<h2>Create Cloudflare Tunnel</h2>

![image](https://github.com/user-attachments/assets/1c390ccf-f220-4dac-bcf6-151e62e6b79e)



![image](https://github.com/user-attachments/assets/6127bc46-30ce-4336-8339-13117c668020)


<h2>Download & Install Cloudflare Tunnel</h2>


![image](https://github.com/user-attachments/assets/be57d751-a028-4659-bc38-0c3b490eb62b)


![image](https://github.com/user-attachments/assets/13dd7218-f031-49bf-bf5f-eed8a2d39286)


![image](https://github.com/user-attachments/assets/38a34d08-b871-4794-bf96-6f9e36c6e437)

<h2>Configure Cloudflare Tunnel w Host IP</h2>

![image](https://github.com/user-attachments/assets/1356dd8c-837c-44c4-84be-a939b0a6c90d)

<h2>Confirm Cloudflare Tunnel Status</h2>

![image](https://github.com/user-attachments/assets/9df695f2-165b-4bb5-b59c-6b0defdbf1ac)


<h2>Settings Json  </h2>
C:\Users\Public\Documents\Open Options, Inc\Flex\settings.json

![image](https://github.com/user-attachments/assets/fa65f05e-df4a-42dd-aa09-5a87ccf3c142)


```
{
    "urls": "http://HOSTIP:80",
    "ConnectionStrings": {
        "DefaultConnection": "Data Source=SERVERNAME\\SQLINSTANCE;Initial Catalog=SQLDATABASE;Integrated Security=true;MultipleActiveResultSets=true;Encrypt=false;Trust Server Certificate=true;Trusted_Connection=True;"
    },
    "mqtt": {
        "Transport": "Tcp",
        "Host": "localhost"
    },
    "authority": {
        "url": "https://CLOUDFLAREURL/identity",
      "uris":"http://HOSTIP",
      "validateCertificate": "False",
      "dynamic": true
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

![image](https://github.com/user-attachments/assets/d304ab99-773c-4729-abd2-42b9c2228e0a)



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
    "RedirectUris": [ "https://CLOUDFLAREURL" ]
}

```

<h2>Test Cloudflare URL</h2>

![image](https://github.com/user-attachments/assets/977720b6-ccd2-4c62-ae08-ce269f782f3d)

