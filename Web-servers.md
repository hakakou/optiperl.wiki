**Internal Server Settings**

_Root folder_

The root folder of the internal server. If enabled, the file being run must reside in this folder or a subfolder.

_Associations_

Shows currently associated extensions.

_Aliases_

Aliases used for internal server, column separated. For example:

`/cgi-bin/=c:\webroot\cgi-bin;`

Read more about [[Aliases]].

_Port_

Port binded with internal server. Default is 80, however you should change this value if you are also testing with an external server like apache.

_When the internal server runs a script, add this value for PERLDB_OPTS_

When the internal server is enabled, and you run a script while listening for a remote debugger, the internal server can run the script adding first in it's environment the setting needed to invoke the debugger. Change this only if you know what you are doing!

**External Server Settings**

_Get from httpd.conf file_

Will import an apache style httpd.conf file.

_Port_

Port binded with external server. Default is 80.

_Document root_

The document root path of the external server. This is usually the path that contains the html documents of the site.

_Access Log File_

The access log file of the external server.

_Error Log File_

The error log file of the external server.

_Aliases_

Aliases used for external server, column separated. For example:

`/cgi-bin/=c:\webroot\cgi-bin;`

Read more about [[Aliases]].