Web GIS is an ArcGIS deployment pattern that includes Portal for ArcGIS, ArcGIS for Server, and ArcGIS Data Store.

[Get Started With ArcGIS Cookbook](https://github.com/Esri/arcgis-cookbook/wiki/Get-Started-With-ArcGIS-Cookbook) page describes how to deploy full stack Web GIS on a single machine.

The additional steps for manual deployment of highly available Web GIS are described in these installation manuals:
* [Configuring a highly available portal](http://server.arcgis.com/en/portal/latest/administer/windows/configuring-a-highly-available-portal.htm)
* [Installing ArcGIS for Server on multiple machines](http://server.arcgis.com/en/server/latest/install/windows/installing-arcgis-for-server-on-multiple-machines.htm)
* [Tasks to perform after you create a data store](http://server.arcgis.com/en/data-store/latest/install/windows/post-setup-tasks.htm)

ArcGIS Chef cookbook helps to simplify and accelerate HA Web GIS deployment by automating these steps. To deploy 10.3.1 HA Web GIS you will need:
* ArcGIS Chef Cookbook  v1.1.2 or later;
* Chef-client 12.2.1 or later;
* Setups files for Portal for ArcGIS 10.3.1, ArcGIS 10.3.1 for Server, ArcGIS 10.3.1 Data Store, and ArcGIS 10.3.1 Web Adaptor for IIS;
* Authorization files for Portal for ArcGIS and ArcGIS for Server;
* A domain name for the Web GIS site;
* SSL certificate issued to the domain name of the Web GIS site;
* Network load balancer (NLB);
* Highly available file server;
* Two machines those meet ArcGIS for Server and Portal for ArcGIS system requirements (see [Portal for ArcGIS system requirements](http://server.arcgis.com/en/portal/latest/install/windows/portal-for-arcgis-system-requirements.htm) and [ArcGIS for Server system requirements]( http://server.arcgis.com/en/server/latest/install/windows/arcgis-for-server-system-requirements.htm)).

Using chef-server to deploy the Web GIS site on multiple machines is recommended but is not strictly required. This workflow describes deploying HA Web GIS using chef-solo without using chef-server.

## On Windows

1. Configure file server machine
  1. Create ‘arcgis’ user account on the file server machine (alternatively, a domain user account could be used).
  1. Create a network file share on the file server machine and give the ‘arcgis’ user account read/write access to the share.
1. On primary and secondary machines configure Windows firewall. 
  1. For portal open ports 7080, 7443, 7005, 7099, 7199, and 7654 for inbound/outbound communication with the peer machine. 
  1. For server open ports 1098, 4000-4004, 6006, 6080, 6099, and 6443 for inbound/outbound communication with the peer machine. 
  1. For Data Store open ports for inbound/outbound communication with the peer machine. Open ports 80 and 443 for inbound traffic from NLB.
1. Configure the primary Web GIS machine
  1. Install [Windows Chef Client](https://www.chef.io/chef/install/).
  1. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to the primary machine.
  1. Extract the content of the cookbook zip file to C:\chef. The final folder structure should be c:\chef\cookbooks\arcgis; c:\chef\coobooks\windows; etc.
  1. Edit c:\chef\webgis-windows-ha-primary.json file.
  1. Start a command line windows as administrator and run ‘chef-solo -j C:\chef\webgis-windows-ha-primary.json’
1. Configure the secondary Web GIS machine
  1. Install [Windows Chef Client](https://www.chef.io/chef/install/).
  1. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to the secondary machine.
  1. Extract the content of the cookbook zip file to C:\chef. The final folder structure should be c:\chef\cookbooks\arcgis; c:\chef\coobooks\windows; etc.
  1. Edit c:\chef\webgis-windows-ha-secondary.json file.
  1. Start a command line windows as administrator and run ‘chef-solo -j C:\chef\webgis-windows-ha-secondary.json’
1. Configure NLB
  1. Add the machines to NLB

## On Linux

Coming soon…

NOTE: Configuring ArcGIS Web Adaptor with Portal requires providing the site domain name and actually sends requests to this domain. The domain name typically points to NLB. In some cases NLB does not forward requests to a machine unless the machine is healthy, that is an application-level health-check succeeds, and the machine is not healthy unless it is fully configured and is ready to accept the traffic. To solve this chicken-egg problem the cookbook adds an entry to  ‘\Windows\System32\drivers\etc\hosts’ file to points the domain name to local IP address. After that the requests to the site domain name from the machine go directly to the machine and bypass NLB. To disable this feature remove hostsfile_entry resources from ‘portal’ and ‘server_wa’ recipes.

This document describes configuration with two Web GIS machines (primary and secondary) with server, portal and data store running on each machine. The cookbook could also be used to deploy fully distributed Web GIS configurations with dedicated role for each machine. The role of the machine is defined by the list of recipes specified in the node’s run_list.
