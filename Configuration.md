# Configuration

You will find the configuration file (config.yml) in the /plugins/SecureServerRestorer/ folder.

`getBackupFileDirectory:` Where are the backups stored

`saveServerJar:` Set to true if the server jar should be backuped

`savePluginJars:` Set to true if the plugin jars should be backuped

`AutosaveDelay:` Delay between backups, time format in days D and hours H (E.G. 0.5H, 6H, 1D, 7D...)

`enableautoSaving:` Should the server autosave

`EnableFTPS:` Set to true if backup should be saved to an FTPS server

`EnableSFTP:` Set to true if backup should be saved to SFTP server

`MaxSaveSize:` max size of backup folder, if limit reached the oldest file will be deleted

`MaxFileSaved:` max number of backups saved, if limit reached the oldest file will be deleted

`DeleteZipOnFTPTransfer:` Set to true if the backup should be deleted if uploaded successfully

`DeleteZipIfFailed:` Set to true if the backup should be deleted even if the Upload failed

***
Delete the server.mv.db file in the plugins folder to reset password. All saved hosts will be deleted.