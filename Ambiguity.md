# Ambiguity

LegaleseScript incorporates structured blocks for managing ambiguities in legal text, drawing inspiration from programming constructs like `try-catch` and Promise chaining. These blocks allow drafters to explicitly handle ambiguous language within contracts.

## Ambiguity Blocks

Use `ambiguity` blocks to encapsulate parts of the contract where the language may be intentionally vague or unclear. Pair these with `clarify` blocks to provide explanations or potential resolutions.

### Syntax for Ambiguity Blocks

```java
ambiguity {
    Text serviceClause = "Service shall be provided to the best ability of the Provider.";
    // The above clause is intentionally ambiguous to allow for provider discretion.
}
clarify {
    explain(serviceClause, "The term 'best ability' is used to account for variable factors affecting service provision that are beyond the Provider's reasonable control.");
}
```

### Alternative Syntax with Chaining (Promise-like)

Alternatively, you could use a syntax reminiscent of Promise chaining, which may be more familiar to those with a background in JavaScript:

```java
ambiguity(serviceClause)
    .clarify("The term 'best ability' allows for flexibility due to external factors.")
    .resolveIfPossible("Please provide specific metrics or conditions that qualify 'best ability'.")
    .document("This ambiguity is preserved to maintain contractual flexibility for the Provider.");
```

## Handling Multiple Ambiguities

In cases where multiple ambiguities need to be addressed, chain multiple `clarify` blocks together to create a sequence of resolutions or explanations.

### Chaining Multiple Clarifications

```java
ambiguity(firstClause)
    .clarify("First clause explanation...")
    .document("First clause documentation...");

ambiguity(secondClause)
    .clarify("Second clause explanation...")
    .resolveIfPossible("Second clause potential resolution...")
    .document("Second clause documentation...");
```

## Conclusion

The structured handling of ambiguities in LegaleseScript ensures that every potential area of uncertainty is captured and addressed. By providing mechanisms to clarify, resolve, or document these ambiguities, LegaleseScript aids in the creation of clearer and more precise legal documents, while still allowing for the strategic use of language when necessary.
