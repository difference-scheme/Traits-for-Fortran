# Answers to the review of the collections extension proposal

*Reply by the authors of
[traits-collections-extension.md](traits-collections-extension.md) to
[traits-collections-review.md](traits-collections-review.md). The
proposal has been revised accordingly. "Sect. 3.2" refers to the revised
proposal, "review, Sect. 3.2" to the review, and "§1.2" to this
document.*

## 0. Summary

We followed the review's main suggestion. Boxing is now tied to
`class(P)` itself, not to `type`: a `class(P)` object owns its value,
and the elements of a `class(P)` array may have different dynamic types
(C1). The explicit box types `type(class(P))` are gone, and `type` and
`class` are no longer mixed in one declaration. We checked that this
changes the meaning of no valid program. Arrays whose elements share one
dynamic type, which are all the arrays that today's rules can create,
keep their layout and performance.

Strings are treated the same way, under a new spelling. Fortran's
`character(len=:)` arrays already have one length for all elements, a
meaning that implicit boxing would change. Strings of differing length
are therefore declared `class(character(len=:))`, which is invalid
today, and follow the rules of `class(P)`, with the length in the role
of the dynamic type (C2).

| Review point | Answer | Change in the proposal |
|---|---|---|
| Should boxing be invoked explicitly? (review, Sect. 2) | No (§1) | C1 rewritten |
| Should boxing be tied to `type`? (review, Sect. 2) | No (§1) | `type(class(P))` removed; strings are `class(character(len=:))` (C2) |
| Optional `type` (review, Sect. 3.1) | Adopted, with one disambiguation rule (§2) | new C7 |
| Implicit boxing and its cost (review, Sects. 3.2, 4.1) | Feasible; no extra indirection for arrays with one dynamic type (§1.2) | C1, "Representation" |
| Substitution semantics (review, Sect. 3.3) | `U :: tmp` with `U = class(P)` is an owning existential (§3) | C1, "Substitution" |
| C3 and the most restrictive plan (review, Sect. 4.2) | C3 is sound without the plan; rules 3 and 5 make its identity the expected one (§4) | C3, new paragraph |
| C4 errata (review, Sect. 4.3) | Both fixed; `type(itself)` dropped from receiver declaration (§5) | C4 |
| C5 syntax (review, Sect. 4.4) | `with` clause adopted; items 2 and 3 left to a separate proposal (§6) | C5 |
| C6 (review, Sect. 4.5) | Moved to a separate sub-proposal (§7) | C6 shortened |
| Open questions (review, Sect. 5) | `List`, `Dict`; insertion order kept; no box types (§8) | Sects. 4 and 6 |

## 1. Implicit boxing

### 1.1 `class(P)`: adopted

The review asks whether boxing could be "pushed" into the `class(P)`
declaration itself, so that
`class(IBCondition), allocatable :: bnds(:,:)` can hold elements of
different types, with arrays of one type remaining a special case. We
think it can. The decisive observation is that no valid program today
can observe the difference:
- A `class(P)` object must today be a dummy argument, allocatable or a
  pointer (F2018 7.3.2.3, C708). gfortran: "CLASS variable 'x' at (1)
  must be dummy, allocatable or pointer".
- Every way of creating a `class(P)` array today gives all its elements
  one dynamic type: `allocate` with a type-spec, `source=` or `mold=`,
  intrinsic assignment of a whole array, argument association and
  pointer assignment.
- Assigning to a single polymorphic element is an error, because the
  variable of an intrinsic assignment must be allocatable if it is
  polymorphic (F2018 10.2.1.2). gfortran: "Nonallocatable variable must
  not be polymorphic in intrinsic assignment".
- The type-spec of an array constructor cannot be polymorphic, so
  `[class(P) :: a, b]` is a syntax error.
- `allocate(a(3))` for an abstract or unlimited polymorphic declared
  type needs a type-spec or a source expression.

The revised C1 gives a meaning to exactly these forms, in five rules
(Sect. 3.2):
1. A `class(P)` variable that is not a dummy, not a pointer and not an
   associate name owns its value, and behaves as if it were allocatable.
2. The elements of a `class(P)` array have their own dynamic types. In
   an owning array, they can be changed by element assignment, by array
   constructors with a `class` type-spec, and by `allocate` without a
   type-spec, which gives unallocated elements.
