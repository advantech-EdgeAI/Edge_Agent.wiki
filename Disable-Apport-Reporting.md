Each time the Edge Agent crashes, a crash report is generated. These reports consume a significant amount of storage and can quickly fill up your system's hard drive. (Apport reports are stored in `/var/lib/apport/coredump`.) To prevent these reports from being generated, you can disable Apport by following these steps:

1. Open the Apport configuration file:

   ```sh
   sudo vim /etc/default/apport
   ```
   Set enabled to `0`.

2. Run the following command to stop the Apport service and prevent it from starting on boot:

   ```sh
   sudo systemctl stop apport && sudo systemctl disable apport
   ```

