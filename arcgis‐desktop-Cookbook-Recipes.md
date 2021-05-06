*arcgis-desktop* cookbook is used to install and configure ArcGIS Desktop and ArcGIS License Manager.

Brief descriptions of arcgis-desktop cookbook recipes along with cookbook attributes are available at [README.md](https://devtopia.esri.com/WebGIS/arcgis-automation/tree/master/cookbooks/arcgis-desktop/README.md). This page provides  more detailed descriptions of the recipes and specifies attributes used by each recipe.

Some cookbook attributes are not used directly by the recipes but used to set the default values for other attributes. For example, node['arcgis']['version'] attribute affects default values of node['arcgis']['...']['product_code'] attributes.

### default
Installs and configures ArcGIS Desktop.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.8.1",
    "desktop": {
      "setup": "C:\\ArcGIS\\10.8.1\\Desktop\\Setup.exe",
      "install_dir": "C:\\Program Files (x86)\\ArcGIS",
      "authorization_file": "C:\\ArcGIS\\10.8\\Authorization_Files\\DTBasic.prvc",
      "authorization_file_version": "10.8",
      "install_features": "ALL",
      "software_class": "Viewer",
      "seat_preference": "Fixed",
      "desktop_config": true,
      "modifyflexdacl": false
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list":[
    "recipe[arcgis-desktop]"
  ]
}
```
:exclamation: Software authorization for ArcGIS Desktop is only supported by the cookbook when "seat_preference" attribute value is "Fixed".

:grey_exclamation: Chef cookbook [ms_dotnet](https://supermarket.chef.io/cookbooks/ms_dotnet/) could be used to install .Net Framework version required by ArcGIS for Desktop. 

For example:
```JSON
{
  "ms_dotnet" : {
    "v4" : {
      "version" : "4.5.1"
    }
  },
  "run_list":[
    "recipe[ms_dotnet::ms_dotnet4]"
  ]
}
```

### licensemanager
Installs and configures ArcGIS License Manager.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "run_as_user": "arcgis",
    "repository": {
       "archives": "C:\\Software\\Esri",
       "setups": "C:\\Software\\Setups" 
    },
    "licensemanager": {
      "version": "2020.1",
      "setup_archive": "C:\\Software\\Esri\\ArcGIS_License_Manager_Windows_2020_1_176572.exe",
      "setup": "C:\\Software\\Setups\\License Manager 2020.1\\LicenseManager\\Setup.exe",
      "install_dir": "C:\\Program Files (x86)\\ArcGIS"
    },
    "python": {
      "install_dir": "C:\\Python27"
    }
  },
  "run_list":[
    "recipe[arcgis-desktop::licensemanager]"
  ]
}
```

:grey_exclamation: run_as_user attribute is ignored on windows.

### lp-install
Installs and configures language packs for ArcGIS for Desktop and ArcGIS License Manager.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.8.1",
    "desktop": {
      "lp-setup": "C:\\ArcGIS\\10.8.1\\Desktop\\Japanese\\Setup.exe"
    },
    "licensemanager": {
      "lp-setup": "C:\\ArcGIS\\10.8.1\\LicenseManager\\Japanese\\Setup.exe"
    }
  },
  "run_list":[
    "recipe[arcgis-desktop::lp-install]"
  ]
}
```

:exclamation: Currently lp-install recipe is supported on windows only.

### uninstall
Uninstalls ArcGIS Desktop and ArcGIS License Manager of the specified ArcGIS version.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "version": "10.8.1",
    "run_as_user": "arcgis",
    "desktop": {
      "install_dir": "C:\\Program Files (x86)\\ArcGIS"
    },
    "licensemanager": {
      "install_dir": "C:\\Program Files (x86)\\ArcGIS"
    }
  },
  "run_list":[
    "recipe[arcgis-desktop::uninstall]"
  ]
}
```

:grey_exclamation: run_as_user attribute is ignored on windows.