*arcgis-enterprise* cookbook is used to install and configure ArcGIS Enterprise products, components, and tools.

Brief descriptions of arcgis-enterprise cookbook recipes along with cookbook attributes are available at [README.md](https://github.com/Esri/arcgis-cookbook/blob/master/cookbooks/arcgis-enterprise/README.md). This page provides  more detailed descriptions of the recipes and specifies attributes used by each recipe.

Some cookbook attributes are not used directly by the recipes but used to set the default values for other attributes. For example node['arcgis']['version'] attribute affects default values of node['arcgis']['...']['product_code'] attributes,   and node['arcgis']['...']['domain_name'] attributes affect default values of different URLs.

node['arcgis']['repository']['archives'] attribute defines path to local ArcGIS software repository with ArcGIS software setup archives. If setup archive for the specified software version is found in the local repository and node['arcgis'][...]['setup'] path is not explicitly specified, the setup is extracted from the archive to the setups repository specified by node['arcgis']['repository']['setups'] attribute and is used to install the software.

### clean
Deletes data and installation directories of ArcGIS Server, Portal for ArcGIS, and ArcGIS Data Store.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "directories_root": "C:\\arcgisserver"
    },
    "portal": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "data_dir": "C:\\arcgisportal"
    },
    "data_store": {
      "install_dir": "C:\\Program Files\\ArcGIS\\DataStore",
      "data_dir": "C:\\arcgisdatastore"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::clean]"
  ]
}
```
### datasources
The recipe is used to:
- Create local folders in the Node's file system,
- Create Windows network shares,
- Register a folder as an ArcGIS Server's data source --> you can even set different publisher and server paths,
- Register either a folder with SDE connection files or an array of SDE connection files as ArcGIS Server data sources,
- Block the copying of data to ArcGIS Server when publishing content.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://sitehost.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    },
    "misc": {
      "scripts_dir": "C:\\Chef\\misc_scripts"
    },
    "datasources":{
      "block_data_copy":true,
      "folders":[
        {
          "server_path":"D:\\Mapfiles",
          "create_folder":true,
          "security_permissions":{
            "authorize_arcgis_service_account":true
          },
          "share_folder":true,
          "share_name":"Mapfiles",
          "sharing_permissions":{
            "full_control_members":["MyDomain\\MyUser", "MyDomain\\MyGroup"]
          },
          "publish_folder":{
            "identifier":"Mapfiles",
            "publish_with_hostname":true
          }
        },{
          "server_path":"D:\\Data",
          "create_folder":true,
          "security_permissions":{
            "authorize_arcgis_service_account":true,
            "full_control_members":["MyDomain\\MyUser", "MyDomain\\MyGroup"]
          },
          "share_folder":true,
          "share_name":"Data",
          "sharing_permissions":{
            "full_control_members":["MyDomain\\MyUser", "MyDomain\\MyGroup"]
          },
          "publish_folder":{
            "identifier":"Data",
            "publish_with_hostname":true
          }
        },{
          "server_path":"D:\\Data",
          "publish_folder":{
            "identifier":"Data_With_Alias",
            "publish_alternative_path":"\\\\<<DNS-Alias>>\\Data"
          }
        },{
          "publish_folder":{
            "identifier":"OtherData",
            "publish_alternative_path":"\\\\Path\\To\\Other\\Data"
          }
        }
      ],
      "sde_files":{
        "folder":"\\\\Folder\\With\\SDE\\Files",
        "files":["\\\\AnotherFolder\\With\\SDE\\Files\\File1.sde", "\\\\AnotherFolder\\With\\SDE\\Files\\File2.sde"]
      }
    }
  },
  "run_list":[
    "recipe[arcgis-enterprise::datasources]"
  ]
}
```

### datastore
Installs and configures ArcGIS Data Store on primary machine.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "configure_windows_firewall": false,
    "server": {
      "url": "https://SERVER:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    },
    "data_store": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\DataStore\\Setup.exe",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "install_dir": "C:\\Program Files\\ArcGIS\\DataStore",
      "data_dir": "C:\\arcgisdatastore",
      "backup_dir": "C:\\arcgisdatastore\\backup",
      "types": "tileCache,relational,spatiotemporal",
      "preferredidentifier": "hostname"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::datastore]"
  ]
}
```
The recipe uses ```https://<server domain_name>:6443/arcgis``` server URL when it configures Data Store.

