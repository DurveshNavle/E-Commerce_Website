# E-commerce Registration Testing

## Project Overview

This project contains TestNG test cases for the **Registration** module
of an e-commerce application. The tests verify that the registration
function accepts valid details and rejects invalid, duplicate, or empty
details.

## Technology Used

-   **Programming Language:** Java
-   **Testing Framework:** TestNG
-   **IDE:** Eclipse (can also be used with other Java IDEs)
-   **Build Tool:** Maven, if the project is configured as a Maven
    project

## File Structure

``` text
src
└── test
    └── java
        └── com
            └── Ecommerce
                └── RegistrationTest.java
```

The test class uses an `EcommerceApp` class, which must be available in
the project. It should contain the
`register(String email, String password)` method and return a boolean
result.

## Test Cases

  ----------------------------------------------------------------------------------------
  Test Method                     Test Scenario     Test Data            Expected Result
  ------------------------------- ----------------- -------------------- -----------------
  `validRegistration()`           Register with     `user@gmail.com`,    Registration
                                  valid details     `12345`              returns `true`

  `existingEmailRegistration()`   Register with an  `admin@gmail.com`,   Registration
                                  existing email    `12345`              returns `false`

  `invalidEmailRegistration()`    Register with an  `usergmail.com`,     Registration
                                  invalid email     `12345`              returns `false`
                                  format                                 

  `emptyRegistrationFields()`     Submit empty      Empty email and      Registration
                                  registration      password             returns `false`
                                  fields                                 
  ----------------------------------------------------------------------------------------

## How the Tests Work

-   `@BeforeMethod` runs the `setup()` method before each test.
-   The setup method creates a new `EcommerceApp` object.
-   `@Test` marks each method as a TestNG test case.
-   `Assert.assertTrue()` checks that a result is `true`.
-   `Assert.assertFalse()` checks that a result is `false`.

## Prerequisites

1.  Install a compatible Java Development Kit (JDK).
2.  Open the project in Eclipse or another Java IDE.
3.  Add TestNG to the project.
4.  Ensure the `EcommerceApp` class is present and implements the
    expected registration behaviour.
5.  If using Maven, ensure the `pom.xml` includes the TestNG dependency
    and test configuration.

## How to Run

### In Eclipse

1.  Open the project in Eclipse.
2.  Locate `RegistrationTest.java` under the test source folder.
3.  Right-click the file.
4.  Select **Run As → TestNG Test**.
5.  Check the TestNG results in the Results view.

### Using Maven

If the project is configured with the TestNG Maven dependency and
Surefire plugin, run:

``` bash
mvn test
```

## Expected Result

All four registration test methods should pass when the
`EcommerceApp.register()` method behaves as described in the test cases.

## Scope

This README describes the registration test class provided. It does not
document implementation details of the login, products, payment, or
logout modules.
