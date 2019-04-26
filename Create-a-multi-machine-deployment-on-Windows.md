# Create a multi-machine deployment on Windows using Chef Server

This workflow describes how to deploy ArcGIS Enterprise 10.6 or later on a set of Windows machines using Chef Server.

Note: The main goal of this workflow is to demonstrate the deployment *process*. It should not be considered a best practice configuration for ArcGIS Enterprise.

### You will need:
* 5 Windows machines in the same domain with access to the internet. 
* Setup archives for ArcGIS Enterprise.
* Software authorization files for base ArcGIS Enterprise (Portal for ArcGIS and ArcGIS GIS Server) and for ArcGIS GeoAnalytics Server. Each must be for the same version.
* A SSL certificate file for the domain name of the base ArcGIS Enterprise machine.
* Starter Kit for Chef Server. See the options below under *Set up Chef Server*.

Below is the intended mapping for our five machines and deployment roles.

1. Machine 1 -> Chef workstation
2. Machine 2 -> Base ArcGIS Enterprise (baseenterprise)
3. Machine 3 -> Big Data Store (bds)
4. Machine 4 -> Primary GeoAnalytics Server, file server (gaserver and fileserver)
5. Machine 5 -> Secondary GeoAnalytics Server (gaserver_node)

![](https://user-images.githubusercontent.com/31675357/34857315-ee50cc92-f6fe-11e7-9b86-5106105a6cf8.png)

## Prerequisites

1. Make sure on all machines participating in this deployment, WinRM service is running and already set up for remote management. By default, WinRM service should be running on Windows machines. You can verify this on individual machines by running the command below in your command prompt.

    ```
    winrm quickconfig -q
    ```
    If WinRM service is not configured on any machine, then above command will configure it on machine.

2. Make sure you have one Windows user (local or domain) with administrator privilege on each machine. This user is used in subsequent PowerShell scripts for deployment purposes.

## Set up Chef Server

There are multiple options available to set up Chef Server. You can download the setup from the Chef website and install it on your machine. Alternatively, you can use Hosted Chef Server provided by Chef (SaaS). If you have an AWS account, then you can leverage on [AWS opsworks for Chef](https://aws.amazon.com/opsworks/chefautomate/) to set up Chef Server.

For this workflow, we are using Hosted Chef Server.

1. [Sign up for a free trial of Hosted Chef](https://manage.chef.io/signup) if you don't already have an account.
2. Sign in to the Chef Server management console, create an organization and download the starter kit for the organization (Administration > Organizations > Starter Kit). 

## Set up your Chef workstation

##### 1. Log in to the Chef workstation machine (Machine 1) with Remote Desktop.

##### 2. On the Chef workstation machine, [install ChefDK](https://docs.chef.io/install_dk.html).

##### 3. Unzip the 'chef-repo' directory from the starter kit for Chef Server into your C:\ drive.
* On the Chef Workstation machine, unzip the starter kit ```starter-kit.zip``` 
* After unzipping, the path should be ```C:\chef-repo```.

##### 4. Configure your SSH key: 
* Copy your SSH key and paste it inside folder ```C:\chef-repo\.chef```.

##### 6. Start the ChefDK PowerShell console.

   ```
   Click Windows button and start 'Chef Development Kit'.   
   ```
##### 7. In the PowerShell console, change the current directory to C:\chef-repo.

##### 8. Install the knife-windows plugin using command below:

   ```
   chef gem install knife-windows
   ```

##### 9. Retrieve your server certificate and verify your workstation can communicate with the Chef server:

   ```
   cmd.exe /c "knife ssl fetch"
   cmd.exe /c "knife ssl check"
   cmd.exe /c "knife client list"
   ```

## Configure Chef Server

##### 1. Copy cookbooks on chef workstation machine.
Download the *Cookbooks* and *Roles* .zip files from [the Esri Chef GitHub site](https://github.com/Esri/arcgis-cookbook). Ensure that the cookbook version you're downloading supports the version of ArcGIS Enterprise you'll be installing. Unzip the contents of the *Cookbooks* file into the ```C:\chef-repo\cookbooks``` directory on your Chef workstation machine.

##### 2. Upload cookbooks to the Chef server. Run the command below in PowerShell console.

   ```
   cmd.exe /c "knife cookbook upload --all"
   ```

##### 3. Copy the 'roles' and 'environments' folders on chef workstation machine
Unzip your *Roles* file and move the two folders into ```C:\chef-repo\roles``` and ```C:\chef-repo\environments``` folders respectively.

##### 4. Modify ```C:\chef-repo\environments\demo.json``` file
Open the file in a text editor like Notepad++. The file has a number of sample values meant to be replaced. Substitute values for these nodes specific to your deployment, like REPOMACHINE name, file paths, user names, and passwords.  
 
##### 5. Upload the 'demo' environment to the Chef server.  

   ```
   cmd.exe /c "knife upload environments\demo.json"
   ```

### Install Base ArcGIS Enterprise (baseenterprise node)

##### 1. Bootstrap the base ArcGIS Enterprise node (Machine 2). 
A bootstrap is a process that installs the chef-client on a target system so that it can run as a chef-client and communicate with a Chef server. Replace _username_ and _password_ in the command below with those specific to your deployment. Replace HOSTNAME2 with system/host name of your Machine 2. The --bootstrap-version parameter allows you to state the version of the Chef Client you want to use; Esri recommends using any version between 12.6 and 13.8.

   ```
   cmd.exe /c "knife bootstrap windows winrm HOSTNAME2 --winrm-user 'username' --winrm-password 'password' --bootstrap-version '13.8.0' --node-name baseenterprise --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret"
   ```

_username_ refers to the local or domain Windows administrator user available on Machine 2. _password_ refers to the password of your Windows administrator user.

##### 2. Modify ```C:\chef-repo\roles\baseenterprise.json``` file on your Chef workstation machine.
Update values for nodes like REPOMACHINE, file paths, user names, and passwords, and upload it to the Chef server.   

   ```
   cmd.exe /c "knife upload roles\baseenterprise.json"
   ``` 

##### 3. Set the role of 'baseenterprise' node to 'baseenterprise'.

   ```
   cmd.exe /c "knife node run_list set baseenterprise 'role[baseenterprise]'"
   ```

##### 4. Set the environment of 'baseenterprise' node to 'demo'.

   ```
   cmd.exe /c "knife node environment set baseenterprise demo"
   ```

##### 5. Run chef-client on nodes of 'baseenterprise' role. Replace _username_ and _password_ as mentioned in step 1.

   ```
   cmd.exe /c "knife winrm 'role:baseenterprise' 'chef-client' --winrm-shell elevated -x 'username' -P 'password'"
   ```
   The Chef run takes about 80 minutes. After the Chef run finishes, you have Portal, Server and Data Store installed on Machine 2 with the appropriate configuration as depicted in the above architecture diagram. You can access your ArcGIS Enterprise portal using the URL format https://<Machine 2 Hostname>/portal/home.

### Install Spatiotemporal Big Data Store (bds node)

##### 1. Bootstrap the big data store node (Machine 3).

Replace _username_ and _password_ in the command below with those specific to your deployment. Replace HOSTNAME3 with system/host name of Machine 3.  

   ```
   cmd.exe /c "knife bootstrap windows winrm HOSTNAME3 --winrm-user 'username' --winrm-password 'password' --node-name bds --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret"
   ```

_username_ refers to the local or domain Windows administrator user available on Machine 3. _password_ refers to the password of your Windows administrator user.

##### 2. Modify node values in the file ```'C:\chef-repo\roles\bds.json'``` available on your Chef workstation machine with values specific to your deployment, and upload it to the Chef server.

   ```
   cmd.exe /c "knife upload roles\bds.json"
   ``` 
   
##### 3. Set the role of the big data store node to 'bds'. 

   ```
   cmd.exe /c "knife node run_list set bds 'role[bds]'"
   ```
##### 4. Set the environment of the big data store node to 'demo'.

   ```
   cmd.exe /c "knife node environment set bds demo"
   ```

##### 5. Run chef client on nodes in 'bds' role. Replace _username_ and _password_ as mentioned in step 1.

   ```
   cmd.exe /c "knife winrm 'role:bds' 'chef-client' --winrm-shell elevated -x 'username' -P 'password'"
   ```

After the Chef run finishes, a spatiotemporal big data store is installed on Machine 3 and registered with the ArcGIS Server installed on Machine 2, as depicted in the architecture diagram. 

### Install Primary GeoAnalytics Server (gaserver node)

##### 1. Bootstrap the primary GeoAnalytics Server node (Machine 4).

Replace _username_ and _password_ in command below with those specific to your deployment. Replace HOSTNAME4 with system/host name of Machine 4.  

   ```
   cmd.exe /c "knife bootstrap windows winrm HOSTNAME4 --winrm-user 'username' --winrm-password 'password' --node-name gaserver --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret"
   ```

_username_ refers to the local or domain Windows administrator user available on Machine 4. _password_ refers to the password of your Windows administrator user.

##### 2. Modify node values in ```'C:\chef-repo\roles\gaserver.json'``` and ```'C:\chef-repo\roles\fileserver.json'``` files on your Chef workstation machine with values specific to your deployment and upload them to the Chef server. 

  ```
   cmd.exe /c "knife upload roles\gaserver.json"
   ``` 

  ```
   cmd.exe /c "knife upload roles\fileserver.json"
   ``` 
 
##### 3. Set the roles of the primary GeoAnalytics Server node to 'fileserver' and 'gaserver' (the order is important). 

   ```
   cmd.exe /c "knife node run_list set gaserver 'role[fileserver],role[gaserver]'"
   ```

##### 4. Set the environment of the primary GeoAnalytics Server node to 'demo'.

   ```
   cmd.exe /c "knife node environment set gaserver demo"
   ```

##### 5. Run chef-client on nodes in 'gaserver' role. Replace _username_ and _password_ as mentioned in step 1.

   ```
   cmd.exe /c "knife winrm 'gaserver' 'chef-client' --winrm-shell elevated -x 'username' -P 'password'"
   ```

After the Chef run finishes, ArcGIS Server is installed on Machine 4, and a file server is configured on Machine 4, as depicted in the architecture diagram. 

### Add a machine to the GeoAnalytics Server ((gaserver_node node)

##### 1. Bootstrap the secondary GeoAnalytics Server (Machine 5).

Replace _username_ and _password_ in command below with those specific to your deployment. Replace HOSTNAME5 with system/host name of Machine 5.  

   ```
   cmd.exe /c "knife bootstrap windows winrm HOSTNAME5 --winrm-user 'username' --winrm-password 'password' --node-name gaserver --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret"
   ```

_username_ refers to the local or domain Windows administrator user available on Machine 5. _password_ refers to the password of your Windows administrator user.

##### 2. Modify values in the ```'C:\chef-repo\roles\gaserver_node.json'``` file on your Chef workstation, with specific to your deployment and upload it to the Chef server.  
 
   ```
   cmd.exe /c "knife upload roles\gaserver_node.json"
   ``` 
##### 3. Set the role of the secondary GeoAnalytics Server node to 'gaserver_node'. 

   ```
   cmd.exe /c "knife node run_list set gaserver_node 'role[gaserver_node]'"
   ```
##### 4. Set the environment of the secondary GeoAnalytics Server node to 'demo'.

   ```
   cmd.exe /c "knife node environment set gaserver_node demo"
   ```
##### 5. Run chef-client on nodes in 'gaserver_node' role. Replace _username_ and _password_ as mentioned in step 1.

   ```
   cmd.exe /c "knife winrm 'gaserver_node' 'chef-client' --winrm-shell elevated -x 'username' -P 'password'"
   ```

After the Chef run finishes, an instance of ArcGIS Server is installed on Machine 5 and joined to the ArcGIS GeoAnalytics Server available on Machine 4, as depicted in the architecture diagram. It also configured to use the file server created on Machine 4.

You can verify deployments by accessing URLs [https://PORTALDOMAINNAME/portal] () and [https://SERVERDOMAINNAME/server] ().

### How to uninstall ArcGIS Enterprise software and delete content directories

##### 1. Modify ```'C:\chef-repo\roles\cleanarcgisenterprise.json'``` file on your Chef workstation,and upload it to your Chef server.

   ```
   cmd.exe /c "knife upload roles\cleanarcgisenterprise.json"
   ``` 

##### 2. Set the role of all above created nodes to 'cleanarcgisenterprise'.

   ```
   cmd.exe /c "knife node run_list set baseenterprise 'role[cleanarcgisenterprise]'"
   cmd.exe /c "knife node run_list set gaserver_node 'role[cleanarcgisenterprise]'"
   cmd.exe /c "knife node run_list set gaserver 'role[cleanarcgisenterprise]'"
   cmd.exe /c "knife node run_list set bds 'role[cleanarcgisenterprise]'"

   ```

##### 3. Run chef-client on the nodes identified with the 'cleanarcgisenterprise' role.

   ```
   cmd.exe /c "knife winrm 'role:cleanarcgisenterprise' 'chef-client' --winrm-shell elevated -x 'username' -P 'password'"
   ```
   The Chef run takes about 30 minutes. After the Chef run finishes, ArcGIS Server, Portal for ArcGIS, ArcGIS Data Store, and ArcGIS Web Adaptor for IIS will be uninstalled from respective nodes. It also cleans up content directories like arcgisserver, arcgisportal and arcgisdatastore.

### Production Deployment workflow

The above workflow was designed to make the deployment process easier to understand and recover from mistakes. In production deployments, instead of deploying one machine at a time, it is recommended to split and script the process into three phases:

##### 1. Define all the environments and roles;
##### 2. Provision all the nodes (machines) and assign roles and environments to the nodes; 
##### 3. Run chef-client on all the roles in a specific order. 

A sample PowerShell script would be:

```
knife bootstrap windows winrm HOSTNAME2 --winrm-user 'AVWORLD\USER' --winrm-password 'password' --node-name baseenterprise --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret
knife bootstrap windows winrm HOSTNAME3 --winrm-user 'AVWORLD\USER' --winrm-password 'password' --node-name bds --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret
knife bootstrap windows winrm HOSTNAME4 --winrm-user 'AVWORLD\USER' --winrm-password 'password' --node-name gaserver --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret
knife bootstrap windows winrm HOSTNAME5 --winrm-user 'AVWORLD\USER' --winrm-password 'password' --node-name gaserver_node --bootstrap-version '13.8.0' --secret-file C:/chef-repo/.chef/encrypted_data_bag_secret

knife upload roles\baseenterprise.json
knife upload roles\bds.json
knife upload roles\fileserver.json
knife upload roles\gaserver.json
knife upload roles\gaserver_node.json

knife node run_list set baseenterprise 'role[baseenterprise]'
knife node run_list set bds 'role[bds]'
knife node run_list set gaserver 'role[fileserver],role[gaserver]'
knife node run_list set gaserver_node 'role[gaserver_node]'

knife node environment set baseenterprise demo
knife node environment set bds demo
knife node environment set gaserver demo
knife node environment set gaserver_node demo

knife winrm 'role:baseenterprise' 'chef-client' --winrm-shell elevated -x 'AVWORLD\USER' -P 'password'
knife winrm 'role:bds' 'chef-client' --winrm-shell elevated -x 'AVWORLD\USER' -P 'password'
knife winrm 'role:gaserver' 'chef-client' --winrm-shell elevated -x 'AVWORLD\USER' -P 'password'
knife winrm 'role:gaserver_node' 'chef-client' --winrm-shell elevated -x 'AVWORLD\USER' -P 'password'
```