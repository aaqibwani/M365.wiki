Download and run https://github.com/aaqibwani/M365/blob/main/SaveAsMsgV2.ps1

### Usage:

You can simply run the script without any parameters. It will prompt to select an Outlook folder and then it will ask for the output folder where you want to store the msg files. 

Note: All files in the selected Outlook folder will be saved in .msg format. If you want to save specific files, create a custom folder and move all emails to that custom folder. 

```
.\SaveAsMsgV2.ps1 
```


```
.\SaveAsMsgV2.ps1 -OutputFolderPath "C:\SavedEmails\MyProject
```
