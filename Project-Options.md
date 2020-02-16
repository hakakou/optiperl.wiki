**Project Tab**

_Transfer session_

Selected transfer session from the Remote transfer sessions setup window

_Local starting directory_

Root path of all files and subfolders of the project.

_Corresponds to directory on Remote Server_

Under what remote path should the project be published

_Files not in starting directory_

If you add files outside of the starting directory, whether to add them under the "non-published" node. This is purely cosmetic.

_Default layout_

Layout loaded when loading the project. Select "none" for no modification each time the project is opened.

**Settings Tab**

_Override "settings" and "server" tab options_

If selected, all options from the "settings" and "server" tabs will be enabled, and will override corresponding main options.

_Run with Server - Host URL_

Http address that will be called when the option "Run with Server" is set in the "Server" menu.

_Default directories_

When opening and saving files, the default folder of the dialog.

_@INC_

Search path for modules used by code explorer. Read more about how [[optiperl finds modules|How-OptiPerl-finds-modules]].

_Parse Lib from project files_

Parse all "use Lib (...)" from the project's files. Read more about how [[optiperl finds modules|How-OptiPerl-finds-modules]].

**Server Tab - Internal Serve**r

_Internal Server Root Path_

The root folder of the internal server. If enabled, the file being run must reside in this folder or a subfolder.

_Value for PERLDB_OPTS_

When the internal server is enabled, and you run a script while listening for a remote debugger, the internal server can run the script adding first in it's environment the setting needed to invoke the debugger. Change this only if you know what you are doing!

**Server Tab - External Server**

_Access - Error Log_

The access and Error log file of the external server.

_Document Root_

The document root path of the external server. This is usually the path that contains the html documents of the site, like htdocs or public_html

**Data Tab**

Data fields used for the %data0%..%data9% tags in user tools. Read more about [[user tools|About-user-tools]].

Read more about projects in "[[Working with projects|Working-with-projects]]".