These installation instructions have been verified on the following Windows operating systems versions:

* Windows Server 2012
* Windows Server 2019


Please note that all these instructions require Administrator-level permissions.

These instructions are for installing versions 3.16 of OpenClinica. Screenshots shown in these instructions might look different than the screens on your system because your operating system might not be exactly the same. For the same reason, your screenshots might not correspond exactly with those in the written instructions. Where the screenshot differs from the written instruction, always follow the written instruction.

All characters in the installation commands are case sensitive. Also note that any additional white space between or after characters in commands could cause installation errors.

## Overview of Installation on Windows Systems
Use the following process to acquire, install, and configure OpenClinica and its software dependencies. In each step, click the link to view detailed instructions for that step:

**A.** [Software dependencies and operating system requirements](#A1).

**B.** [Install Java](#A2)

**C.** [Install PostgreSQL](#A3)

**D.** [Install Tomcat](#A4)

**E.** [Starting and Stopping Tomcat](#A5)

**F.** [Install OpenClinica Package](#A6)

**G.** [Set Up the PostgreSQL Database](#A7)

**H.** [Configure Tomcat to Work with OpenClinica and OpenClinica Web Services](#A8)

**I.** [Configure the OpenClinica Installation](#A9)

**J.** [Verify the Installation](#A10)

**K.** [Install OpenClinica Web Services Package](#A11)

**L.** [Configure OpenClinica Web Services](#A12)

**M.** [Verify the Installation of OpenClinica Web Services](#A13)

After completing the OpenClinica installation, see the Overview of OpenClinica for instructions to start using the application. A good first step is to define one or more users (especially a Study Director), and then build a Study.

## A. <a name="A1"></a>Software Dependencies and Operating System Requirements

##### Windows Configuration
Your Windows operating system must be configured to show file extensions by default. To configure this behavior:

1. Open a **Windows Explorer** window.

2. Select **Tools > Folder Options**.

3. Click the **View** tab.

4. In **Advanced** settings, clear the **Hide extensions for known file types** checkbox.

5. Click **Apply**.

##### Software Dependencies

New installations require the following software dependencies, all of which are open source. These installation instructions walk through the process of downloading, installing, and configuring them for use with OpenClinica.

- OpenJDK 8 (LTS)  (**Note:** Java frequently changes its naming conventions.)
- Tomcat 9
- PostgreSQL 11


## B. <a name="A2"></a>Install AdoptOpenJDK

The OpenClinica software is written in the Java programming language, so you must have Java installed on your system in order to run the OpenClinica application. Follow these instructions to install Java:

1. OpenClinica 3.16 is designed to run on a OpenJDK 8 (LTS) platform. To avoid conflicts with other versions of Java, clear out any other Java installations on the system. Select **Start > Control Panel > Add Remove Programs**, then remove any Java JREs and SDKs.

2. Download the AdobtOpenJDK 8 latest version
   
   [from here](https://adoptopenjdk.net/?variant=openjdk8&jvmVariant=hotspot)

3. From **downloads folder**  **Run** OpenJDK8U-jdk_x64_windows_hotspot_xxx.msi

4. The **Open File - Security Warning** message displays.

5. Click **Run**

6. The **Welcome to AdoptOpenJDK Setup Wizard** opens.

7. Click **Next**

   The **Custom Setup** screen displays.

8. Click **Set JAVA_HOME variables**
   
   **Select** Will be installed on local hard drive

   The **Custom Setup** screen should now look like this:
   
   <img width="502" alt="OpenJDK" src="https://user-images.githubusercontent.com/70550630/115750564-4be19a00-a366-11eb-8162-43f1564a7ff5.png">

9. Click **Next**

10. Click **Install**
    
    **User Account Control Security Message** Displays

11. Click **Yes**

12. Click **Finish**
   
    OpenJDK successfully installed on your system
   
## C. <a name="A3"></a>Install PostgreSQL Database

The OpenClinica software uses the PostgreSQL relational database management system.  Complete these instructions to install PostgreSQL.

1. Download the PostgresSQL 11 latest version
   
   [from here](https://www.enterprisedb.com/postgresql-tutorial-resources-training?cid=55)

2. From **downloads folder**  **Run** postgresql-11.xx-windows-x64.exe.

3. The **Open File Security Warning** message displays.
   
   Click **Yes**

4. Click **Next**.

5. The **Installation directory** screen displays.
   
   Click **Next**

6. Click **Next** to accept the default values on Select Components.
   
   The **Data directory** screen displays.

7. Click **Next** to accept the default values.

8. Enter a password for the Postgres superuser. Record the password for use later in the installation process. Re-enter the password, and click **Next**.
   
   The **Port** screen displays.

9. Click **Next** to accept the default value (5432).
   
   The **Advanced Options** screen displays.

   <img width="549" alt="PgAdmin" src="https://user-images.githubusercontent.com/70550630/115761851-cb746680-a370-11eb-9e9e-1f1b1f7174c0.png">

10. Click **Next** to accept the default values on Pre Installation Summary

11. Click **Next** to accept Ready to Install

12. Click **Finish**

12. Click **Cancel** from Stack Builder 4.2.1 display

## D. <a name="A4"></a>Install Tomcat

1. Download Tomcat 9 latest version
   
   [from here](https://tomcat.apache.org/download-90.cgi)

   **Note** Install 32-bit/64-bit Windows Service Installer from above link
   
2. From **downloads folder**  **Run** apache-tomcat-9.xx.exe.

3. When the **Open File - Security Warning message** displays, click **Yes**

4. On the **Welcome** screen of the Apache Tomcat Setup Installation Wizard, click **Next**.

   The **License Agreement** screen displays.

5. Click **I Agree** to accept the agreement.

   The **Choose Components** screen displays.

6. Click **Next** to accept the default values.

   The **Configuration** screen displays.

7. Click **Next** to accept the default values.

   The **Java Virtual Machine** screen displays.

8. Click ..., then select the path you installed the AdoptOpenJDK into:'C:\Program Files\AdoptOpenJDK\jdk-8.0.292.10-hotspot\'

   The screen now should look like this:

   <img width="498" alt="Tomcat" src="https://user-images.githubusercontent.com/70550630/115781303-35e4d100-a388-11eb-90dc-e334498a73f9.png">

9. Click **Next**.

   The **Choose Install Location** screen displays.

10. Edit the **Destination Folder** to be `C:\Program Files\Apache Software Foundation\Tomcat 9.0`
   
    The screen should look like this:

    <img width="498" alt="tomcat location" src="https://user-images.githubusercontent.com/70550630/115781782-dd620380-a388-11eb-9ba7-7ea5c23e04b1.png">

11. Click **Install** to start the installation.

   When the installation is finished, the **Completing the Apache Tomcat Setup Wizard** screen displays.

12. Complete the screen as follows:
  
  * Clear the **Run Apache Tomcat** checkbox.
  * Clear the **Show Readme** checkbox.

   The screen should now look like this:
   
   <img width="502" alt="Screen Shot 2021-04-22 at 10 47 05 AM" src="https://user-images.githubusercontent.com/70550630/115781931-0a161b00-a389-11eb-9bba-a62bce2274d0.png">


13. Click **Finish**.

## E. <a name="A5"></a>Starting and Stopping Tomcat

Start Tomcat using any one of these methods:

1. From the Apache Tomcat 9 **Properties** window:
  * Select **Start > Apache Tomcat 9.0 > Configure Tomcat** to open the window.
  * Click the **General** tab.
  * On the **General** page, click the **Start** button to start Tomcat.

2. Using the Windows run command:
  * Select **Start > Run**.
  * In the **Run** box, type `cmd`, then click **OK**.
  * At the new command prompt, start Tomcat by typing `net start tomcat9` then press **Enter**.

   When you need to stop Tomcat, type `net stop tomcat9`, then press **Enter**.


## F. <a name="A6"></a>Install OpenClinica Package

##### Download OpenClinica-3.16.zip file

From one of the following website, download the install.zip file for softwares and OpenClinica 3.16 zip files

[OC Dev website](https://dev.openclinica.com/oc/software/xxx/):

1. From downloads **extract** OpenClinica-3.16.zip file
   
   The **Extraction Wizard** opens.

2. Copy Tomcat 9.0 folder to 'C:\Program Files\Apache Software Foundation'
   
   Overwrite Tomcat 9.0 folder

3. There will be openclinica folders in new Tomcat 9.0 folder

4. Open this folder 'C:\Program Files\Apache Software Foundation\Tomcat 9.0\webapps\OpenClinica\WEB-INF\classes' 
   
   Open **datainfo.propreties** file
   
   Default configuration should like this 
   
   dbType=postgres
   dbUser=clinica
   dbPass=openclinica
   db=openclinica
   dbPort=5432
   dbHost=localhost