### datastore_standby
Installs and configures ArcGIS Data Store on standby machine.

The recipe uses that same attributes as arcgis-enterprise::datastore recipe.

### disable_geoanalytics
Resets the big data analytics configuration on the Portal for ArcGIS. 

Applies to: ArcGIS 10.5 and newer versions.

The recipe uses that same attributes as arcgis-enterprise::enable_geoanalytics recipe.

### disable_imagehosting
Resets the image hosting configuration on the Portal for ArcGIS. 

Applies to: ArcGIS 10.5 and newer versions.

The recipe uses that same attributes as arcgis-enterprise::enable_imagehosting recipe.

### disable_rasteranalytics
Resets the raster analytics server role in the Portal for ArcGIS. 

Applies to: ArcGIS 10.5 and newer versions.

The recipe uses that same attributes as arcgis-enterprise::enable_rasteranalytics recipe.

### egdb
Registers enterprise GeoDatabases with ArcGIS Server.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "private_url": "https://domain.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "managed_database": "<connection string>",
      "replicated_database": "<connection string>"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::egdb]"
  ]
}
```

### enable_geoanalytics
Configures the Portal for ArcGIS to perform big data analytics.

Applies to: ArcGIS 10.5 and newer versions.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "private_url": "https://domain.com:6443/arcgis",
      "web_context_url": "https://domain.com/server",
      "admin_username": "admin",
      "admin_password": "changeit",
      "is_hosting": false
    },
    "portal": {
      "private_url": "https://portal.domain.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enable_geoanalytics]"
  ]
}
```

### enable_imagehosting
Configures the Portal for ArcGIS to perform image hosting.

Applies to: ArcGIS 10.5 and newer versions.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "private_url": "https://domain.com:6443/arcgis",
      "web_context_url": "https://domain.com/server",
      "admin_username": "admin",
      "admin_password": "changeit",
      "is_hosting": false
    },
    "portal": {
      "private_url": "https://portal.domain.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enable_imagehosting]"
  ]
}
```


### enable_rasteranalytics
Configures the Portal for ArcGIS to perform raster analytics.

Applies to: ArcGIS 10.5 and newer versions.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "private_url": "https://domain.com:6443/arcgis",
      "web_context_url": "https://domain.com/server",
      "admin_username": "admin",
      "admin_password": "changeit",
      "is_hosting": false
    },
    "portal": {
      "private_url": "https://portal.domain.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enable_rasteranalytics]"
  ]
}
```

### enterprise_installed
Installs ArcGIS Server, Portal for ArcGIS, ArcGIS Data Store, and ArcGIS Web Adaptors for server and portal.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "server": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Server\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "wa_name": "server"
    },
    "portal": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Portal\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "wa_name": "portal"
    },
    "data_store": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\DataStore\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\DataStore"
    },
    "web_adaptor": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\WebAdaptorIIS\\Setup.exe",
      "install_dir": ""
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enterprise_installed]"
  ]
}
```

### enterprise_uninstalled
Uninstalls all ArcGIS Enterprise software of the specified version.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "wa_name": "server"
    },
    "portal": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "wa_name": "portal"
    },
    "data_store": {
      "install_dir": "C:\\Program Files\\ArcGIS\\DataStore"
    },
    "web_adaptor": {
      "install_dir": ""
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enterprise_uninstalled]"
  ]
}
```

