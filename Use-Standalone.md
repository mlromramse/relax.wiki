The relax project can be used as is in a standalone way.

Make sure you are in the projects folder.

    cd ~/code/relax

Use the package phase with the shade goal from the shade plugin.

    mvn clean package shade:shade

_This generates a runnable jar in the target sub folder_

Run the jar very simply like this:

    java -jar target/relax-n.n.n.jar

_As you understand you have to use the build version instead of the n.n.n_

In the console you will see this log message:

    INFO RelaxServer - The server is active and monitors port 8080

Go to your web browser and go to the url `localhost:8080`. In your console you will see the log message for the requests, yes requests since your browser request the icon for the page also behind the scenes.

In your browser you will see a clickable file listing.

> This is a full blown REST server that is active here so be careful. Exposing this enables anyone with access to your machine via your ip to GET, PUT and DELETE files in the exposed folder hierarchy.

You can try this from your console if you have curl installed.

    curl -XPUT -d "This is the contents of the file" http://localhost:8080/thefilename.txt

In the console log you will see the PUT request received. Return to your web browser and refresh the page. You will find the new file, why not click on it?

It might be time to delete the file with this command in your console.

    curl -XDELETE http://localhost:8080/thefilename.txt

If you refresh you web server once more you will find the file gone.



### Create a very simple handler class

Here you can read about the possibility to create a separate handler class and use that with the standalone version of Relax.

##### Write the MyHandler.java file

We first need a java file that we can compile. Write this file in the `lab/handler` folder relative to the relax jar.

	package lab.handler;
	
	import se.romram.handler.RelaxHandler;
	import se.romram.server.RelaxRequest;
	import se.romram.server.RelaxResponse;
	
	public class MyHandler implements RelaxHandler {
	
		public boolean handle(RelaxRequest request, RelaxResponse response) {
			response.respond(200, "Hello World!\n");
			return true;
		}
	}

##### Compile MyHandler.java to a java class file

When compiling we need to point out the relax jar file so that our class can find the classes it imports, like this:

	javac -cp ./relax-n.n.n.jar lab/handler/MyHandler.java

_This results in a class file that is placed in the same directory as the java file. Although this is seldom a wanted place for it its OK for now._

##### Run the relax jar and point out the newly created handler

Like this:

	java -jar relax-n.n.n.jar handlerClass=lab.handler.MyHandler

_Remember that the lab folder must be in the same folder as the relax jar for this to work. Relax only searches for additional classes in its own folder._

##### Try it out with curl

	curl localhost:8081

_You should get `Hello World!` back_

[« Return to the Test page](Test) - [Home](Home) - [Continue to the Include in your project page »](Include)