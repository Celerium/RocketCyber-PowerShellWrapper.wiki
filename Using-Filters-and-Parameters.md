# What are filters and parameters?

When you run a command like `Get-RocketCyberEvents`, you might want to see events in a RocketCyber account, or you might just want to get details about a specific event. In order to do that, you need to either filter your search or add parameters that tells the RocketCyber's API what data to give you.

Sticking with `Get-RocketCyberEvents`, the following parameters are supported:
> *Formatted to help with reading*
```posh
    Get-RocketCyberEvents   -id <Int64> [-startDate <DateTime>] [-endDate <DateTime>]
                            [-filterBy <String>] [-filterValue<String>]
                            [-sortBy <String>] [-orderBy <String>]
                            [-pageNumber <Int64>] [-pageSize <Int32>] [<CommonParameters>]
```
<details>
<summary>Example Response Body:</summary>

```json
        {
            "totalCount": 1,
            "currentPage": 1,
            "totalPages": 1,
            "dataCount": 1,
            "data": [
                {
                "app_id": 1,
                "device_id": null,
                "verdict": 3,
                "detection_date": "2001-12-12T22:52:59.000Z",
                "value": "Ohio, US",
                "value_type": "SignInLocation",
                "details": {
                    "type": "signin",
                    "source": "source",
                    "msgraph": {
                    "correlationId": "id1234"
                    },
                    "priority": 1,
                    "attributes": {
                    "user": {
                        "name": "John Doe",
                        "loginAttempt": "Failure",
                        "principalName": "jdhardee@example.com"
                    },
                    "location": {
                        "city": "London",
                        "state": "Ohio",
                        "source": "",
                        "latitude": 4.91006,
                        "longitude": 111.0802,
                        "ip_address": "192.168.0.254",
                        "threatsFound": [],
                        "countryOrRegion": "US"
                    },
                    "device_detail": {
                        "browser": "",
                        "appDisplayName": "Office 365 Exchange Online",
                        "operatingSystem": ""
                    },
                    "threat_detail": {
                        "riskState": "none",
                        "detections": 0,
                        "riskDetail": "none",
                        "riskLevelAggregated": "none",
                        "riskLevelDuringSignIn": "none",
                        "conditionalAccessStatus": "notApplied",
                        "appliedConditionalAccessPolicies": []
                    }
                    }
                },
                "created_at": "2001-12-12T23:05:46.508Z",
                "updated_at": "2001-12-12T23:05:46.508Z",
                "customer_id": 123456,
                "account_path": "1234.5678",
                "incident_id": 654321
                }
            ]
        }
```

</details>
<br>

As an example let's say we would like to find certain RocketCyber events with the following requirements:
  1. I only want to get events whose incidentId is 3
  2. Any returned data should be sorted by detectionDate and returned in ascending order

To accomplish this request you would run the following command:

> See the *Example Response Body* above for example fields.
```posh
Get-RocketCyberEvents -filterBy incidentId -filterValue 1 -sortBy detectionDate -orderBy asc
```

This command will return the first 1000 events whose incidentId is 3 and the data that is returned will be sorted by detectionDate in ascending order.



---
## Parameter Breakdown

Now let's break down each parameter from the command above in detail:
> See the *Example Response Body* above for example fields.
  - `-filterBy`
    - This parameter lets you define what field you would like to filter by.
    - There are multiple options to select what to filter by.
      - appId
      - deviceId
      - incidentId
      - verdict
    - If you do not define this parameter then `nothing` is used

  - `-filterValue`
    - This parameter lets you filter by a specific value that may be in the filterBy parameter.
    - If you do not define this parameter then `nothing` is used

  - `-sortBy`
    - This parameter lets you define what field you would like to sort by.
    - There are multiple options to select what to sort by.
      - appId
      - deviceId
      - incidentId
      - verdict
      - detectionDate
      - createdDate
    - If you do not define this parameter then `detectionDate` is used
  - `-orderBy`
    - This parameter lets you order the returned data by either an ascending or descending order.
    - There are multiple options to select what to order by.
      - asc
      - desc
    - If you do not define this parameter then `desc` is used



# What parameters are supported?

You can find the parameters that any command offers by utilizing PowerShell's built-in `Get-Help <function name>` cmdlet.
  - Each function also includes detailed help comments as well as command & JSON body examples.
  - For a list of commands available with this module, run `Get-Commands -module RocketCyberAPI`.


```posh
Get-Help Get-RocketCyberEvents
Get-Help Get-RocketCyberEvents -Full
```

---

For the most part, all parameters that are listed in RocketCyber's API documentation are respected. There were some modifications to parameter names to help provided a better user experience but for the most part, this PowerShell wrapper and its parameters are as close to a 1:1 match as I could get it.
<br><br>
 For more info on what these parameters are, check out https://api-doc.rocketcyber.com