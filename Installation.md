
### Linux 

Git clone. 

Gradle run.

### Windows advice

The project should work on any OS that has a JVM SE installed, independently of Eclipse.
Check that :
* Eclipse is in the last version (mars)
* Gradle plugin is installed : https://marketplace.eclipse.org/content/gradle-integration-eclipse-0
* That there is a JDK (not just a JRE) in order to build with gradle : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
 

Then
* Import project from Git, « as general project »
* Right-click on project > configure > convert to gradle project
* Right-click on project > run as > Gradle build …, then, in the window : eclipse run