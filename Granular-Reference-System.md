# Granular Reference System

LegaleseScript employs a granular reference system, similar to URLs, which enables precise referencing of clauses, sections, and documents down to specific versions. This system facilitates the management of legal documents on a large scale by allowing for instant identification of dependencies and necessary reviews when sources are updated.

## Reference Structure

Each reference in LegaleseScript follows a structured format that uniquely identifies a resource:

```
LegaleseScript://[DocumentType]/[Repository]/[DocumentID]/[Version]/[Section]/[Clause]
```

- **DocumentType:** The type of document being referenced (e.g., Contract, Statute, CaseLaw).
- **Repository:** The repository where the document is stored.
- **DocumentID:** A unique identifier for the document.
- **Version:** The version number of the document.
- **Section:** The specific section within the document, if applicable.
- **Clause:** The specific clause within the section, if applicable.

## Example Usage

Here is how you might use the granular reference system in a LegaleseScript contract:

```java
// Reference to a specific version of a confidentiality clause in an NDA document
const Ref confidentialityClauseRef = "LegaleseScript://Contract/GlobalTemplates/NDA/2.1/Confidentiality/DataHandling";

// Use the reference in a section
section DataProtection {
    includeRef(confidentialityClauseRef);
}
```

In this example, `confidentialityClauseRef` specifies the exact location of the confidentiality clause, including the version number, which ensures that the correct version is always used.

## Updating References

When a source document is updated, the reference system allows you to easily determine which documents include that source and need to be reviewed.

### Syntax for Updating References

```java
updateRef(confidentialityClauseRef, "2.2");
```

This function call would update all instances where `confidentialityClauseRef` is used to the new version number.

## Reference Status

References can also have statuses such as 'Active', 'Deprecated', or 'Under Review' to indicate their current usability.

### Syntax for Checking Reference Status

```java
checkRefStatus(confidentialityClauseRef);
```

This function would return the status of the reference, allowing for appropriate action to be taken if the clause is no longer fit for purpose.

## Conclusion

The granular reference system in LegaleseScript is designed to manage complex dependencies and updates across a multitude of legal documents. By providing a detailed and structured method for referencing, LegaleseScript ensures that legal professionals can maintain the integrity and accuracy of legal contracts at scale.
