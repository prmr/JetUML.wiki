## Building the application in Eclipse

* To build JetUML in Eclipse, it is necessary to [define a user library for JavaFX](https://openjfx.io/openjfx-docs/#IDE-Eclipse).

* To run the application, ensure that the option 

* Run the thin jar with the commands `java --module-path "%PATH_TO_FX%" --add-modules=javafx.controls,javafx.swing,java.desktop,java.prefs -jar JetUML-3.0.jar`

* To [build a run-time image](https://openjfx.io/openjfx-docs/#IDE-Eclipse), use the command `jlink --module-path %FXMODS%;bin\jetuml --add-modules=jetuml --output image` from the root of the git repo.

* To run the image, do `image\bin\java -m jetuml/ca.mcgill.cs.jetuml.UMLEditor`. You can also create a desktop shortcut for this command.

* Don't forget to move or delete the runtime image from the git repo.

# jpackage command

On Windows run this from the git repo root (where `FXMODS` points to the JavaFX mods directory

Here is the [jpackage documentation](https://docs.oracle.com/en/java/javase/14/docs/specs/man/jpackage.html)

```
jpackage --module-path %FXMODS%;bin\jetuml --add-modules jetuml --module jetuml/ca.mcgill.cs.jetuml.JetUML --app-version 3.0 --icon docs\JetUML.ico --win-shortcut --win-dir-chooser
```