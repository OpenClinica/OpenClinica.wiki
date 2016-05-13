The following process describes the process of upgrading to latest OpenClinica on Linux. Be sure to back up your database before starting the upgrade process.

Before you begin, the following packages should be installed with your Linux operating system: 
* vim
* unzip
* tar
(eg:~# yum install vim)

You will require "root" user access to your operating system. Run all commands in this guide with a user account possessing root-level permissions.

# Upgrade to OpenClinica 3.x

If you're OpenClinica version is lower than **3.2** you will need to upgrade the software stack first. 
Upgrade [Java](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#install-java) & [Tomcat](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#install-tomcat).

* Follow these [instructions](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#deploying-openclinica-within-tomcat) to upgrade OpenClinica and [confiure](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#configure-the-openclinica-application) it.
* Follow these [instructions](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#deploying-openclinica-web-services-within-tomcat) to upgrade OpenClinica Web Services and [configure](https://github.com/OpenClinica/OpenClinica/wiki/Install-OpenClinica-3.5-on-Linux#configure-the-openclinica-web-services) it. 

**3.11 adds support for SAS data extracts. To enable it you need to remove extract.properties from openclinica.config before starting OpenClinica 3.11 (This operation will copy the new and updated extract.properties that ships with the product)**

