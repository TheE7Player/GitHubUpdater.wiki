# C# Installation
This will covering the following IDE(s):

 - Visual Studio 2019

*If any other IDE are not mentioned, please inform me with images and instructions.*
*You can also do a google search...*

## Installing GitHubUpdater with Visual Studio 2019
### Step 1

Download the latest library from C#/GitHubUpdater.dll, and store it somewhere safe and accessible

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/C%23/setup/Visual%20Studio/2017%262019/1.png)

### Step 2

Open your project, right-click your project and navigate to: Add >> Reference

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/C%23/setup/Visual%20Studio/2017%262019/2.png)

### Step 3

Navigate to the "Browse" tab, click the "Browse" button and select the .dll.
After doing so, make sure the library has a tick and click "Apply"

![](https://raw.githubusercontent.com/TheE7Player/GitHubUpdater/master/wiki_ref/C%23/setup/Visual%20Studio/2017%262019/3.png)

You can now access the library by referencing it in your desired files:

```csharp
//Reference the library at top of the file
using TheE7Player;
```