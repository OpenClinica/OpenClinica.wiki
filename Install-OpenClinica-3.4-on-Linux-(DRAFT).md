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
