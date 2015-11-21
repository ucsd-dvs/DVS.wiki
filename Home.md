Welcome to the DVS wiki!

## IntelliJ

1. Install IntelliJ (If IntelliJ asks you for an SDK, point it to the folder JDK is installed in)

2. Open IntelliJ and do checkout from version control
![Import from github](http://i.imgur.com/uYCD1Gv.png)

3. Choose the repository you want to clone
![Choose repo](http://i.imgur.com/sNHWieG.png)

4. When it asks you if you want to open the IntelliJ project file build.gradle, click 'yes'

5. When you import from Gradle, choose to use the recommended wrapper
![Gradle import](http://i.imgur.com/vVCJnAm.png)

6. Go to File > Settings (or wherever the hell OSX puts it), then Plugins and then click Browse Repositories.

7. Search for Lombok Plugin and install it. Then restart IntelliJ.

8. Now go back to Settings and this time go to Build, Execution, Deployment > Compiler > Annotation Preprocessors. And enable Annotation Preprocessing. Click apply.
![Annotation Preprocessing](http://i.imgur.com/oZLMzhX.png)

9. Go to File > Project Structure > Modules > Sources and change Language Level from Project default to 8
![Language Level](http://i.imgur.com/gVtR6kC.png)

10. Now go to Run > Edit Configurations and click the plus icon > Application. Then enter the main class and press apply.
![Run config](http://i.imgur.com/FMALsMx.png)

11. Copy the libopencv_java<version>.dylib (for OSX) or libopencv_java<version>.dll (for windows) or libopencv_java<version>.so (for linux) into `src/main/resources/opencv` if its not already in there.

12. Lastly, do a gradle refresh, before running the project.
![Gradle refresh](http://i.imgur.com/PrP89gD.png)