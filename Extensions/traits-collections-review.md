# On the proposal: "Traits extension: collection types and dynamically sized type arguments"

## 1. Overview

The above proposal aims at solving some fundamental, long-standing
problems in Fortran, in particular the lack of collection types like
Swift's (or Java's) `Array` (`ArrayList`), `Set` (`Set`) and `Dictionary`
(`HashMap`). I very much like the fact that the proposal not only
provides a well-thought out roadmap towards portable support of such
collection types through the LFortran prototype's generics features,
but that it also aims to improve Fortran's native array facilities
with heterogenous polymorphic elements, and jagged arrays of
non-constant-length strings. The proposed Fortran features are well
researched. As much as I agree that their capabilities are very
much needed, I believe there a few points regarding their "packaging"
that could potentially be improved.

## 2. Regarding the "packaging" of the features

I have two fundamental questions regarding the proposed extensions:

1. Should boxing need to be explicitly invoked by the user?
2. Should boxing be truly tied to the `type` specifier?

The proposal appears to have chosen "yes" as an answer to both
questions. However, I'd like to encourage the authors to investigate
whether these questions could both be answered with "no", to further
improve Fortran's ergonomics.

In this context, consider the following points:

- Mingling `type` and `class` in the same declaration runs counter to
  the philosophy of the original traits proposal, namely to have a
  clear separation between the two: everything that needs run-time
  polymorphism is declared using `class`, and everything that does not
  is declared using `type`. These two are never intermixed, in order
  not to confuse the user.

- The `type` specifier for variable declarations is a Fortran
  peculiarity: a syntactic legacy feature that introduced needless
  verbosity, and an unfortunate division between variable declarations
  of intrinsic and derived-types. Dropping it completely is
  unfortunately unfeasible, as this would break existing programs. But
  the semantics of the language would not be affected, and its
  ergonomics improved, if Fortran allowed one to optionally skip it
  from derived type variable declarations, in order to mimic those of
  intrinsic types.

## 3. Desired ergonomics

That being said, I will attempt to sketch here a few aims that I
think should all be supported simultaneously by an alternative
"packaging" of the proposed capabilities.

### 3.1 Optional omission of `type` specifiers

I believe it should be one of our goals for the language to write the
 examples of the proposal's Sect. 1.2

```
use, intrinsic :: containers, only: Array, Dictionary

type(Array{real(real64)})                   :: xs
type(Array{class(IObserver)})               :: subscribers
type(Dictionary{character(len=:), integer}) :: counts
```
in the following, more concise, form; without the "noise" that stems
from the, presently mandatory, use of explicit `type` specifiers:

```
use, intrinsic :: containers, only: Array, Dictionary

Array{real(real64)}                   :: xs
Array{class(IObserver)}               :: subscribers
Dictionary{character(len=:), integer} :: counts
```

In contrast to the `class` specifier (that must remain mandatory,
since it signals the declaration of a run-time polymorphic variable),
there's presently no indispensable semantics that is connected to the
`type` syntax. Which I think is what enabled the authors of the
proposal to use `type` for tying the box semantics to it. I think the
above goal, of making declarations more concise, might no longer be
achievable if the boxing semantics were directly tied to `type`.

### 3.2 Implicit boxing

Which brings me to my most important question: Shouldn't "boxing" be
tied to the actual dynamically sized types (DSTs) themselves, i.e. to
the `class(...)` and `character(:)` declarations that actually need
it, instead of the `type` specifier? In the proposal, `type` acquires
the "box" meaning solely if it is applied to such declarations.

For an illustration, consider the following example from the proposal's
Sect 1.1

```
type :: Box{AnyTrait :: P}
   class(P), allocatable :: v
end type
```

that shows the commonly practiced workaround, in the present language,
of wrapping a DST (here an existential) inside a derived type. The
authors' general approach is essentially tantamount to formally
codifying this workaround into the language. Hence, their use of the
`type` specifier, to wrap DST declarations, could be seen as the
present practice's natural extension of wrapping these by hand inside
derived types.

