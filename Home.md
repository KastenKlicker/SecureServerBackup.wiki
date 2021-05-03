Welcome to the SecureServerBackup wiki!

SecureServerBackup is a more secure version of ZombieStriker's [ServerRestorer](https://github.com/ZombieStriker/ServerRestorer).
It's purpose is to upload your Minecraft server backups securely to remote SFTP or FTPS servers.

[Features of ServerRestorer](https://www.spigotmc.org/resources/serverrestorer.48853/) (list shortened):
* Backs-up the full server directory, including plugins, worlds, and config/property files.
* Compresses backups. Can reduces the files down to 1/4th the size.
* Includes automatic scheduled backups. Delay between backups is configurable.
* Anti-Lag: Your server will not freeze when backups occur.
* Fast backups: Saving servers can take less than a minute.
* Supports FTP: Upload your backups to your home computer
* Backup limits: If you're limited on space, you can configure limits to the amount of backups that are stored.

Additional Features of SecureServerBackup:
* Small size
* FTPS (and SFTP) works
* Upload backup to multiple servers at once
* Password protected AES-128bit encrypted H2 database.
* Easy handling

If you are not planning to upload your backups to a FTPS/SFTP server use [ServerRestorer](https://www.spigotmc.org/resources/serverrestorer.48853/).
Use my plugin if you are planning to upload your backups, because the connection information like username and password are encrypted instead of being written as blank text in the config file.

There is no warranty your connection informations are absolutly save!