### enterprise_validate
Checks if ArcGIS Enterprise setups and authorization files exist.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Server\\Setup.exe",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\Server.prvc"
    },
    "portal": {
      "setup": "C:\\ArcGIS\\10.5\\Setups\\Portal\\Setup.exe",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\Portal.prvc"
    },
    "data_store": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\DataStore\\SetupFile\\Setup.exe"
    },
    "web_adaptor": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\WebAdaptorIIS\\Setup.exe"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::enterprise_validate]"
  ]
}
```

### federation
Federates ArcGIS Server with Portal for ArcGIS.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "domain_name": "domain.com",
      "private_url": "https://domain.com:6443/arcgis",
      "web_context_url": "https://domain.com/server",
      "admin_username": "admin",
      "admin_password": "changeit",
      "is_hosting": true
    },
    "portal": {
      "private_url": "https://portal.domain.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "root_cert": "",
      "root_cert_alias"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::federation]"
  ]
}
```

### fileserver
Creates and shares directories on file server machine.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis", 
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "fileserver": {
       "directories": [
          "C:\\data\\arcgisserver",
          "C:\\data\\arcgisbackup",
          "C:\\data\\arcgisbackup\\tilecache",
          "C:\\data\\arcgisbackup\\relational",
          "C:\\data\\arcgisportal",
          "C:\\data\\arcgisportal\\content"
       ],
       "shares": [
          "C:\\data\\arcgisserver",
          "C:\\data\\arcgisbackup",
          "C:\\data\\arcgisportal"
       ]
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::fileserver]"
  ]
}
```

### hosts
Creates entries in /etc/hosts file for the specified hostname to IP address map.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "hosts": {
      "domain.com": "12.34.56.78",
      "node.com": ""
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::hosts]"
  ]
}
```

For empty IP address strings the IPv4 address of the machine is used. 

### iptables
Configures iptables to forward ports 80/443 to 8080/8443.

### install_datastore
Installs ArcGIS Data Store on the machine.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "data_store": {
      "setup": "C:\\Users\\Administrator\\Documents\\ArcGIS 10.9\\ArcGISDataStore\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\DataStore",
      "data_dir": "C:\\arcgisdatastore",
      "backup_dir": "C:\\arcgisdatastore\\backup",      
      "install_system_requirements": true,
      "configure_autostart": true
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::install_datastore]"
  ]
}
```

### install_portal
Installs Portal for ArcGIS on the machine.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "portal": {
      "setup": "C:\\Users\\Administrator\\Documents\\ArcGIS 10.9\\PortalForArcGIS\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "data_dir": "C:\\arcgisportal"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::install_portal]"
  ]
}
```

### install_portal_wa
Installs ArcGIS Web Adaptor instance for Portal for ArcGIS.

Attributes used by the recipe on Windows:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_adaptor": {
      "setup": "C:\\Users\\Administrator\\Documents\\ArcGIS 10.9\\WebAdaptorIIS\\Setup.exe",
      "install_dir": "",
      "install_system_requirements": true
    },
    "portal": {
      "wa_name": "portal"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::install_portal_wa]"
  ]
}
```

### install_server
Installs ArcGIS Server on the machine.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "server": {
      "setup": "C:\\Users\\Administrator\\Documents\\ArcGIS 10.9\\ArcGISServer\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "install_system_requirements": true,
      "configure_autostart": true
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::install_server]"
  ]
}
```

### install_server_wa
Installs ArcGIS Web Adaptor instance for ArcGIS Server.

Attributes used by the recipe on Windows:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_adaptor": {
      "setup": "C:\\Users\\Administrator\\Documents\\ArcGIS 10.9\\WebAdaptorIIS\\Setup.exe",
      "install_dir": ""
    },
    "server": {
      "wa_name": "server"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::install_server_wa]"
  ]
}
```

### lp-install
Installs language packs for ArcGIS Enterprise software.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "server": {
      "lp-setup": "C:\\ArcGIS\\10.9\\Setups\\Server\\Japanese\\setup.msi"
    },
    "portal": {
      "lp-setup": "C:\\ArcGIS\\10.9\\Setups\\Portal\\Japanese\\setup.msi"
    },
    "data_store": {
      "lp-setup": "C:\\ArcGIS\\10.9\\Setups\\DataStore\\Japanese\\setup.msi"
    },
    "web_adaptor": {
      "lp-setup": "C:\\ArcGIS\\10.9\\Setups\\WebAdaptorIIS\\Japanese\\setup.msi"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::lp-install]"
  ]
}
```
### patches
Installs hot fixes and patches for ArcGIS Enterprise software.

