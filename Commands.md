# Commands

The following commands are available:

SFTP and FTPS server are referred as server on this page.

`/ssb addServer <host> <port> <user> <password> <path> <sftp>`
1. <host> hostname or IP of your server
2. <port> port of your server, usually 22
3. <user> account's username you want to connect to
4. <password> account's password
5. <path> directory to save the backup on the server. End with / on Unix based systems and \ on Windows
6. <sftp> Write _sftp_ to enable sftp mode, leave blank to run in ftps mode


`/ssb enableAutoSaver <delay>`
1. <delay> Set the frequency of backups 1H, 0.5H, 3D, 7D


`/ssb login <user> <password1> <password2>`
1. <user> username of the database
2. <password1> first password of the database
3. <password2> second passoword of the database


`/ssb removeServer <host>`
1. <host> hostname of the server you want to remove


`/ssb `