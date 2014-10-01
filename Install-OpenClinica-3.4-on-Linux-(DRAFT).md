The recommended and tested platform is RHEL/CentOS 6.5

These instructions are for installing version 3.4 of OpenClinica, and also apply to installing the maintenance releases of 3.4 for example 3.4.1. When you see v.x or v.x.y in the instructions, use your version number, e.g. 3.4.1.

# Overview of Installation on Linux Systems

Use the following process to acquire, install, and configure OpenClinca and its software dependencies. In each step, click the link to view detailed instructions for that step:

1. Ensure your operating system meets the specified requirements
1. Download the installation files
1. Install Java
1. Install Tomcat
1. Install PostgreSQL database
1. Set up the PostgreSQL database
1. Deploy OpenClinica within Tomcat
1. Set Tomcat to start
1. Configure the OpenClinica application
1. Restart the system and verify access to OpenClinica
1. Configure Tomcat to use HTTPS
1. Verify the installation by ensuring you can log in to OpenClinica.

After completing the OpenClinica installation, see the Overview of OpenClinica for instructions to start using the application. A good first step is to define one or more users (especially a Study Director) and then build a Study.

# Operating System Requirements

The following packages should be installed for your Operating System:

* vim
* unzip
* tar
You require "root" user access. Run all commands in the installation instructions using root-level permission.


# Install Java

The OpenClinica software is written in the Java programming language, so you must have Java installed on your system in order to run the OpenClinica application.

```bash
#Create folder if it doesn't exist
mkdir -p /usr/local/oc/install

#Change to this folder:
cd /usr/local/oc/install

#Download jdk into the above folder
#find the 32-bit version here: https://openclinica.app.box.com/oc-downloads/1/2186650849
#find the 64-bit version here: https://openclinica.app.box.com/oc-downloads/1/2186651363

#Install Java by running:
tar -zxvf jdk-7*

#Install Java in the operating system by running:
mv jdk1* /usr/local/
ln -s /usr/local/jdk1* /usr/local/java
```

Java is now installed in the correct location.

# Install Tomcat

The OpenClinica software uses the Apache Tomcat Java application server.

```bash
#Create folder if it doesn't exist
mkdir -p /usr/local/oc/install

#Change to this folder:
cd /usr/local/oc/install

#Download tomcat into the above folder
#find the 32-bit/64-bit version here: https://openclinica.app.box.com/oc-downloads/1/2186656927

#Install Tomcat by running the following:
tar -zxvf apache-tomcat-*
mv apache-tomcat-* /usr/local/
ln -s /usr/local/apache-tomcat-7.0.52 /usr/local/tomcat
/usr/sbin/adduser tomcat

#Move the web apps provided with Tomcat that are not needed by OpenClinica to another location by running:
mkdir /usr/local/tomcat/oldwebapps
mv /usr/local/tomcat/webapps/* /usr/local/tomcat/oldwebapps
```
Tomcat is now installed.

# Install PostgreSQL Database

The OpenClinica software uses PostgreSQL as an underlying relational database management system. Complete these instructions to install the PostgreSQL database.

```bash
#Create folder if it doesn't exist
mkdir -p /usr/local/oc/install

#Change to this folder:
cd /usr/local/oc/install

#Download postgres into the above folder
#find the 32-bit version here: https://openclinica.app.box.com/oc-downloads/1/2186650849
#find the 64-bit version here: https://openclinica.app.box.com/oc-downloads/1/2186651363


#Start the PostgreSQL setup by running:
chmod a+x postgresql-8.4.*
./postgresql-8.4.* --mode text

#The PostgreSQL Setup Wizard starts.
```
| Prompt        | Action          |
| -------------      |:-------------:|
| Installation Directory [/opt/PostgreSQL/8.4]     |Press Enter to accept. |
| Data Directory [/opt/PostgreSQL/8.4/data]  |Press Enter to accept. |
| Password  | Enter a password for the PostgreSQL database superuser, then press Enter. Record the password because you will need it again in this installation.      |
| Retype Password  |Type the password again, then press Enter. |
| Port [5432]  |Press Enter to accept. |
| Please choose an option [1]  |Press Enter to accept. |
| Install pl/pgsql in template1 database? [Y/n]  |Type n, then press Enter. |
| Do you want to continue? [Y/n]  |Press Enter to accept.|
| Setup has finished installing PostgreSQL on your computer. Stack Builder will attempt to install additional tools [Y/n]  |Type n, then press Enter.|
PostgreSQL is now installed on your system and will start when you start up your system.

