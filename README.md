<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h2>What is osTicket?</h2>

osTicket is an open-source help desk and ticketing system that lets organizations manage customer support requests by converting emails, phone calls, and web form submissions into organized, trackable tickets 

<h2>osTicket - Prerequisites and Installation</h2>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (26H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Phase 1: Prepare the Azure Infrastructure
  - Create the osTicket Virtual Machine
  - Connect to the Virtual Machine using Remote Desktop
- Phase 2: Install and Configure the Web Server
  - Install Internet Information Services (IIS)
  - Enable CGI within IIS
  - Install PHP Manager, URL Rewrite, and Visual C++ Redistributable
  - Install and configure MySQL
  - Create PHP folder, Extract files then configure PHP
  - Register PHP with IIS
- Phase 3: Deploy and Configure osTicket
  - Extract the osTicket installation files
  - Enable the required PHP extensions
  - Rename the osTicket configuration file
  - Configure permissions for the osTicket configuration file
- Phase 4: Configure the osTicket Database
  - Create the osTicket database
  - Install and configure HeidiSQL
- Phase 5: Complete osTicket Installation and Verify Functionality
  - Finish creating Help Desk and Administrator account
  - Verify administrator login access
  - Verify end-user access and ticket creation

<h2>Phase 1: Prepare the Azure Infrastructure</h2>

Step 1: Create the osTicket Virtual Machine

- Open Azure
- Go to “search” at the top and type “Virtual Machines”
- Select '+ Create' and select Virtual Machine
<br><br>
<img width="1360" height="897" alt="Screenshot 2026-12-07 141433" src="https://github.com/user-attachments/assets/41abc0f7-3dd7-4113-92a5-030991782bce" />
<br><br>

- Next to Resource Group* select 'Create new'
- Name*:  osTicket
<br><br>
<img width="1228" height="871" alt="Screenshot 2026-12-07 142611" src="https://github.com/user-attachments/assets/189e0c80-7d04-4c07-8429-9cb02734b3ff" />
<br><br>

- Virtual machine name*:  osTicket-VM
- Region*:  (US) East US (or whatever Region you prefer)
- Image*:  Windows 11 Pro (26H2) – x64 Gen2
<br><br>
<img width="1420" height="878" alt="Screenshot 2026-12-07 143230" src="https://github.com/user-attachments/assets/6ca0e95c-bcfa-4ac8-a44c-e464308bf570" />
<br><br>

- Size*. Click 'See all sizes'. Choose anything with 2 vcpus, 8 GiB memory
- Username:  labuser
- Password:  osTicketPassword1!
<br><br>
<img width="1422" height="850" alt="Screenshot 2026-12-07 162047" src="https://github.com/user-attachments/assets/9663c764-d31c-443b-975a-b960d15a32c4" />
<br><br>

- Select the check box at the bottom
- Select 'Review & Create', then 'Create'
<br><br>
<img width="1153" height="925" alt="Screenshot 2026-12-07 162316" src="https://github.com/user-attachments/assets/d6beecc8-73d3-4450-9173-6670dc157912" />
<br><br>

__!! NOTE: It is NOT good practice to put passwords like this in plain/readable text in any documentation, ever. Best practice is to use a password manager to store passwords, such as KeePass, LastPass, or NordPass. Passwords will continue to be listed in these documents for ease of use, but please just keep security and password managers in mind, especially when it comes to working in the real world.__
<br><br>
Step 2: Connect to the Virtual Machine using Remote Desktop

- Return to the search bar at the top of the screen and again type "Virtual Machine". You should see your VM you just created.
- Write down the public IP address
<br><br>
<img width="1836" height="802" alt="Screenshot 2026-12-07 163327" src="https://github.com/user-attachments/assets/874ef365-3bd1-431b-b808-13406e5ecb04" />
<br><br>

- Click the Start Menu. Type "Remote Desktop Connection". Select it.
<br><br>
<img width="1235" height="985" alt="Screenshot 2026-12-07 163759" src="https://github.com/user-attachments/assets/b95eba1e-157e-450f-b1fc-fa85babc63d0" />
<br><br>

Within Remote Desktop Connection, type in the osTicket VM public IP address you just copied. Hit 'Connect'
<br><br>
<img width="1020" height="610" alt="Screenshot 2026-12-07 164227" src="https://github.com/user-attachments/assets/b273d966-bb28-4872-ae61-3d08e216b53b" />
<br><br>

- Click 'More choices'
- Click 'Use a different account'
- Username: labuser
- Password: osTicketPassword1!
- Hit OK
<br><br>
<img width="1081" height="943" alt="Screenshot 2026-12-07 164752" src="https://github.com/user-attachments/assets/ad922eb7-1e6a-48b0-a680-ad5540ef5f42" />
<br><br>

<h2>Phase 2: Install and Configure the Web Server</h2>

Step 1: Install Internet Information Services (IIS)

- Download the [osTicket-Installation-Files.zip](https://github.com/Ttdixon0341/osticket-prereqs/releases/download/V1.0/osTicket-Installation-Files.zip) onto your computer.
  - You can also, while in the osTicket VM, go into Gibhub to this project and download it directly into the VM desktop.
- Go to your downloads folder. Right-click the file, click on 'cut'
<br><br>
<img width="1447" height="1017" alt="Screenshot 2026-12-07 174221" src="https://github.com/user-attachments/assets/56328f11-5c1c-4dd9-81ab-eef54f4cd585" />
<br><br>
 
- Go to your osTicket VM. On the Desktop, right-click the screen. Click 'paste'
<br><br>
<img width="1920" height="1080" alt="Screenshot 2026-12-07 144246" src="https://github.com/user-attachments/assets/e0d40331-fe2a-4c0f-9d57-18f00ffc6b41" />
<br><br>

- Right-click the zip file, click 'Extract All'
<br><br>
<img width="963" height="1035" alt="Screenshot 2026-12-07 145023" src="https://github.com/user-attachments/assets/05f82723-ebc1-415f-b549-279fbf7c8475" />
<br><br>

- Unselect "Show extracted files when complete". Click 'Extract'.
<br><br>
<img width="1235" height="1042" alt="Screenshot 2026-12-07 145630" src="https://github.com/user-attachments/assets/1370f678-3c5c-4ae6-a866-0b6b07a2e12b" />
<br><br>

Now we need to install a web server
- Within the osTicket VM, go to Start/Control Panel/Programs/Programs and Features
- On the left side, click on ‘Turn Windows features on or off’
- Select 'Internet Information Services'
<br><br>
<img width="1644" height="1068" alt="Screenshot 2026-12-07 150619" src="https://github.com/user-attachments/assets/48a0a77c-384e-41ea-8c2a-2e9b984160d8" />
<br><br>

Step 2: Enable CGI within IIS

- Click the + button to the left of 'Internet Information Services'
  - Go to Internet Information Services/World Wide Web Services/Application Development Services
  - Select 'CGI', hit OK
<br><br>
<img width="1433" height="767" alt="Screenshot 2026-12-07 151041" src="https://github.com/user-attachments/assets/b8c74f1a-0ac8-4c42-9d21-ce7be9dfe939" />
<br><br>

Step 3: Install PHP Manager, URL Rewrite, and Visual C++ Redistributable

Open the osTicket-installation-Files folder
- Double-click:  PHPManagerForIIS_V1.5.0 to install (say YES to everything during installation)
- Double-click:  rewrite_amd64_en-US.msi to install
- Double-click:  VC_redist.x86 to install
<br><br>
<img width="1467" height="787" alt="Screenshot 2026-12-09 103129" src="https://github.com/user-attachments/assets/d1cc76fb-5fc1-4b63-8670-a2a87e8d80b8" />
<br><br>

Step 4: Install and configure MySQL

- Double-click:  mysql-5.5.62-win32 to install
  - Choose Setup Type:  Typical
<br><br>
<img width="1538" height="861" alt="Screenshot 2026-12-09 102205" src="https://github.com/user-attachments/assets/0c2e9855-3428-4e6c-8a05-70f9517309be" />
<br><br>

- Select 'Launch the MySQL Instance Configuration Wizard, click 'Finish'
<br><br>
<img width="1455" height="776" alt="Screenshot 2026-12-09 103539" src="https://github.com/user-attachments/assets/ac0757e0-97b0-4989-9a83-ea1782bcfcdb" />
<br><br>

- Select 'Standard Configuration'
<br><br>
<img width="1462" height="787" alt="Screenshot 2026-12-09 102609" src="https://github.com/user-attachments/assets/6d4be178-50af-42a1-be89-976f8c3e3073" />
<br><br>

- Keep clicking 'Next'
- Password: root
- Keep clicking 'Next', then 'Execute'
<br><br>
<img width="1472" height="796" alt="Screenshot 2026-12-09 102849" src="https://github.com/user-attachments/assets/6928ec76-65f5-42c3-b523-22033734a368" />
<br><br>

Step 5: Create PHP folder, Extract files then configure PHP

Create the directory C: \PHP
- Within your osTicket VM, right-click Start, select 'File Explorer'
<br><br>
<img width="713" height="1074" alt="Screenshot 2026-12-10 064720" src="https://github.com/user-attachments/assets/0ffafe4d-d79a-49e9-a597-5cd2eee6dcca" />
<br><br>

- Double-click on 'OS (C:)' to open it
- Right-click anywhere on the screen, select 'New', then 'Folder'
<br><br>
<img width="1169" height="1068" alt="Screenshot 2026-12-10 064822" src="https://github.com/user-attachments/assets/eb91f6e8-ebeb-4bd0-b67b-ced9aa0fd06b" />
<br><br>

- Name the new folder “PHP”, hit Enter
<br><br>
<img width="1163" height="1074" alt="Screenshot 2026-12-10 064853" src="https://github.com/user-attachments/assets/b8ba57a4-c35f-423b-b6d3-9b160865e979" />
<br><br>

- Open the 'osTicket-Installation-Files folder'
- Right-click on 'php-7.3.8-nts-Win32-VC15-x86.zip'
- Select 'Extract All'
<br><br>
<img width="1192" height="1008" alt="Screenshot 2026-12-10 065625" src="https://github.com/user-attachments/assets/583ea4b0-6c58-461f-b3d8-2ce00e54b2cc" />
<br><br>

- Click on 'browse'
<br><br>
<img width="779" height="648" alt="Screenshot 2026-12-10 065650" src="https://github.com/user-attachments/assets/71ca853f-3cc0-4e22-91c3-39ba42583eed" />
<br><br>

- Double-click on 'OS (C:)'
- Left-click the 'PHP' folder, click on 'Select Folder', 'Extract' (this will have the unzipped data placed inside the PHP folder)
<br><br>
<img width="994" height="663" alt="Screenshot 2026-12-10 065724" src="https://github.com/user-attachments/assets/685aec5d-e592-468a-b6f6-c46eb0eddbcb" />
<br><br>

Step 6: Register PHP with IIS

- Left-click Start, type “IIS”, select 'Run as Administrator'
<br><br>
<img width="989" height="989" alt="Screenshot 2026-12-10 074043" src="https://github.com/user-attachments/assets/aca747b6-d65a-4133-8981-7b3ac0f6a286" />
<br><br>

-Double-click 'PHP Manager'
<br><br>
<img width="1463" height="765" alt="Screenshot 2026-12-10 074335" src="https://github.com/user-attachments/assets/c48cd663-8943-4bc2-81a1-d88e8b013262" />
<br><br>

- Click "Register a new PHP version"
- Type 'C:\PHP\php-cgi.exe', hit OK
<br><br>
<img width="1508" height="819" alt="Screenshot 2026-12-10 075401" src="https://github.com/user-attachments/assets/41d3a088-2a7b-42cc-b902-f494bef712fa" />
<br><br>

-Left-click 'osTicket-VM'. On the right side of the screen click 'restart'. (We are restarting the IIS so the changes take effect)
<br><br>
<img width="1439" height="751" alt="Screenshot 2026-12-10 080109" src="https://github.com/user-attachments/assets/2ba35068-c2bf-4240-b8d7-862bdb5a230c" />
<br><br>

<h2>Phase 3: Deploy and Configure osTicket</h2>

Step 1: Extract the osTicket installation files

Install osTicket-v1.15.8
- Go into the osTicket-Installation-Files
- Right-click 'osTicket-v1.15.8'. Select 'Extract All', hit 'Extract'.
<br><br>
<img width="1188" height="931" alt="Screenshot 2026-12-14 140811" src="https://github.com/user-attachments/assets/fbbe563a-ec89-464f-a289-0719ba6c4ab2" />
<br><br>

- Go into the unzipped version of osTicket-v1.15.0 folder. Right-click on 'upload', Click on 'Copy'
<br><br>
<img width="1169" height="928" alt="Screenshot 2026-12-14 142628" src="https://github.com/user-attachments/assets/72a2e2c0-c38e-4115-a904-31ae46c38eff" />
<br><br>

- Paste the file into c:\inetpub\wwwroot
<br><br>
<img width="1129" height="872" alt="Screenshot 2026-12-14 143200" src="https://github.com/user-attachments/assets/85e8ce80-f8c5-4c01-8f7f-eaea1a76eba2" />
<br><br>

- Once copied, rename the 'upload' folder to "osTicket"

Step 2: Enable the required PHP extensions

(Several extensions required for osTicket to function properly will now be enabled and loaded)

__What is an extension?__

An extension is an additional software component that adds specific functionality to an application. Think of it as an add-on that provides features or capabilities the application needs to operate correctly.

(In the case of osTicket, extensions provide additional functionality that allows the system to perform certain tasks, such as processing data, connecting to databases, and handling specific operations)

- Return to Internet Information Services (IIS) Manager, Run as Administrator. Once again click on 'restart' (like you did before)
- Within IIS, click the arrow to the left of 'Sites', than the arrow to the left of 'Default Web Site'. Double-click on 'osTicket'
- Click on PHP Manager
<br><br>
<img width="1500" height="793" alt="Screenshot 2026-12-14 144421" src="https://github.com/user-attachments/assets/3b0c18cf-5243-4f6a-a4c4-768b8a25a0da" />
<br><br>

- Click Enable or Disable an extension.
<br><br>
<img width="1508" height="812" alt="Screenshot 2026-12-14 144713" src="https://github.com/user-attachments/assets/3995e149-a7e3-4e82-8524-6d97909a5157" />
<br><br>

- Find 'php_imap.dll'. Left-click it. Click 'enable'
<br><br>
<img width="1499" height="811" alt="Screenshot 2026-12-14 144923" src="https://github.com/user-attachments/assets/e35235f9-834a-4b95-ba9b-191e886638a4" />
<br><br>

- Repeat the process with:
  - php_intl.dll
  - php_opcache.dll

Step 3: Rename the osTicket configuration file

- Go to C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php
- Rename 'ost-sampleconfig.php' to "ost-config.php"
<br><br>
<img width="1168" height="1014" alt="Screenshot 2026-12-14 150017" src="https://github.com/user-attachments/assets/cf47738e-a295-4b7e-9e9f-0ae03a38a64f" />
<br><br>

Step 4: Configure permissions for the osTicket configuration file

- Right-click 'ost-config.php', select 'Properties'
<br><br>
<img width="1020" height="976" alt="Screenshot 2026-12-19 063117" src="https://github.com/user-attachments/assets/36fc1bbe-c1c5-483d-a007-c68504596192" />
<br><br>

- Click on the Security tab, select Advanced
<br><br>
<img width="561" height="677" alt="Screenshot 2026-12-19 063516" src="https://github.com/user-attachments/assets/54b3fc67-d59c-4c12-b88e-beb99f29db95" />
<br><br>

- Click on Disable inheritance, Select 'Remove all inherited permissions from this object'
<br><br>
<img width="1046" height="663" alt="Screenshot 2026-12-19 063650" src="https://github.com/user-attachments/assets/c4275a9f-09b4-4109-92ec-be14871b51dc" />
<br><br>

- Click 'Add'
<br><br>
<img width="1061" height="674" alt="Screenshot 2026-12-19 063826" src="https://github.com/user-attachments/assets/e18c3bba-a84c-4f42-9f53-463091106b59" />
<br><br>

- Click on 'Select a principle'
<br><br>
<img width="1251" height="743" alt="Screenshot 2026-12-19 063840" src="https://github.com/user-attachments/assets/cbdc7767-b5d5-4be9-ae3d-5c1bb34c5609" />
<br><br>

- Type "everyone", click Check Names, click OK
<br><br>
<img width="678" height="382" alt="Screenshot 2026-12-19 064025" src="https://github.com/user-attachments/assets/d5da799e-1d5a-4166-811c-038d82de99ca" />
<br><br>

- Select 'Full Control', click 'OK', then 'Apply'
<br><br>
<img width="1243" height="748" alt="Screenshot 2026-12-19 064105" src="https://github.com/user-attachments/assets/1d67b0d2-dae6-4ef8-a409-b914ee5a4dcc" />
<br><br>

<h2>Phase 4: Configure the osTicket Database</h2>

Step 1: Create the osTicket database

- Return to Internet Information Services (IIS), Run as Administrator
- On the left side go to osTicket-VM/Sites/Default Web Site/osTicket
- On the right, click “Browse *:80”
<br><br>
<img width="1452" height="760" alt="Screenshot 2026-12-19 070018" src="https://github.com/user-attachments/assets/fee48982-db8c-4dbb-8901-c5f4d1e17b51" />
<br><br>

- At the bottom click 'Continue'
<br><br>
<img width="1501" height="1070" alt="Screenshot 2026-12-19 070320" src="https://github.com/user-attachments/assets/1a1e70cb-8d1a-48e3-b17a-785599180f7c" />
<br><br>

- Create a Help Desk name, and Default Email (this will receive emails from customers)
- Admin User
  - Email (must be different than Default Email)
  - Username:  adminuser
  - Password:  Password1
<br><br>
<img width="1045" height="917" alt="Screenshot 2026-12-19 071427" src="https://github.com/user-attachments/assets/e07932ef-4b47-462f-a96d-13814d23e4dd" />
<br><br>

(Keep this screen open for now)

Step 2: Install and configure HeidiSQL

- Open osTicket-installation-Files folder
- Click on 'HeidiSQL_12.3.0.6589_Setup' to install
<br><br>
<img width="1060" height="862" alt="Screenshot 2026-12-19 071852" src="https://github.com/user-attachments/assets/16e19b18-3d08-4373-afb4-593f64fd4258" />
<br><br>

- Follow the prompts, than 'Install'. Once the installation is complete select 'Skip'
<br><br>
<img width="500" height="582" alt="Screenshot 2026-12-19 072246" src="https://github.com/user-attachments/assets/3e2e0634-8a20-49b2-bdbb-cbe43a9f8fcf" />
<br><br>

- Select 'New'
- User: root
- Password: root
- Click 'Open'
<br><br>
<img width="887" height="628" alt="Screenshot 2026-12-19 072629" src="https://github.com/user-attachments/assets/409a77f5-abbe-4439-a101-3d62756c44f4" />
<br><br>

- Right-click Unnamed/create new/Database
<br><br>
<img width="1191" height="763" alt="Screenshot 2026-12-19 072915" src="https://github.com/user-attachments/assets/28499f2f-7e88-49be-92c3-eba2f403acb6" />
<br><br>

- Name: "osTicket", click OK
<br><br>
<img width="1187" height="762" alt="Screenshot 2026-12-19 073125" src="https://github.com/user-attachments/assets/5e9e49c5-40f5-47f0-8a75-3aa5130baf9e" />
<br><br>

<h2>Phase 5: Complete osTicket Installation and Verify Functionality</h2>

Step 1: Finish creating Help Desk and Administrator account

Return to the osTicket browser
- mySQLDatabase: osTicket
- mySQL Username: root
- mySQL Password: root
- Click 'Install Now'
<br><br>
<img width="1528" height="1007" alt="Screenshot 2026-12-19 073433" src="https://github.com/user-attachments/assets/c4e2f85a-f5d4-480d-b68d-a116f50b93c7" />
<br><br>

Step 2: Verify administrator login access

- To sign in as an admin user (must be in the VM) go to http://localhost/osTicket/scp/login.php
  - Username: adminuser
  - Password: Password1

Step 3: Verify end-user access and ticket creation

- To sign in as a normal employee (End User) to create a "ticket" (must be in the VM) go to http://localhost/osTicket/
