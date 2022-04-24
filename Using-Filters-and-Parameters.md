# What are filters and parameters?

When you run a command like `Get-DattoDevice`, you might want to see devices in all Datto accounts, or you might just want to get details about a specific event. In order to do that, you need to either filter your search or add parameters that tells the Datto's API what data to give you.

Sticking with `Get-DattoDevice`, the following parameters are supported:
> *Formatted to help with reading*

```posh
    Get-DattoDevice [-showHiddenDevices <String>] [-showChildResellerDevices <String>] [-page <Int64>] [-pageSize <Int32>] [<CommonParameters>]

    Get-DattoDevice -serialNumber <String> [<CommonParameters>]
```

<details>
<summary>Example Response Body:</summary>

```json
        {
        "pagination": {
            "page": 0,
            "perPage": 0,
            "totalPages": 0,
            "count": 0
        },
        "items": [
            {
                "serialNumber": "string",
                "name": "string",
                "model": "string",
                "lastSeenDate": "string",
                "clientCompanyName": "string",
                "hidden": true,
                "servicePlan": "string",
                "registrationDate": "string",
                "servicePeriod": "string",
                "warrantyExpire": "string",
                "localStorageUsed": {
                    "size": 0,
                    "units": "string"
                },
                "localStorageAvailable": {
                    "size": 0,
                    "units": "string"
                },
                "offsiteStorageUsed": {
                    "size": 0,
                    "units": "string"
                },
                "internalIP": "string",
                "activeTickets": 0,
                "resellerCompanyName": "string",
                "agentCount": 0,
                "shareCount": 0,
                "alertCount": 5,
                "uptime": 0,
                "remoteWebUrl": "string"
                }
            ]
        }
```

</details>
<br>

As an example let's say we would like to find certain Datto devices with the following requirements:

  1. I only want to get a Datto device whose serialNumber is 12345

To accomplish this request you would run the following command:

> See the *Example Response Body* above for example fields.

```posh
Get-DattoDevice -serialNumber 12345
```

This command will a single Datto BCDR with the  serialNumber of 12345

<br>

As another example let's say we would like to find all Datto devices with the following requirements:

  1. I want to get all Datto BCDR devices, but not any hidden Datto devices and I only want to see the first 10 results

To accomplish this request you would run the following command:

```posh
Get-DattoDevice -showHiddenDevices 0 -page 1 -pageSize 10
```

This command will show any registered Datto BCDR devices that are not hidden and will only show the first 10 results.

---

## Parameter Breakdown

Now let's break down each parameter from the command above in detail:
> See the *Example Response Body* above for example fields.

- `-serialNumber 12345`
    - Defines the device's serial number
    - The parameter is mandatory if you want to get a specific device.

- `-showHiddenDevices 0`
    - Whether hidden devices should be included in your results
    - Acceptable values are:
        - '0', '1'
    - By default '1' is returned by the API which shows hidden devices.

- `-page 1`
    - Defines the page number to return.
    - The default value is 1

- `-pageSize 10`
    - Defines the amount of items to return with each page.
    - The default value is 100


# What parameters are supported?

You can find the parameters that any command offers by utilizing PowerShell's built-in `Get-Help <function name>` cmdlet.
- Each function also includes detailed help comments as well as command & JSON body examples.
- For a list of commands available with this module, run `Get-Commands -module DattoAPI`.


```posh
Get-Help Get-DattoDevice
Get-Help Get-DattoDevice -Full
```

---

For the most part, all parameters that are listed in Datto's API documentation are respected. There were some modifications to parameter names to help provided a better user experience but for the most part, this PowerShell wrapper and its parameters are as close to a 1:1 match as I could get it.
<br><br>
 For more info on what these parameters are, check [here](https://portal.dattobackup.com/integrations/xml) *[ Requires a login ]*.