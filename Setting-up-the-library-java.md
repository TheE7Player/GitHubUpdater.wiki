_These are based on IDE's I use, please look into how it works in your IDE if it's not stated above!_

_Also, please inform me the IDE that isn't included to help everyone!_
# Java Installation
This will covering the following IDE(s):

 - IntelliJ

*If any other IDE are not mentioned, please inform me with images and instructions.*
*You can also do a google search...*

## Installing GitHubUpdater with IntelliJ
### Step 1
Download the latest library from Java/GitHubUpdater.jar, and store it somewhere safe and accessible

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/1.png)

### Step 2
With your project open, access the Project Structure (Top right of the screen)

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/2.png)

### Step 3
After opening the Project Structure window, navigate to the sidebar and highlight "Libraries"

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/3.png)

After clicking the plus symbol, click "Java" and navigate to where you saved GitHubUpdater.jar

### Step 4
After comfirming the location, this window should pop up, check if its the correct library then proceed.

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/4.png)

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/5.png)

A chart-like symbol indicates that the library is now referenced, so now you can access the features!

### Step 5
Once your happy and ready to build/release your project, you have to let IntelliJ know to compile the library also!
*Not doing so will lead to exceptions which breaks the program completely!*

Navigate to the Artifacts tab, hit the plus symbol then:

 - Click/Hover JAR
 - Select "From modules with dependencies"

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/6.png)

Now, select your projects entry point - this is usually Main method, highlight the desired main method and continue

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/7.png)

After confirming the entrypoint and popup window, you'll see the library in the right hand side in a tab called "Available Elements". IntelliJ doesn't know what libraries you want to include!

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/8.png)

Right-click the desired library the project requires and select "Extract Into Output Root"

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/9.png)

This tells IntelliJ that you want that library to be compiled within your jar.

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/Java/setup/IntelliJ/10.png)

If you see an arrow with a folder icon, it means IntelliJ will decompile the library and includes it signatures into your project's jar file... Congrats! You've now referenced the library and can now distribute your hard working project!
