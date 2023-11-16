# Classes and Internal Referencing

LegaleseScript uses classes and internal references to structure contracts and refer to various parts within them, much like how a table of contents outlines the sections of a document. This feature allows for modular design and reusability of contract clauses.

## Main Section

Every LegaleseScript contract should have a main section, which serves as the starting point of the contract. It lists all the references to other sections, imported clauses, and legal references, providing a clear outline of the contract's structure.

### Syntax for Main Section

```java
mainSection EmploymentContractMain {
    // References to internal sections
    reference Section EmploymentTerms;
    reference Section ConfidentialityAgreement;
    reference Section TerminationClause;

    // References to imported clauses
    import "NonCompeteClause.legalese" as NonCompete;
    
    // References to legal documents
    const Law employmentAct = LawReference("Employment Act 2006");
    
    // Initializing the contract
    init() {
        // Logic to initialize the contract's state, if necessary
    }
}
```

## Classes

Classes in LegaleseScript represent templates for contract sections, clauses, or any other reusable component. They encapsulate data and behavior related to specific aspects of a contract.

### Defining a Class

```java
class ConfidentialityAgreement {
    // Data related to the confidentiality agreement
    Text confidentialInformationDefinition;

    // Behavior encapsulated in methods
    obligation maintainConfidentiality() {
        // Logic to maintain confidentiality
    }
}
```

### Instantiating a Class

```java
mainSection EmploymentContractMain {
    // ... previous content ...

    // Creating an instance of the ConfidentialityAgreement class
    ConfidentialityAgreement confidentialityClause = new ConfidentialityAgreement();
    confidentialityClause.confidentialInformationDefinition = "Trade secrets and company financials";
}
```

## Internal Referencing

Use internal references to link different parts of the contract within the main section or across other sections.

### Referencing Sections

```java
mainSection EmploymentContractMain {
    // ... previous content ...

    // Referencing another section within the contract
    reference Section TerminationClause;
}
```

### Using Imported Clauses

```java
mainSection EmploymentContractMain {
    // ... previous content ...

    // Utilizing an imported clause
    NonCompete.enforce();
}
```

## Conclusion

By utilizing classes and internal referencing, LegaleseScript allows drafters to create complex contracts with interconnected parts. This approach ensures contracts are both organized and modular, facilitating maintenance and updates over time.