Attributes used by the recipe:
```JSON
{
  "arcgis" : {
    "repository" : {
      "patches" : "%USERPROFILE%\\Software\\Esri\\Patches"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::patches]"
  ]
}
```

### portal
Installs, authorizes, and configures Portal for ArcGIS.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "cache_authorization_files": false,
    "configure_windows_firewall": false,
    "portal": {
      "domain_name": "portal.domain.com",
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Portal\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\portal.json",
      "user_license_type_id" : "creatorUT",
      "authorization_file_version": "10.9",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "data_dir": "C:\\arcgisportal",
      "content_dir":"C:\\arcgisportal\\content",   
      "log_dir":"C:\\arcgisportal\\logs",   
      "log_level": "WARNING",
      "max_log_file_age": 90,
      "content_store_type": "fileStore",
      "content_store_provider": "FileSystem",
      "content_store_connection_string": "C:\\arcgisportal\\content",
      "object_store": null,
      "url": "https://localhost:7443/arcgis",
      "private_url": "https://portal.domain.com:7443/arcgis",
      "web_context_url": "https://portal.domain.com/portal",
      "admin_username": "admin",
      "admin_password": "changeit",
      "admin_email":"admin@domain.com",
      "admin_full_name": "Administrator",
      "admin_description": "Initial account administrator",
      "security_question":"Your favorite ice cream flavor?",
      "security_question_answer":"bacon",
      "keystore_file": "C:\\domain_com.pfx",
      "keystore_password": "test",
      "cert_alias": "portal.domain.com",
      "root_cert": "",
      "root_cert_alias": "",
      "upgrade_backup": true,
      "upgrade_rollback": true,
      "system_properties": {
       
      }
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::portal]"
  ]
}
```

### portal_security
Configures Portal for ArcGIS identity stores and assigns privileges to roles.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "portal": {
      "url": "https://sitehost.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "security": {
        "user_store_config" : {
          "type" : "BUILTIN", 
          "properties" : {
          }
        },
        "role_store_config" : {
          "type" : "BUILTIN", 
          "properties" : {
          }
        }
      }
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::portal_security]"
  ]
}
```

### portal_standby
Installs and configures Portal for ArcGIS on standby machine

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "cache_authorization_files": false,
    "configure_windows_firewall": false,
    "portal": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Portal\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Portal",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\Portal.prvc",
      "authorization_file_version": "10.9",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "data_dir": "C:\\arcgisportal",
      "content_dir":"C:\\arcgisportal\\content",   
      "url": "https://standby.com:7443/arcgis",
      "primary_machine_url": "https://primary.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "upgrade_backup": true,
      "upgrade_rollback": true
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::portal_standby]"
  ]
}
```

### portal_wa
Installs ArcGIS Web Adaptor and configures it with Portal for ArcGIS. IIS or Java application server such as Tomcat must be installed and configured before installing ArcGIS Web Adaptor.

Attributes used by the recipe on Windows:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_adaptor": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\WebAdaptorIIS\\Setup.exe",
      "install_dir": "",
      "install_system_requirements": true
    },
    "portal": {
      "wa_name": "portal",
      "wa_url": "https://primary.com/portal",
      "url": "https://primary.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::portal_wa]"
  ]
}
```

Attributes used by the recipe on Linux:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_server": {
      "webapp_dir": "/opt/tomcat_arcgis/webapps"
    },
    "web_adaptor":{
      "setup": "/arcgis/10.9/WebAdaptor/CD_Linux/Setup",
      "install_dir": "/",
      "install_system_requirements": true
    },
    "portal": {
      "wa_name": "portal",
      "wa_url": "https://primary.com/portal",
      "url": "https://primary.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::portal_wa]"
  ]
}
```
### post_install
Executes custom post-installation script if it exists.

```JSON
{
  "arcgis": {
    "post_install_script": "C:\\imageryscripts\\deploy.bat"
  }
}
``` 

### rds_egdb 
Creates managed and replicated GeoDatabases in Amazon RDS DB instance.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "run_as_user": "arcgis",
    "server": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "private_url": "https://sitehost.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    },
    "rds": {
      "engine": "postgres",
      "endpoint": "myinstance.123456789012.us-east-1.rds.amazonaws.com:5432",
      "username": "EsriRDSAdmin",
      "password": "changeit"
    }
  }
}
```