3. Whole-array `select type`, `same_type_as`, `extends_type_of` and
   `storage_size` keep their meaning for arrays with one dynamic type.
   For other arrays, a type guard matches when it matches every element,
   and the inquiry functions are errors.
4. `class(P)` may be the argument of an unconstrained type parameter.
5. In an instance with `U = class(P)`, a scalar dummy `U` with
   `intent(out)` or `intent(inout)` is allocatable, so that assignment
   to it can change its dynamic type.

Three details need rules that the review did not mention:
- **Which designators can change a dynamic type.** A `class(P)` dummy can
  be associated with a nonpolymorphic actual such as
  `type(Circle) :: cs(3)`, whose elements cannot change their type. An
  element of a `class(P)` array can therefore get another dynamic type
  only through a designator whose base object is the owning array
  itself, as `self%elems(i)` in a method of `List`. Through a
  nonallocatable dummy, a pointer or an associate name, an assignment
  must keep the element's dynamic type, or it is an error detected at
  run time. The revised proposal lists this as a restriction: a generic
  procedure that permutes a heterogeneous array passed to a
  nonallocatable dummy fails.
- **Defined assignment.** If a type-bound defined assignment applies to
  `a(i) = x`, it is called, as today. Element assignment changes the
  dynamic type only when intrinsic assignment applies.
- **Pure procedures.** A pure procedure may not deallocate a polymorphic
  entity (F2018 15.7), so pure and elemental generics with a local
  `U :: tmp` cannot be instantiated with `U = class(P)`.

As a side effect, the boxing conversion of the first version, and our
open question 2 about it, disappear. A generic dummy
`U, intent(in) :: x` with `U = class(IObserver)` is now an ordinary
`class(IObserver)` dummy, so `call subscribers%append(Printer())` passes
the `Printer` as it is.

### 1.2 Can the indirections be collapsed?

The review asks whether the compiler can collapse the levels of
indirection, so that existing code keeps its performance. Yes. A
processor can store each `class(P)` array in one of two layouts, and
record which one in the array descriptor:
- **uniform:** today's layout, with one dynamic type for all elements
  and the elements contiguous;
- **element-wise:** one entry per element, holding its dynamic type and
  its value, either inline if small or on the heap, as in Swift's
  existential containers.

Every array that today's rules create is uniform from the start, and
stays uniform unless an element is given another dynamic type. That
assignment converts the array once, in O(n), like a reallocation. Since
only a designator based on the owning array can do it (§1.1), the
owner's descriptor is always the one updated. Element access reads the
layout flag, a test that the compiler hoists out of loops. Existing
programs thus keep a single level of indirection. Only arrays whose
elements actually differ in type pay for the second one, which they need
anyway. An explicit, opt-in box, which the review proposes as the
fallback, is therefore not needed.

The element-wise layout is new, so it matters only where a `class`
array leaves Fortran. A `class(P)` array can be passed to a
`type(*), dimension(..)` dummy of a `bind(c)` interface. A uniform array
is passed as today. An element-wise array has no single element type,
and passing it there is an error.

### 1.3 Strings: `class(character(len=:))`

For `character(len=:)`, the same idea would change the meaning of
existing programs. All elements of a
`character(len=:), allocatable :: s(:)` array share one length, and
element assignment truncates or pads to it:

```fortran
program chars
  implicit none
  character(len=:), allocatable :: s(:)
  s = [character(len=2) :: "ab", "cd"]
  s(1) = "abcdef"
  print '(a,i0,3a)', "len=", len(s), " s(1)=[", s(1), "]"
end program
```

gfortran prints `len=2 s(1)=[ab]`. With each element its own length, the
program would print `abcdef`, and `len(s)` would have no single value.
The same holds inside a generic: substituting `character(len=:)` into
`U, allocatable :: e(:)` would store all strings with one length.

The first version's box `type(character(len=:))` is not a way out:
`type(character(len=:)), allocatable :: s(:)` is valid Fortran 2008
today, and means the same as `character(len=:)`.

Strings of differing length are therefore declared
`class(character(len=:))` (C2). The spelling is invalid today, since
`class` takes only a derived type or `*`. It also fits the review's view
that `class` marks what varies at run time: the length of each string
object, as the type of each `class(P)` object. The five rules of C1
apply, with the length in the role of the dynamic type:

