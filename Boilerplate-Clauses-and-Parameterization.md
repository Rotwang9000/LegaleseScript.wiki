# Boilerplate Clauses and Parameterization

Boilerplate clauses are common in legal contracts and can be reused across different documents. LegaleseScript supports the creation of boilerplate clauses that can be imported and parameterized with specific details as needed.

## Defining Boilerplate Clauses

A boilerplate clause is defined as a class that includes placeholders for variables. These placeholders can later be filled with actual values.

### Syntax for Boilerplate Definition

```java
class BoilerplateNonDisclosure {
    Text recipient;
    Text disclosurePeriod;
    Text purpose;

    obligation maintainConfidentiality() {
        // Logic for the obligation to maintain confidentiality
    }
}
```

## Importing Boilerplate Clauses

Boilerplate clauses can be imported into any LegaleseScript document, allowing for reuse and consistency across contracts.

### Syntax for Importing

```java
import "BoilerplateNonDisclosure.legalese" as NDABoilerplate;
```

## Instantiating Boilerplate with Parameters

You can instantiate a boilerplate clause with specific details by passing a parameter map directly to the boilerplate name.

### Syntax for Instantiation with Parameters

```java
section NonDisclosureSection {
    // Instantiating the boilerplate clause with parameters
    NDABoilerplate nda = NDABoilerplate({
        "recipient": "John Doe",
        "disclosurePeriod": "two years",
        "purpose": "evaluation of joint venture"
    });

    // The 'nda' object now has the obligation method with the parameters filled in
    nda.maintainConfidentiality();
}
```

## Conclusion

Parameterized boilerplate clauses in LegaleseScript streamline the creation and maintenance of common clauses across different contracts. This feature not only saves time but also ensures consistency in the language and obligations of the legal documents.
