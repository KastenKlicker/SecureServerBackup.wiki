# Configuration

You will find the configuration file (config.yml) in the /plugins/SecureServerBackup/ directory.
You have to start the server once with the plugin installed to generate the default configuration file.

`backupFolder:` Where are the backups stored

`maxBackupFolderSize:` The maximum backup size in Gigabyte

`excludeFiles:` List of files which should be excluded 

`uploadProtocol:` Which protocol should be used for uploading. Possible values sftp and ftps. Default: No upload

`hostname:` Hostname or IP address of remote server

`port:` Port of remote server, 22 default for SFTP / 21 default for FTPS

`username:` Username of remote server user

`authentication:` Private RSA Key without password or just plain password for SFTP / password for FTPS

`knownHosts:` k

`DeleteZipOnFTPTransfer:` Set to true if the backup should be deleted if uploaded successfully

`DeleteZipIfFailed:` Set to true if the backup should be deleted even if the Upload failed

***
Delete the server.mv.db file in the plugins folder to reset password. All saved hosts will be deleted.