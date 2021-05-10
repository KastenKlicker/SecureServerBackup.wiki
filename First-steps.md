# First steps

What to do when the plugin is started the first time.

### 1. Enable SFTP or/and FTPS
> Go into the plugins folder<br>
> open the config.yml with your favourite Text Editor<br>
> Set SFTP or/and FTPS to true<br>
> Restart the server<br>

### 2. Set Login
> Set your login informations with `/ssb setLogin <user> <password1> <password2>`<br>
> Use two different password in your own interest!<br>
> After running the command successfully you will automatically logged in.<br>
> At the next server start run `/ssb login <user> <password1> <password2>` to log in.<br>

### 3. Add a server
> Use the `/ssb addServer` to add a server<br>
> More information at the [commands](https://github.com/KastenKlicker/SecureServerBackup/wiki/Commands) page <br>

### 4. Backup the server
> Run `/ssb save` to backup the server to your FTPS/SFTP server