```fortran
class(character(len=:)) :: names(3)      ! jagged: each its own length
names = [class(character(len=:)) :: "x", "Fortran", "is"]
print *, len(names(2))                   ! 7

Dict{class(character(:)), integer} :: counts
call counts%insert("apple", 3)
```

A scalar `class(character(len=:)), intent(in)` dummy accepts any
character expression, as a `character(len=*)` dummy does. So
`call counts%insert("apple", 3)` needs no boxing conversion either.
We keep `class(character(len=:))` for now (which can be written more
concisely as `class(character(:))`), rename `Dictionary` to `Dict`, and
leave a dedicated string type for Fortran to a separate proposal.

## 2. Optional `type` keyword (review, Sect. 3.1)

Adopted as C7 (Sect. 3.8). In a type declaration statement and in a
data component definition statement, `type(derived-type-spec)` may be
written as the `derived-type-spec` alone, followed by `::`:

```fortran
List{real(real64)}                 :: xs
List{class(IObserver)}             :: subscribers
Dict{class(character(:)), integer} :: counts
```

Fortran already omits `type` wherever a type-spec, rather than a
declaration type specifier, is used: `allocate(Circle :: s)`,
`[Circle :: c1, c2]` and `type is (Circle)`. C7 makes declarations
consistent with these.

One rule is needed to keep existing programs valid. A derived type may
be named after a keyword, for example `type :: pointer`, which gfortran
accepts. Fortran also has a standalone `POINTER` attribute specification
statement (F2018 R853, `POINTER [ :: ] pointer-decl-list`, alongside
`allocatable :: x`, `target :: x`, `save :: x`, etc.), so the following
is valid Fortran today (accepted by gfortran):

```fortran
type :: pointer
   integer :: v
end type
integer :: n
pointer :: n          ! standalone POINTER attribute statement
type(pointer) :: p
```

(Without `implicit none`, `pointer :: x` on its own is also a valid
`POINTER` statement for an implicitly typed `x`.) Thus `pointer :: n`
really can be read as either a `POINTER` statement or a C7 declaration.
We propose that a statement which can be read as another statement is
that statement, so such a type still needs `type(pointer) :: p`.

The review is right that C7 and explicit box types do not fit together:
with `type(class(P))` as the box, omitting `type` would turn the box
into `class(P)`. With C1, omitting `type` loses nothing, because
`class(P)` itself is the existential.

## 3. Substitution semantics (review, Sect. 3.3)

The technical question of #19454 still has a simple answer. A generic
writes `U :: tmp`, the counterpart of Swift's `var tmp: Element`, and
substitution produces:

| Declaration in the generic | `U = integer` | `U = class(IObserver)` |
|---|---|---|
| `U :: tmp` | an integer | an existential that owns its value (C1, rule 1) |
| `U, allocatable :: e(:)` | an integer array | an owning array whose elements have their own dynamic types (rule 2) |
| `U, intent(in) :: x` | an integer dummy | a `class(IObserver)` dummy |
| `U, intent(inout) :: x` | an integer dummy | an allocatable `class(IObserver)` dummy (rule 5) |

The generic body is the same for both. `type(U)`, which the generic code
written so far uses, remains a synonym of `U` for now until omitting
`type` has proven itself in practice. Making `U` the only spelling in
generic code (which avoids mingling `type` and `class` when
`U = class(P)`) is kept in Sect. 6's outlook.

## 4. C3 and the most restrictive plan (review, Sect. 4.2)

No, C3 does not mean implementing the
[most restrictive plan](../most-restrictive-plan.md). The two are
related as follows.

C3 counts the conformances selected for the type arguments as part of
an instance's identity. It is therefore sound on its own: if two program
units used different `Hashable` conformances for `Point`, their
`Dict{Point, V}` would be different types, and assigning one to the
other would be rejected. A hash table can then never be built with one
hash function and searched with another.

For the identity to be the one users expect, with one
`Dict{Point, V}` everywhere, each pair of a type and a trait must
have at most one conformance in a program. That is the plan's rule 5. It
relies on rule 3, which records conformances in module files. The plan's
rules on where a conformance may be declared (rules 1 and 2) and how
clients find it (rules 4, 6 and 7) are independent of C3.

