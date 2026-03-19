**Upgrading from a previous Pandora FMS OpenSource version**

We recommend upgrading to 777 first and then from there to Pandora OPEN 1.0. Databases can be upgraded using the automatic MR system present in 777 (which continues to work in Pandora OPEN 1.0), but this has not been explicitly tested.

**Upgrading from Pandora FMS 777**

WARNING: Perform a full backup of your current installation (database and disk) before continuing. If something fails, the system may end up in an inconsistent and non-operational state with no way back.

**Requirements**

- PHP 8.2.28 or higher.
- MySQL 8.0.41 or higher

NOTE: Review the requirements carefully; Pandora FMS 777 may have worked fine on this system, but Pandora OPEN has somewhat higher requirements in PHP version.

**Console**

Extract the contents of the Pandora OPEN tarball package into a safe temporary directory. We will copy the console content over the current console. This will preserve attachments, custom images (e.g.: logos, visual console icons, custom images for wizards or reports, etc.), as well as configuration files, etc.

```
cd /root
mkdir tmp
cd tmp
tar xvzf <pandoraopen_xxxx.tar.gz>
cd pandora_console
cp -Rf * /var/www/html/pandora_console
chown -R apache /var/www/html/pandora_console
```

NOTE: On **Ubuntu/Debian** systems the user is _www-data_ not _apache_

**Update the Database**

Updates versions and some additional data, cleaning up some values in the 777 database to match version 1.0 Open. Requires a valid include/config.php (the one from the 777 version currently running) and a working MySQL client.

`bash migrate_from_777.sh`

**Update browser styles and Javascript**

Open the browser and force a cache refresh (CTRL-ALT I, then right-click on the refresh button and select "Empty cache and hard reload")

**Server**

Stop the Pandora FMS v777 server

`service pandora_server stop`

Extract the contents of the Pandora OPEN tarball package (tar.gz) into a temporary directory:

```
cd /root
mkdir tmp
cd tmp
tar xvzf <pandoraopen_xxxx.tar.gz>
cd pandora_server
./pandora_server_upgrade --upgrade 
```

**Agents**

Agents are 100% compatible with those from version 777NG, so there is no need to upgrade them. You can install them on top of the existing ones, or install the new Pandora OPEN agent on new systems.

The OPEN version incorporates the ability to remotely edit agent configuration files; you just need to enable it on the agents by editing their configuration file (simply adding _remote_config 1_ and restarting the agent service).