### server
Installs and configures ArcGIS Server site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "cache_authorization_files": false,
    "configure_windows_firewall": false,
    "server": {
      "setup": "C:\\ArcGIS\\10.5\\Setups\\Server\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\Server.prvc",
      "authorization_file_version": "10.9",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "directories_root": "C:\\arcgisserver",
      "url": "https://sitehost.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "system_properties": {},
      "log_level": "WARNING",
      "log_dir": "C:\\arcgisserver\\logs",
      "max_log_file_age": 90,
      "config_store_type": "FILESYSTEM",
      "config_store_connection_string": "C:\\arcgisserver\\config-store",
      "config_store_connection_secret": "",
      "keystore_file": "C:\\domain_com.pfx",
      "keystore_password": "test",
      "cert_alias": "domain.com",
      "soc_max_heap_size" : 64
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::server]"
  ]
}
```

### server_node
Installs ArcGIS Server on the machine and joins an existing site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "cache_authorization_files": false,
    "configure_windows_firewall": false,
    "server": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\Server\\Setup.exe",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "authorization_file": "C:\\ArcGIS\\10.9\\Authorization_Files\\Server.prvc",
      "authorization_file_version": "10.9",
      "install_system_requirements":  true,
      "configure_autostart": true,
      "directories_root": "C:\\arcgisserver",
      "log_dir": "C:\\arcgisserver\\logs",
      "url": "https://node.com:6443/arcgis",
      "primary_server_url": "https://sitehost.com:6443/arcgis",
      "use_join_site_tool": false,
      "admin_username": "admin",
      "admin_password": "changeit",
      "keystore_file": "C:\\domain_com.pfx",
      "keystore_password": "test",
      "cert_alias": "domain.com",
      "soc_max_heap_size" : 64
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::server_node]"
  ]
}
```
### server_security
Configures ArcGIS Server identity stores and assigns privileges to roles.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://sitehost.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "security": {
        "user_store_config" : {
          "type" : "BUILTIN", 
          "properties" : {
          }
        },
        "role_store_config" : {
          "type" : "BUILTIN", 
          "properties" : {
        },
        "privileges" : {
          "PUBLISH" : [], 
          "ADMINISTER" : []
        }
      }
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::server_security]"
  ]
}
```

### server_wa
Installs ArcGIS Web Adaptor and configures it with ArcGIS Server. IIS or Java application server such as Tomcat must be installed and configured before installing ArcGIS Web Adaptor.

Attributes used by the recipe on Windows:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_adaptor": {
      "setup": "C:\\ArcGIS\\10.9\\Setups\\WebAdaptorIIS\\Setup.exe",
      "install_dir": "",
      "install_system_requirements": true,
      "admin_access": true
    },
    "server": {
      "wa_name": "server",
      "wa_url": "https://node.com/server",
      "url": "https://node.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::server_wa]"
  ]
}
```

Attributes used by the recipe on Linux:
```JSON
{
  "arcgis": {
    "version": "10.9",
    "web_server": {
      "webapp_dir": "/opt/tomcat_arcgis/webapps"
    },
    "web_adaptor":{
      "setup": "/arcgis/10.9/WebAdaptor/CD_Linux/Setup",
      "install_dir": "/",
      "install_system_requirements": true,
      "admin_access": true
    },
    "portal": {
      "wa_name": "server",
      "wa_url": "https://node.com/server",
      "url": "https://node.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::server_wa]"
  ]
}
```

