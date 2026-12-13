# Traits extension: collection types and existentials as values

*A proposed extension to the Fortran traits proposal, motivated by
Swift's collection types `Array`, `Set` and `Dictionary`
([lfortran/lfortran#19454](https://github.com/lfortran/lfortran/issues/19454)).
It follows the format of the
[DI extension](traits-di-extension.md). Statements about the
LFortran prototype refer to its `traits_06` branch at commit
`7ef3a2cf2b`.*

*Revised after the [review](traits-collections-review.md); the
[answers to the review](traits-collections-review-answers.md) explain
the changes. The main one: `class(P)` objects box their values
implicitly (C1), and strings of differing length are
`class(character(len=:))` (C2). The explicit box types of the first
version are gone, and Swift's `Array` and `Dictionary` are called
`List` and `Dict`.*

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
- closes with restrictions, settled design choices and an outlook
  (Sect. 6).

### 1.1 What is possible today

Generic derived types with type parameters, and trait parameters
(`{AnyTrait :: U}`, DI extension E1), already allow containers that are
generic over *either* concrete types *or* traits.

**A container over concrete types.** This `List{U}` grows its storage
geometrically. It compiles and runs with any concrete type argument,
including an instance of itself:

```fortran
type, sealed :: List{U}
   type(U), allocatable :: e(:)
   integer :: n = 0
contains
   procedure, pass :: append
   procedure, pass :: item
   procedure, pass :: length
end type

type(List{integer})        :: a      ! works
type(List{List{integer}}) :: aa     ! works
```

**A container over a trait.** The `Array{AnyTrait :: U}` of #19454, with
a component `type(Entry{U}), allocatable :: elements(:)` and
`class(U), allocatable :: elem` in `Entry{AnyTrait :: U}`, stores
objects of *different* types that implement `U`.
`type(Array{IObserver})` holds subscribers of types `A` and `B` and
dispatches `notify` to each of them.

**One container for both, with manual boxing.** The concrete-type
`List{U}` above also accepts an *instance of a box type* as its
argument:

```fortran
type :: Box{AnyTrait :: P}
   class(P), allocatable :: v
end type

type(List{Box{IObserver}}) :: subs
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
4. **Instances are not shared between program units** (TD-25). A
   `List{integer}` returned by a module procedure and a variable
   `type(List{integer})` of the main program are different types:
   assigning one to the other is "Type mismatch in assignment". A
   container library cannot be used across modules until this is
   resolved.
5. **Every binding is checked for every instance** (TD-27). A method
   like `contains(x)`, which needs `==` on the elements, cannot be bound
   to `List{U}` if `U` may lack `==`.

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
use, intrinsic :: containers, only: List, Dict

List{real(real64)}                 :: xs
List{class(IObserver)}             :: subscribers
Dict{class(character(:)), integer} :: counts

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
class(IBCondition) :: bc(2, 3)              ! one per side and dimension
bc(1, 1) = Dirichlet(0.0)
bc(2, 1) = Neumann(1.0)
call bc(2, 1)%apply(u)
```

With this extension:
- **One implementation:** each collection is written once, with
  declarations `U :: x` only.
- **No boxing boilerplate:** `class(P)` objects box their values
  implicitly, and `class(character(len=:))` does the same for strings
  of differing length.
- **No `type` noise:** `List{real(real64)} :: xs` declares a variable of
  a derived type without the `type(...)` around it.
- **Hash maps out of the box:** `Hashable` is predefined, and every
  intrinsic type implements it, and so does `class(character(len=:))`
  (C2).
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
"`Element` is an existential" is that the type argument is `class(P)`,
whose objects box their values implicitly (C1), as Swift's `any P` does.
The instance is then ordinary static code, and only calls on the boxed
values dispatch dynamically.

The three languages declare trait objects as follows (review, Sect.
4.1):

```
let av: Box<dyn IAverager>;          // Rust: explicit Box<...> needed to store it
let av: any IAverager                // Swift: implicit boxing
class(IAverager), allocatable :: av  ! Fortran
```

This proposal follows Swift: storing a `class(P)` value in an array,
a component or a container needs no explicit box.

**Multi-dimensional collections.** Swift has none: a matrix is `[[T]]`.

## 3. The Fortran design

### 3.1 Overview

| Swift | Fortran (this proposal) | |
|---|---|---|
| `Array<any P>`: an existential as a type argument | `List{class(P)}` | C1 |
| `any P` as a value type, `[any P]` | `class(P)` objects own their values; the elements of a `class(P)` array have their own dynamic types | C1 |
| `[1, 2]` with an existential element type | `[class(P) :: Sq(1.), Circ(2.)]` | C1 |
| `[String]` (strings of differing length) | `class(character(len=:))`: strings as existentials; jagged string arrays; `List{class(character(len=:))}` | C2 |
| (one type `Array<Int>` everywhere) | one identity of an instance across program units | C3 |
| `Equatable`, `Hashable`, `Comparable`, `Hasher` | predefined in the intrinsic module `generics` | C4 |
| synthesized `Hashable` | synthesized componentwise conformances | C4 |
| conditional conformance, constrained extensions | `implements ... with` clauses | C5 |
| `AnyHashable`, implicit opening | a separate sub-proposal (Sect. 3.7) | C6 |
| `var xs: [Double]` | `List{real(real64)} :: xs`: `type(...)` is optional | C7 |
| `Array`, `Set`, `Dictionary` | `List`, `Set`, `Dict` in the intrinsic module `containers` | Sect. 4 |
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

### 3.2 C1: Existentials as values (implicit boxing)

An *existential* is an object declared with `class(P)`, where `P` is a
trait, a trait combination such as `IA + IB`, an extensible derived
type, or `*`. Fortran 2023 permits such an object only as a dummy
argument, or with the `allocatable` or `pointer` attribute (F2018
7.3.2.3, C708), and all elements of a `class(P)` array share one dynamic
type. C1 makes existentials values, as Swift's `any P` is, by five
rules. Each rule gives a meaning only to programs that are invalid
today, so no valid program changes its meaning.

**Rule 1: `class(P)` objects that own their value.** A `class(P)`
variable that is not a dummy argument, not a construct entity of an
`associate` or `select type` construct, and has no `pointer` attribute
*owns* its value. A scalar without the `allocatable` attribute behaves as if it
had it. An explicit-shape array keeps its shape, and each of its
elements behaves in the same way:
- a scalar, or an element of an owning array (rule 2), that has not been
  given a value is *unallocated*, and `allocated` inquires it;
- intrinsic assignment gives it the dynamic type of the right-hand side
  and a copy of its value, as for a `class(P), allocatable` variable
  today (F2018 10.2.1.3);
- the value is finalized and deallocated when the object ceases to
  exist.

Local variables, components, function results and explicit-shape arrays
can thus be declared `class(P)`:

```fortran
class(IObserver)   :: s           ! a local existential
class(IBCondition) :: bc(2, 3)    ! six unallocated elements
type, sealed :: Solver
   class(IBCondition) :: bc(2, 3) ! an owning component
end type
```

**Rule 2: every element has its own dynamic type.** The elements of a
`class(P)` array may have different dynamic types. An *owning* array is
an allocatable `class(P)` array, or one that rule 1 makes owning. In an
owning array, each element owns its value. The following operations,
all invalid today, can give elements different dynamic types:
- **Intrinsic assignment to an element or a section**, `bc(1, 1) =
  Dirichlet(0.0)`, when the array is owning. Today a polymorphic variable
  in an intrinsic assignment must be allocatable (F2018 10.2.1.2), so
  `a(1) = T2()` is an error (gfortran: "Nonallocatable variable must not
  be polymorphic in intrinsic assignment"). If a defined assignment
  applies, it is called, as today.
- **Array constructors with a `class` type-spec**,
  `[class(IShape) :: Square(1.), Circle(2.)]`, which box each item. Today
  the type-spec of an array constructor cannot be polymorphic. Without a
  type-spec, the items must still have one type (F2018 7.8).
- **`allocate(a(n))` without a type-spec** when `P` is a trait, an
  abstract type or `*`. It gives `n` unallocated elements. For a
  nonabstract `P` it keeps its meaning: `n` elements of dynamic type `P`.
- **Whole-array assignment** from such a constructor or array.

**Which designators can change a dynamic type.** An assignment can give
an element another dynamic type only through a designator whose base
object is the owning array itself, possibly reached through components,
as in `self%elems(i)` for a dummy `self`. The processor can then convert
the owner's storage (see "Representation" below). Every other
designator is *non-owning*: a nonallocatable dummy array, a pointer, an
associate name. It may refer to the elements of a nonpolymorphic array
(`type(Circle) :: cs(3)` passed to a `class(IShape)` dummy), or of a
target that `allocate` created for a pointer. An assignment through a
non-owning designator must keep the element's dynamic type. Otherwise it
is an error, which the processor detects at run time.

**Rule 3: whole-array inquiries.** A `class(P)` array whose elements are
all allocated and have one dynamic type behaves exactly as today. Every
array that today's rules create is of this kind. For other arrays:
- a type guard of a `select type` construct with a whole array as
  selector matches when it matches every element, and an unallocated
  element matches no type guard. If a `type is` guard matches an array
  that is stored element-wise, the associate name designates its
  elements, which do not lie at a constant stride; the processor may
  pass a temporary copy where an actual argument needs one, as for
  array sections with vector subscripts;
- `same_type_as`, `extends_type_of` and `storage_size` require an array
  with one dynamic type, and referencing them for other arrays is an
  error.

**Rule 4: existential type arguments.** `class(P)` may be the type
argument of a type parameter whose constraints it satisfies. It
satisfies the unconstrained `AnyType`. Sect. 3.7 leaves constrained
parameters to a separate sub-proposal.

```fortran
List{class(IObserver)}                     :: subscribers
List{class(*)}                             :: anything
List{class(Shape)}                         :: shapes   ! extensible derived type
Dict{class(character(:)), class(IFactory)} :: factories
```

**Rule 5: dummies of an existential type argument.** In an instance with
`U = class(P)`, a dummy declared `U` with `intent(out)` or
`intent(inout)`, and without `pointer` or `allocatable`, has the
`allocatable` attribute. Its actual must be an owner: an owning scalar,
or an element of an owning array through a designator with the array as
base object. Assignment to the dummy can thus give it a new dynamic
type, as `value = self%evals(e)` in `Dict%lookup` must for
`V = class(IFactory)`. Dummy arrays keep their declared form, and
follow the rule above for non-owning designators. A dummy with
`intent(in)` is an ordinary `class(P)` dummy.

**Substitution.** Substitution semantics apply unchanged. With C7, a
generic writes its declarations as `U :: tmp`, and every `U` becomes
`class(P)`:
- `U :: tmp` becomes an owning existential (rule 1);
- `U, allocatable :: e(:)` becomes an owning array whose elements have
  their own dynamic types (rule 2);
- a dummy `U, intent(in) :: x` becomes a `class(P)` dummy, so an actual
  of any type that conforms to `P` is passed as it is, without a
  conversion;
- a scalar dummy `U, intent(inout) :: x` becomes an allocatable
  `class(P)` dummy (rule 5).

The generic body is written, and type-checked, exactly as for a
concrete `U`. For an unconstrained `U` it can only copy, store, pass and
return values, and none of these depends on the size of a value.

**This answers the technical question of #19454.** The natural Fortran
counterpart of Swift's `var tmp: Element` is `U :: tmp`, and
substituting `class(P)` into it yields an existential that owns its
value. No new declaration syntax is needed to "subsume `type` and
`class`", and `type` and `class` are never mixed in one declaration.
The alternatives were considered and rejected:
- **`class(U)` in generic code.** It would have no sensible meaning for
  `U = integer`.
- **Fortran 2023's `typeof`/`classof`.** They copy the declared type of
  an existing object and do not change element-wise polymorphism.
- **Explicit box types `type(class(P))`**, the first version of this
  proposal. They mix `type` and `class` and would rule out C7 (review,
  Sects. 3.1 and 3.2).
- **A Swift-like `any(P)` type specifier.** It would be a new keyword
  for what `class(P)` already denotes.

**Representation.** The rules cost nothing in the arrays that exist
today. A processor can store a `class(P)` array in one of two ways, and
record which one in the array's descriptor:
- **uniform:** one dynamic type for all elements, and the elements
  contiguous with the stride of that type. This is today's layout, with
  a single level of indirection;
- **element-wise:** one entry per element, holding the dynamic type and
  the value. A value may sit in the entry itself if it is small, or on
  the heap, as in Swift's existential containers.

Every array that today's rules create starts uniform. An assignment that
gives one element of a uniform owning array another dynamic type
converts the array to element-wise storage, once. This takes O(n) time,
like a reallocation, and it likewise makes pointers to the array's
elements undefined. Only a designator whose base object is the owner can
trigger it, so the owner's descriptor is always the one updated. Code
that accesses elements reads the descriptor's
flag, a test that the compiler hoists out of loops. Existing programs
thus keep their layout and their performance. Only arrays whose
elements actually differ in type pay for the extra indirection.

**`{AnyTrait :: U}` remains.** Trait parameters stay what the DI
extension needs: `class(P)` declarations, `select type` guards and
`type_name{P}()`. For containers, `{U}` with a `class(P)` argument
supersedes `{AnyTrait :: U}` and its `Entry` boxes.

### 3.3 C2: Strings as existentials, `class(character(len=:))`

Strings of differing length need the same treatment as values of
differing type, but `character(len=:)` cannot get it. In
`character(len=:), allocatable :: s(:)` all elements share one length,
and existing programs depend on it:

```fortran
character(len=:), allocatable :: s(:)
s = [character(len=2) :: "ab", "cd"]
s(1) = "abcdef"                          ! s(1) is "ab": truncated to len(s)
print *, len(s)                          ! one length for the whole array
```

gfortran prints `ab` and `2`. Giving each element its own length would
change the output of such programs. By the substitution rule, a
`List{character(len=:)}` would also store all its strings with one
length. `type(character(len=:))` is no way out either: it is valid
Fortran 2008 and means the same as `character(len=:)`.

**Rule.** `class(character(len=:, kind=k))` declares a *string
existential*: an object whose length, like the dynamic type of a
`class(P)` object, is a property of each object, scalar or array
element. As for `character(len=:)`, the shorter spelling
`class(character(:))` is equivalent. The spelling is invalid today,
since `class` takes only a derived type or `*`. String existentials
follow the five rules of C1, with the length in the role of the dynamic
type:
- **Owning objects (rule 1).** A local variable, component or function
  result `class(character(len=:)) :: name` owns its string, as a
  `character(len=:), allocatable` variable does. Assignment gives it the
  length of the right-hand side.
- **Element-wise lengths (rule 2).** The elements of an owning array
  have their own lengths. Element assignment, and array constructors
  with the type-spec `class(character(len=:))`, give jagged arrays.
  Through a non-owning designator, an element keeps its length, and an
  assignment of another length is an error.
- **Whole-array inquiries (rule 3).** `len(names(2))` is the length of
  one element. `len(names)`, and passing `names` to a `character(*)`
  array dummy, require all elements to have one length.
- **Type argument (rule 4).** `class(character(len=:))` is the type
  argument for strings: `List{class(character(len=:))}`.
  `character(len=:)` itself is not admissible as a type argument, and
  the diagnostic suggests the string existential.
- **Dummies (rule 5).** A scalar dummy `class(character(len=:)),
  intent(in)` accepts any character expression of kind `k`, as a
  `character(len=*)` dummy does. This is what makes
  `call counts%insert("apple", 3)` work against `insert`'s
  `K, intent(in)` dummy. With `intent(out)` or `intent(inout)` it is an
  allocatable dummy, as a `character(len=:), allocatable` dummy.

```fortran
class(character(len=:)) :: names(3)      ! jagged: each its own length
names = [class(character(len=:)) :: "x", "Fortran", "is"]
print *, len(names(2))                   ! 7
names(1) = "Hello"                       ! now 5 long; the others unchanged
```

An element of a string existential designates a character string
wherever one is permitted: actual arguments to `character(*)` dummies,
`associate` selectors, intrinsic functions, operands and input/output.
`allocated(names(1))` inquires whether an element has been given a
value.

**Representation.** As for C1, an array is stored either uniformly, as a
`character` array of one length is today, or element-wise, with one
string per element. An array is converted when an element is first
given another length.

**Identity.** Two string existential types are the same type when their
kinds agree, in every scoping unit, as for intrinsic types.

### 3.4 C3: One identity of an instance across program units

Two instances of a generic derived type are the same type, in every
program unit, when three things agree:
- the generic type;
- the type arguments, where `class(P)` and `class(character(len=:))`
  count as in C1 and C2;
- the conformances selected for the arguments.

`List{integer}` declared in a client is then the same type as the
result of a function of another module that returns one.

This is a prerequisite of any container library. It is the "planned
work" of the prototype's TD-25. It is not a new language idea: a
derived type normally has one definition. Under separate compilation,
the processor may emit an instance's procedures in every unit that
needs them and merge the duplicates at link time, as C++ does for
templates (`linkonce_odr`/COMDAT). With the intrinsic types' conformances
predefined in `generics` (C4), coherence is automatic for the most
common arguments.

**Relation to the most restrictive plan.** C3 does not require the
[most restrictive plan](../most-restrictive-plan.md) as a whole. Because
the selected conformances are part of an instance's identity, C3 is
sound on its own: two instances built with different conformances are
different types, and assigning one to the other is rejected. That
identity coincides with what users expect, one `Dict{Point, V}`
everywhere, only when each pair of a type and a trait has at most one
conformance in a program. This is rule 5 of the plan, and it needs
rule 3, which records conformances in module files. The plan's other
rules, on where a conformance may be declared and how clients find it,
are independent of C3. In particular, C4's conformances of intrinsic
types are unique if no other module may declare them, which rule 2 of
the plan provides and Sect. 3.5 states for `generics`.

### 3.5 C4: Predefined `Equatable`, `Hashable`, `Comparable` and `Hasher`

The intrinsic module `generics` gains:

```fortran
type, sealed :: Hasher          ! components private, processor dependent
contains
   procedure :: combine         ! subroutine combine{Hashable :: T}(self, value)
   procedure :: finalize        ! function finalize(self) result(h), integer(int64) :: h
end type Hasher

abstract interface :: Equatable
   elemental function operator(==)(lhs, rhs) result(res)
      type(itself), intent(in) :: lhs, rhs
      logical                  :: res
   end function operator(==)
end interface Equatable

abstract interface, extends(Equatable) :: Hashable
   subroutine hash(self, state)
      pass, intent(in)            :: self
      type(Hasher), intent(inout) :: state
   end subroutine hash
end interface Hashable

abstract interface, extends(Equatable) :: Comparable
   elemental function operator(<)(lhs, rhs) result(res)
      type(itself), intent(in) :: lhs, rhs
      logical                  :: res
   end function operator(<)
end interface Comparable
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
   procedure         :: hash         => point_hash
end implements

subroutine point_hash(self, state)
   type(Point),  intent(in)    :: self
   type(Hasher), intent(inout) :: state
   call state%combine(self%x)           ! combine{integer}, inferred
   call state%combine(self%y)
end subroutine
```

As in `traits.tex`, the receiver `self` is declared in the trait with
`pass` and its `intent`, but without an explicit `type(itself)`
specifier, since its type is implicitly that of the implementing type;
only the implementation `point_hash` names the concrete receiver type
`type(Point)`. Procedures declared in a trait import the trait's host
by default, so `Hasher` needs no `import` statement.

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
| `character(kind=*, len=*)`, including `class(character(len=:))` | `==` with blank padding; `hash` ignores trailing blanks | `<` (collating sequence, blank padding) |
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
constraints of the type's parameters with a `with` clause, the
counterpart of Swift's `where`. Its bindings and conformances then exist
only in the instances whose arguments satisfy the stronger constraints:

```fortran
implements :: List{U} with Equatable :: U           ! a constrained extension
   procedure :: contains => list_contains
   procedure :: index_of
end implements

implements :: List{U} with Comparable :: U
   procedure :: sort
end implements

implements Hashable :: List{U} with Hashable :: U   ! conditional conformance
   procedure, static :: operator(==) => list_eq
   procedure         :: hash         => list_hash
end implements
```

`List{integer}` then has `contains`, `sort` and `hash`.
`List{class(IObserver)}` has none of them, and calling
`subscribers%sort()` is a compile-time error naming the unmet
constraint. `Set{List{integer}}` and `Dict{List{integer}, V}`
become valid.

Only this use of `with` is part of this proposal. Using `with` clauses
for associated types, for bounds shared by several parameters, and for
making every constraint explicit (review, Sect. 4.4, items 2 and 3) is
left to a separate proposal.

The bindings of each `implements` statement are checked against its own
constraints, at the definition, and are instantiated only where they
apply. This also replaces the prototype's eager check of every binding
for every instance (TD-27).

Until C5 exists, the same algorithms are free generic procedures of
`containers`: `index_of{Equatable :: T}(a, x)` and
`sort{Comparable :: T}(a)`.

### 3.7 C6: Existentials that satisfy constraints (a separate sub-proposal)

C1 admits `class(P)` only for unconstrained parameters. The first
version of this proposal let `class(P)` also satisfy constraints:
- **self-conformance:** `class(P)` satisfies `P` and its ancestors, when
  each of their requirements can be dispatched dynamically;
- **the `AnyHashable` rule:** `class(Hashable + P)` satisfies `Hashable`,
  with `a == b` true when the dynamic types are the same and their `==`
  holds, so `Dict{class(Hashable), V}` has heterogeneous keys.

Following the review (Sect. 4.5), this becomes a separate sub-proposal.
It also covers two changes to traits themselves:
- **a dispatch strategy for each requirement:** the `static` attribute
  in the procedure signatures of traits, so that a trait states which
  requirements are dispatched statically and which dynamically;
- **type erasure of associated types**, which the dynamic dispatch of
  operators such as `==` needs.

Until then, a `class(P)` argument satisfies only unconstrained
parameters, and `List{class(IShape)}` has no `contains` or `sort`.

### 3.8 C7: An optional `type` keyword in declarations

In a type declaration statement and in a data component definition
statement, `type(derived-type-spec)` may be written as the
`derived-type-spec` alone (review, Sect. 3.1). This also
applies to instances of generic types and to type parameters in generic
code:

```fortran
List{class(IObserver)}         :: subscribers   ! type(List{class(IObserver)})
Point, allocatable             :: pts(:)        ! type(Point), allocatable
U                              :: tmp           ! in generic code: type(U)
```

The `::` is then required. `class(...)` stays mandatory, since it
declares a polymorphic object. Fortran already omits `type` wherever a
type-spec, as opposed to a declaration type specifier, is used:
`allocate(Circle :: s)`, `[Circle :: c1, c2]` and `type is (Circle)`.
C7 makes declarations consistent with these.

**Ambiguity.** A derived type may have the name of a keyword: a type
named `pointer` is valid Fortran today. Fortran also has standalone
attribute specification statements (such as `pointer :: n` in F2018
R853, alongside `allocatable :: x`, `target :: x`, `save :: x`, etc.),
so `integer :: n; pointer :: n` (or `pointer :: x` with implicit typing)
is valid Fortran in the same scope as `type :: pointer`. If a statement
can be read as another statement, as `pointer :: x` can, it is that
statement, and such a type still needs `type(pointer) :: x`. Every
existing program thus keeps its meaning.

**`type(U)` in generic code** stays valid for now, as a synonym of `U`,
so the generic code written so far keeps working until omitting `type`
has proven itself in practice. It names the type that `U` denotes, and
with `U = class(P)` that is the existential `class(P)`. New code should
write `U`; making `U` the only spelling in generic code is kept as an
outlook (Sect. 6).

## 4. The `containers` module

The module provides `List{U}`, `Set{Hashable :: E}` and
`Dict{Hashable :: K, V}`. Its interfaces are standardized, and its
implementation is processor dependent. Everything below can, however,
be written in Fortran with C1–C4 and C7, which keeps the design honest.

### 4.1 Common conventions

- **Indexing.** Indices start at 1. An index out of range, or a missing
  key without `default=`, stops the program with an error message, as
  Swift traps.
- **Values.** Collections are values. Assignment copies, and arguments
  are passed by reference.
- **Construction.**
  - An empty collection is the structure constructor with explicit type
    arguments, e.g. `Dict{class(character(:)), integer}()`, or the
    default initialization of a declared variable.
  - Initializers from Fortran arrays infer the arguments:
    `List([1, 2, 3])`,
    `Set([class(character(:)) :: "a", "bc"])`,
    `Dict(keys=[...], values=[...])`.
- **Order.** `Set` and `Dict` iterate in *insertion order*, as
  Python's `dict` does. Updating the value of an existing key keeps its
  position. A removed and re-inserted key moves to the end. Unlike
  Swift's unspecified order, this makes output reproducible across
  runs and processors.
- **Positional access.** `item(i)`, `key_at(i)`, `value_at(i)` and
  `element_at(i)` replace iteration. Positions are those of the
  entries present, so they are invalidated by removal.

### 4.2 `List{U}`

`List` is Swift's `Array`, renamed because "array" already denotes
Fortran's own arrays.

| Swift | Fortran |
|---|---|
| `[T]()`, `[1, 2, 3]` | `List{T}()`, `List([1, 2, 3])` |
| `a.append(x)`, `a.append(contentsOf: b)` | `call a%append(x)`, `call a%append_all(b)` |
| `a.insert(x, at: i)`, `a.remove(at: i)`, `a.removeLast()`, `a.removeAll()` | `call a%insert(x, i)`, `call a%remove_at(i)`, `call a%remove_last()`, `call a%clear()` |
| `a[i]`, `a[i] = x` | `a%item(i)`, `call a%set_item(i, x)` |
| `a.first`, `a.last` | `a%first()`, `a%last()` |
| `a.count`, `a.isEmpty`, `a.capacity`, `a.reserveCapacity(n)` | `a%size()`, `a%is_empty()`, `a%capacity()`, `call a%reserve(n)` |
| `Array(a)` as a plain buffer | `a%to_array()`, a Fortran array of `U` |
| `a.contains(x)`, `a.firstIndex(of: x)` (`Equatable`) | `a%contains(x)`, `a%index_of(x)` (C5) |
| `a.sort()` (`Comparable`) | `call a%sort()` (C5) |

Implementation sketch:

```fortran
type, public, sealed :: List{U}
   private
   U, allocatable :: elems(:)
   integer :: n = 0
contains
   initial   :: from_array
   procedure :: append, item, reserve, capacity
   procedure :: size => list_size
   ! ... the other bindings of the table
end type List

contains

function from_array(xs) result(self)
   U, intent(in) :: xs(:)
   List{U}       :: self
   call self%reserve(size(xs))
   self%elems(1:size(xs)) = xs
   self%n = size(xs)
end function from_array

subroutine reserve(self, cap)
   List{U}, intent(inout) :: self
   integer, intent(in)    :: cap
   U, allocatable :: tmp(:)
   if (self%capacity() >= cap) return
   allocate(tmp(max(cap, 4)))
   if (self%n > 0) tmp(1:self%n) = self%elems(1:self%n)
   call move_alloc(tmp, self%elems)
end subroutine reserve

subroutine append(self, x)
   List{U}, intent(inout) :: self
   U,       intent(in)    :: x
   if (self%n == self%capacity()) call self%reserve(2*self%n)
   self%n = self%n + 1
   self%elems(self%n) = x
end subroutine append

function item(self, i) result(x)
   List{U}, intent(in) :: self
   integer, intent(in) :: i
   U                   :: x
   if (i < 1 .or. i > self%n) error stop "List: index out of range"
   x = self%elems(i)
end function item
```

For `U = class(IObserver)`:
- `elems` is an owning `class(IObserver)` array, and each element holds
  its own dynamic type (C1, rule 2);
- `allocate(tmp(...))` gives unallocated elements, because `IObserver`
  is a trait;
- `x` in `append` is a `class(IObserver)` dummy, to which any conforming
  actual is passed as it is;
- `item` returns an existential, which the caller uses directly:

```fortran
class(IObserver) :: s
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

`Set{E}` is a `Dict{E, ...}` without values, and shares its
implementation.

### 4.4 `Dict{Hashable :: K, V}`

`Dict` is Swift's `Dictionary`, following Python's `dict` naming
convention.

| Swift | Fortran |
|---|---|
| `[K: V]()`, `["a": 1]` | `Dict{K, V}()`, `Dict(keys=[...], values=[...])` |
| `d[k] = v`, `d.updateValue(v, forKey: k)` | `call d%insert(k, v)` |
| `d[k]!` | `d%get(k)` |
| `d[k, default: v]` | `d%get(k, default=v)` |
| `if let v = d[k]` | `call d%lookup(k, v, found)` |
| `d[k] != nil` | `d%contains(k)` |
| `d[k] = nil`, `d.removeValue(forKey: k)`, `d.removeAll()` | `call d%remove(k)`, `call d%clear()` |
| `d.count`, `d.isEmpty` | `d%size()`, `d%is_empty()` |
| `d.keys`, `d.values` | `d%keys()`, `d%values()`, as `List{K}`, `List{V}` |
| `for (k, v) in d` | `do i = 1, d%size()` with `d%key_at(i)`, `d%value_at(i)` |

The implementation uses the compact layout of CPython's `dict`:
- dense arrays of keys and values, in insertion order;
- a sparse, open-addressing index table into them.

```fortran
type, public, sealed :: Dict{Hashable :: K, V}
   private
   K, allocatable       :: ekeys(:)      ! entries, in insertion order
   V, allocatable       :: evals(:)
   logical, allocatable :: live(:)       ! .false. once removed
   integer, allocatable :: index(:)      ! 0 empty, -1 deleted, else entry
   integer :: used = 0, count = 0
contains
   procedure :: insert, get, lookup, contains, remove
   ! ...
end type Dict

contains

integer function find_slot(self, key) result(s)
   ! slot of key in index(:), or else the slot where it is to be inserted
   Dict{K,V}, intent(in) :: self
   K,         intent(in) :: key
   Hasher  :: h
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
   Dict{K,V}, intent(inout) :: self
   K,         intent(in)    :: key
   V,         intent(in)    :: val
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
   Dict{K,V},   intent(in) :: self
   K,           intent(in) :: key
   V, optional, intent(in) :: default
   V                       :: val
   integer :: e
   e = 0
   if (self%count > 0) e = self%index(find_slot(self, key))
   if (e > 0) then
      val = self%evals(e)
   else if (present(default)) then
      val = default
   else
      error stop "Dict: key not found"
   end if
end function get
```

With `K = class(character(len=:))`, the following happens:
- `ekeys` is a jagged array of strings (C2);
- `key%hash(h)` and `==` are the intrinsic conformances of C4;
- `call d%insert("apple", 3)` passes `"apple"` as to a `character(*)`
  dummy (C2, rule 5).

With `V = class(IFactory)`, `evals` is an owning `class(IFactory)` array
whose elements have different dynamic types.

### 4.5 Uses

**Observer pattern.**

```fortran
type, sealed :: Subject
   private
   List{class(IObserver)} :: observers
contains
   procedure :: attach, notify_all
end type

subroutine attach(self, o)
   Subject,          intent(inout) :: self
   class(IObserver), intent(in)    :: o
   call self%observers%append(o)        ! o is passed on as it is
end subroutine
```

**Boundary conditions** use a native `class` array (C1), of any rank:

```fortran
type, sealed :: Solver
   class(IBCondition) :: bc(2, 3)        ! (side, dimension)
end type

solver%bc(:, 1) = [class(IBCondition) :: Dirichlet(0.0), Neumann(1.0)]
do d = 1, 3
   do side = 1, 2
      call solver%bc(side, d)%apply(u, side, d)
   end do
end do
```

A Swift-like nested container,
`List{List{class(IBCondition)}}`, works as well.

**DI container.** The hand-written `HashMapMod` (147 lines) of
[FortranDIContainer](https://github.com/difference-scheme/FortranDIContainer),
a `HashMap{AnyTrait :: T}` with `character(:)` keys, separate chaining
and pointer components, is replaced by one declaration:

```fortran
Dict{class(character(:)), class(IFactory)} :: factories

call self%factories%insert(type_name{P}(qualified=.true.), Factory(ctor))
fact = self%factories%get(type_name{P}(qualified=.true.))
```

**Counting words** needs no type declarations beyond the dictionary:

```fortran
Dict{class(character(:)), integer} :: counts
do i = 1, size(words)
   call counts%insert(words(i), counts%get(words(i), default=0) + 1)
end do
```

### 4.6 What the compiler does

For `List{class(IObserver)} :: subscribers` and
`call subscribers%append(Printer())`:
1. **Bind the argument (C1, rule 4).** `U = class(IObserver)`, and `U`
   is unconstrained, so the argument is admissible.
2. **Instantiate.** `List{class(IObserver)}` is instantiated with every
   `U` replaced by `class(IObserver)`. It is one type in every program
   unit (C3).
3. **Pass the actual.** `append`'s dummy `x` is
   `class(IObserver), intent(in)`, and `Printer()` conforms to
   `IObserver`, so it is passed as to any `class` dummy today.
4. **Copy into storage.** `self%elems(self%n) = x` gives the element the
   dynamic type `Printer` and a copy of the value (C1, rules 1 and 2).
   `elems` was allocated without a type-spec, so it is stored element-wise
   from the start.
5. **Dispatch on use.** `s = subscribers%item(i)` copies an existential
   out, and `call s%notify(42)` dispatches through its witness for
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
   - Test: a module function returning `List{integer}`, assigned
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
1. **C7, the optional `type` keyword.** A parser change, with the
   keyword reading taking precedence (Sect. 3.8).
2. **C1 for scalars.** A `class(P)` local, component or function result
   without `allocatable` gets the `allocatable` attribute in AST→ASR.
   Copies, finalization and intent checks then reuse the existing
   machinery.
3. **C1 for arrays.**
   - Element-wise storage of `class(P)` arrays, as an array of the
     prototype's existing scalar trait-object owners. This is what
     Sect. 1.1's `Box{AnyTrait :: P}` does by hand.
   - A descriptor flag for uniform or element-wise storage, and the
     conversion on a type-changing element assignment.
   - Element assignment, `class` type-specs in array constructors,
     `allocate` without a type-spec, and `allocated` on elements.
   - Whole-array `select type` (rule 3), and the run-time check for
     non-owning arrays.
   - A check that programs using today's `class` arrays keep uniform
     storage and their performance.
4. **C1 for `class(Base)` and `class(*)`**, as for traits.
5. **C2, `class(character(len=:))`.** Owning scalars become
   `character(len=:), allocatable` in AST→ASR. Element-wise storage of
   arrays reuses that of C1, with one `character(len=:), allocatable`
   string per element, and uniform storage is today's character array.
   Add the type-spec in array constructors, `allocated` on elements, and
   the `character(*)`-like association of `intent(in)` dummies.
6. **C4.**
   - Add `Equatable`, `Hashable`, `Comparable` and `Hasher` to
     `generics`.
   - Add the intrinsic conformances of Sect. 3.5.
   - Derive `/=`, `>`, `<=` and `>=` in constrained generic code.
7. **`containers` v1: `List`, `Set` and `Dict`** with the method
   interfaces of Sect. 4. Write them in Fortran with traits and build
   them like `lfortran_intrinsic_generics`. Provide `index_of` and
   `sort` as free generic procedures.
8. **Acceptance programs.**
   - The Observer pattern with heterogeneous subscribers.
   - A 2-D boundary-condition array `class(IBCondition) :: bc(2, 3)`.
   - The DI container with
     `Dict{class(character(:)), class(IFactory)}` replacing
     `HashMapMod`.
   - Word counting with string keys.
   - Swift ports of `Array`/`Set`/`Dictionary` examples, each with a
     standard-Fortran oracle where one exists.

**Stage 2: library-grade ergonomics.**
1. **C5: conditional bindings and conditional conformance**, with `with`
   clauses. Move `contains`, `index_of`, `sort`, `==` and `hash` onto
   `List` (also `Set` and `Dict` as `Equatable`/`Hashable`). This
   replaces the eager check of TD-27.
2. **C4's synthesized conformances.**
3. **In-place element access.** An accessor
   `ref(i) result(p)`, with `U, pointer :: p` and `self` a
   `target`. Specify that a reallocating operation invalidates it, as
   for C++ iterators. Also `update(key, proc)` for in-place dictionary
   updates.

C6 follows its own sub-proposal (Sect. 3.7).

## 6. Restrictions, settled choices and outlook

**Restrictions of this design.**
- **No subscripts.** `a%item(i)` and `call a%set_item(i, x)` are less
  terse than `a[i]`. An element of a function result cannot be
  designated directly, so `subscribers%item(i)%notify()` is not
  Fortran; use an `associate` or a `class(P)` variable.
- **Rank-1 containers.** `List` has rank one, as in Swift.
  Multi-dimensional heterogeneous data uses native `class` arrays (C1),
  which have every rank.
- **Values are copied.** Copying in and out of a container copies an
  existential's value, as in Swift. Large values that should be shared
  belong behind a pointer, or in a `List` of a derived type with a
  pointer component.
- **Unconstrained existentials only.** Until the C6 sub-proposal, a
  `class(P)` argument satisfies only unconstrained parameters.
- **Retyping through non-owning designators.** A generic procedure that
  permutes the elements of a nonallocatable dummy array, such as
  `reverse{U}(a)`, fails for a heterogeneous `class(P)` actual, because
  an element cannot change its dynamic type through the dummy (C1). The
  dummy must be declared `allocatable`, or the data kept in a `List`.
- **Pure procedures.** A pure procedure may not contain a statement that
  might deallocate a polymorphic entity (F2018 15.7). A pure or elemental
  generic procedure with a local `U :: tmp` can therefore not be
  instantiated with `U = class(P)`.

**Settled by the review.**
- Swift's `Array` and `Dictionary` are called `List` and `Dict`
  (following Python's naming conventions).
- `Set` and `Dict` iterate in insertion order (Sect. 4.1). If its
  cost turns out too high, a processor-dependent order can still be
  chosen later, as a library change.
- Parameterized derived types get no box types.
- Strings of differing length are `class(character(len=:))` (C2), which
  can also be written as `class(character(:))`, not a separate box type
  or alias in `containers`.
- `type(U)` remains valid in generic code as a synonym of `U` for now,
  until omitting `type` has proven itself in practice.
- Whole-array inquiries of heterogeneous arrays keep Rule 3 of C1 as
  specified: a `select type` guard matches a whole array when it matches
  every element (matching the homogeneous use case), while
  `same_type_as`, `extends_type_of` and `storage_size` remain errors for
  arrays without one dynamic type.

**Outlook.**
- **Making `U` the only spelling in generic code.** Once optional `type`
  omission (C7) has proven itself in practice, dropping `type(U)` in
  generic code would be cleaner, avoiding mingling `type` and `class`
  when `U = class(P)`.
- **A full-blown string type for Fortran.** A shorter, dedicated string
  type name will be revisited in a separate proposal.
- **Defined element references.** A binding, for example
  `procedure :: element => item, set_item`, through which `a(i)`
  designates an element of a derived-type object. This would give
  Swift's subscripts, including the mutable `d(key, default=0)`.
- **An iteration construct.** For example `do x in c` over a trait
  `Sequence` with an associated type `Element`.
- **Collection literals** beyond array constructors, e.g. dictionary
  literals.
- **Rank genericity** (the main proposal's outlook). A rank-generic
  container type would complement native `class` arrays.
- **`with` clauses beyond C5** and **C6**, each in its own proposal.
