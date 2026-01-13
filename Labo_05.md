# TP05: LibreNMS Infrastructure Installation and Diagnostic Report

This report documents the technical interventions performed on the monitoring server. While the system-level infrastructure has been upgraded and stabilized, the application remains non-functional at this stage.

---
## 0. Initial Environment Setup
The project started with the deployment of a dedicated virtualized environment to host the monitoring solution.
* **Platform:** Proxmox Virtual Environment.
* **Operating System:** Installation of a Linux distribution (Ubuntu Server).
* **Network Configuration:** Assignment of a static IP address (172.31.80.92) and SSH access configuration for remote management.
* **Initial Stack:** Deployment of the LAMP stack (Linux, Apache, MariaDB, PHP) as the foundation for LibreNMS.

## 1. Critical PHP Environment Upgrade
The project began with a major correction of the software stack, as the default versions were incompatible with LibreNMS requirements.
* **Migration:** Forced upgrade from PHP 8.1 to PHP 8.3.
* **Apache Configuration:** Activation of the mpm_prefork module and switching of PHP modules.
* **Result:** The PHP engine is now functional and correctly interpreted by the server, although the application still rejects requests.

## 2. Permission and Access Rights Troubleshooting
The server was persistently blocked by "Permission Denied" errors and the general "Whoops, something went wrong" error message.

### Actions performed:
* **Ownership Modification:** Multiple attempts to transfer ownership between the 'librenms' and 'www-data' users to satisfy web server requirements.
* **Permission Overrides:** Application of recursive rights (chmod 777) on vital directories: storage, logs, and bootstrap/cache.
* **Current Status:** Despite these actions, the "Whoops" lock persists at the application level, indicating a deep conflict between the framework configuration and the physical write permissions on the disk.

## 3. Application Framework Initialization (Artisan CLI)
The Artisan command-line interface was used to validate backend components despite the web interface failure:
* **APP_KEY:** The security key was successfully generated and saved into the .env file.
* **Maintenance Commands:** The config:clear and route:clear commands now execute without errors in the terminal.
* **Outcome:** While CLI operations are successful, they do not resolve the browser-side display, which remains stuck on 403 Forbidden or 404 Not Found errors.

## 4. Current Technical Blockage
As of the current state of the TP:
* **Infrastructure:** Apache, MariaDB, and PHP 8.3 are operational.
* **Application:** Display failure. The 403 Forbidden error persists.
* **Final Diagnostic:** The issue is localized within the /opt/librenms/html directory. The absence or corruption of the original index files, combined with an internal framework routing failure, prevents the installation wizard from launching.

---

## 5. Conclusion
The deployment is not finalized. The work performed stabilized the System layers (OS, PHP, Permissions), but the Application layer (LibreNMS) requires a complete re-installation of the source files in the /html directory to resolve the routing deadlock.
<img width="2557" height="897" alt="last" src="https://github.com/user-attachments/assets/85c93da1-5b28-4cf2-b714-f1c7026cc890" />
<img width="2560" height="475" alt="secondlast" src="https://github.com/user-attachments/assets/fb7701bd-df3e-4aab-91ff-36e2911fa3ef" />
