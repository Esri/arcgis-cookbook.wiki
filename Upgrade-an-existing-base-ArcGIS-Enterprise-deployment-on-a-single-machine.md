In this workflow, the `arcgis-enterprise` Chef cookbook will upgrade an existing ArcGIS Enterprise base deployment to 10.7.1. The deployment must have been previously created by Chef, so that the upgrade can use and modify the existing role JSON file.
 
# Prerequisites
 
Before performing the upgrade, obtain the following items:
 
* 10.7.1 setups for Esri software
* Portal for ArcGIS
* ArcGIS Server
* ArcGIS Data Store
* ArcGIS Web Adaptor (IIS)
* Esri authorization files. Make sure to use the correct authorization file for each product.

Additionally, it is recommended you create a backup of your existing deployment using the ArcGIS Enterprise WebGIS DR Tool.
 
# Steps for Windows OS
 
1. Install Windows Chef Client. ArcGIS Chef cookbooks support Chef-Client versions 12.7 to 13.8. Note: If the Chef client already exists on your machine from the existing deployment, it does not need to be re-installed.
2. Download the [arcgis-cookbook version 3.3.1](https://github.com/Esri/arcgis-cookbook/releases/tag/v3.3.1) to your machine.
3. Extract the content of the cookbook ZIP file to C:\chef. The final folder structure should be `c:\chef\cookbooks\arcgis`; `c:\chef\cookbooks\windows`; etc.
4. Locate the same role JSON file that was used to originally deploy ArcGIS Enterprise. Save it as a new file with a new name in the `C:\chef\roles` directory. For example: `C:\chef\roles\arcgis-enterprise-upgr-10.7.1.json`
5. Using a text editor, open this new copy of the file. Modify it as follows:
* Update the setup paths to point to the 10.7.1 setup files.
* Update the authorization file paths to point to the 10.7.1 authorization files.
* Ensure you include the `node['arcgis']['portal']['user_license_type_id']` attribute. For example: `"user_license_type_id":"creatorUT"`
* Ensure the "run-list" is in the following order:

`"recipe[arcgis-enterprise::portal]",
"recipe[arcgis-enterprise::portal_wa]",
"recipe[arcgis-enterprise::server]",
"recipe[arcgis-enterprise::server_wa]",
"recipe[arcgis-enterprise::datastore]"`

6. Start a command prompt window as an administrator and run the following command:
> chef-solo -j C:\chef\roles\arcgis-enterprise-upgr-10.7.1.json
7. After the chef-solo run is completed, your 10.7.1 ArcGIS Enterprise portal and ArcGIS Server site will be available at https://hostname/portal and https://hostname/server URLs, respectively.
 
# Steps for Red Hat Enterprise Linux
 
1. Install Linux Chef Client. ArcGIS Chef cookbooks support Chef-Client versions 12.7 to 13.8. Note: If the Chef client already exists on your machine from the existing deployment, it does not need to be re-installed.
2. Download the [arcgis-cookbook version 3.3.1](https://github.com/Esri/arcgis-cookbook/releases/tag/v3.3.1) to your machine.
3. Unzip and untar the .gz file to the /var/chef folder. The final folder structure should be `/var/chef/cookbooks/arcgis`; `/var/chef/cookbooks/tomcat`; etc.
4. Locate the same role JSON file that was used to originally deploy ArcGIS Enterprise. Save it as a new file with a new name in the /var/chef/roles directory. For example: `/var/chef/roles/arcgis-enterprise-upgr-10.7.1.json`
5. Edit this new copy of the file as follows:
* Update the setup paths to point to the 10.7.1 setup files.
* Update the authorization file paths to point to the 10.7.1 authorization files.
* Ensure you include the `node['arcgis']['portal']['user_license_type_id']` attribute. For example:
`"user_license_type_id":"creatorUT"`
* Ensure the "run-list" is in the following order:

`"recipe[arcgis-enterprise::portal]",
"recipe[arcgis-enterprise::portal_wa]",
"recipe[arcgis-enterprise::server]",
"recipe[arcgis-enterprise::server_wa]",
"recipe[arcgis-enterprise::datastore]"`

6. As the super user, run the following command:
> chef-solo -j /var/chef/roles/arcgis-enterprise-upgr-10.7.1.json
7. After the chef-solo run is completed, your 10.7.1 ArcGIS Enterprise portal and ArcGIS Server site will be available at https://hostname/portal and https://hostname/server URLs, respectively.
 
 
# Supported platforms
 
* Windows: Windows 7, Windows 8 and 8.1, Windows 10, Windows Server 2008 and 2008 R2, Windows Server 2012 and 2012 R2, Windows Server 2016, Windows Server 2019
* Linux: Ubuntu 14.04 LTS, Ubuntu 16.04 LTS, RHEL 6.5, RHEL 7, CentOS 7
* Non-English OS are supported
 
Note the following:
 
* Currently, cookbook version 3.3.1 supports ArcGIS 10.7 and ArcGIS 10.7.1.
* For a disconnected environment, make sure you have access to the component resources, such as for Tomcat, .NET Framework, etc.

ArcGIS Enterprise Cookbook 3.3.1 has the following dependencies:
* arcgis-repository
* aws
* Hostsfile
* Limits
* Authbind
* Iptables
* Windows
* windows_firewall
* ms_dotnet