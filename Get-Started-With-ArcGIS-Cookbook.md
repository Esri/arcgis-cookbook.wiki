# Deploy a full stack ArcGIS for Server Web GIS on a single machine.

The ArcGIS cookbook will:

1. Install ArcGIS Server, authorize it, create a site and enable HTTPS in Server Admin.
1. Install IIS on Windows or Tomcat and Java on Linux if not installed.
1. Import the CA-certificate if it's defined, or generate a self-signed certificate for the web server.
1. Install and configure WA for ArcGIS Server.
1. Install Portal for ArcGIS and authorize it. Create Initial Administrative Account.
1. Install and configure WA for Portal for ArcGIS.
1. Install Data Store and register it with ArcGIS Server.
1. Federate ArcGIS Server with Portal. Set it as the hosted Server.

## Prerequisites:

Before setting up the deployment, you'll need to have obtained:
* Setups for Esri software
* Esri authorization files
* A domain name for your web site
* CA-cert issued to your domain (Note: If you don't define a CA-cert, this tool will generate a self-signed cert and deploy it. This is just for testing purposes. A self-signed cert is not supported by Portal for ArcGIS.)

<p> If you are running Linux, your machine needs to allow running sudo to execute commands without a password. </p>
<p> On some Linux distributions, sudo is configured to require a tty as a default configuration. This is usually set in <b>/etc/sudoers</b> with the entry of "<b>Defaults requiretty</b>". </p>
<p>You can either change the entry to "<b>Defaults !requiretty</b>" in the /etc/sudoers file or change this configuration for certain user, group or command. </p>
RedHat will remove this default setting, as mentioned in https://bugzilla.redhat.com/show_bug.cgi?id=1020147.

## On Windows

1. Install [Windows Chef Client](https://www.chef.io/chef/install/). Use Chef-Client v12.4 or older. (ArcGIS cookbook was not tested with the new Chef-Client v12.5).
2. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to your machine.
3. Extract the content of the cookbook zip file to C:\chef. The final folder structure should be c:\chef\cookbooks\arcgis; c:\chef\cookbooks\windows; etc.
4. Edit c:\chef\webgis-windows.json file.
    + If the property does not exist in the node.json file, the script will take a default value.
    + If you remove the entry for IIS certificate, the script will generate a self-signed cert for you.
    + If you remove the domain_name, the script will just use the FQDN of the machine.
5. Start a command prompt window as administrator and run

```"chef-solo -j C:\chef\webgis-windows.json"```

## On Linux

1. Install [Linux Chef Client](https://www.chef.io/chef/install/).
2. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to your machine.
3. Unzip and untar the gz file to the /var/chef folder. The final folder structure should be /var/chef/cookbooks/arcgis; /var/chef/cookbooks/tomcat; etc.
4. Edit /var/chef/node-rhel.json or /var/chef/node-linux file.
    + If a property does not exist in the node.json file, the script will use a default value.
    + If you remove the entry for keystore certifcates in tomcat session, the script will generate a self-sign cert for you.
    + If you remove the domain_name, the script will just use the FQDN of the machine.
    + For the install_dir, give the location without the subfolder. For example, use "/data/work" instead of "/data/work/arcgis/server".
As the super user, run

```"chef-solo -j /var/chef/node-linux.json"```

## Supported Platforms

+ Windows: Windows 7, Windows 8 and 8.1, Windows 2008 and 2008 R2 Server, Windows 2012 and 2012 R2 Server
+ Linux: Ubuntu 14.04 LTS (Amazon AWS), Rhel 6.5, RHEL 7
+ Support Non-English OS.

Note: 
+ Currently this cookbook supports ArcGIS 10.3.1. It doesn't support upgrading from previous versions of ArcGIS software yet. 
+ For a disconnected environment, make sure you have access to the component resources, e.g. for Tomcat, .NET Framework, etc.

Copyright © Esri 2015