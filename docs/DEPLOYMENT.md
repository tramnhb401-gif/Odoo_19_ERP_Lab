# Deployment Guide



## 1. Overview



Project: Odoo 19 ERP Docker Custom Module Lab



Application: Odoo 19.0



Database: PostgreSQL 15



Deployment method: Docker Compose



Operating environment: Windows with Docker Desktop and PowerShell.



## 2. Prerequisites



Install the following software before deployment:



\- Docker Desktop

\- Docker Compose (included with Docker Desktop)

\- Git



Verify Docker installation:



```powershell

docker --version

docker compose version

```



## 3. Project Structure



```text

Odoo_lab/

â”œâ”€â”€ addons/

â”‚   â”œâ”€â”€ lab_equipment/

â”‚   â””â”€â”€ lab_sale_extension/

â”œâ”€â”€ config/

â”‚   â””â”€â”€ odoo.conf.example

â”œâ”€â”€ data/

â”œâ”€â”€ docs/

â”œâ”€â”€ backups/

â”œâ”€â”€ .env.example

â”œâ”€â”€ .gitignore

â””â”€â”€ compose.yaml

```



The actual `config/odoo.conf` and `.env` files contain local configuration and must not be committed to Git.



## 4. Initial Setup



### 4.1 Clone the Repository



```powershell

git clone <repository-url>

cd Odoo_lab

```



### 4.2 Configure Environment Variables



Copy the example environment file:



```powershell

Copy-Item .env.example .env

```



Edit `.env` and configure a strong database password.



### 4.3 Configure Odoo



Copy the example configuration:



```powershell

Copy-Item .\\config\\odoo.conf.example .\\config\\odoo.conf

```



Edit `config/odoo.conf`.



Set a secure Odoo master password before running the application.



Do not commit the real configuration file.



## 5. Start the Application



Start the containers:



```powershell

docker compose up -d

```



Check container status:



```powershell

docker compose ps

```



View application logs:



```powershell

docker compose logs -f web

```



Open Odoo in a browser:



http://localhost:8069



## 6. Database Setup



Create or select the Odoo database through the Odoo Database Manager.



The main lab database is named:



`odoo_lab`



Configure the database administrator credentials when creating the database.



## 7. Custom Addon Installation



Ensure that the custom addons directory is mounted in the Odoo container.



In Odoo:



1\. Enable Developer Mode.

2\. Open Apps.

3\. Update the Apps List.

4\. Search for `Lab Equipment`.

5\. Install `Lab Equipment`.

6\. Search for `Lab Sales Extension`.

7\. Install `Lab Sales Extension`.



Verify that both modules are installed.



## 8. Stop and Restart



Stop containers without deleting persistent data:



```powershell

docker compose down

```



Start them again:



```powershell

docker compose up -d

```



Do not use `docker compose down -v` for normal shutdown because it removes named volumes.



## 9. Data Persistence



The project uses named Docker volumes:



\- `db_data`: PostgreSQL database files.

\- `odoo_data`: Odoo application data and filestore.



These volumes preserve data when containers are stopped and recreated without deleting the volumes.



## 10. Backup and Restore



Create a database backup through Odoo Database Manager.



Choose ZIP format to include the database dump and filestore.



To restore:



1\. Open Odoo Database Manager.

2\. Select Restore Database.

3\. Enter a new database name.

4\. Upload the backup ZIP.

5\. Complete the restore.

6\. Verify business records, attachments and custom modules.



The lab restore verification database is:



`odoo_restore_test`



The original database `odoo_lab` must remain unchanged.



## 11. Security Considerations



\- Never commit `.env`.

\- Never commit `config/odoo.conf`.

\- Never commit database backups or SQL dumps.

\- Use strong database and master passwords.

\- Keep production credentials outside the source repository.



## 12. Troubleshooting



### Odoo is not accessible



Check container status:



```powershell

docker compose ps

```



Check logs:



```powershell

docker compose logs --tail 100 web

```



### Database connection problems



Check the database container:



```powershell

docker compose logs --tail 100 db

```



### Custom modules are not visible



Verify the addon directory:



```powershell

Get-ChildItem .\\addons

```



Then update the Apps List in Odoo.



## 13. Deployment Completion Criteria



\- Docker services start successfully.

\- Odoo web interface is accessible.

\- PostgreSQL connection works.

\- Main database can be created or selected.

\- Both custom modules can be installed.

\- Standard ERP workflows operate correctly.

\- Database and filestore persistence are verified.

\- Backup and restore are verified.

\- Sensitive configuration files are excluded from Git.


