Using the [basic credit card processing program](https://github.com/danubevictoria/credit-card), you can perform the following 3 functions:
1. [Save new user information](https://github.com/danubevictoria/credit-card/wiki/Features#save-new-user-information)
2. [Charge a credit card](https://github.com/danubevictoria/credit-card/wiki/Features#charge-a-credit-card)
3. [Credit a credit card](https://github.com/danubevictoria/credit-card/wiki/Features#credit-a-credit-card)

# Implementation
Before performing any actions on a user or credit card provided, the program first checks that the user's credit card number is valid using the [Luhn Formula](https://github.com/danubevictoria/credit-card/wiki/Formulas#luhn-10-formula).

## Save New User Information
To save new user information, once the program validates the credit card provided, the program will:
1. Check if the user already exists in the system. If the user doesn't exist yet, the program will save:
    * user's name
    * credit card number provided
> **NOTE**: If the credit card number is invalid, the name will be stored, but no credit card will be associated to it. Storing the name is important for keeping a history of users.

## Charge a Credit Card
To charge a credit card, once the program validates the credit card provided, the program will:
1. Add the charged amount to the credit card's current balance.
2. Update the credit card's current balance to the new balance.
> **NOTE**: The charge will not be applied if the new balance goes above the credit card's maximum limit.

## Credit a Credit Card
To credit a credit card, once the program validates the credit card provided, the program will:
1. Subtract the credited amount from the credit card's current balance.
2. Update the credit card's current balance to the new balance.
> **NOTE**: The credit will be applied even if the new balance is negative. Credit cards are allowed to have negative balances in this program.

Lastly, these 3 functions use Java's `synchronized` keyword to prevent race conditions and concurrency issues, which could arise if multiple threads attempt to complete the functions simultaneously on the same credit card. Doing this ensures accuracy in credit card balances and keeping data uncorrupted.