**WeatherDataSyncHourly.sh User Documentation**

**Overview:**

The "WeatherDataSyncHourly.sh" script is designed to automate the hourly synchronization of weather data between two MySQL database servers. It performs incremental backups on a source server running MySQL 5.7 and restores the backups on a destination server running MySQL 8.0, ensuring both databases stay up-to-date.

**Usage:**

1. **Configuration File:**

   Before using the script, configure the `config.sh` file with the necessary database information, such as server IPs, MySQL usernames, passwords, and folder paths. Update the list of databases in the `databases` array if needed.

2. **Running the Script:**

   Execute the script by running:

   ```bash
   ./WeatherDataSyncHourly.sh
   ```

   The script will automatically perform the following actions:

   - Check the accessibility of the specified databases on both source and destination servers.
   - Perform incremental backups of the databases on the source server and store them in the specified backup folder.
   - Transfer the backup files from the source to the destination server using SCP (Secure Copy).
   - Restore the backups on the destination server, ensuring both databases are synchronized.

3. **Cron Job Scheduling:**

   For regular hourly synchronization, set up a cron job to run the script. You can use the following cron syntax:

   ```bash
   0 * * * * /bin/bash /path/to/WeatherDataSyncHourly.sh
   ```

   Adjust the path to the script file accordingly.

**Error Handling:**

- The script includes error handling and reports any issues that may arise during SSH, SCP, or MySQL commands, ensuring that you are notified of any problems that occur during the synchronization process.

**Note:**

- Make sure the script is executed with the appropriate permissions and user access to execute SSH, SCP, and MySQL commands.
- Always test the script in a non-production environment before deploying it in a production setting.

The `config.sh` file is crucial as it stores the configuration details and parameters required for the proper functioning of the `WeatherDataSyncHourly.sh` script. It contains the settings specific to the databases and server connections. Here's an explanation of the sections within the `config.sh` file:

```bash
#!/bin/bash

# Database configurations
source_server="192.168.17.10"       # IP address of the source server
source_mysql_user="source_username" # Username for the source MySQL server
source_mysql_password="source_password" # Password for the source MySQL server
dest_server="192.168.17.20"         # IP address of the destination server
dest_mysql_user="destination_username"  # Username for the destination MySQL server
dest_mysql_password="destination_password" # Password for the destination MySQL server

backup_source_path="/path/to/backup/source/folder"  # Path to store backups on the source server
backup_dest_path="/path/to/backup/destination/folder"  # Path to store backups on the destination server

databases=("VillebonWeatherReport" "BethuneWeatherReport")  # List of databases to be synchronized
```

**Explanation of Configuration Parameters:**

- **source_server:** The IP address or hostname of the server where the source MySQL 5.7 database resides.
- **source_mysql_user:** The username required to access the MySQL database on the source server.
- **source_mysql_password:** The password associated with the username for the source MySQL server.
- **dest_server:** The IP address or hostname of the server where the destination MySQL 8.0 database is located.
- **dest_mysql_user:** The username required to access the MySQL database on the destination server.
- **dest_mysql_password:** The password associated with the username for the destination MySQL server.
- **backup_source_path:** Path where the backups will be stored on the source server.
- **backup_dest_path:** Path where the backups will be stored on the destination server.
- **databases:** An array containing the names of the databases that need to be synchronized between the source and destination servers.

**Usage and Modification:**

- Before executing the `WeatherDataSyncHourly.sh` script, the `config.sh` file must be modified with the appropriate server IPs, MySQL usernames, passwords, and file paths.
- Ensure the `databases` array includes the names of the databases you intend to synchronize.

The `config.sh` file acts as a central location to update and manage key configuration details required for the successful execution of the synchronization script.
---

This user documentation provides an overview of how to configure, use, and schedule the "WeatherDataSyncHourly.sh" script for hourly weather data synchronization between two MySQL servers.