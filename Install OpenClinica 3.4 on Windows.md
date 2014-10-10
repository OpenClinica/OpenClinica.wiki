These installation instructions have been verified on the following Windows operating systems versions:

* Windows Server 2003 Standard Edition SP2
* Windows Server 2003 Standard Edition SP1
Please note that all these instructions require Administrator-level permissions.

These instructions are for installing version 3.4 of OpenClinica. Screenshots shown in these instructions might look different than the screens on your system because your operating system might not be exactly the same. For the same reason, your screenshots might not correspond exactly with those in the written instructions. Where the screenshot differs from the written instruction, always follow the written instruction.

All characters in the installation commands are case sensitive. Also note that any additional white space between or after characters in commands could cause installation errors.

## Overview of Installation on Windows Systems
Use the following process to acquire, install, and configure OpenClinca and its software dependencies. In each step, click the link to view detailed instructions for that step:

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
OpenClinica runs on any Servlet/JSP container that implements the Servlet 2.4 and JavaServer Pages 2.0 specifications from the Java Community Process. OpenClinica was developed to run on and has been tested with Apache Tomcat 7.0.52.

OpenClinica runs on the PostgreSQL relational database. Using a
JDBC (Java Database Connectivity) driver, the database connects to the OpenClinica web application and provides the data to the user.

New installations require the following software dependencies, all of which are open source. These installation instructions walk through the process of downloading, installing, and configuring them for use with OpenClinica.

- Java 7 Standard Edition Development Kit 7.0 update 52 (**Note:** Java frequently changes its naming conventions.)
- Tomcat 7.0.52
- PostgreSQL 8.4.7.2

##### Other Versions of Dependent Software
The software dependencies OpenClinica uses are frequently updated with minor versions and revisions. Sometimes only a matter of weeks separates the release of two adjacent versions. In some cases, the particular revision number used may no longer be available. In general, you should be able to use more recent minor versions and revisions of the software dependencies. For example, if the installation instructions refer to PostgreSQL 8.4.7.2, then PostgreSQL 8.4.8 should work successfully too (but not PostgreSQL 9).

