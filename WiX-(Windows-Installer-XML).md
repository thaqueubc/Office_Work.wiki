# Outline:
1. [ Create a Simple WiX installer ](#1)
2. [ Build a WiX installer ](#2)
3. [ File Type ](#3)
4. [ Add Global variables and Include files ](#4)
5. [ Add an UI/Screen ](#5)
6. [ To install a feature in a specific folder ](#6)
7. [ To add a textbox on UI ](#7)
8. [ Adding a Custom Action method ](#8)
9. [ Add Heat engine to harvest files ](#9)
10. [ Batch command to handle Errors ](#10)
11. [ Update an Installer ](#11)
12. [Run an installer ](#12)
<a name="1"></a>
## Create a Simple WiX installer:
   - Resource: https://wixtoolset.org/documentation/manual/v3/votive/authoring_first_votive_project.html
   - Tutorial with good Explanation: https://www.youtube.com/watch?v=XfwlWUJPmYU&ab_channel=svnug
   - Resource: https://skullbogger.wordpress.com/2015/10/12/my-first-project-in-wix/

<a name="2"></a>
## Build a WiX installer:
   - Right-click on project, then "build solution"
   - If the build is successful, the go to bin->debug. VS will create a .msi file to install the project.

### ePASS Report installer:
   - Every time we release a new version, we need to update the 'Prerelease' Branch. In VS release mood, we need to build and publish the project(ePassReporting or ePassWebAPI). This will publish the project for the updates.
   - To create an installer/.msi file, we need to build the WixCustomActions project first. Otherwise, WixSetup project will give an error.
   - Then we need to build the WixSetup project. If the build is successful, then we will get the path of the installer on the Output window.
     ![create installer for epass reports](https://github.com/thaqueubc/Office_Work/blob/main/images/msi.jpg)

   - Note From Joe: I make a folder called Manual and copy all the published files there. So there's a WebUI, WebAPI, and Service folder. I zip the whole thing up as the manual zip. I then do the WiX builds and zip those up separately
   - Note From Joe: [3:42 PM] Joe Tremblay
If you publish a debug version, WiX Heat won't find it. It will pick up an old version.  In the WiX .proj file the location it looks for the published files is very specific.  Anytime you have really weird results, check that location against where you're publishing to. To check, unload the project and go to the very bottom to find where Heat is looking.

<a name="3"></a>
## File Type:
   - Installer file : filename with **.wxs** extension
   - Include file : filename with **.wxi** extension
   - Localization file: filename with **.wxl** extension

<a name="4"></a>
## Add Global variables and Include files:
   -  Add an Include file(.wxi)
      ![global file](https://github.com/thaqueubc/Office_Work/blob/main/images/wix1.jpg)

<a name="5"></a>
## Add an installation UI/Screen:
   - Resource: https://wixtoolset.org//documentation/manual/v3/wixui/dialog_reference/wixui_featuretree.html
   - Source Code for Dialog Screen: https://github.com/wixtoolset/wix3/tree/develop/src/ext/UIExtension/wixlib
   - Inside of the project directory, add a folder called **UI** to contain all of the screens.
   - Include a Installer file(e.g. MainSetupUI.wxs)
   - Reference that file using UIRef 

     ![wxs file](https://github.com/thaqueubc/Office_Work/blob/main/images/wix2.jpg) 
   - Need to add a reference of **WixUIExtension**. (**important**, otherwise it will show an **unsolved reference** error)
     - To add a reference, Right-click on Reference and select "add reference"
     - Browse the directory : C:\Program Files (x86)\WiX Toolset v3.11\bin. All of the dll's are stored on Bin folder.
     - Add the Reference of WixUIExtension (or any other extension)
     - Reference: https://wixtoolset.org/documentation/manual/v3/howtos/general/extension_usage_introduction.html#:~:text=Right%2Dclick%20on%20the%20WiX,to%20the%20chosen%20extension%20DLL.
   - At this point, the installer will show all default installation Screen.
   - To add a Custom Screen,
      ![custom dialog screen](https://github.com/thaqueubc/Office_Work/blob/main/images/wix3.jpg)
   - Buttons are really important when we add a screen. We need to carefully define the **Back** and **next** button. Otherwise, it may create a loop of screens. 
      ![custom dialog screen](https://github.com/thaqueubc/Office_Work/blob/main/images/wix4.jpg)
    - In this case, the sequence of screens are, **1. WelcomeDlg -> 2. ePASSWelcomeDlg -> 3. LicenseAgreementDlg** 
    - Resource: http://www.peshkov.biz/2015/03/replacing-standard-welcomedlg-with.html

<a name="6"></a>
## To install a feature in a specific folder:
   - Install a feature inside of a folder.
     ![install a feature](https://github.com/thaqueubc/Office_Work/blob/main/images/wix6.jpg)

<a name="7"></a>
## To add a textbox on UI:
   - Add a control with **Type="Edit"**
     ![install a feature](https://github.com/thaqueubc/Office_Work/blob/main/images/wix7.jpg)
   - In this case, the sequence of screens are, **1. WelcomeDlg -> 2. ePASSWelcomeDlg -> 3. LogfileDlg -> 4. LicenseAgreementDlg**

<a name="8"></a>
## Adding a Custom Action method:
   - We can do it in two different approach.
     ### Approach-01: Using C# Custom Action Library
     - 1. Declare a control with an ID
           ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix8.jpg)
     - 2. In the Product.wxs file, declare the custom action component. (similar to method declaration)
           ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix9.jpg)
     - 3. In the C# Action Library, declare a method to execute the custom action
           ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix10.jpg)
     - 4. In the Product.wxs file, execute the custom action. **Install Execute Sequence is very important.**
            ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix22.jpg)

     ### Approach-02: Executing command using appcmd:
        - 1. Instead of using an action method, we can directly execute the custom action using appcmd. This is good for execution of single command.
        - 2. We can declare a Custom action with an ID which will hold a command
             ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix23.jpg)
        - 3. Using InstallExecuteSequence execute that command.
             ![browse](https://github.com/thaqueubc/Office_Work/blob/main/images/wix24.jpg)
<a name="9"></a>
## Add Heat engine to harvest files:
   - **Important:** Add a C# project which has publish option.
   - Inside of the Wix installer folder, Add a folder(any folder, in this case we have added 'Publish') to contain all the files that we want to publish.

      ![harvesting files](https://github.com/thaqueubc/Office_Work/blob/main/images/wix11.jpg)
   - Right-click on the C# project and select Publish. Then choose the folder Publish as a Target Location.
      ![harvesting files](https://github.com/thaqueubc/Office_Work/blob/main/images/wix12.jpg)
   - Right-click on **Wix Installer** project and click on unload. This will open up **.wixproj**. Add the following Target.
       ![harvesting files](https://github.com/thaqueubc/Office_Work/blob/main/images/wix13.jpg)
   - Reload the project and Right-click on Properties -> Build. then set the **SourceDir** to the folder that we want to publish
      ![harvesting files](https://github.com/thaqueubc/Office_Work/blob/main/images/wix14.jpg)
   - Add the ComponentGroupRef for the "HarvestedFilesComponents" on the Product.wxs
     ![harvesting files](https://github.com/thaqueubc/Office_Work/blob/main/images/wix15.jpg)
   - Build the installer. This will generate a new wxs file inside of the Component Folder containing all of the harvested files from the **Publish** folder.

<a name="10"></a>
## Batch command to handle Errors:
   - Installing a product (.msi file) using batch command is helpful to add custom error message to the Log file. This customize error message will provide more insight about the internal error. Otherwise, in most of the cases, System generated error messages are not detailed and not very helpful to troubleshoot.
       ![batch cmd](https://github.com/thaqueubc/Office_Work/blob/main/images/wix20.jpg)

<a name="11"></a>
## Update an Installer:
   - Replace the Product ID with another GUID.
   - Add MajorUpgrade Component
   - Change the version Number. **Never change the Upgrade Code. Upgrade code is unique for all versions.**
   - Clean and build the installer.
       ![update](https://github.com/thaqueubc/Office_Work/blob/main/images/wix21.jpg)

<a name="12"></a>
## Run an Installer:
   - Clean and Rebuild the project.
   - Go to: \bin\Debug\en-us\ folder and run the **.msi** file.
   - Or, run the batch(.bat) file on the wix project directory , e.g. run TestWithLog-debug.bat from install-yale-report-pack\ReportPack directory. Install using a batch file will give more info in the log file.