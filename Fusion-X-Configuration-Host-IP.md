

 

 

<h2>Settings Json  </h2>
C:\Users\Public\Documents\Open Options, Inc\Flex\settings.json


 
![image](https://github.com/user-attachments/assets/aa3b3599-6eec-46fa-aa6a-f176f68e464f)



```
{ 
    "urls": "http://10.0.231.139:80", 
    "ConnectionStrings": { 
        "DefaultConnection": "Data Source=VM-ENG-SQLSVR20\\MSSQL2019;Initial Catalog=DNAFusion;Integrated Security=true;MultipleActiveResultSets=true;Encrypt=false;Trust Server Certificate=true;Trusted_Connection=True;" 
    }, 
    "mqtt": { 
        "Transport": "Tcp", 
        "Host": "localhost" 
    }, 
    "authority": { 
        "url": "http://10.0.231.139/identity" 
    }, 
    "SmartInspect": { 
        "Level": "Debug", 
        "Pipe": { 
            "Reconnect": { 
                "Enabled": true, 
                "Interval": "1s" 
            } 
        } 
    }, 
    "Audit": { 
        "LogLevel": "Medium" 
    }, 
    "Logging": { 
        "IncludeScopes": false, 
        "LogLevel": { 
            "Default": "Error", 
            "System": "Error", 
            "Microsoft": "Error", 
            "Microsoft.AspNetCore": "None", 
            "Flex.UI": "None", 
            "Engine": "Error", 
            "CorrelationId": "Warning" 
        } 
    } 
} 

```
<h2>Identity Settings Json </h2>

C:\Users\Public\Documents\Open Options, Inc\Flex\identity.settings.json
 
![image](https://github.com/user-attachments/assets/b7289523-2b47-4690-b01e-e8136f7ef9c9)


```
{ 
    "SmartInspect": { 
        "Level": "Debug", 
        "Pipe": { 
            "Reconnect": { 
                "Enabled": true, 
                "Interval": "1s" 
            } 
        } 
    }, 
    "claim": { 
        "includeRights": false 
    }, 
    "RedirectUris": [ ] 
}
```


