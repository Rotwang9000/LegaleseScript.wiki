# Testing Contracts

Testing is a critical part of the contract development process in LegaleseScript. It ensures that the clauses and logic within your contracts behave as expected. This guide will introduce you to writing and running tests for your LegaleseScript contracts.

## Understanding Test Cases

A test case in LegaleseScript is a scenario that checks whether a particular aspect of your contract meets a defined condition. Good test cases should cover both typical and edge-case scenarios to ensure the contract is robust and behaves correctly under all circumstances.

## Writing Test Cases

Test cases are written as separate sections within your LegaleseScript files, and they typically use assertions to validate contract behavior.

### Step 1: Create a Test Section

Start by creating a dedicated section for your tests.

```java
section ContractTests {
    // Test cases will be added here
}
```

### Step 2: Write Assertions

Within the test section, write functions that assert the expected behavior of your contract's clauses.

```java
section ContractTests {
    test paySalaryOnTime() {
        // Setup the contract state
        Date paymentDate = Date("2023-07-01");
        Currency expectedSalary = Currency("GBP", 5000);
        
        // Call the obligation to simulate paying salary
        paySalary(paymentDate);
        
        // Assert that the salary has been paid correctly
        assert(payments.contains(paymentDate, expectedSalary));
    }
}
```

## Running Tests

After writing your test cases, you can run them using the LegaleseScript test runner. This tool will execute each test and report the results.

### Command to Run Tests

Assuming the LegaleseScript test runner is available via command line, you might run your tests like so:

```shell
legalese test EmploymentAgreement.legalese
```

## Interpreting Test Results

The test runner will provide output for each test case, indicating whether it passed or failed. A pass indicates that the contract behaves as expected for the given test case, while a failure indicates a potential problem in the contract's logic or the test case itself.

## Best Practices

- **Comprehensive Coverage:** Aim to cover all functions and clauses within your contract.
- **Clear Test Names:** Name your test functions in a way that clearly indicates what they are testing.
- **Test Early and Often:** Run your tests frequently as you develop the contract to catch issues early.

## Conclusion

Testing is an integral part of the contract development lifecycle in LegaleseScript. By writing thorough test cases and regularly running them, you can ensure the reliability and correctness of your legal contracts.
