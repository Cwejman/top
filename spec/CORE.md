# Core

## Project

A 2D top-down game built with TypeScript, PixiJS for rendering, and a hand-rolled Entity Component System. Networking is server-authoritative. Development is spec-driven: every slice of the system has a spec in `spec/`, and implementation answers to its spec.

## Principles

Inspired by functional programming and UNIX. The four sections overlap; treat them as facets of one orientation.

### Simplicity and coherence

- Choose the simplest solution that meets the requirement. Complexity must be earned by a stated requirement.
- Match existing patterns. Coherence beats local "improvement"; refactors plan how every instance of a pattern moves together.
- Dumb is smart. A bit of repetition is cheaper than a premature abstraction.

### Describe over instruct

- Declarative over imperative. State the outcome, not the steps. Prefer `map`/`filter`/`reduce` over loops, ternaries over branching mutations.
- Data over logic. Restructure state so logic shrinks. Tables and records beat sprawling `if`/`switch`.

### Composition

- Favour pure functions. Same input, same output, no side effects.
- Decouple side effects. Keep impure boundaries — I/O, network, storage — separate from pure transformation.
- One thing well. Small functions, composed.

### Integrity and flow

- Single source of truth. Never store the same data in two places; reference the source.
- Flat and normalized. Avoid nesting; derive views from the source.
- Stateless transformation. Compute derived data on demand; do not cache it as a second state.
- Unidirectional flow. Data moves in one direction from source to consumer.

## Specs

Specs live in `spec/`, one file per concern, named in `UPPERCASE.md`. Each spec is self-contained: it can be read and implemented without referencing other specs except by explicit cross-link. The principles above apply to specs as well as to code.

### Structure

Every spec has, in this order:

1. **One-paragraph purpose** — what this spec defines and what it does not.
2. **Definitions** — the nouns the spec uses.
3. **Rules** — the constraints the implementation must satisfy.
4. **Verifiable properties** — numbered, testable statements derived from the rules.

Sections may be subdivided when content warrants. Sections may not be added.

### Spec-specific rules

- **The spec is the contract.** If reality conflicts, change one of them deliberately. Never let them silently diverge.
- **Verifiable over descriptive.** A rule that can be turned into a passing test is worth more than one that explains intent.
- **No speculative scope.** If a feature is not required now, it is not in the spec now.

### Grading

Every spec is graded on three axes. All three apply every time the spec is touched.

**1. Completeness.** Could a competent implementer produce the system in one pass, without stopping to ask questions because something was undefined? Once produced, would the result hold against every rule the spec declares? If yes to both, the spec is complete.

Symptoms of incompleteness:
- Ambiguous terms ("appropriate", "reasonable", "etc.")
- Edge cases left implicit (zero, empty, max, error, concurrent)
- Dependencies on knowledge that lives outside the spec
- Stated values with no rule that enforces them

**2. Size and structure.** The spec is no larger than the thing it describes. Complexity in the spec is acceptable only when the system itself is complex. The structure is predictable, free of repetition, free of nested asides.

Symptoms of bloat:
- The same constraint restated in multiple sections
- Examples longer than the rule they illustrate
- Speculative "future" sections
- Three explanations of the same concept

**3. Convergence.** If N independent competent implementations were produced from this spec, would they expose interchangeable public APIs and identical observable behavior? Convergence is stricter than completeness: completeness asks whether the implementer could proceed; convergence asks whether two implementers would land in the same place. For behavior-only specs (gameplay rules) the two collapse; for specs of public APIs and protocols, the API surface must be pinned, not just the behavior.

*Measure — the substitution test.* Swap any one module between two independent implementations of the spec. The combined system still passes every numbered property.

Symptoms of low convergence:
- Public construction patterns left to choice (class vs factory)
- Type aliases used in prose but not declared
- Module layout and export surface unspecified
- Wire format fields whose ordering or presence is undefined

### Flow

1. Draft the spec.
2. Grade against both axes. Cut, sharpen, fill gaps.
3. Implement against the spec.
4. If implementation surfaces a question the spec did not answer, the spec failed completeness — update the spec, then continue.
5. Verify: each numbered property in the spec corresponds to a passing test or an executed check.
