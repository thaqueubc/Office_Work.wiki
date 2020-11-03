## Create a Simple WiX installer:
   - Resource : https://wixtoolset.org/documentation/manual/v3/votive/authoring_first_votive_project.html

## File Type:
   - Installer file : filename with **.wxs** extension
   - Include file : filename with **.wxi** extension
   - Localization file: filename with **.wxl** extension

## Add Global variables and Include files:
   -  Add an Include file(.wxi)
      ![global file](https://github.com/thaqueubc/Office_Work/blob/main/images/wix1.jpg)

## Add installation UI/Screen:
   - Resource: https://wixtoolset.org//documentation/manual/v3/wixui/dialog_reference/wixui_featuretree.html
   - Inside of the project directory, add a folder called **UI** to contain all of the screens.
   - Include a Installer file(e.g. MainSetupUI.wxs)
   - Reference that file using <UIRef />

     ![wxs file](https://github.com/thaqueubc/Office_Work/blob/main/images/wix2.jpg) 
   - Need to add a reference of **WixUIExtension**.
     - To add a reference, Right-click on Reference and select "add reference"
     - Browse the directory : C:\Program Files (x86)\WiX Toolset v3.11\bin. All of the dll's are stored on Bin folder.
     - Add the Reference of WixUIExtension
    