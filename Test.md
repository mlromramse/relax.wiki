To run all the tests in the project just run the maven test phase.

    mvn test

_The test phase also runs the compile phase as needed_

To run only a specific test class, do this:

    mvn test -Dtest=RelaxClientTest

To run only a specific test method, do this:

    mvn test -Dtest=RelaxServerTest#testGet

[« Return to the Build page](Build) - [Home](Home) - [Continue to the Use standalone page »](Use Standalone) 