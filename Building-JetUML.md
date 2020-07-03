## Building the application in Eclipse

* To build JetUML in Eclipse, it is necessary to [define a user library for JavaFX](https://openjfx.io/openjfx-docs/#IDE-Eclipse).

* The application should then run in Eclipse as a normal Run configuration.

* To run the thin jar from the command line, use `java --module-path "%PATH_TO_FX%" --add-modules=javafx.controls,javafx.swing,java.desktop,java.prefs -jar JetUML-3.0.jar`

# jpackage command

On Windows run this from the git repo root (where `FXMODS` points to the JavaFX mods directory

Here is the [jpackage documentation](https://docs.oracle.com/en/java/javase/14/docs/specs/man/jpackage.html)

```
jpackage --module-path %FXMODS%;bin\jetuml --add-modules jetuml --module jetuml/ca.mcgill.cs.jetuml.JetUML --app-version 3.0 --icon docs\JetUML.ico --win-shortcut --win-dir-chooser
```
## Runtime image

Normally it is not necessary to create a run-time image separately from the one created through the jpackage tool. However, if for any reason one is needed, here is how to create it:

* To [build a run-time image](https://openjfx.io/openjfx-docs/#IDE-Eclipse), use the command `jlink --module-path %FXMODS%;bin\jetuml --add-modules=jetuml --output image` from the root of the git repo.

* To run the image, do `image\bin\java -m jetuml/ca.mcgill.cs.jetuml.UMLEditor`. 

* Don't forget to move or delete the runtime image from the git repo.
