# Developing a library with GitHubUpdater
So you want to create this library in a language that is not already supported? Neat!
Your library contribution should following the guidelines:

> Current DL-GHU v1 Standard, Guidelines and Structure may change over versions

 - Must contain valid documentation in form of comments of any url's used
 - Comments must only be written in English
 - Cannot perform any other actions then stated
 - Cannot abuse the API (*GitHub API*) calls (Calling in quick sessions)
 - Cannot contain other libraries (Should be natively coded, no external dependencies)
 - Must comply with structure stated to be approved

## Guidelines In Depth
### Must contain valid documentation in form of comments of any url's used
If you used any resource to help with your code, you must state the url in a form of a comment.
### Comments must only be written in English
The library's source code should be written in English, this restricts the source for being confusing to other users. 
### Cannot perform any other actions then stated
The library's task is to search or grab information on repositories, any other actions like File handling, Opening external links or any other actions that doesn't resemble the library will be disqualified. 
### Cannot abuse the API (*GitHub API*) calls (Calling in quick sessions)
Performing url tasks in a quick manner is forbidden, API calls should be handled. No more than (at least) 2 API calls for a method inside the library
### Cannot contain other libraries (Should be natively coded, no external dependencies)
When writing the library, you are forbidden to use any form of external dependencies (Libraries or other peoples work). This library should work natively, the library will not depend on any dependencies to perform or parse a task. 
### Must comply with structure stated to be approved
Any failure of guidelines or unsatisfied coding methods within the library will result on being disqualified to be included in this project.