Record the version or revision number of all the software you use. If you have concerns about a particular combination, post your question to the [OpenClinica Forums](https://www.openclinica.com/forums).

## B. <a name="A2"></a>Install Java

The OpenClinica software is written in the Java programming language, so you must have Java installed on your system in order to run the OpenClinica application. Follow these instructions to install Java:

1. OpenClinica 3.3 is designed to run on a Java 7 SDK platform. To avoid conflicts with other versions of Java, clear out any other Java installations on the system. Select **Start > Control Panel > Add Remove Programs**, then remove any Java JREs and SDKs.

2. Create the directory `c:\oc\install`

3. From one of the following websites, download the Java 7 SE Development Kit 7.0 update 52 (jdk-7u51-windows-i586.exe ) into `c:\oc\install`

   From the [Java website](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html):

4. **Run** `c:\oc\install\jdk-7u51-windows-i586.exe`

5. The **Open File - Security Warning** message displays.

6. Click **Run**

   The **Welcome to Java Installation Wizard** opens.

7. Click **Next**

   The **Custom Setup** screen displays.

8. Click **Change**

9. Change the path to `c:\oc\ jdk1.7.0_51\`, then click **OK**.

   The **Custom Setup** screen should now look like this:

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4581431/ef312324-4fdf-11e4-963a-d03192c9dc56.png)

10. Click **Next**

   The Setup Wizard installs the JDK. When setup completes, a screen to install JRE7 displays.

11. Click **Cancel**, and in the confirmation dialog box click **Yes**.

   The **Install Success** screen displays.

12. Click **Close**

13. A web browser window opens, presenting you with the option to register the JDK. Register, or close the window.

## C. <a name="A3"></a>Install PostgreSQL Database

The OpenClinica software uses the PostgreSQL relational database management system.  Complete these instructions to install PostgreSQL.

1. From [this location](http://www.enterprisedb.com/postgresql-8421-installers-win32?ls=Crossover&type=Crossover), download the executable to `c:\oc\install`.

2. Run the executable

   The **Open File Security Warning** message displays

3. Click **Run**.

   The **PostgreSQL Installation Wizard** opens.

4. Click **Next**.

   The **Installation directory** screen displays.

5. Click **Next** to accept the default values.

   The **Data directory** screen displays.

6. Click **Next** to accept the default values.

   The **Password** screen displays.

7. Enter a password for the Postgres superuser. Record the password for use later in the installation process. Re-enter the password, and click **Next**.

   The **Port** screen displays.

8. Click **Next** to accept the default value (5432).

   The **Advanced Options** screen displays.

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4594642/51e8aca6-5091-11e4-80d8-01f351b99694.gif)

9. Complete the screen as follows:
  * For Locale, select **Default** locale.
  * Clear the **Install pl/pgsql in template1** database? checkbox.
  * Click **Next**.

   The **Ready to install** screen displays.

10. Click **Next** to start the installation.

   When the installation finishes, the **Completing the PostgreSQL Setup Wizard** screen displays.

11. Clear the **Launch Stackbuilder at exit** checkbox, then click **Finish**.

## D. <a name="A4"></a>Install Tomcat

1. From either of the following websites, download the Windows Service Installer Version, apache-tomcat-7.0.52.exe, and save it to `c:\oc\install:`

   [Apache website](http://tomcat.apache.org/download-70.cgi)

2. Run `c:\oc\install\ apache-tomcat-7.0.52.exe`
   
   The **Apache Tomcat Setup Installation Wizard** opens.

3. When the **Open File - Security Warning message** displays, click **Run**.

4. On the **Welcome** screen of the Apache Tomcat Setup Installation Wizard, click **Next**.

   The **License Agreement** screen displays.

5. Click **I Agree** to accept the agreement.

   The **Choose Components** screen displays.

6. Click **Next** to accept the default values.

   The **Configuration** screen displays.

7. Click **Next** to accept the default values.

   The **Java Virtual Machine** screen displays.

8. Click ..., then select the path you installed the JDK into:`c:\oc\ jdk1.7.0_51\`

   The screen now should look like this:

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4594863/7ec64e2a-5093-11e4-89b7-c2a1b12907a5.png)

9. Click **Next**.

   The **Choose Install Location** screen displays.

10. Edit the **Destination Folder** to be `c:\oc\tomcat.` The screen should look like this:

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4594924/fa27169e-5093-11e4-90f7-22503392cc50.png)

11. Click **Install** to start the installation.

   When the installation is finished, the **Completing the Apache Tomcat Setup Wizard** screen displays.

12. Complete the screen as follows:
  * Clear the **Run Apache Tomcat** checkbox.
  * Clear the **Show Readme** checkbox.

   The screen should now look like this:

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4594979/8beb2386-5094-11e4-9442-0f42c5a8df2d.png)

13. Click **Finish**.

   Create the directory `c:\oc\tomcat\oldwebapps`.

14. Move the web apps provided with Tomcat that OpenClinica does not need by moving the contents of `c:\oc\tomcat\webapps` to `c:\oc\tomcat\oldwebapps`.

## E. <a name="A5"></a>Starting and Stopping Tomcat

Start Tomcat using any one of these methods:

1. From the Apache Tomcat 7 **Properties** window:
  * Select **Start > Apache Tomcat 7.0 > Configure Tomcat** to open the window.
  * Click the **General** tab.
  * On the **General** page, click the **Start** button to start Tomcat.

2. Using the Windows run command:
  * Select **Start > Run**.
  * In the **Run** box, type `cmd`, then click **OK**.
  * At the new command prompt, start Tomcat by typing `net start tomcat7` then press **Enter**.

   When you need to stop Tomcat, type `net stop tomcat7`, then press **Enter**.

## F. <a name="A6"></a>Install OpenClinica Package

1. Download the OpenClinica software, OpenClinica-v.x.y.zip, from the [OpenClinica website] (https://community.openclinica.com/project/openclinica). To download the software, you need a community account, which is free to create. You will be required to log in to this account to download the OpenClinica software.

   After downloading the OpenClinica software, move it to the directory with the other software dependencies you downloaded: `c:\oc\install`.

2. Right-click OpenClinica-v.x.y.zip and select **Extract All**.

   The **Extraction Wizard** opens.

3. Click **Next**.

4. In the next screen, change the directory to `c:\oc\install`, and click **Next**.

5. In the next screen, clear the **Show Extracted Files** checkbox, and click **Finish**.

6. Copy `c:\oc\install\OpenClinica-v.x.y\distribution\OpenClinica.war` to `c:\oc\tomcat\webapps`.

## G. <a name="A7"></a>Set Up the PostgreSQL Database

Complete these instructions to setup PostgreSQL database.

1. Select **Start > Programs > PostgreSQL 8.4 > pgAdminIII**.

2. The **pgAdminIII** window opens. Right-click the PostgreSQL 8.4 (localhost:5432) icon, and select **Connect**, as shown here:

   ![alt text](https://cloud.githubusercontent.com/assets/8493408/4597636/2158bda0-50b0-11e4-893d-ec219f5f5ce5.gif)

3. Log in to the database server using the password you set up during the PostgreSQL installation.

4. Create the database openclinica and the database user clinica, which OpenClinica uses to connect to the database:
  1. Expand the databases, and select **postgreSQL**.
  
  2. Select **Tools > Query** tool.
   
    The **Query** window opens.

  3. In the **SQL Editor** box, delete all the text.

  4. In the **SQL Editor** box, type the following:

    `CREATE ROLE clinica LOGIN ENCRYPTED PASSWORD 'clinica' SUPERUSER NOINHERIT NOCREATEDB NOCREATEROLE;`

  4. Select **Query > Execute**, which runs the SQL query.

    When the query completes, a message displays in the History window.

  5. In the **SQL Editor** box, delete all the text.

  6. In the **SQL Editor** box, type the following:

    `CREATE DATABASE openclinica WITH ENCODING='UTF8' OWNER=clinica;`

  7. Select **Query > Execute**.

    When the query completes, a message displays in the **History** window.

  8. Close the **Query** window, and click **No** when prompted to save changes.

5. The database password is set to ***clinica*** by default, which is not a secure password. Change the password as follows:

  a. In the **pgAdminIII** window, expand and select **Login Roles**.

  b. Select **View > Refresh**.

  c. The clinica database user is listed.

  d. Right-click the clinica user account and select **Properties**.

  e. In the **Login Role** for clinica box that displays, enter the new password and re-enter it, then click **OK**.
   
   Record the password for future use.

## H. <a name="A8"></a>Configure Tomcat to Work with OpenClinica and (if installed) OpenClinica Web Services

## I. <a name="A9"></a>Configure the OpenClinica Application

## J. <a name="A10"></a>Verify the Installation

## K. <a name="A11"></a>Install OpenClinica Web Services Package

## L. <a name="A12"></a>Configure OpenClinica Web Services

## M. <a name="A13"></a>Verify the Installation of OpenClinica Web Services