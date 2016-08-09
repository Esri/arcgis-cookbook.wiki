*arcgis-pro* cookbook is used to install and configure ArcGIS Pro.

Brief descriptions of arcgis-pro cookbook recipes along with cookbook attributes are available at [README.md](https://devtopia.esri.com/WebGIS/arcgis-automation/tree/master/cookbooks/arcgis-pro/README.md). This page provides  more detailed descriptions of the recipes and specifies attributes used by each recipe.

### default
Installs and configures ArcGIS Pro.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "pro": {
      "version": "1.2",
      "setup": "C:\\ArcGIS\\Pro\\ArcGISPro.msi",
      "install_dir": "C:\\Program Files\\ArcGIS\\Pro",
      "blockaddins": "#0",
      "allusers": 2
    }
  },
  "run_list": [
    "recipe[arcgis-pro]"
  ]
}
```

### uninstall
Uninstalls ArcGIS Pro of the specified version.

Attributes used by the recipe:
```JSON
{
  "arcgis": {
    "pro": {
      "version": "1.2"
    }
  },
  "run_list":[
    "recipe[arcgis-pro::uninstall]"
  ]
}
```