However, I will argue here that such wrapping appears to be only
required because of the present lack of appropriate semantics in DST
declarations (i.e. `class(...)`, and `character(:)`). That is, instead
of putting an explicit box around a DST, I'd prefer the box to be
"pushed" into the DST declaration itself.

Notice, that the present language allows the use of such DSTs *only*
via references to heap storage of them. Hence, it already uses
indirection for them that could be enhanced to provide the additional
semantics that we need. For instance, both the previous and the
following example, as written in the present language,

```
class(IBCondition), allocatable :: bnds(:,:)
```

already make use of a form of "box" that is provided by the
`allocatable` attribute. Implicit boxing of `class(IBCondition)` could
then be perhaps implemented as an additional level of indirection. The
`bnds` array of above could then also be used to store heterogenous
elements that conform to `IBCondition`, with the case of homogenous
elements remaining still supported as a special case (hence existing
programs would continue to work).

It should be investigated whether, in cases like the above example,
the compiler might be able to collapse any such multiple levels of
indirection into a single one. Code that makes use of the present form
of the respective language features could then continue to run with
the same performance.

Only if performance loss due to implicit boxing of DSTs would become a
significant concern, should we rethink the approach and provide,
instead, an explicit boxing feature for DSTs. So that the programmer
can explicitly opt into such use. If we'd like to pursue the goal that
was stated in Sect. 3.1, such an explicit box might not be necessarily
tied to the `type` specifier.

For further illustration, see also my comparison of examples in Rust,
Swift, and Fortran in Sect. 4.1.

### 3.3 Substitution semantics in generics

Of course, a successful alternative "packaging" of the proposal's
features must still support simple substitution semantics in
generics. So the technical question of #19454 would still apply,
and need to be answered.


## 4. Remarks on the single extensions

This section contains some questions that I have, or remarks that I'd
like to make, regarding the proposed features or the work-plan for
them. I agree with the general line of how the authors would like to
proceed, even though I may differ in some details. If I have specific
suggestions of my own to make, I will spell them out explicitly in the
following, as e.g. regarding features C5 and C6, that I think should
be (partly) handled within sub-proposals. Because they touch on wider
issues that need to be handled in the framework of the wider language
design.


### 4.1 C1: Dynamically sized type arguments, and C2: Box types

As a continuation of my previous comments of how I believe the
language should handle "boxing" of dynamically sized type arguments,
consider also the following comparison of trait object declarations
between Rust, Swift, and Fortran:

```
let av: Box<dyn IAverager>;          // Rust
let av: any IAverager                // Swift
class(IAverager), allocatable :: av  ! Fortran
```

- **Rust**: trait objects are declared with `dyn`; an explicit
  `Box<...>` is required, e.g. to store heterogenous objects of a
  trait in a hash map: `HashMap<String, Box<dyn Operation>>`

- **Swift**: trait objects are declared with `any`, whose semantics
  include implicit boxing, allowing one to simply write:
  `Dictionary<String,any Operation>`. There are no explicit box types.
  Instead, superior language ergonomics is being given precedence over
  full user control.

- **Fortran**: trait objects are declared with `class`; no
  language-provided boxing is possible at the moment.


**Suggestion**: Investigate whether boxing could be incorporated "under
the hood" into `class` (and `allocatable`, `pointer`, etc., if this
should turn out to be required), as Swift does conceptually with
`any`, and what implications this would have for optimization and
performance. Appropriate boxing and unboxing should be a
responsibility of the language and the compiler. Ideally, the user of
a numerical programming language shouldn't have to know about their
existence.

### 4.2 C3: One identity of an instance across program units

Could the authors comment on whether enabling feature C3 means implementing
the pending "most restricitve plan" that is mentioned on the main
traits proposal's GitHub page?


### 4.3 C4: Predefined `Equatable`, `Hashable`, `Comparable` and `Hasher`

There seem to be two errata in the section of the proposal that
discusses feature C4:

1. `Hasher` appears as both a type and a variable name in trait
   `Hashable`. The two mutually collide, because Fortran is case
   insensitive.

