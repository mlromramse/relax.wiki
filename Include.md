The relax project can be used in, and is aimed for, your own project.

Make sure you are in the projects folder.

    cd ~/code/relax

Install relax to your local maven repository.

    mvn clean install

_As you notice the Test phase is run also. When done the jar is installed into your local repository._

Take a look at the repository folder.

    ls -la ~/.m2/repository/se/romram/relax

_At this stage you will find two files and one sub folder in this folder. The sub folder is the current version of relax._

### A very small test program that uses relax

Change directory to your code folder (where you want your new app folder created).

    cd ~/code

Run maven with the archetype:generate command like this:

    mvn archetype:generate -DgroupId=com.domain -DartifactId=myrelaxtest -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

You will, after a short while, have a boilerplate for a simple java app. It's hierarchy looks like this.

    myrelaxtest
    ├── pom.xml
    └── src
        ├── main
        │   └── java
        │       └── com
        │           └── domain
        │               └── App.java
        └── test
            └── java
                └── com
                    └── domain
                        └── AppTest.java

Move into the myrelaxtest folder with `cd myrelaxtest`.

Edit the `pom.xml` file in that folder to contain this.

    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>
        <groupId>com.domain</groupId>
        <artifactId>myrelaxtest</artifactId>
        <packaging>jar</packaging>
        <version>1.0-SNAPSHOT</version>
        <dependencies>
            <dependency>
                <groupId>se.romram</groupId>
                <artifactId>relax</artifactId>
                <version>LATEST</version>
            </dependency>
            <dependency>
                <groupId>junit</groupId>
                <artifactId>junit</artifactId>
                <version>4.11</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </project>

_In this maven config file we have added two dependencies: relax of the LATEST version and junit version 4.11. This is all we need to be able to use relax._

##### Edit the app

The app you got generated is a very simple "Hello World!" app which we want to change. Our aim is to create an app that fetches the Hello World! text from a server we created. To do this we need to change the app and create a test that verifies that it worked.

Edit the file `src/main/java/com/domain/App.java` into this:

	package com.domain;

	import se.romram.client.RelaxClient;

	/**
	 * Hello world!
	 *
	 */
	public class App 
	{
	    public String getHelloWorld()
	    {
	        return new RelaxClient().get("http://localhost:8080").toString();
	    }
	}

We also need to change the `src/test/java/com/domain/AppTest.java` into this:

    package com.domain;

    import static org.junit.Assert.*;

    import junit.framework.Test;
    import junit.framework.TestCase;
    import junit.framework.TestSuite;

    import com.domain.App;

    import se.romram.server.RelaxServer;
    import se.romram.handler.RelaxHandler;
    import se.romram.server.RelaxRequest;
    import se.romram.server.RelaxResponse;

    import java.io.IOException;

    /**
     * Unit test for simple App.
     */
    public class AppTest 
        extends TestCase
    {
        /**
         * Create the test case
         *
         * @param testName name of the test case
         */
        public AppTest( String testName )
        {
            super( testName );
        }

        /**
         * @return the suite of tests being tested
         */
        public static Test suite()
        {
            return new TestSuite( AppTest.class );
        }

        /**
         * Rigourous Test :-)
         */
        public void testApp() throws IOException
        {
            RelaxServer server = new RelaxServer(8080, new RelaxHandler() {
                public boolean handle(RelaxRequest request, RelaxResponse response) {
                    response.respond(200, "Hello World!");
                    return true;
                }
            });
            server.start();
            assertEquals( "Hello World!", new App().getHelloWorld() );
        }
    }

_In this example we use a inline handler by implementing the interface RelaxHandler directly in the code. This is the easy way to do something very simple._

When this is done we can run the test from the console like this:

    mvn test

If everything goes as expected the log in the console should have `BUILD SUCCESS` in the end somewhere.

[« Return to the Use standalone page](Use Standalone) - [Home](Home)