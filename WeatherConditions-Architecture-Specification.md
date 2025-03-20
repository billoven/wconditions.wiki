
## **Overview**
The *WeatherConditions (wconditions)* project aims to deploy a private ecosystem for collecting, storing, and presenting weather data from personal weather stations compatible with WeatherUnderground.com. This system ensures data ownership and private access, running on a dedicated Linux server at home.

---

## **1. Weather Station Selection & Setup**
- **Choose a Weather Station:**
  - Prefer *Pro models* (e.g., Davis Vantage Pro2, Ambient Weather WS-2902) that support WeatherUnderground data transmission.
  - Verify the station supports API-based data retrieval.

- **Install and Configure the Weather Station:**
  - Mount in an open space following meteorological best practices (e.g., proper height, distance from obstacles).
  - Connect to the internet via Wi-Fi or Ethernet.
  - Configure update frequency (typically every 2 minutes or upon parameter change).

- **Create a [WeatherUnderground](https://www.wunderground.com/) Account:**
  - Register at [WeatherUnderground](https://www.wunderground.com/).
  - Add and validate your weather station.

- **Obtain an API Key from WeatherUnderground:**
  - Navigate to the WeatherUnderground API section.
  - Generate and store the API key securely for later use.

---

## **2. Server Deployment**
- **Hardware Requirements:**
  - A *Mini-PC* (e.g., Intel NUC) with at least:
    - Core i3 Processor (or higher)
    - 8GB RAM
    - 250GB SSD (expandable for backups)
  - Reliable internet (fiber preferred over ADSL).

- **Operating System Installation:**
  - Install *Ubuntu Server 24.04* (minimum supported: Ubuntu Server 18.04).
  - Enable SSH for remote administration.

- **Create Dedicated Linux Account:**
  - Create `wconditions` user to run all WeatherConditions software.

---

## **3. WeatherConditions Software Deployment**
- **Retrieve Source Code:**
  - Clone from GitHub:
    ```bash
    git clone --recursive https://github.com/billoven/wconditions.git
    ```

- **Database Setup:**
  - Install MySQL/MariaDB.
  - Create required databases and tables using a dedicated *WeatherConditions database initialization tool* (to be developed).
  - Ensure secure access policies (grant minimal required privileges to each user).

- **Configure Network & Security:**
  - Forward a secure HTTPS port for external access.
  - Use Let's Encrypt for SSL certificates.
  - Implement firewall rules (e.g., UFW) to restrict unnecessary access.

---

## **4. Data Flow & Processing**
### **4.1 Real-Time Weather Data Acquisition**
- Weather station sends data to WeatherUnderground.
- `MV_RealTimeUpdDB.py` (running every **2 minutes**, configurable) retrieves data via WU API.
- Data is stored in the `WeatherStationDB` MySQL database.

### **4.2 Daily Weather Aggregation**
- `MV_UpdateDailyStatDB.py` runs every **10 minutes**.
- Computes daily averages and updates the `DailyWeatherConditions` table.

### **4.3 Weather Alerts Monitoring**
- `weatherAlert.py` runs every **5 minutes**.
- Monitors predefined conditions and triggers alerts if thresholds are met.

### **4.4 Climate Normals Data Integration (Optional)**
- If local climate normals are available (e.g., Météo-France), a dedicated database is populated.
- WeatherConditions provides specialized tools to parse and import data (France-specific).

---

## **5. Web Application Deployment**
- **Install Required Software:**
  - Apache HTTP Server
  - PHP (for web application, e.g., phpMyAdmin for DB management)
  - MySQL/MariaDB (with appropriate access control policies)

- **Deploy Web Application:**
  - Place web application files in:
    ```bash
    /var/www/html/weathermetrics
    ```
  - Configure Apache VirtualHost for `weathermetrics`.
  - Ensure the web interface retrieves real-time and historical weather data from the database.

---

## **6. Backup & Maintenance**
- **Database Backups:**
  - Scheduled backups to an external USB disk or secondary backup server.
  - Example backup script:
    ```bash
    mysqldump -u root -p --all-databases > /mnt/backup/weather_backup.sql
    ```
- **Regular Software Updates:**
  - Keep WeatherConditions software and server packages updated.
- **System Monitoring:**
  - Use `cron` jobs and systemd timers to ensure scripts execute properly.

---

## **7. Security Considerations**
- **Access Control:**
  - Limit MySQL access to local network.
  - Restrict SSH access to authorized users.
- **Secure API Key Storage:**
  - Store WeatherUnderground API key in `/etc/wconditions/secrets.env` with strict permissions:
    ```bash
    chmod 600 /etc/wconditions/secrets.env
    ```
- **Regular Security Audits:**
  - Monitor logs (`/var/log/apache2/`, `/var/log/mysql/`).
  - Use Fail2Ban to prevent brute-force attacks.

---

## **Conclusion**
This architecture ensures a secure and efficient weather data management system, providing real-time updates, historical analytics, and alert monitoring within a private ecosystem. By leveraging open-source tools and a structured approach, *WeatherConditions* offers a self-hosted alternative to commercial weather platforms while maintaining full data ownership.