2. `Hasher` is explicitly imported into the `hash` procedure
   signature. The intent of the original traits proposal was to have
   the following defaults for procedure signatures in traits: `import;
   implicit none`. Hence, explicit imports should never be
   required. Unfortunately, this was not explicitly pointed out in the
   proposal's original text; it will be added to its next update.

**Side note**: Continued use of `type(itself)` for declaring the
receiver's type in a trait is distracting, if `type(itself)`
declarations of other variables also happen to appear in the trait. We
already allow optional omission of the receiver's type in traits. I
think we should make such omission mandatory.

### 4.4 C5: Conditional bindings and conditional conformance

I agree with the overall plan for the feature but I have some suggestions
regarding the employed syntax.

1. I think it would be better to replace the proposed syntax by a
   `with` clause (equivalent to the `where` clause of the original
   Swift example):

    ```
    implements :: Array{U} with Equatable :: U  ! a constrained extension
       procedure :: contains => array_contains
       procedure :: index_of
    end implements
    ```

2. The introduction of such a clause would be useful not just for
   providing bounds for `implements` statements, but also for
   associated types in traits (or more generally for any other
   associated items, e.g. once we are going to support full KART
   genericity).

3. It should be investigated whether such a `with` clause could also
   be used to express that a bound is shared by multiple, different,
   generic parameters (thus avoiding useless repetition in procedure,
   type, and `implements` declarations), and for formulating multiple
   constraints. Here's an example of how this might look like, drawn
   from the DI container's implementation code:

   ```
   subroutine register1{P,T1,U}(self,ctor) with AnyTrait::P,T1, P::U
      type(Container), intent(inout) :: self
      procedure(ctor1{T1,U})         :: ctor
      key := type_name{P}(qualified=.true.)
      call self%factories%store(key,Factory(ctor))
   end subroutine register1
   ```

   Such gains in conciseness would also allow us to drop the
   "`{U}` means `{AnyType::U}`" rule, and instead make all of the
   generics constraints explicit.


**Suggestion**: Item 1 above can be implemented in the framework of
this proposal. The investigations and implementations related to Items
2 and 3 should better be the topic of a separate proposal, in order
not to disturb the present work plan.


### 4.5 C6: Existentials that satisfy constraints

Feature C6 should be used as an opportunity to

  - revamp the declarations of operator and method signatures in
    traits. The present syntax and implementation do not allow the
    user to prescribe the binding/dispatch strategy (dynamic or
    static) for single operator and method signatures in traits. The
    syntax is therefore not strictly conformant to the "strong
    concepts" idea. To make all of this possible, the `static`
    attribute (that is presently exclusively tied to derived types)
    must be allowed to appear in procedure signatures of traits; one
    will also need to

  - introduce into traits the type erasure of associated types that is
    required for expressing the aforementioned dynamic dispatch of
    operators (see the authors' own remarks in the proposal, but also
    their Answer 8 to the DI proposal's review). This seems to be the
    last truly large item that would make adjustments necessary to
    LFortran's internal traits-related design. Only after
    implementation of this feature, should the internal design of the
    traits facilities in the prototype have stabilized sufficiently to
    allow us to start thinking about porting these facilities to the
    main branch.

**Suggestion**: All of what I stated in this section should better be
done in a separate sub-proposal.


## 5. Answers to the "Open questions for review"

1. **Names**. I think both `ArrayList` or just `List` would work as
    names for what is called `Array` in Swift.

2. **Boxing conversion**. Presently, I cannot answer this question
   since we may not wish to have explicit box types, and since
   I cannot foresee the requirements of an alternative solution.

3. **Insertion order**. I am fine with the choice that gives
   reproducibility, since we are presently still trying to figure out
   the full actual requirements. If performance should be found to
   be lacking, we could relatively easily switch to processor dependent
   order later (as this would only be a library implementation
   question).

4. **Should box types extend to other deferred type parameters**. See
   my answer to Item 2 above, given that we may not wish to have
   explicit box types. Also, I am of the conviction that Fortran's old
   parameterized derived types should be retired and replaced by some
   new capabilities in the wider framework of the traits proposal.
   