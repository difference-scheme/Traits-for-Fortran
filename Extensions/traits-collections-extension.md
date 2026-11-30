# Traits extension: collection types and dynamically sized type arguments

*A proposed extension to the Fortran traits proposal, motivated by
Swift's collection types `Array`, `Set` and `Dictionary`
([lfortran/lfortran#19454](https://github.com/lfortran/lfortran/issues/19454)).
It follows the format of the
[DI extension](traits-di-extension.md). Statements about the
LFortran prototype refer to its `traits_06` branch at commit
`7ef3a2cf2b`.*

## 1. Introduction

Collection types are needed in every area of modern programming:
- **Growable one-dimensional arrays** with polymorphic, heterogeneous
  elements, from which single entries are appended and removed. The
  Observer pattern, for example, keeps such a list of subscribers.
- **Multi-dimensional arrays** of polymorphic elements. A PDE solver
  stores one boundary condition, of a trait `IBCondition`, for each side
  of each dimension, and each one may be of a different implementing
  type.
- **Hash maps** from keys to values of any type. A DI container, for
  example, maps trait names to factories.

Fortran's arrays are multi-dimensional, but all their elements have one
type: the elements of a `class(T)` array also share one dynamic type.
Fortran has no hash map at all, so users write one for every key and
value type they need.

This document:
- shows what the LFortran prototype can already do (Sect. 1.1);
- analyzes how Swift's collections work (Sect. 2);
- proposes the Fortran extensions needed for a library of comparable
  functionality (Sect. 3);
- sketches the library, an intrinsic module `containers`
  (Sect. 4);
- gives a staged work plan for the prototype (Sect. 5);
- closes with restrictions, open questions and an outlook
  (Sect. 6).

### 1.1 What is possible today

Generic derived types with type parameters, and trait parameters
(`{AnyTrait :: U}`, DI extension E1), already allow containers that are
generic over *either* concrete types *or* traits.

**A container over concrete types.** This `Array{U}` grows its storage
geometrically. It compiles and runs with any concrete type argument,
including an instance of itself:

```fortran
type, sealed :: Array{U}
   type(U), allocatable :: e(:)
   integer :: n = 0
contains
   procedure, pass :: append
   procedure, pass :: item
   procedure, pass :: length
end type

type(Array{integer})        :: a      ! works
type(Array{Array{integer}}) :: aa     ! works
```

**A container over a trait.** The `Array{AnyTrait :: U}` of #19454, with
a component `type(Entry{U}), allocatable :: elements(:)` and
`class(U), allocatable :: elem` in `Entry{AnyTrait :: U}`, stores
objects of *different* types that implement `U`.
`type(Array{IObserver})` holds subscribers of types `A` and `B` and
dispatches `notify` to each of them.

**One container for both, with manual boxing.** The concrete-type
`Array{U}` above also accepts an *instance of a box type* as its
argument:

```fortran
type :: Box{AnyTrait :: P}
   class(P), allocatable :: v
end type

type(Array{Box{IObserver}}) :: subs
call subs%append(Box{IObserver}(A(1)))
call subs%append(Box{IObserver}(B()))
bx = subs%item(2)
call bx%v%notify(42)
```

This already works. It shows that a single implementation is possible
in principle. What remains is boilerplate that the user must write: the
`Box` type, the explicit `Box{IObserver}(...)` constructors, and the
`%v` on every access.

**A hash map over a user trait.** A trait with an operator requirement
and a message,

```fortran
abstract interface :: IHashable
   function hash(self) result(h)
      type(itself), pass, intent(in) :: self
      integer(int64) :: h
   end function
   elemental function operator(==)(lhs, rhs) result(res)
      type(itself), intent(in) :: lhs, rhs
      logical :: res
   end function operator(==)
end interface IHashable
```

implemented for `integer` by `implements IHashable :: integer`,
constrains the key of a working `Dict{IHashable :: K, V}`. Its generic
body calls `key%hash()` and `self%keys(i) == key`.

**What does not work.** The prototype stops at five points:
1. **Existential type arguments.** `type(Vector{class(IShape)})` is
   rejected with "this generic type argument is not implemented yet".
   As a result, a library-grade container needs either two
   implementations, one over types and one over traits, or manual boxing.
2. **Strings of varying length.** A type argument must have a constant
   length (TD-21 of the prototype's decisions record), so
   `Dict{character(len=:), V}` is not possible. String keys, the most
   common kind, need fixed-length padding. Furthermore, "intrinsic
   implementations currently require a scalar numeric or logical
   type", so no character type can implement `IHashable`.
3. **No predefined `Hashable`.** The intrinsic module `generics` exports
   only the type set `Numeric`. Every user has to declare a hashable
   trait and implement it for each intrinsic key type.
4. **Instances are not shared between program units** (TD-25). An
   `Array{integer}` returned by a module procedure and a variable
   `type(Array{integer})` of the main program are different types:
   assigning one to the other is "Type mismatch in assignment". A
   container library cannot be used across modules until this is
   resolved.
5. **Every binding is checked for every instance** (TD-27). A method
   like `contains(x)`, which needs `==` on the elements, cannot be bound
   to `Array{U}` if `U` may lack `==`.

Two prototype bugs also came up:
- `call move_alloc(tmp, self%e)` on `type(U)` arrays inside a method of a
  generic type fails the ASR verifier
  (`asr.verify.type_parameter.concrete_executable`, in the
  `intrinsic_subroutine` pass).
- LFortran does not reallocate on assignment by default (TD-28), so
  `self%e = [self%e, x]` needs `--realloc-lhs-arrays`.

### 1.2 The goal

A single implementation of each collection, which the user instantiates
for any concrete type, any existential, and strings of any length:

```fortran
use, intrinsic :: containers, only: Array, Dictionary

type(Array{real(real64)})                   :: xs
type(Array{class(IObserver)})               :: subscribers
type(Dictionary{character(len=:), integer}) :: counts

call xs%append(1.5_real64)
call subscribers%append(Printer())          ! heterogeneous elements
call subscribers%append(Logger("run.log"))
call counts%insert("apple", 3)              ! keys of any length
call counts%insert("kiwi",  1)
print *, counts%get("apple"), counts%get("plum", default=0)
```

Heterogeneous native arrays of any rank also become available, without
any container:

```fortran
type(class(IBCondition)) :: bc(2, 3)        ! one per side and dimension
bc(1, 1) = Dirichlet(0.0)
bc(2, 1) = Neumann(1.0)
call bc(2, 1)%apply(u)
```

With this extension:
- **One implementation:** each collection is written once, with
  `type(U)` declarations only.
- **No boxing boilerplate:** the compiler boxes and unboxes.
- **Hash maps out of the box:** `Hashable` is predefined, and every
  intrinsic type implements it, including `character(len=:)`.
- **Portability:** the library lives in an intrinsic module
  `containers`, so it is portable across processors that support traits.

## 2. How it works in Swift

### 2.1 Usage

```swift
var xs: [Double] = [1.0, 2.0]                  // Array<Double>
var subscribers: [any IObserver] = []          // Array<any IObserver>
subscribers.append(Printer())
subscribers.append(Logger("run.log"))
for s in subscribers { s.notify(42) }

var counts: [String: Int] = [:]                // Dictionary<String, Int>
counts["apple", default: 0] += 1
if let n = counts["kiwi"] { print(n) }

var seen: Set<String> = ["a", "b"]
seen.insert("c")
```

### 2.2 The language features involved

**Unconstrained generic structs.** The three collections are ordinary
library types:
- `struct Array<Element>`;
- `struct Set<Element: Hashable>`;
- `struct Dictionary<Key: Hashable, Value>`.

`[T]` and `[K: V]` are sugar for `Array<T>` and `Dictionary<K, V>`.

**Existential types are types.** `any IObserver` is a type in its own
right, so it can be the argument of an unconstrained parameter:
`Array<any IObserver>`. Its values are *existential containers*:
- a fixed-size inline value buffer of three words;
- a pointer to the type metadata of the dynamic type;
- one witness-table pointer per protocol.

A value too large for the buffer is boxed on the heap. Every
`any IObserver` therefore has the same size, so an array of them is an
ordinary contiguous array whose elements have different dynamic types.
Since Swift 5.7 (SE-0309) every protocol can be used this way.

**Generic code is unaware of existentials.** Inside `Array`, a
temporary is just `var tmp: Element`. This works for `Element = Double`,
`Element = MyStruct` and `Element = any IObserver` alike, because
generic code manipulates values only through the *value witness table*
of `Element`'s metadata (size, alignment, copy, move, destroy). For
`any P`, that table describes the existential container.

**Value semantics with copy-on-write.** The collections are structs:
assignment copies them. Their storage is a reference-counted heap
buffer that a copy shares. A mutation first checks
`isKnownUniquelyReferenced` and copies the buffer only if it is shared.

**`Hashable` and `Hasher`** (SE-0206).
`protocol Hashable: Equatable { func hash(into hasher: inout Hasher) }`.
A type feeds its significant components into the hasher, which runs a
keyed SipHash. The seed is random per process, so iteration order changes
between runs. Setting `SWIFT_DETERMINISTIC_HASHING` disables the random
seed. `Equatable` requires `static func == (Self, Self) -> Bool`, and
`!=` is derived. For structs and enums whose stored properties are all
`Hashable`, the compiler *synthesizes* the conformance (SE-0185).

**Conditional conformance** (SE-0143).
`extension Array: Hashable where Element: Hashable` makes
`[[Int]]` and `Set<[Int]>` valid. *Constrained extensions* add methods
only for some arguments, for example `sort()` where `Element: Comparable`
and `firstIndex(of:)` where `Element: Equatable`.

**Subscripts and optionals.**
- `a[i]` reads and writes an element. Out-of-range indices trap.
- `d[k]` returns `Value?`, which is `nil` if `k` is absent.
- `d[k] = nil` removes `k`.
- `d[k, default: v]` reads with a fallback, and is mutable in place.

**Literals and iteration.**
- `ExpressibleByArrayLiteral` and `ExpressibleByDictionaryLiteral` let
  `[1, 2]` and `["a": 1]` build collections.
- `for x in c` uses `Sequence.makeIterator()`, with an associated type
  `Element`.

### 2.3 Existentials and constraints

An existential does **not** in general satisfy its own protocol as a
generic constraint. `any Hashable` does not conform to `Hashable`,
because `==` takes two values of the *same* type, which two existentials
need not have. Swift's answers are:
- **`AnyHashable`,** a type-erasing struct. Two values are equal when
  their dynamic types are equal and their values are equal by that
  type's `==`. `Dictionary<AnyHashable, V>` thus has heterogeneous keys.
- **Implicit opening** (SE-0352, Swift 5.7). A *single* `any P` value
  can be passed to a generic `<T: P>(_ x: T)`. The compiler opens the
  box and binds `T` to the dynamic type. An `[any P]` still cannot be
  passed to `<T: P>(_ xs: [T])`.

`Array<any P>` itself needs neither: `Array`'s parameter is
unconstrained.

### 2.4 What Swift does at run time

Swift compiles a generic once and passes metadata and witness tables at
run time. Specialization is an optimization. An `Array<any P>` is thus
not a special case: its `Element` metadata is that of the existential
container.

Fortran's generics are instantiated statically. The equivalent of
"`Element` is an existential" is that the type argument is a fixed-size
box type. The instance is then ordinary static code, and only calls on
the boxed values dispatch dynamically.

**Multi-dimensional collections.** Swift has none: a matrix is `[[T]]`.

## 3. The Fortran design

### 3.1 Overview

| Swift | Fortran (this proposal) | |
|---|---|---|
| `Array<any P>`: an existential as a type argument | `Array{class(P)}`: dynamically sized type arguments | C1 |
| `any P` as a value type, `[any P]` | box types `type(class(P))`; heterogeneous arrays of any rank | C2 |
| `[String]` (strings of differing length) | `type(character(len=:))`: jagged string arrays; `Array{character(len=:)}` | C1, C2 |
| `[1, 2]` with an existential element type | `[type(class(P)) :: Sq(1.), Circ(2.)]` | C2 |
| (one type `Array<Int>` everywhere) | one identity of an instance across program units | C3 |
| `Equatable`, `Hashable`, `Comparable`, `Hasher` | predefined in the intrinsic module `generics` | C4 |
| synthesized `Hashable` | synthesized componentwise conformances | C4 |
| conditional conformance, constrained extensions | conditional `implements` of generic types | C5 |
| `AnyHashable`, implicit opening | existentials that satisfy constraints | C6 |
| `Array`, `Set`, `Dictionary` | intrinsic module `containers` | Sect. 4 |
| COW value semantics | Fortran value semantics (deep copy), by-reference arguments | (existing) |
| subscripts, optionals, `for ... in` | methods: `item`, `get(key, default=)`, `lookup`, positional `key_at(i)` | (library) |

Not adopted in the first stages:
- **Subscript syntax and iteration statements.** Fortran has no
  user-defined element reference and no iterator protocol. Methods
  cover the functionality, and Sect. 6 treats both as outlook.
- **Optionals.** `contains`, `get(key, default=)` and
  `lookup(key, value, found)` take their place.
- **Copy-on-write.** Assignment of a derived type with allocatable
  components already has value semantics. Arguments are passed by
  reference, so passing a collection to a procedure never copies it.
  COW would only be an optimization of assignment, which a processor may
  apply without any language change.

### 3.2 C1: Dynamically sized type arguments

**Definition.** A *dynamically sized type* (DST) is one of:
- `class(P)`, where `P` is a trait, a trait combination such as
  `IA + IB`, an extensible derived type, or `*`;
- `character(len=:, kind=k)`.

These are exactly the declaration type specifiers whose objects Fortran
allows only as allocatables, pointers or dummy arguments, because the
size of a value is known only at run time.

**Rule.** A DST may be the type argument of a type parameter whose
constraints it satisfies (Sect. 3.7 extends this):
- `class(...)` satisfies the unconstrained `AnyType`.
- `character(len=:, kind=k)` satisfies every trait that the language
  declares for all character types of kind `k`, including the C4 traits.

```fortran
type(Array{class(IObserver)})                       :: subscribers
type(Array{class(*)})                               :: anything
type(Array{class(Shape)})                           :: shapes    ! extensible derived type
type(Dictionary{character(len=:), class(IFactory)}) :: factories
```

**Meaning inside the generic.** Substitution semantics apply unchanged.
Every `type(U)` becomes `type(class(P))`, or `type(character(len=:))`,
which is a *box type* (C2). The generic body is written, and
type-checked, exactly as for a concrete `U`. It cannot tell, and need
not know, that `U` is a DST. For an unconstrained `U` it can only copy,
store, pass and return values, and none of these depends on the size of
a value.

**This answers the technical question of #19454.** No new declaration
syntax is needed to "subsume `type` and `class`". The natural Fortran
counterpart of Swift's `var tmp: Element` is `type(U) :: tmp`, and
substituting a DST into `type(...)` yields a box. The alternatives were
considered and rejected:
- **`class(U)` in generic code.** A `class` array has one dynamic type
  for all its elements, so it does not give heterogeneous arrays. A
  non-allocatable `class` scalar must be a dummy argument. And
  `class(U)` would have no sensible meaning for `U = integer`.
- **A new specifier for "type or class".** It is not needed once
  `type(U)` of a DST is a box.
- **Fortran 2023's `typeof`/`classof`.** They copy the declared type of
  an existing object and do not change element-wise polymorphism.
- **A Swift-like `any(P)` type specifier.** It would be a new keyword,
  it does not cover strings, and it is not what substitution into
  `type(U)` produces.

**`{AnyTrait :: U}` remains.** Trait parameters stay what the DI
extension needs: `class(P)` declarations, `select type` guards and
`type_name{P}()`. For containers, `{U}` with a `class(P)` argument
supersedes `{AnyTrait :: U}` and its `Entry` boxes.

### 3.3 C2: Box types

`type(class(P))` and `type(character(len=:, kind=k))` are
*declaration type specifiers*. They extend the existing Fortran 2008
`TYPE(intrinsic-type-spec)`, as in `type(integer) :: i`. A box is a
**nonpolymorphic** object of fixed size that **owns** one value of a
DST:
- for `type(class(P))`, a polymorphic object of declared type `P`, of
  any dynamic type that conforms to or extends `P`;
- for `type(character(len=:))`, a string of any length.

Boxes can be declared anywhere a variable can:

```fortran
type(class(IBCondition))  :: bc(2, 3)       ! heterogeneous, any rank
type(character(len=:))    :: names(3)       ! jagged: each its own length
type(class(*)), allocatable :: row(:)

names = [type(character(len=:)) :: "x", "Fortran", "is"]
bc(1, 1) = Dirichlet(0.0)
print *, len(names(2))                      ! 7
```

**Definition of a box's value.** Intrinsic assignment `b = expr` to a
box is defined whenever `expr` could be assigned to a
`class(P), allocatable` (or `character(len=:), allocatable`) variable.
The box takes the dynamic type (or length) of `expr`, and receives a
copy of its value, as on assignment to an allocatable polymorphic
variable (F2018 10.2.1.3). Box-to-box assignment copies the value. The
value a box held before is finalized.

**Reference to a box's value.** A box designates its value wherever a
`class(P)` (or `character`) object is permitted:
- type-bound calls, `call bc(2, 1)%apply(u)`;
- actual arguments to `class(P)` or `character(*)` dummies;
- `select type` and `associate` selectors;
- intrinsic inquiries, such as `len(names(2))`;
- operands and input/output.

**State.** A box that has not been given a value is *unallocated*.
`allocated(b)` inquires it, and referencing its value is an error, which
the processor should detect at run time. `deallocate(b)` returns it to
that state. A sparse boundary-condition array thus needs no extra flags.

**Argument association.** A box dummy is associated with a box actual of
the same box type. If the dummy is `intent(in)` and has no `pointer` or
`allocatable` attribute, the actual may also be any expression whose
value could be assigned to the box (*boxing conversion*). The processor
then passes a temporary box, or a borrowed view of the actual's value.
This is what makes `call subscribers%append(Printer())` work against
`append`'s `type(U), intent(in)` dummy.

**Arrays and constructors.**
- A box has a fixed size, so arrays of boxes are ordinary Fortran
  arrays: any rank, sections, `reshape`, `move_alloc`, allocatable and
  pointer arrays.
- An array constructor with a box type-spec,
  `[type(class(IShape)) :: Square(1.), Circle(2.)]`, boxes each item.
  Without the type-spec, the items of an array constructor must still
  have one type (F2018 7.8). This gives heterogeneous and jagged array
  literals.

**Identity.** Two box types are the same type when their `P` is the same
trait, combination, derived type or `*`, or their character kinds
agree. This holds in every scoping unit, as for intrinsic types.

**Relation to existing `class` arrays.** The two kinds of arrays differ
only in their elements:
- `class(P), allocatable :: a(:)` keeps its Fortran meaning: one dynamic
  type for all elements (TD-46).
- `type(class(P)), allocatable :: a(:)` is an array whose elements each
  have their own dynamic type.

### 3.4 C3: One identity of an instance across program units

Two instances of a generic derived type are the same type, in every
program unit, when three things agree:
- the generic type;
- the type arguments, where box types count as in C2;
- the conformances selected for the arguments.

`type(Array{integer})` declared in a client is then the same type as the
result of a function of another module that returns one.

This is a prerequisite of any container library. It is the "planned
work" of the prototype's TD-25. It is not a new language idea: a
derived type normally has one definition. Under separate compilation,
the processor may emit an instance's procedures in every unit that
needs them and merge the duplicates at link time, as C++ does for
templates (`linkonce_odr`/COMDAT). With the intrinsic types' conformances
predefined in `generics` (C4), coherence is automatic for the most
common arguments.

### 3.5 C4: Predefined `Equatable`, `Hashable`, `Comparable` and `Hasher`

The intrinsic module `generics` gains:

```fortran
abstract interface :: Equatable
   elemental function operator(==)(lhs, rhs) result(res)
      type(itself), intent(in) :: lhs, rhs
      logical                  :: res
   end function operator(==)
end interface Equatable

abstract interface, extends(Equatable) :: Hashable
   subroutine hash(self, hasher)
      import :: Hasher
      type(itself), pass, intent(in)    :: self
      type(Hasher),       intent(inout) :: hasher
   end subroutine hash
end interface Hashable

abstract interface, extends(Equatable) :: Comparable
   elemental function operator(<)(lhs, rhs) result(res)
      type(itself), intent(in) :: lhs, rhs
      logical                  :: res
   end function operator(<)
end interface Comparable

type, sealed :: Hasher          ! components private, processor dependent
contains
   procedure :: combine         ! subroutine combine{Hashable :: T}(self, value)
   procedure :: finalize        ! function finalize(self) result(h), integer(int64) :: h
end type Hasher
```

In generic code constrained by `Equatable`, `a /= b` means
`.not. (a == b)`. With `Comparable`, `>`, `<=` and `>=` are derived from
`<` and `==` in the same way. Generic code never needs a second
requirement for them.

**User types** implement `Hashable` as any trait with an operator
requirement:

```fortran
type, sealed :: Point
   integer :: x, y
end type

implements Hashable :: Point
   procedure, static :: operator(==) => point_eq
   procedure, pass   :: hash         => point_hash
end implements

subroutine point_hash(self, hasher)
   type(Point),  intent(in)    :: self
   type(Hasher), intent(inout) :: hasher
   call hasher%combine(self%x)          ! combine{integer}, inferred
   call hasher%combine(self%y)
end subroutine
```

Like Swift, the design passes a `Hasher` to `hash` instead of having
`hash` return an integer. The type only lists its significant
components, and the hasher mixes them well. Combining hash values by
hand is a frequent source of poor hash functions.

**Synthesized conformances.** An `implements Equatable`, `Hashable` or
`Comparable` statement for a derived type may bind nothing. The
compiler then synthesizes `==` and `hash` componentwise, and `<`
lexicographically in component order. This requires every component to
conform, and no component may be a pointer. It corresponds to Swift's
SE-0185, and removes the remaining boilerplate:

```fortran
implements Hashable :: Point            ! == and hash synthesized
end implements
```

**Intrinsic types** implement the traits by language rule. The
conformances live in `generics`, are visible wherever the trait is, and
cannot be redeclared:

| type | `Equatable` / `Hashable` | `Comparable` |
|---|---|---|
| `integer(*)` | `==` | `<` |
| `logical(*)` | `==` bound to `.eqv.` | — |
| `character(kind=*, len=*)`, including `len=:` | `==` with blank padding; `hash` ignores trailing blanks | `<` (collating sequence, blank padding) |
| `real(*)` | IEEE `==`; `hash` maps `-0.0` to `+0.0` | `<` |
| `complex(*)` | componentwise | — |

Three consequences follow from keeping Fortran's own `==`:
- **Trailing blanks.** `"a"` and `"a  "` are the same key, because
  Fortran's `==` pads with blanks. The hash must therefore ignore
  trailing blanks.
- **`real` keys behave as in Swift.** `-0.0` and `+0.0` are one key. A
  NaN key can be inserted but never found again, since `NaN == NaN` is
  false. The documentation of `containers` states this, as Swift's
  does.
- **`logical`.** Fortran has no `==` for `logical`, so the conformance
  binds the requirement to `.eqv.`.

**Determinism.** The hasher is deterministic for a given processor, with
no random seed. Section 4 makes iteration order independent of hashing
altogether, so results are reproducible across runs. Resistance to
hash-flooding attacks is not a goal.

### 3.6 C5: Conditional bindings and conditional conformance

An `implements` statement of a generic type may *strengthen* the
constraints of the type's parameters. Its bindings and conformances
then exist only in the instances whose arguments satisfy the stronger
constraints:

```fortran
implements :: Array{Equatable :: U}          ! a constrained extension
   procedure :: contains => array_contains
   procedure :: index_of
end implements

implements :: Array{Comparable :: U}
   procedure :: sort
end implements

implements Hashable :: Array{Hashable :: U}  ! conditional conformance
   procedure, static :: operator(==) => array_eq
   procedure, pass   :: hash         => array_hash
end implements
```

`type(Array{integer})` then has `contains`, `sort` and `hash`.
`type(Array{class(IObserver)})` has none of them, and calling
`subscribers%sort()` is a compile-time error naming the unmet
constraint. `Set{Array{integer}}` and `Dictionary{Array{integer}, V}`
become valid.

The bindings of each `implements` statement are checked against its own
constraints, at the definition, and are instantiated only where they
apply. This also replaces the prototype's eager check of every binding
for every instance (TD-27).

Until C5 exists, the same algorithms are free generic procedures of
`containers`: `index_of{Equatable :: T}(a, x)` and
`sort{Comparable :: T}(a)`.

### 3.7 C6: Existentials that satisfy constraints

C1 admits `class(P)` only for unconstrained parameters. C6 lets a box
type satisfy two kinds of constraints.

**Self-conformance.** `class(P)` satisfies a constraint `Q` when two
conditions hold:
- `Q` is `P` or one of its ancestors;
- `Q` is *dynamically usable*: each of its requirements is a message
  whose only `type(itself)` argument is the receiver, and it has no
  initializer, operator or associated-type requirements.

The box then implements `Q` by forwarding each message to its value.
This lets a generic algorithm constrained by `IShape` accept an
`Array{class(IShape)}`. It is more than Swift's implicit opening, which
cannot do this for arrays.

**`Hashable` existentials (the `AnyHashable` rule).**
`type(class(Hashable + P))` satisfies `Hashable` as follows:
- `a == b` is true when the dynamic types are the same and their `==`
  holds;
- `hash` combines the identity of the dynamic type with the value's
  `hash`.

`Dictionary{class(Hashable), V}` then has heterogeneous keys, as Swift's
`Dictionary<AnyHashable, V>`.

C6 needs runtime dispatch of `==`, a requirement with two `itself`
operands. The prototype does not yet support such runtime views over
operator requirements. C6 is therefore the last stage.

## 4. The `containers` module

The module provides `Array{U}`, `Set{Hashable :: E}` and
`Dictionary{Hashable :: K, V}`. Its interfaces are standardized, and its
implementation is processor dependent. Everything below can, however,
be written in Fortran with C1–C4, which keeps the design honest.

### 4.1 Common conventions

- **Indexing.** Indices start at 1. An index out of range, or a missing
  key without `default=`, stops the program with an error message, as
  Swift traps.
- **Values.** Collections are values. Assignment copies, and arguments
  are passed by reference.
- **Construction.**
  - An empty collection is the structure constructor with explicit type
    arguments, e.g. `Dictionary{character(len=:), integer}()`, or the
    default initialization of a declared variable.
  - Initializers from Fortran arrays infer the arguments:
    `Array([1, 2, 3])`,
    `Set([type(character(len=:)) :: "a", "bc"])`,
    `Dictionary(keys=[...], values=[...])`.
- **Order.** `Set` and `Dictionary` iterate in *insertion order*, as
  Python's `dict` does. Updating the value of an existing key keeps its
  position. A removed and re-inserted key moves to the end. Unlike
  Swift's unspecified order, this makes output reproducible across
  runs and processors.
- **Positional access.** `item(i)`, `key_at(i)`, `value_at(i)` and
  `element_at(i)` replace iteration. Positions are those of the
  entries present, so they are invalidated by removal.

### 4.2 `Array{U}`

| Swift | Fortran |
|---|---|
| `[T]()`, `[1, 2, 3]` | `Array{T}()`, `Array([1, 2, 3])` |
| `a.append(x)`, `a.append(contentsOf: b)` | `call a%append(x)`, `call a%append_all(b)` |
| `a.insert(x, at: i)`, `a.remove(at: i)`, `a.removeLast()`, `a.removeAll()` | `call a%insert(x, i)`, `call a%remove_at(i)`, `call a%remove_last()`, `call a%clear()` |
| `a[i]`, `a[i] = x` | `a%item(i)`, `call a%set_item(i, x)` |
| `a.first`, `a.last` | `a%first()`, `a%last()` |
| `a.count`, `a.isEmpty`, `a.capacity`, `a.reserveCapacity(n)` | `a%size()`, `a%is_empty()`, `a%capacity()`, `call a%reserve(n)` |
| `Array(a)` as a plain buffer | `a%to_array()`, a Fortran array `type(U)`, of boxes for a DST |
| `a.contains(x)`, `a.firstIndex(of: x)` (`Equatable`) | `a%contains(x)`, `a%index_of(x)` (C5) |
| `a.sort()` (`Comparable`) | `call a%sort()` (C5) |

Implementation sketch:

```fortran
type, public, sealed :: Array{U}
   private
   type(U), allocatable :: elems(:)
   integer :: n = 0
contains
   initial   :: from_array
   procedure :: append, item, reserve, capacity
   procedure :: size => array_size
   ! ... the other bindings of the table
end type Array

contains

function from_array(xs) result(self)
   type(U), intent(in) :: xs(:)
   type(Array{U})      :: self
   call self%reserve(size(xs))
   self%elems(1:size(xs)) = xs
   self%n = size(xs)
end function from_array

subroutine reserve(self, cap)
   type(Array{U}), intent(inout) :: self
   integer,        intent(in)    :: cap
   type(U), allocatable :: tmp(:)
   if (self%capacity() >= cap) return
   allocate(tmp(max(cap, 4)))
   tmp(1:self%n) = self%elems(1:self%n)
   call move_alloc(tmp, self%elems)
end subroutine reserve

subroutine append(self, x)
   type(Array{U}), intent(inout) :: self
   type(U),        intent(in)    :: x
   if (self%n == self%capacity()) call self%reserve(2*self%n)
   self%n = self%n + 1
   self%elems(self%n) = x
end subroutine append

function item(self, i) result(x)
   type(Array{U}), intent(in) :: self
   integer,        intent(in) :: i
   type(U)                    :: x
   if (i < 1 .or. i > self%n) error stop "Array: index out of range"
   x = self%elems(i)
end function item
```

For `U = class(IObserver)`, `elems` is an array of boxes. Each element
holds its own dynamic type, `x` in `append` is boxed by the caller, and
`item` returns a box whose value the caller uses directly:

```fortran
type(class(IObserver)) :: s
do i = 1, subscribers%size()
   s = subscribers%item(i)
   call s%notify(42)
end do
```

`tmp(1:self%n) = self%elems(1:self%n)` in `reserve` copies each value.
Swift moves elements instead. Since the old storage is freed right
after, an intrinsic `containers` may move them, with amortized O(1)
`append` either way.

### 4.3 `Set{Hashable :: E}`

| Swift | Fortran |
|---|---|
| `Set<E>()`, `Set([..])` | `Set{E}()`, `Set([..])` |
| `s.insert(x)`, `s.remove(x)`, `s.contains(x)` | `call s%insert(x)`, `call s%remove(x)`, `s%contains(x)` |
| `s.count`, `s.isEmpty`, `for x in s` | `s%size()`, `s%is_empty()`, `s%element_at(i)` |
| `s.union(t)`, `s.intersection(t)`, `s.subtracting(t)`, `s.isSubset(of: t)` | `s%union(t)`, `s%intersection(t)`, `s%subtracting(t)`, `s%is_subset_of(t)` |
| `Array(s)` | `s%to_array()` |

`Set{E}` is a `Dictionary{E, ...}` without values, and shares its
implementation.

### 4.4 `Dictionary{Hashable :: K, V}`

| Swift | Fortran |
|---|---|
| `[K: V]()`, `["a": 1]` | `Dictionary{K, V}()`, `Dictionary(keys=[...], values=[...])` |
| `d[k] = v`, `d.updateValue(v, forKey: k)` | `call d%insert(k, v)` |
| `d[k]!` | `d%get(k)` |
| `d[k, default: v]` | `d%get(k, default=v)` |
| `if let v = d[k]` | `call d%lookup(k, v, found)` |
| `d[k] != nil` | `d%contains(k)` |
| `d[k] = nil`, `d.removeValue(forKey: k)`, `d.removeAll()` | `call d%remove(k)`, `call d%clear()` |
| `d.count`, `d.isEmpty` | `d%size()`, `d%is_empty()` |
| `d.keys`, `d.values` | `d%keys()`, `d%values()`, as `Array{K}`, `Array{V}` |
| `for (k, v) in d` | `do i = 1, d%size()` with `d%key_at(i)`, `d%value_at(i)` |

The implementation uses the compact layout of CPython's `dict`:
- dense arrays of keys and values, in insertion order;
- a sparse, open-addressing index table into them.

```fortran
type, public, sealed :: Dictionary{Hashable :: K, V}
   private
   type(K), allocatable :: ekeys(:)      ! entries, in insertion order
   type(V), allocatable :: evals(:)
   logical, allocatable :: live(:)       ! .false. once removed
   integer, allocatable :: index(:)      ! 0 empty, -1 deleted, else entry
   integer :: used = 0, count = 0
contains
   procedure :: insert, get, lookup, contains, remove
   ! ...
end type Dictionary

contains

integer function find_slot(self, key) result(s)
   ! slot of key in index(:), or else the slot where it is to be inserted
   type(Dictionary{K,V}), intent(in) :: self
   type(K),               intent(in) :: key
   type(Hasher) :: h
   integer :: mask, e, free
   call key%hash(h)                      ! static: K's conformance
   mask = size(self%index) - 1           ! size(index) is a power of 2
   s    = int(iand(h%finalize(), int(mask, int64))) + 1
   free = 0
   do
      e = self%index(s)
      if (e == 0) then
         if (free /= 0) s = free
         return
      else if (e < 0) then
         if (free == 0) free = s
      else if (self%ekeys(e) == key) then
         return
      end if
      s = iand(s, mask) + 1              ! linear probing
   end do
end function find_slot

subroutine insert(self, key, val)
   type(Dictionary{K,V}), intent(inout) :: self
   type(K),               intent(in)    :: key
   type(V),               intent(in)    :: val
   integer :: s
   call make_room(self)                  ! grows and compacts at 2/3 load
   s = find_slot(self, key)
   if (self%index(s) > 0) then
      self%evals(self%index(s)) = val    ! existing key keeps its position
   else
      self%used  = self%used + 1
      self%count = self%count + 1
      self%ekeys(self%used) = key
      self%evals(self%used) = val
      self%live(self%used)  = .true.
      self%index(s) = self%used
   end if
end subroutine insert

function get(self, key, default) result(val)
   type(Dictionary{K,V}), intent(in) :: self
   type(K),               intent(in) :: key
   type(V), optional,     intent(in) :: default
   type(V)                           :: val
   integer :: e
   e = 0
   if (self%count > 0) e = self%index(find_slot(self, key))
   if (e > 0) then
      val = self%evals(e)
   else if (present(default)) then
      val = default
   else
      error stop "Dictionary: key not found"
   end if
end function get
```

With `K = character(len=:)`, the following happens:
- `ekeys` is a jagged array of strings;
- `key%hash(h)` and `==` are the intrinsic conformances of C4;
- `call d%insert("apple", 3)` boxes `"apple"` by boxing conversion.

With `V = class(IFactory)`, the values are boxes of different dynamic
types.

### 4.5 Uses

**Observer pattern.**

```fortran
type, sealed :: Subject
   private
   type(Array{class(IObserver)}) :: observers
contains
   procedure :: attach, notify_all
end type

subroutine attach(self, o)
   type(Subject),    intent(inout) :: self
   class(IObserver), intent(in)    :: o
   call self%observers%append(o)        ! boxing conversion
end subroutine
```

**Boundary conditions** use a native box array (C2), of any rank:

```fortran
type, sealed :: Solver
   type(class(IBCondition)) :: bc(2, 3)  ! (side, dimension)
end type

solver%bc(:, 1) = [type(class(IBCondition)) :: Dirichlet(0.0), Neumann(1.0)]
do d = 1, 3
   do side = 1, 2
      call solver%bc(side, d)%apply(u, side, d)
   end do
end do
```

A Swift-like nested container,
`Array{Array{class(IBCondition)}}`, works as well.

**DI container.** The hand-written `HashMapMod` (147 lines) of
[FortranDIContainer](https://github.com/difference-scheme/FortranDIContainer),
a `HashMap{AnyTrait :: T}` with `character(:)` keys, separate chaining
and pointer components, is replaced by one declaration:

```fortran
type(Dictionary{character(len=:), class(IFactory)}) :: factories

call self%factories%insert(type_name{P}(qualified=.true.), Factory(ctor))
fact = self%factories%get(type_name{P}(qualified=.true.))
```

**Counting words** needs no type declarations beyond the dictionary:

```fortran
type(Dictionary{character(len=:), integer}) :: counts
do i = 1, size(words)
   call counts%insert(words(i), counts%get(words(i), default=0) + 1)
end do
```

### 4.6 What the compiler does

For `type(Array{class(IObserver)}) :: subscribers` and
`call subscribers%append(Printer())`:
1. **Bind the argument (C1).** `U = class(IObserver)` is a DST, and `U`
   is unconstrained, so the argument is admissible.
2. **Instantiate.** `Array{class(IObserver)}` is instantiated with every
   `type(U)` replaced by the box type `type(class(IObserver))` (C2). It
   is one type in every program unit (C3).
3. **Box the actual (C2).** `append`'s dummy `x` is
   `type(class(IObserver)), intent(in)`, and `Printer()` is a
   `type(Printer)` value that conforms to `IObserver`. Boxing conversion
   passes a box holding it, or a borrowed view of it.
4. **Copy into storage.** `self%elems(self%n) = x` is box-to-box
   assignment: it allocates the element's value with dynamic type
   `Printer` and copies it.
5. **Dispatch on use.** `s = subscribers%item(i)` copies a box out, and
   `call s%notify(42)` dispatches through the box's witness for
   `IObserver`, as on any trait object.

No code is generated at run time, and only the calls on the elements
dispatch dynamically.

## 5. Work plan for the LFortran prototype

Each stage ends with integration tests run in normal and `--fast` modes,
with `--separate-compilation` and with `--detect-leaks`. Sect. 1.1's
probes become regression tests.

**Stage 0: prerequisites (no new syntax).**
1. **C3, one identity of an instance across program units (TD-25).**
   - Mangle instances canonically, by generic type, arguments and
     selected conformances.
   - Emit instance procedures and witnesses as mergeable (`linkonce_odr`)
     definitions.
   - Record in module files the instances that a unit's public entities
     use.
   - Test: a module function returning `type(Array{integer})`, assigned
     in the main program.
2. **Character conformances.**
   - Lift "intrinsic implementations currently require a scalar numeric
     or logical type".
   - Allow kind and length wildcards in the predefined conformances.
3. **Bug: `move_alloc` of `type(U)` arrays in a generic method** fails
   the ASR verifier. File an issue and fix it.
4. **Reallocation on assignment.** Generic container code must not
   depend on `--realloc-lhs-arrays` (TD-28). Compile the intrinsic
   module with standard semantics, or write it with explicit
   allocation.

**Stage 1: the minimal essential features.** After this stage, the
library is usable for every case of #19454.
1. **C1 and C2 for `class(trait)` and trait combinations.** The box is
   what Sect. 1.1's `Box{AnyTrait :: P}` already does: a scalar
   allocatable trait-object owner. Represent `type(class(P))` in ASR by
   a canonical, compiler-synthesized derived type with one
   `class(P), allocatable` component, identified by `P`. Make value
   references explicit member accesses inserted in AST→ASR. Then copies,
   finalization, arrays, intent checks and separate compilation reuse
   the existing machinery, and backends stay unchanged. Diagnostics
   print `type(class(P))`, never the synthesized name.
2. **C1 and C2 for `character(len=:)`, `class(Base)` and `class(*)`.**
   They work the same way, with a `character(len=:), allocatable` or
   polymorphic allocatable component.
3. **C2's boxing conversion, array constructors with a box type-spec,
   and `allocated` on boxes.**
4. **C4.**
   - Add `Equatable`, `Hashable`, `Comparable` and `Hasher` to
     `generics`.
   - Add the intrinsic conformances of Sect. 3.5.
   - Derive `/=`, `>`, `<=` and `>=` in constrained generic code.
5. **`containers` v1: `Array`, `Set` and `Dictionary`** with the method
   interfaces of Sect. 4. Write them in Fortran with traits and build
   them like `lfortran_intrinsic_generics`. Provide `index_of` and
   `sort` as free generic procedures.
6. **Acceptance programs.**
   - The Observer pattern with heterogeneous subscribers.
   - A 2-D boundary-condition array of `type(class(IBCondition))`.
   - The DI container with `Dictionary{character(len=:), class(IFactory)}`
     replacing `HashMapMod`.
   - Word counting with string keys.
   - Swift ports of `Array`/`Set`/`Dictionary` examples, each with a
     standard-Fortran oracle where one exists.

**Stage 2: library-grade ergonomics.**
1. **C5: conditional bindings and conditional conformance.** Move
   `contains`, `index_of`, `sort`, `==` and `hash` onto `Array` (also
   `Set` and `Dictionary` as `Equatable`/`Hashable`). This replaces the
   eager check of TD-27.
2. **C4's synthesized conformances.**
3. **In-place element access.** An accessor
   `ref(i) result(p)`, with `type(U), pointer :: p` and `self` a
   `target`. Specify that a reallocating operation invalidates it, as
   for C++ iterators. Also `update(key, proc)` for in-place dictionary
   updates.

**Stage 3: existentials as constrained arguments.**
1. **C6 self-conformance** for dynamically usable traits.
2. **The `AnyHashable` rule.** This needs runtime witnesses for `==`.

## 6. Restrictions, open questions and outlook

**Restrictions of this design.**
- **No subscripts.** `a%item(i)` and `call a%set_item(i, x)` are less
  terse than `a[i]`. An element of a function result cannot be
  designated directly, so `subscribers%item(i)%notify()` is not
  Fortran; use an `associate` or a box variable.
- **Rank-1 containers.** `Array` has rank one, as in Swift.
  Multi-dimensional heterogeneous data uses native box arrays (C2), which
  have every rank.
- **Box values are copied.** Copying in and out of a container copies a
  boxed value, as Swift copies an existential's value. Large values that
  should be shared belong behind a pointer, or in an `Array` of a
  derived type with a pointer component.
- **C6 comes last.** Until then, a `class(P)` argument satisfies only
  unconstrained parameters.

**Open questions for review.**
1. **Names.** `Array` is the Swift name, but in Fortran "array" already
   means the language's own arrays. Do the authors prefer `Array`, or
   `List` or `Vector`? The module name `containers` comes from #19454.
2. **Boxing conversion** is proposed for `intent(in)` dummies only.
   Should it also apply to `value` dummies?
3. **Insertion order** (Sect. 4.1) is proposed for reproducibility. It
   costs one extra dense array and a compaction after many removals.
   The alternative is a processor-dependent order, as in Swift.
4. **Should box types extend to other deferred type parameters**, such as
   a parameterized derived type `type(matrix(n=:))`? Their values are
   dynamically sized too.

**Outlook.**
- **Defined element references.** A binding, for example
  `procedure :: element => item, set_item`, through which `a(i)`
  designates an element of a derived-type object. This would give
  Swift's subscripts, including the mutable `d(key, default=0)`.
- **An iteration construct.** For example `do x in c` over a trait
  `Sequence` with an associated type `Element`.
- **Collection literals** beyond array constructors, e.g. dictionary
  literals.
- **Rank genericity** (the main proposal's outlook). A rank-generic
  container type would complement native box arrays.
