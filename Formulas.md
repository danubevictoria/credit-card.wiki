The Luhn 10 formula is an algorithm used for validating credit card numbers by checking if the sum of the digits is divisible by 10. It is used to distinguish random numbers from valid numbers to screen out invalid numbers quickly before starting a transaction.

# Luhn 10 formula

To validate credit card numbers, use the Luhn 10 formula.
1. Reverse the order of the digits in the number. 
2. Take the first, third, and every other odd digit in the reversed digits and sum them to form the partial sum `s1`.
3. Taking the second, fourth, and every other even digit in the reversed digits:

    a. Multiply each digit by 2 and sum the digits if the answer is greater than 9 to form partial sums for the even digits.

    b. Sum the partial sums of the even digits to form `s2`.
4. If `s1 + s2` ends in `0` then the original number is in the form of a valid credit card number as verified by the Luhn test.
    For example, if the trial number is `49927398716`:

    ```
    Reverse the digits:
      61789372994
    Sum the odd digits:
      6 + 7 + 9 + 7 + 9 + 4 = 42 = s1
    The even digits:
        1,  8,  3,  2,  9
      Two times each even digit:
        2, 16,  6,  4, 18
      Sum the digits of each multiplication:
        2,  7,  6,  4,  9
      Sum the last:
        2 + 7 + 6 + 4 + 9 = 28 = s2
    ```
    `s1 + s2 = 42 + 28 = 70` 70 ends in `0`, which means that `49927398716` passes the Luhn test.