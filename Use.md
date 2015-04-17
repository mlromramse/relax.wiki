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

[« Return to the Test page](Test) - [Home](Home) - [Continue to the Include in your project page »](Include)