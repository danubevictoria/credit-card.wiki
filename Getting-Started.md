Running the [basic credit card processing program](https://github.com/danubevictoria/credit-card) runs all test cases. The result determines if the program is successful at processing credit card transactions or needs work to fix. Errors will be printed out to help debug any issues on failures. 

The result of running the program will be:
* **true** when all of the test cases succeed
* **false** when at least one test case fails

# Prerequisites
* To run this program, you'll need to have the same versions of [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) and [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed and set up correctly. 
* Extract all of the zipped files to a directory. 
* Open a command prompt.

# Run the program
1. Navigate to the java files to compile. For example:
   ```
   thinkorview@SonyVaio8 MINGW64 ~/workspace/credit-card/src/main (master)
   $ cd java
   ```
2. Compile the files. **Note**: Java is case-sensitive and you must fully specify package name.
    ```
    thinkorview@SonyVaio8 MINGW64 ~/workspace/credit-card/src/main/java (master)
    $ javac com/creditcard/credit_card/*.java
    ```
3. Once compiled successfully, run the program with the example text file. **Note**: You must fully specify package name.
    ```
    thinkorview@SonyVaio8 MINGW64 ~/workspace/credit-card/src/main/java (master)
    $ java com.creditcard.credit_card.CreditCardRunner Example.txt
    ```
4. Output for example file should be:
    ```
    Lisa: $-93
    Quincy: error
    Tom: 00
    ```
5. Open the project in Eclipse IDE and run the `TestRunner.java`.