_** Important **_
 
Before creating an Identity Client, make sure you can log in to the web interface first. This confirms the API is running, is licensed, and has proper permissions for the DNAFUsion database. This requires setting up the bindings and data connection string in the settings.json.

***

You will need a client ID and client secret in order to get started using the sample code. 

## Flex Identity Client

You can create your own Identity client by going to your Identity server, or by using the supplied test site here.

[Identity Server Client Configuration](https://flex.ooaccess.com/identity/Configuration/Clients)

To begin, press the **ADD CLIENT** button in the top left.

**If ADD CLIENT is missing, your DNAFusion is not licensed for the Flex API. Contact your RSM or Inside Sales.

![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/7ab6e1f9-fa7f-4289-b52f-746b2ca0ced5)

Enter a ClientID and Client Name that would like to use. The Client Name is used for logging and informational purposes. That is also what is displayed in the events and auditing. 

Select **Native Application - Mobile/Desktop** for the authentication flow 

![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/cf03b88e-dafd-4ad6-8d38-95caf83b7957)

Press **SAVE CLIENT** 

## Scopes

Next, in the Basics tab, select all of the available scopes.

![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/2e0a4db8-0676-403c-a768-b5bfd3480b59)

***Note: Depending on the Authorization Type, you may need to select 1 or both of these grant types

![image](https://github.com/user-attachments/assets/6d9d6632-9289-4a46-b29f-6d9dd92e10be)


## Localhost Redirect URL Validation

We support localhost as a valid redirect URL and a random port. In order for this to work, you must enable **Require Pkce**, enable **Allow Offline Access**, and supply http://127.0.0.1 as a redirect URL.

![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/4069b781-7b00-4c5c-88bb-e93ba6de36db)

Be sure to press the **SAVE CLIENT** button.

## Client Secrets

Pressing the **MANAGE CLIENT SECRETS** button will bring you to another page where you can enter a value to use as your client secret. Do not lose this value, otherwise, you will have to recreate another one.

![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/c5dea392-3ebf-418a-ac27-abe004ea8877)

## Visual Studio/VSCode App Settings
Each project has its own appsettings.json file that will need to be supplied with your new information.

```json
{
  "FlexApi": {
    "Api": "https://flextest.ooaccess.net",
    "Authority": "https://flextest.ooaccess.net/identity",
    "ClientId": "<YOUR CLIENT ID>",
    "ClientSecret": "<YOUR CLIENT SECRET>",

    "Mqtt": {
      // TCP
      //"Transport": "tcp",
      //"Host": "flextest.ooaccess.net"

      // WebSocket
      "TlsVersion": "Tls12",
      "Transport": "WebSocket",
      "Host": "wss://flextest.ooaccess.net/mqtt"
    }
  }
}
```


## CURL Example 

Example CURL command using client credentials to retrieve a bearer token.


```
curl -v -X POST https://flex.ooaccess.com/identity/connect/token   -d "client_id=SampleTest&client_secret=MysampleSecret&grant_type=client_credentials" 
```
*** CURL cmd example requires client_credentials grant type


Have fun!