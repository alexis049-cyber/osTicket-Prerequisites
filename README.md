<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />

You can find all the necessary installation files for this project below:  
[Download Files](https://drive.google.com/drive/u/1/folders/1APMfNyfNzcxZC6EzdaNfdZsUwxWYChf6)
<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- Azure subscription
- Azure Virtual Machine with the following configuration:
  - OS: Windows 10
  - vCPUs:4
  - Name: osticket-vm
  - Username:
  - Password:
- Remote Desktop Client

<h2>Installation Steps</h2>

### Step 1: Create and Configure the Azure Virtual Machine
  - Log in to the Azure portal and create a Virtual Machine with the specified configuration.
  - Connect to the VM using Remote Desktop with the provided credentials. 
<p>
<img width="2200" height="764" alt="image" src="https://github.com/user-attachments/assets/b0b5a587-67cf-436a-934f-5c21737c91a5" />
<img width="910" height="910" alt="image" src="https://github.com/user-attachments/assets/b8e67415-5882-4606-a08e-dedb5d441172" />

### Step 2: Prepare the Virtual Machine
  - Inside the VM, download [osTicket-Installation-Files.zip](https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD) to the desktop.
  - Extract the files into a folder named `osTicket-Installation-Files` on the desktop.
<img width="852" height="332" alt="image" src="https://github.com/user-attachments/assets/52feff5a-c1f1-460b-8239-61c4c6958ca4" />
<img width="878" height="636" alt="image" src="https://github.com/user-attachments/assets/63c26e26-aea5-437c-9554-8b02271d05fe" />

### 3. Install and Enable IIS with CGI
1. Open **Control Panel** -> **Programs** -> **Turn Windows features on or off**.
2. Enable the following:
   - **Internet Information Services (IIS)**
   - **World Wide Web Services** -> **Application Development Features** -> **[X] CGI**
<img width="588" height="558" alt="image" src="https://github.com/user-attachments/assets/fe75210d-d408-48ba-b456-8324a3fc6b4b" />
<img width="592" height="546" alt="image" src="https://github.com/user-attachments/assets/fbd3a0f1-1e22-443b-914f-c039da0b4d45" />

### 4. Install Required Components
From the `osTicket-Installation-Files` folder, perform the following installations:
1. Install **PHP Manager for IIS** (`PHPManagerForIIS_V1.5.0.msi`).
2. Install **Rewrite Module** (`rewrite_amd64_en-US.msi`).

<img width="760" height="422" alt="image" src="https://github.com/user-attachments/assets/ad59aa99-853a-4d95-b8b3-96701fabb8e8" />
<img width="694" height="574" alt="image" src="https://github.com/user-attachments/assets/b6cb6ecc-9cbb-4189-b474-74b11fa658f9" />
<img width="698" height="548" alt="image" src="https://github.com/user-attachments/assets/fe678d76-0e41-4df4-afe0-b36810d63ed2" />

### 5. Set Up PHP
1. Create the directory `C:\PHP`.
2. Extract `PHP 7.3.8` (`php-7.3.8-nts-Win32-VC15-x86.zip`) into the `C:\PHP` folder.
3. Install **VC_redist.x86.exe**.

<img width="934" height="522" alt="image" src="https://github.com/user-attachments/assets/fba50526-174b-49d6-bfc3-fd7385f3144e" />
<img width="874" height="636" alt="image" src="https://github.com/user-attachments/assets/59e4662c-2bad-48a5-a5f8-b340f7db8ad8" />
<img width="664" height="412" alt="image" src="https://github.com/user-attachments/assets/abe7e251-c523-4072-9a4b-20d2667266d9" />

### 6. Install MySQL
1. Install **MySQL 5.5.62** (`mysql-5.5.62-win32.msi`) with the following configuration:
   - Choose **Typical Setup**.
   - Launch the **Configuration Wizard** after installation.
   - Select **Standard Configuration**.
   - Set MySQL credentials:
     - Username: `root`
     - Password: `root`

<img width="664" height="412" alt="image" src="https://github.com/user-attachments/assets/63be3e88-3b19-4c3c-bfd7-1df7407db72a" />
<img width="700" height="534" alt="image" src="https://github.com/user-attachments/assets/21210941-fcb2-497b-bd60-1ba8ce60eb79" />
<img width="692" height="528" alt="image" src="https://github.com/user-attachments/assets/5022dbe1-f671-40a9-9bcd-41b39c528f8b" />
<img width="690" height="530" alt="image" src="https://github.com/user-attachments/assets/ee3bfa24-5803-4efc-ba61-87f0c432a134" />

### 7. Configure IIS
1. Open IIS as an Administrator.
2. Register PHP:
   - Open **PHP Manager** in IIS.
   - Register `C:\PHP\php-cgi.exe`.
3. Reload IIS:
   - Open IIS.
   - Stop and Start the server.

<img width="722" height="528" alt="image" src="https://github.com/user-attachments/assets/aec6420a-4c3b-4166-9349-0a935eec5ae8" />
<img width="1194" height="1010" alt="image" src="https://github.com/user-attachments/assets/fdb3fa23-8056-4341-83d3-96216e660603" />

### 8. Install osTicket
1. Extract `osTicket v1.15.8` (`osTicket-v1.15.8.zip`) from the `osTicket-Installation-Files` folder.
2. Copy the `upload` folder to `C:\inetpub\wwwroot`.
3. Rename the folder from `upload` to `osTicket`.
4. Reload IIS.
5. In IIS:
   - Navigate to **Sites** -> **Default** -> **osTicket**.
   - On the right-hand side, click **Browse *:80**.
6. Address missing extensions:
   - Navigate to **PHP Manager** in IIS.
   - Enable the following extensions:
     - `php_imap.dll`
     - `php_intl.dll`
     - `php_opcache.dll`
7. Refresh the osTicket site in your browser.

<img width="804" height="598" alt="image" src="https://github.com/user-attachments/assets/4cef3784-cde6-432a-b5c9-95eefed70878" />
<img width="1324" height="970" alt="image" src="https://github.com/user-attachments/assets/cf41560c-c0db-44a0-877e-33c83e80489a" />
<img width="838" height="800" alt="image" src="https://github.com/user-attachments/assets/58df8d91-cfef-4a1c-abc6-ee79563e7315" />
<img width="828" height="378" alt="image" src="https://github.com/user-attachments/assets/27ca1412-aa1a-42e0-a23b-da55350ae2e2" />
<img width="1262" height="460" alt="image" src="https://github.com/user-attachments/assets/9afe9502-92b4-4aee-b58a-c8810d90d014" />
<img width="1192" height="1202" alt="image" src="https://github.com/user-attachments/assets/ee83a3c3-7f7a-4155-ba10-4bc36ed9a298" />
<img width="1114" height="1170" alt="image" src="https://github.com/user-attachments/assets/4654c2c6-192b-47c4-a81d-f5f8316a31de" />
<img width="1212" height="1310" alt="image" src="https://github.com/user-attachments/assets/599d86d5-547d-4caa-96ce-b631168ab3a5" />


### 9. Configure osTicket
1. Rename `ost-config.php`:
   - From: `C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php`
   - To: `C:\inetpub\wwwroot\osTicket\include\ost-config.php`
2. Assign permissions to `ost-config.php`:
   - Disable inheritance -> Remove all permissions.
   - Add new permissions: `Everyone -> Full Control`.
3. Continue setup in the browser:
   - Name your help desk.
   - Set a default email for receiving customer emails.
  
<img width="988" height="844" alt="image" src="https://github.com/user-attachments/assets/fefd03f1-d7a6-4262-add8-f8102f09f994" />
<img width="692" height="278" alt="image" src="https://github.com/user-attachments/assets/8e209209-b5c4-4796-b779-78cf52b9851b" />
<img width="1154" height="802" alt="image" src="https://github.com/user-attachments/assets/1da7b8e6-72e3-4d2c-b623-c8a1949f2f64" />
<img width="830" height="520" alt="image" src="https://github.com/user-attachments/assets/bc691ad7-d775-4e35-8ea8-4a1939919060" />
<img width="830" height="1328" alt="image" src="https://github.com/user-attachments/assets/59d1b416-7c53-414f-aee2-993b53177f93" />


### 10. Set Up the Database
1. Install **HeidiSQL** from the `osTicket-Installation-Files` folder.
2. Open HeidiSQL and create a new session:
   - Username: `root`
   - Password: `root`
3. Create a database named `osTicket`.
4. Complete the setup in the browser:
   - MySQL Database: `osTicket`
   - MySQL Username: `root`
   - MySQL Password: `root`
   - Click **Install Now!**

<img width="826" height="644" alt="image" src="https://github.com/user-attachments/assets/801b3812-e14b-4a1e-b790-7727c1266d31" />
<img width="946" height="636" alt="image" src="https://github.com/user-attachments/assets/8d21b98e-d8ea-47f6-afb4-2c4cc1c759be" />
<img width="1250" height="788" alt="image" src="https://github.com/user-attachments/assets/5adb7a42-5166-4598-a583-52859c97d08d" />
<img width="1000" height="738" alt="image" src="https://github.com/user-attachments/assets/76843b33-acc0-4792-9a30-7f99f9e5fcae" />
<img width="1072" height="528" alt="image" src="https://github.com/user-attachments/assets/0752bbca-c5ff-431a-b49a-fcead7702783" />
<img width="1224" height="1088" alt="image" src="https://github.com/user-attachments/assets/a177c8bb-1dfe-40a6-bd2a-711b6067a93a" />


### 11. Post-Installation Cleanup
1. Delete the `C:\inetpub\wwwroot\osTicket\setup` folder.
2. Set `C:\inetpub\wwwroot\osTicket\include\ost-config.php` to **Read-only** permissions.

### 12. Access osTicket
- Admin Panel: [http://localhost/osTicket/scp/login.php](http://localhost/osTicket/scp/login.php)
- End-User Portal: [http://localhost/osTicket/](http://localhost/osTicket/)

## Conclusion
Following these steps, you should have a fully functional osTicket installation. Enjoy managing your help desk with osTicket!
