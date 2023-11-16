# Examples

The following examples provide a practical look at how LegaleseScript can be used to draft different types of contracts. These samples demonstrate the language's syntax and how its various features can be applied to create structured and testable legal documents.

## Simple Employment Contract

This example illustrates a basic employment contract with defined terms, obligations, rights, and a signature clause.

```java
section EmploymentContract {
    Party employer = "Acme Corporation";
    Party employee = "John Doe";

    Text position = "Software Developer";
    Currency annualSalary = Currency("GBP", 50000);
    Date startDate = Date("2023-01-01");

    obligation paySalary(WholeNumber dayOfMonth) {
        // Logic to pay the employee's salary on the specified day of the month
    }

    right toReceiveSalary() {
        // Logic for the employee to receive the salary
    }

    signature signContract() {
        // Logic to confirm that both parties have signed the contract
    }
}
```

## Lease Agreement

This example shows a lease agreement with clauses pertaining to rent, term, and termination.

```java
section LeaseAgreement {
    Party lessor = "Jane Smith";
    Party lessee = "John Doe";
    Text propertyAddress = "123 Main Street";

    Currency monthlyRent = Currency("USD", 1200);
    Date leaseStartDate = Date("2023-01-01");
    Duration leaseTerm = Duration("Months", 12);

    obligation payRent() {
        // Logic for lessee to pay rent
    }

    obligation provideProperty() {
        // Logic for lessor to provide the property to the lessee
    }

    right toTerminateLease() {
        // Logic for terminating the lease under certain conditions
    }

    signature signLease() {
        // Logic to confirm that both parties have signed the lease
    }
}
```

## Non-Disclosure Agreement (NDA)

This example demonstrates a non-disclosure agreement with confidentiality obligations.

```java
section NonDisclosureAgreement {
    Party disclosingParty = "XYZ Corporation";
    Party receivingParty = "John Consultant";

    Text definitionOfConfidentialInformation = "All financial data, trade secrets, and other information not publicly available.";

    obligation maintainConfidentiality() {
        // Logic for the receiving party to maintain confidentiality
    }

    right toDiscloseInformation() {
        // Logic under which the receiving party may disclose information
    }

    signature signNDA() {
        // Logic to confirm that both parties have signed the NDA
    }
}
```

## Testing the Examples

Remember to write tests for your contracts to ensure that they behave as expected. Refer to the [Testing Contracts](#testing-contracts) section for guidance on writing test cases.

## Conclusion

These examples provide a snapshot of what you can accomplish with LegaleseScript. As you become more familiar with the language, you can tackle more complex contracts and utilize the full range of LegaleseScript's capabilities.