# Set Up the PostgreSQL Database

Complete these instructions to set up the PostgreSQL database. 
```bash
#Create the clinica role:
/opt/PostgreSQL/8.4/bin/psql -U postgres -c "CREATE ROLE clinica LOGIN ENCRYPTED PASSWORD 'clinica' SUPERUSER NOINHERIT NOCREATEDB NOCREATEROLE"
#Create the database:
/opt/PostgreSQL/8.4/bin/psql -U postgres -c "CREATE DATABASE openclinica WITH ENCODING='UTF8' OWNER=clinica"

#For added security change the role's password:
#Run the command below to enter the psql prompt:
/opt/PostgreSQL/8.4/bin/psql -U postgres

#At the psql prompt enter this command (Replace XXXX with a secure password):
ALTER USER clinica WITH PASSWORD 'XXXX';

#Exit the psql prompt by running:
\q
```
# Deploying OpenClinica within Tomcat

```bash
#Create folder if it doesn't exist
mkdir -p /usr/local/oc/install

#Change to this folder:
cd /usr/local/oc/install

#Download the OpenClinica software from the OpenClinica website: https://community.openclinica.com/project/openclinica. To download the software, you need an OpenClinica community user account, which is free to create; you will be required to log in to the account to download the OpenClinica software.

#Run the following commands. In the commands, v.x is your version of OpenClinica, e.g. 3.4:
unzip OpenClinica-v.x*
cd OpenClinica-v.x*/distribution
unzip OpenClinica.war -d OpenClinica
cp -rf OpenClinica* /usr/local/tomcat/webapps
```
OpenClinica is now deployed for use with the database.
# Deploying OpenClinica Web Services within Tomcat
```bash
#Create folder if it doesn't exist
mkdir -p /usr/local/oc/install

#Change to this folder:
cd /usr/local/oc/install

#Download the OpenClinica Web Services software from the OpenClinica website: https://community.openclinica.com/project/openclinica. To download the software, you need an OpenClinica community user account, which is free to create; you will be required to log in to the account to download the OpenClinica software.

#Run the following commands. In the commands, v.x is your version of OpenClinica, e.g. 3.4:
unzip OpenClinica-ws-v.x*
cd OpenClinica-ws-v.x*/distribution
unzip OpenClinica-ws.war -d OpenClinica-ws
cp -rf OpenClinica* /usr/local/tomcat/webapps
```
OpenClinica web services are now deployed for use with the database.

# Set Tomcat to Start


```bash
#To set Tomcat to start automatically on system startup, run the following:
cp /usr/local/oc/install/OpenClinica-v.x*/install-docs/linux/tomcat /etc/init.d/
cd /etc/init.d
chmod a+x /etc/init.d/tomcat
/sbin/chkconfig --add tomcat #(Note: This command is only for Red Hat Linux. For other operating systems, see the operating system instructions for adding an init script.)

#To stop and start Tomcat manually by issuing commands, run the following:
/usr/local/tomcat/bin/shutdown.sh (stops Tomcat)
/usr/local/tomcat/bin/startup.sh (starts Tomcat)
```
# Configure the OpenClinica Application

If you followed all the previous instructions exactly, there is only one property in the configuration file, datainfo.properties, that you may need to change in order for OpenClinica to start. There are other properties in the configuration file you will probably want to modify for your system.

* Open the configuration file: /usr/local/tomcat/webapps/OpenClinica/WEB-INF/classes/datainfo.properties
* Edit values for the properties in the datainfo.properties file. You must change the value for dbPass to the password you selected in Set Up the PostgreSQL Database. Change the values for any other properties, then save the file.
* Update the filePath parameter to the right value.
* Run the following commands:

```bash
chown -R tomcat /usr/local/tomcat/*
chown -R tomcat /usr/local/apache-*
```
* You may also need to configure OpenClinica for internationalization should you wish to utilize OpenClinica in different languages. Also, if you need to use some UTF-8 characters in your application, you may need to modify your default connecter configuration. For more information regarding configuring OpenClinica for internationalization and using UTF-8 characters, please refer to  https://docs.openclinica.com/3.1/technical-documents/openclinica-and-internationalization