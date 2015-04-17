Maven 3 is used to build this project. Make sure you have that installed.

Make sure you are in the project folder on your computer.

    cd ~/code/relax

_You should find a file named `pom.xml` in that folder that maven uses._



### Compile

Try this first just to see that everything works. The words after mvn (short for maven) are called phase as a part of the build lifecycle.

    mvn clean compile

* clean - makes the project cleaned from any previous builds. Basically removes the target folder.
* compile - compiles the code and creates artifacts in the target sub folder.

_The order of these commands are important. `mvn compile clean` will end up with a removed target folder._



### Install

The install phase does the compile phase as well so there is no need to specify that.

But what install is about is that the artifact (jar) created is copied to your local repository which is at `~/.m2/repository`. After this has been done you can use the artifact in your other projects if wanted. Read more about this in the [Use](use) page.

    mvn install



### Package

The package phase does the compile phase as well. The package phase can, depending on the contents of your `pom.xml` file, do more than just compile. In the case of relax we make use of the shade goal from the shade plugin to make the jar runnable.

    mvn clean package shade:shade

_The result will be a runnable jar in the target folder._

[« Return to the Download page](Download) - [Home](Home) - [Continue to the Test page »](Test)