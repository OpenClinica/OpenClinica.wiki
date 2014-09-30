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

# Download Installation Files

OpenClinica and OpenClinica Web Services run and depend on several external software technologies: the Java Development Kit, the Apache Tomcat Servlet Container, and the PostgreSQL relational database. We have copies of the 
necessary installers for Java, Tomcat, and PostgreSQL.

* Run the following commands to create the OpenClinica directory on your system and to make it the current directory:
```bash
mkdir -p /usr/local/oc/install
cd /usr/local/oc/install
```

* Use the links below to download the installation files for your **32/64-bit** operating system:

| Application        | Link          |
| -------------      |:-------------:|
| Apache Tomcat 32/64-bit     |https://openclinica.app.box.com/oc-downloads/1/2186656927 |
| JDK and Postgres 32-bit  | https://openclinica.app.box.com/oc-downloads/1/2186650849      |
| JDK and Postgres 64-bit  | https://openclinica.app.box.com/oc-downloads/1/2186651363      |

You can also download these packages from their native websites; but these versions may not be explicitly tested to work with OpenClinica:

| Application        | Link          |
| -------------      |:-------------:|
| Apache Tomcat      |http://tomcat.apache.org/ |
| JDK   | http://www.oracle.com/technetwork/java/index.html      |
| PostgreSQL   | http://www.postgresql.org/      |

* Download the OpenClinica software from the OpenClinica website:  https://community.openclinica.com/project/openclinica. To download the software, you need an OpenClinica community user account, which is free to create; you will be required to log in to the account to download the OpenClinica software.

* After downloading the OpenClinica software, move it to the directory where you downloaded the other software components to:
`/usr/local/oc/install`

# Install Java

The OpenClinica software is written in the Java programming language, so you must have Java installed on your system in order to run the OpenClinica application.

```bash
#Change to this folder:
cd /usr/local/oc/install

#Install Java by running:
tar -zxvf jdk-7*

#Install Java in the operating system by running:
mv jdk1* /usr/local/
ln -s /usr/local/jdk1* /usr/local/java
```

Java is now installed in the correct location.