> It is better to look at the only included libraries (Java and C#) to build from if your still confused how it should be structured ....

# Library Structure
In order to be accepted to include/improve your work in the library of your choice, it must follow the structure:

## Classes (Criteria 1.0)
Your library may contain other classes for maintainability (Enum in separate class file etc) but will NEED to have:

 - **Updater class**
	 - This holds the internal logic of the library, **Hidden from user interaction**.
 - **Functions class**
	 - This class is the visible class that communicates with the **Updater class**.
	 - Class will give user to grab or fetch information
 - **ProductComparer**
	 - This class will compare latest version to client running version

> If the language doesn't support properties, please use Getters (Not setters, only internal setters)

## Updater Class (Criteria 1.1.0)
> Look at Criteria 2.0 for other classes reference in these classes

The class must do the following:
 - State the version (and language type) on class is instancised, should display only once during run-time
	 - Example: RUNNING GitHubUpdater (C#) version: 0.1, RUNNING GitHubUpdater (Python) version: 1.5

- Must have 2 Constructors
	- Constuctor 1 -> Param 1: Username, Param 2: LogTypeSettings
	- Constuctor 2 -> Param 1: DirectSearchText Param 2: LogToConsole, Param 3:  IsDirectURL
 
 - Must deal with "DirectSearch" option
	 - A boolean which prevents any method which searches into repositories, Direct Search is used if the user knows what repository to target (Direct URL link)
 
 - The following Enums:
	 - APIStatus
		 - Holds the API responce with **{ None, Working, Max_Fetch, Responce_Null, Match_Fail }**
	 
	 - LogTypeSettings
		 - Holds the behaviour of the internal logging with **{ LogAll, LogWithError, LogStatusOnly, LogErrorOnly, LogInformationOnly}**
	 
	 - LogType
		 - The type of log message, this goes along side **LogTypeSettings** with **{ Error, Status, Information }**
 
 - Must hold a variable of "LogTypeSettings" called "lastAPIStatus" which holds the latest/last APIStatus call
 
 - Logging method (Must include **LogType** parameter)
 
 - Must hold a variable which is string which holds the username of the repo that is targeted
 
 - Function which returns **String Array** called "**GetJsonURL**"
	 - This function will check if it can search first
	 - Uses functions ValidURL & GetJsonResponce
 
 - Function which returns URL Data Type called "**ValidURL**"
	 - This function will check if the URL is real
	 - It will attempt to connect to the URL and will respond back if it is active
 
 - Function which returns **String Array** called  "**GetJsonResponse**"
	 - This function will connect to the GitHub API and return back an Array of String
	 - This will be the response from the URL for parse through

 - Function which returns **List of Repo** called "**SubSectionJson**"
	 - This function takes the array returned from "GetJsonURL" and cycle through the whole array and targets specific points of information needed (The name, the date, the releases etc)
 
- Function which returns **Boolean** called "**IsConnected**"
	- This function will check if the device is connected to the internet
> You could either check a URL site (Google, Yahoo) or target the devices API library (If supported)
	
- Function which returns **Boolean** called "**IsSafeToSearch**"
	- This function returns variable from Updater class (lastAPIStatus) 

 - Function which returns **Boolean**  which does: (*Choose a valid name for this function*)
	 - Looks at the arrays max size and determines if adding 1 is over the arrays max size
 
 - Function which returns **Boolean** called "**GetValue**"
	 - Uses Regex to locate the value from the line given by the parameter
 
```
Regex used for GetValue: \"\w+\":(\"?.+\"?)
```

 - Function which returns **Boolean** called "**GetKey**"
	 - Returns back the name in Json form
		 - input "name" will return back "\\"name\\"
 
 - Method(s) called "**Init**" & "**Direct_Init**"
	 - This method looks to see if the username exists in GitHub (2 API hits)
	 - Direct_Init skips this search as we know the user may exist (1 API hit)

## Functions Class (Criteria 1.1.1)
> This class extends/inheriates Updater class, gives user functions to use...

The class must do the following:
 - Hold a variable storing the username
 
- Must have 2 Constructors
	- Constuctor 1 -> Param 1: Username, Param 2: LogTypeSettings
	- Constuctor 2 -> Param 1: DirectSearchText Param 2: LogToConsole, Param 3:  IsDirectURL

- Function which returns **Repo** called "**GetRepository**" with Parameter ( String: name )
	- > This function expands onto GitHubUpdater
	- This function takes in a string where the user might want to search for a specific repository 

- Function which returns **Repo** called "**GetRepository**" with Parameter ( Int: index )
    - > This function expands onto GitHubUpdater
	- This function takes in integer, this method might not be used often by the user. It is used for DirectSearch (As it only returns one result)

- Function which returns **String Array** called "**GetRepos()**"
    - > This function expands onto GitHubUpdater
    - This functions returns back the names of the repos (that are public) of a specific user

- Function/Property which returns **String** called "**GetResetLimitDate**"
	- > This function is derived from GitHubUpdater
	- This Getter method returns back how many (API) calls left until it hits 0

## ProductComparer Class (Criteria 1.1.2)
> This class does not need to be initialised to be accessed, should be usable Globally (static)

The class must do the following:

 - Hold a static string variable which holds the current online release version
	 - Include a Getter if the language doesn't support Properties

 - Function which returns **boolean** called "**CompareVersionEqual**"
 - > Contains 3 Parameters: Username (String), currentVersion (String) and Repository (Repo)
	 - This function compares if the current and the latest version are equal each other
	 - It will return **true** ONLY if the current version is equal to the latest version available
	 - It will return false ONLY if the current version isn't equal

- Function which returns ** boolean** called "**CompareVersionLess**"
 - > Contains 3 Parameters: Username (String), currentVersion (String) and Repository (Repo)
	 - Acts the same as CompareVersionEqual but:
		 - If current version is less than latest version, returns **FALSE**
		 - If current version is equal and not less than latest version, returns **TRUE**

- Function which returns **String** called "**FixVersion**" with 1 String param
	- > As of DL-GHU v1, This method doesn't valid text characters - you may implement this check.... 
	- > This function fixes the version to a valid format (d.dd)
		- This internal/private function changes the version into a valid compare format
		- Example: 1.4.5 -> 1.45,  0.4.5.1 -> 0.451
		- > Program may crash if no dot in the string, please valid this into the library
	- > Must include regex replace pattern: "[^\\\d.]" to remove any letter

- Functions which returns **Array of Repo** called "**GetUpdates**"
- > Contains 3 Parameters: Repository (Repo) ,  FindReleaseFiles (Boolean) , MaxReleaseSearch (Int)
	- This big function holds an Array of Repo, of each release in the given repository
		- FindReleaseFiles
			- This parameter lets the function know if it should fetch the files in each release, if true, it will populate each release with the available files (which also includes the direct download link!)
		- MaxReleaseSearch
			- This parameter has to be set to 1 or more to function, this prevents the function taking ages if the repositories has a lot of releases available

- Function which returns **Boolean** called **ArrayFull**
-  >This function is optional, depending if the language has a method available...
	- This function will test if an certain array is full (Helps the GetUpdates function!)
	- Returns **false** if any of the indexes are unassigned, **true** if each index has been assigned

## Classes (Criteria 2.0)
With the classes from Criteria 1, you'll also need the following:

 - **Release class**
	 - This class holds the release information, can hold an Assets array if set to true when fetching the releases
 - **Repo class**
	 - This class holds the users current public repositories
	 - > GitHub API doesn't pick up any private repositories.
 - **Assets Class**
	 - This class goes along side **Release class**, it will hold each downloadable file for each release.
	 - It also holds it downloadable URL link, allowing the user to download the file directly
	 - > Source files are ignored from the GitHub API

## Release Class (Criteria 2.1.0)
|Name|Type|Purpose|
|--|--|--|
|ParsedCorrectly|Boolean|Holds state if it was parsed without failure|
|Name|String|Holds releases title|
|Tag|String|Holds version|
|URL|String|Holds URL link|
|Info|String|Holds release body content|
|Created|Date|Holds releases first creation date|
|Published|Date|Holds release first date being public|
|IsPreRelease|Boolean|Holds if release is Pre-Release|
|Files|List of Assets|List of files from the release|

> [NOTE]: GitHub API holds dates in UTC format, Unix time (Epoch time) 
>
> **YOU WILL NEED TO PARSE THIS INTO DATE FORMAT**
> 
>  YYYY-MM-DD**T**hh:mm:ss**Z**

> An constructor will initialize the variables from above, the user should only fetch the variables and not be able to assign them

- Method which is called "AddAsset"
- > Parameter: assets (Assets)
	- Will check if "Files" isn't null, creates it if so
	- Will check if "assets" is already in the list
		- If the param "assets" is already in list, ignore it and send a message to log
	- Add "assets" to the list if not already included

- Function which returns **List of Assets** called "**getAssets**"
	-	Returns the list of assets found from the releases back to the user

## Repo Class (Criteria 2.1.1)
|Name|Type|Purpose|
|--|--|--|
| Project_Name |String|Holds Repos name
| Project_Full_Name |String|Holds User and Repo name (TheE7Player/GitHubUpdater)
| Project_URL |String|Holds Repos URL
| Project_APIURL |String|Holds Repos API URL
| Project_Description |String|Holds Repos description
| Project_Language |String|Holds Repos languaged used for the project
| Projects_Creation_Date |Date|Holds Repos first date when repo was created
| Projects_Latest_Update_Date |Date|Holds last update to the project
| Projects_Latest_Push_Date |Date|Holds last "push" in the project (Not release!)

> *You may use a String instead of Date*

> [NOTE]: GitHub API holds dates in UTC format, Unix time (Epoch time) 
>
> **YOU WILL NEED TO PARSE THIS INTO DATE FORMAT**
> 
>  YYYY-MM-DD**T**hh:mm:ss**Z**

> An constructor will initialize the variables from above, the user should only fetch the variables and not be able to assign them

- Function which returns **Boolean** called "**SuccessfulFind**"
	- Function which returns **true** ONLY if all fields are not assigned null or empty

## Assets Class (Criteria 2.1.2)
|Name|Type|Purpose|
|--|--|--|
| itemName | String |Holds file name
| itemDownloadUrl | String |Holds file download link
| itemSize | Double |Holds file size

> An constructor will initialize the variables from above, the user should only fetch the variables and not be able to assign them

### Enum
Asset classes uses an enum which holds amount of times to divide by 1024
> GitHub API shows the file size in Bytes

Example is shown in Java (Short snippet)
```java
public enum DisplaySize
{
	Kilobytes(2),
	Megabytes(3),
	Gigabytes(4);
	...
}
```
### Function with Enum
This Enum is to go along side the function "**getItemSize**", the following steps are shown in pseudocode

*Not based on any pseudocode format/structure*
```
PARAM "SizeType" IS ENUM "DisplaySize"

START
	
	INT IterationAmount = SizeType.Value
	DOUBLE initialSize = THIS.itemSize

	INCREAMENT x = 1, WHILE (x < IterationAmount) DO:
		initialSize /= 1024

	STRING SizeExtension IS:
	SizeType = DisplaySize.Kilobytes |> "KB"
	SizeType = DisplaySize.Megabytes |> "MB"
	SizeType = DisplaySize.Gigabytes |> "GB"

	//Round down the file size to 1dp (Deciaml Place) 92.8253 -> 92.8
	//Example: 92.8MB, 1.3GB, 0.7KB
	RETURN STRING (TO 1 DECIMAL PLACE) |> JOIN (initialSize, SizeExtension)

END
```