Two points go beyond the plan as written. Its rule 8 accepts only
conformances of exact concrete types, and rule 9 leaves uniqueness for
other kinds of types open. C5's conditional conformance
`implements Hashable :: List{U} with Hashable :: U` is generic, and the
identity of `Set{List{integer}}` depends on it being unique. C5
therefore needs the plan extended to generic conformances. C3 alone does
not.

For the intrinsic types the question is already settled by C4. Their
`Equatable`, `Hashable` and `Comparable` conformances are predefined in
`generics` and cannot be redeclared, which is rule 2 of the plan applied
to intrinsic types. The most common instances, such as
`Dict{integer, V}` and `Dict{class(character(:)), V}`,
therefore have one identity even before the plan is implemented.

## 5. C4 (review, Sect. 4.3)

Both errata are fixed:
1. The dummy of `hash` is now `state`, so it no longer collides with
   the type `Hasher`.
2. The `import :: Hasher` line is removed, following the default
   `import; implicit none` for procedure signatures in traits. The type
   `Hasher` is now defined before the traits that use it.

On the side note, we agree. In accordance with `traits.tex` and
[lfortran/lfortran#19184](https://github.com/lfortran/lfortran/issues/19184),
`hash` keeps its `self` receiver declaration with `pass` and `intent(in)`
(as required for strong concepts), dropping only the explicit
`type(itself)` type specifier:

```fortran
abstract interface, extends(Equatable) :: Hashable
   subroutine hash(self, state)
      pass, intent(in)            :: self
      type(Hasher), intent(inout) :: state
   end subroutine hash
end interface Hashable
```

The concrete implementation `point_hash(self, state)` declares the
implementing type `type(Point), intent(in) :: self`. The operator
requirements of `Equatable` and `Comparable` keep
`type(itself), intent(in) :: lhs, rhs`, since an operator has two
operands rather than a `pass` receiver. Updating the LFortran prototype
to accept `pass, intent(...) :: self` without `type(itself)` (and
eventually reject `type(itself), pass`) is tracked in #19184.

## 6. C5 (review, Sect. 4.4)

Item 1 is adopted. Constrained extensions and conditional conformances
are now written with a `with` clause (Sect. 3.6):

```fortran
implements :: List{U} with Equatable :: U
   procedure :: contains => list_contains
   procedure :: index_of
end implements

implements Hashable :: List{U} with Hashable :: U
   procedure, static :: operator(==) => list_eq
   procedure         :: hash         => list_hash
end implements
```

This is clearer than our first syntax, `implements :: List{Equatable :: U}`,
which looked like a redeclaration of the type's parameters.

We agree that items 2 and 3, `with` clauses for associated types and
for bounds shared by several parameters, belong in a separate proposal.
Making every constraint explicit, and thereby dropping the rule that
`{U}` means `{AnyType :: U}`, changes the generic code written so far,
which is a further reason to treat it separately. C5 as proposed is
compatible with both items.

## 7. C6 (review, Sect. 4.5)

Agreed. C6 is now only a short section (Sect. 3.7) that records what the
sub-proposal must cover:
- self-conformance of `class(P)` and the `AnyHashable` rule, from the
  first version;
- the `static` attribute in procedure signatures of traits, which
  states the dispatch strategy for each requirement;
- type erasure of associated types, which dynamic dispatch of operators
  such as `==` needs.

Nothing in the revised C1–C5 and C7 depends on C6. Until then, a
`class(P)` argument satisfies only unconstrained parameters.

## 8. Open questions of the first version (review, Sect. 5)

1. **Names.** `List` and `Dict` it is: shorter than `ArrayList` and
   `Dictionary`, and following Python's `list` and `dict` naming
   conventions.
2. **Boxing conversion.** The question is gone. A `class(P)` or
   `class(character(len=:))` dummy with `intent(in)` accepts any
   conforming actual directly (§1.1 and §1.3).
3. **Insertion order.** Kept. We agree that switching to a
   processor-dependent order later would only be a library change.
4. **Box types for other deferred type parameters.** Dropped, since there
   are no box types any more. We take note of the review's view that
   parameterized derived types should be replaced by capabilities within
   the traits proposal.
