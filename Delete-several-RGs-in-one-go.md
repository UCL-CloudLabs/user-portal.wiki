Deleting RGs is a bit painful from the portal. It can be sped up with the Azure CLI a bit. 

To list all machines your user has access to (see [note below](#working-with-multiple-subscriptions) when working with multiple subscriptions):

```
az group list 
```

Returns:

```
[
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/CloudLabs",
    "location": "uksouth",
    "managedBy": null,
    "name": "CloudLabs",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": null
  },
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/CloudLabs-Staging",
    "location": "uksouth",
    "managedBy": null,
    "name": "CloudLabs-Staging",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": null
  },
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/criticalcare-RG",
    "location": "ukwest",
    "managedBy": null,
    "name": "criticalcare-RG",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": {}
  },
...
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/uclwhitecloud115orangebrook4a40rg",
    "location": "ukwest",
    "managedBy": null,
    "name": "uclwhitecloud115orangebrook4a40rg",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": {}
  },
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/uclwhitedawn598namelessglade7475rg",
    "location": "ukwest",
    "managedBy": null,
    "name": "uclwhitedawn598namelessglade7475rg",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": {}
  },
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/uclwhitewind468redfrost6f4drg",
    "location": "ukwest",
    "managedBy": null,
    "name": "uclwhitewind468redfrost6f4drg",
    "properties": {
      "provisioningState": "Succeeded"
    },
    "tags": {}
  },
  {
    "id": "/subscriptions/962877a6-abbd-4d1f-93e2-3d8094dc6682/resourceGroups/uclwintermode790autumnbutterfly80f5rg",
    "location": "ukwest",
    "managedBy": null,
    "name": "uclwintermode790autumnbutterfly80f5rg",
    "properties": {
      "provisioningState": "Deleting"
    },
    "tags": {}
  }
]
```

This can be filtered using JMESpath - See http://jmespath.org. Since we know all the machines created by CloudLabs tests start with "ucl", we can do this to print them out, filter and display output as tsv:

```
az group list --query "[?starts_with(name,'ucl')].name" -o tsv
```

Returns:

```
uclbillowingmeadow013darkcell7407rg
uclbitterunion664autumnsaladd03frg
uclblacksnow911stillsmokea4c6rg
uclboldmouse741bittershadowb227rg
uclcoldrain603wanderingrice5758rg
...
uclwanderinghaze775lingeringhalle110rg
uclweatheredsnow068tightsalad2f2brg
uclwhitecloud115orangebrook4a40rg
uclwhitedawn598namelessglade7475rg
uclwhitewind468redfrost6f4drg
```


Then just use some bash magic to delete them all:

```bash
for rg in `az group list --query "[?starts_with(name,'ucl')].name" -o tsv`
do
    az group delete --yes --no-wait --name $rg
done
```


### Working with multiple subscriptions
The commands listed above will list, delete etc the resource groups within a single subscription. To see which subscriptions are available, run `az account list`. This will return something like:
```
[
  {
    "cloudName": "AzureCloud",
    "id": "64000dc3-4bc5-402a-b303-f61c76d5b5d2",
    "isDefault": false,
    "name": "CloudLabs Use Cases (Azure in Open)",
    "state": "Enabled",
    "tenantId": "1faf88fe-a998-4c5b-93c9-210a11d9a5c2",
    "user": {
      "name": "cceaaag@ucl.ac.uk",
      "type": "user"
    }
  },
  {
    "cloudName": "AzureCloud",
    "id": "9a8485bc-3157-45d3-b80f-28738849faae",
    "isDefault": true,
    "name": "CloudLabs Development (Azure in Open)",
    "state": "Enabled",
    "tenantId": "1faf88fe-a998-4c5b-93c9-210a11d9a5c2",
    "user": {
      "name": "cceaaag@ucl.ac.uk",
      "type": "user"
    }
  }
]
```
where the currently selected subscription has `"isDefault": true` (this can also be checked with `az account show`). To select another subscription on which to perform operations, use `az account set -s <subscription name or ID>`. More information can be found [here](https://docs.microsoft.com/en-us/azure/azure-resource-manager/xplat-cli-azure-resource-manager#set-subscription).