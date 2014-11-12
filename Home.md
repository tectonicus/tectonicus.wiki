# How to build the Tectonicus project

Tectonicus is written in Java.  In order to build it you'll need the Java SE Development Kit(JDK) installed on your system, preferably version 1.7 or 1.8.

### Eclipse IDE
1. Open Eclipse and then switch to the Git perspective.
2. Click "Clone a Git repository".
3. Set the Repository URL to https://github.com/tectonicus/tectonicus.git (Leave the username and password blank.)
4. Click Next, Next, then set a destination directory and click Finish.
5. Switch back to the Java perspective and in the Package Explorer right-click TectonicusBuild.xml and select Run As -> Ant Build
6. If everything worked correctly, a new Tectonicus jar and zip file should have been created in the tectonicus\Dist\FactoryFloor directory.

### IntelliJ IDEA
1. Open IntelliJ and click "Check out from Version Control" -> Git on the Welcome screen or on the VCS menu.
2. Set the Repository URL to https://github.com/tectonicus/tectonicus.git and set a destination directory. Click Clone.
3. Wait for the repository to download and then answer Yes when it prompts you to open an IDEA project file.
4. Make sure a Project SDK is set in the Project Structure settings.
5. In the project view, right-click TectonicusBuild.xml and click "Add as Ant Build File".
6. A new pane should open on the right with a list of the build tasks.  Double-click BuildCopy.
7. If everything worked correctly, a new Tectonicus jar and zip file should have been created in the tectonicus\Dist\FactoryFloor directory.

### NetBeans IDE
1. Open NetBeans and then on the Team menu, point to Git then click Clone...
2. Set the Repository URL to https://github.com/tectonicus/tectonicus.git (Leave the username and password blank.) Set a destination folder for the repository.
3. Click Next, Next, then Finish and wait for the repository to download.
4. After the download finishes, click File -> Import Project -> Eclipse Project...
5. Select "Import Project ignoring Project Dependencies", then browse to the Tectonicus project folder for both import and destination folder paths. Click Finish.
6. Go to the Files view and click TectonicusBuild.xml, then in the lower Navigator pane right-click BuildCopy and select Run Target.
7. If everything worked correctly, a new Tectonicus jar and zip file should have been created in the tectonicus\Dist\FactoryFloor directory.