### services
Publishes services to ArcGIS Server.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://domain.com:6443/arcgis",
      "publisher_username": "publisher",
      "publisher_password": "changeit",
      "services": [{
         "folder": "",
         "name": "MyMap",
         "type": "MapServer",
         "definition_file": "C:\\data\\map_bv.sd",
         "properties": {
           "maxInstancesPerNode" : 4
         } 
      }] 
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::services]"
  ]
}
```

Service configuration properties, such as configuredState, minInstancesPerNode, maxInstancesPerNode, and all other properties can be specified by node['arcgis']['server']['services']['properties'] attribute. 

### sql_alias
Creates SQL Server alias 'egdbhost' for Amazon RDS endpoint.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "install_dir": "C:\\Program Files\\ArcGIS\\Server"
    },
    "rds": {
      "engine": "sqlserver-se",
      "endpoint": "myinstance.123456789012.us-east-1.rds.amazonaws.com:1433"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::sql_alias]"
  ]
}
```

### start_datastore
Starts ArcGIS Data Store on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::start_datastore]"
  ]
}
```

### start_portal
Starts Portal for ArcGIS on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::start_portal]"
  ]
}
```

### start_server
Starts ArcGIS Server on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::start_server]"
  ]
}
```

### stop_datastore
Stops ArcGIS Data Store on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::stop_datastore]"
  ]
}
```

### stop_machine
Stops the local machine in ArcGIS Server's site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://domain.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::stop_machine]"
  ]
}
```

### stop_portal
Stops Portal for ArcGIS on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::stop_portal]"
  ]
}
```

### stop_server
Stops ArcGIS Server on the machine.

Attributes used by the recipe:
```JSON
{
  "run_list": [
    "recipe[arcgis-enterprise::stop_server]"
  ]
}
```

### system
Creates arcgis user account, includes 'hosts' recipe. On Linux the recipe also sets process and file limits for the user account to 25059 and 65535 respectively to meet the requirements of ArcGIS Enterprise setups.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "run_as_user": "arcgis",
    "run_as_password": "Pa$$w0rdPa$$w0rd",
    "hosts": {
      "domain.com": "12.34.56.78",
      "local.com": ""
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::system]"
  ]
}
```

`node['arcgis']['run_as_password']` attribute is not required on Linux.

### unfederate_server
Unfederates an ArcGIS Server from Portal for ArcGIS.

> Caution: Unfederating a server site has several significant consequences and should not be done as part of routine troubleshooting. It is an act that is not easily undone and may have irreversible consequences. Only unfederate a site if you have a clear understanding of the impact. See [Administer a federated server](https://enterprise.arcgis.com/en/portal/latest/administer/windows/administer-a-federated-server.htm) for more details.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "web_context_url": "https://domain.com/server"
    },
    "portal": {
      "private_url": "https://portal.domain.com:7443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::unfederate_server]"
  ]
}
```

### unregister_machine
Unregisters the local machine from the ArcGIS Server's site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://domain.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::unregister_machine]"
  ]
}
```

### unregister_machines
Unregisters from the ArcGIS Server site all the server machines except for the local.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://domain.com:6443/arcgis",
      "admin_username": "admin",
      "admin_password": "changeit",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::unregister_machines]"
  ]
}
```

### unregister_server_wa
Unregisters all ArcGIS Web Adaptors from ArcGIS Server Site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "use_join_site_tool": false,
      "url": "https://SERVER:6443/arcgis",
      "install_dir": "C:\\Program Files\\ArcGIS\\Server",
      "admin_username": "siteadmin",
      "admin_password": "change.it"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::unregister_server_wa]"
  ]
}
```

### unregister_stopped_machines
Unregisters stopped machines that are in an ArcGIS Server Site.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "server": {
      "url": "https://SERVER:6443/arcgis",
      "admin_username": "siteadmin",
      "admin_password": "change.it"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::unregister_stopped_machines]"
  ]
}
```

### webstyles

Installs ArcGIS WebStyles.

Attributes used by the recipe:

```JSON
{
  "arcgis": {
   "version":"10.9",
    "webstyles": {
      "setup":"C:\\ArcGIS\\10.9\\Setups\\ArcGIS 10.9\\ArcGISWebStyles\\Setup.exe"
    }
  },
  "run_list": [
    "recipe[arcgis-enterprise::webstyles]"
  ]
}
```
