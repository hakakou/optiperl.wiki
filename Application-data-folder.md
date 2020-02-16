OptiPerl uses a folder to store its settings and cached files. The application data folder has 3 sub-folders:

*   **Sessions**: Saves a cached copy of remote files. The files are saved in sub folders named after the session of the remote transfer.
*   **Debug**: Saves cached copies of scripts that are Remotely debugged. The scripts are saved in folders named after the IP of the remote machine, for example Remote\127.0.0.1\test.pl
*   **Settings**: Stores files with the settings of OptiPerl.

The application data folder is usually at:

Windows 98/Me: `C:\windows\All Users\Application Data\OptiPerl\`

Windows NT: `c:\WinNT\Profiles\{Active User}\Application Data\OptiPerl\`

Windows 2000/XP: `C:\Documents and Settings\{Active User}\Application Data\OptiPerl\`

For security reasons, we recommend setting the Encrypted properly of the folder in Windows 2000 and XP.

![icon_idea](icon_idea.gif) You can change this folder from Options / Environment II. If you access this folder a lot, you can move it to a simpler to access location, like in the root or in "My Documents".

![icon_idea](icon_idea.gif) In multi user versions of OptiPerl, each user of OptiPerl can have his own Application Data folder.