Deleting RGs is a bit painful from the portal. It can be sped up with the Azure CLI a bit. 

To list all machines your user has access to:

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
