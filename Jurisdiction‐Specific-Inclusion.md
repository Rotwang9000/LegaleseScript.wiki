# Jurisdiction-Specific Inclusion

LegaleseScript provides a mechanism to ensure that certain text, references, or legal statutes are included in the document based on the intended jurisdiction. This is achieved through a special construct that behaves similarly to a block or a Promise, which we will refer to as a `JurisdictionBlock`.

## JurisdictionBlock

A `JurisdictionBlock` allows you to specify conditions under which certain parts of the contract should be included during the generation process.

### Syntax for JurisdictionBlock

```java
JurisdictionBlock("England and Wales") {
    includeRef(employmentActRef);
    includeText(employmentTermsText);
}.ensureCompliance();
```

In the example above, `employmentActRef` and `employmentTermsText` will only be included if the contract is being generated for the jurisdiction "England and Wales".

### Conditional Logic Based on Jurisdiction

You can apply conditional logic to handle multiple jurisdictions within a single contract template.

```java
JurisdictionBlock("Scotland") {
    includeRef(scottishEmploymentActRef);
}.elseJurisdiction("England and Wales") {
    includeRef(employmentActRef);
}.ensureCompliance();
```

This structure ensures that the correct legal references are used depending on the jurisdiction selected for the contract.

## Enforcing Jurisdiction-Specific Clauses

LegaleseScript can also enforce the inclusion of clauses that are critical for certain jurisdictions using a syntax similar to a Promise `.then` method.

### Syntax for Enforcing Clauses

```java
JurisdictionBlock("California") {
    includeRef(californiaLaborCodeRef);
}.thenEnforce(clause => {
    // Logic to enforce a clause specific to California
}).catch(error => {
    // Handle the error if the clause cannot be enforced
});
```

In the snippet above, the `thenEnforce` method acts upon the jurisdiction block to enforce jurisdiction-specific clauses. The `catch` method provides error handling if the clause cannot be included.

## Conclusion

The `JurisdictionBlock` in LegaleseScript helps ensure that contracts are compliant with the relevant jurisdiction's legal requirements. By using conditional inclusion blocks and promise-like enforcement structures, LegaleseScript makes it easier to create contracts that are valid and enforceable across different legal landscapes.
