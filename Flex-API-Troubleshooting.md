# Flex License Expired

If DNA is now no longer showing expired, then the process is:
DNADrvr32 recognizes the new license information, then when the Flex services start-up this is the process of updating that file above from the Flex cache.

Flex Relay talks to DNADrvr32, gets the updated license information then creates that .dat file and then the all the Flex services (API/Identity/MQTT) will see that. That enables users to login to the API/Web UI, Identity and MQTT services.

So, the only option I see is they need to stop the relay service via the services. 

Open an admin command window, goto the Relay service folder
cd C:\Program Files\Flex\Relay\
C:\Program Files\Flex\Relay\OpenOptions.Flex.Relay.exe stop
(stops the running service manually)
C:\Program Files\Flex\Relay\OpenOptions.Flex.Relay.exe
(runs the service in an debug mode and dumps out all the information via the command window.
 
Flex Relay

Example of running the commands 
<img width="624" height="361" alt="img1" src="https://github.com/user-attachments/assets/f794cdfb-1309-4f6d-b727-6c0e9ab21617" />

Example of successful startup of Relay Service
<img width="624" height="444" alt="img2" src="https://github.com/user-attachments/assets/a7de46f0-55e5-49c6-b388-356a78c8dbf5" />


Flex API

C:\Program Files\Flex\API\OpenOptions.Flex.exe stop
C:\Program Files\Flex\API\OpenOptions.Flex.exe


Example of successful startup of Flex API/WebUI Service
<img width="624" height="481" alt="img3" src="https://github.com/user-attachments/assets/e29e9f49-3757-41f1-9b01-4d55ccd0f93e" />

 

Flex Identity
C:\Program Files\Flex\Identity\OpenOptions.Flex.Identity.exe stop
C:\Program Files\Flex\ Identity \OpenOptions.Flex.Identity.exe

Example of successful startup of Identity Service 
<img width="624" height="438" alt="img4" src="https://github.com/user-attachments/assets/1534d27f-fc4a-4b3b-8747-d9e076ce871e" />



If nothing is seen in any of those terminals running at the same time while trying to access the Web UI then the logging may need to be turned up for each service, temporarily and re-run the test. 

Provide screenshots or copy the text from the Relay, Identity and API command windows for review.


# Flex API Database Errors

Check Connection string for Flex API Settings.json

`Microsoft.Data.SqlClient.SqlException (0x80131904): A network-related or instance-specific error occurred while establishing a connection to SQL Server. The server was not found or was not accessible. Verify that the instance name is correct and that SQL Server is configured to allow remote connections. (provider: Named Pipes Provider, error: 40 - Could not open a connection to SQL Server)`

<img width="1565" height="246" alt="error1" src="https://github.com/user-attachments/assets/af114ac7-3b6a-4201-99c1-e46838a96c93" />

# Flex retrieving Maximum size of Card Number

<img width="1602" height="435" alt="error2" src="https://github.com/user-attachments/assets/085290b6-dda9-4f52-9888-970ffb24b544" />


# Flex missing servces

C:\Program Files\Flex\API>OpenOptions.Flex.exe install -username .\??? -password ???
Or 
C:\Program Files\Flex\API>OpenOptions.Flex.exe install –localsystem
Then type is the service account needed.

 
<img width="685" height="72" alt="step1" src="https://github.com/user-attachments/assets/2e810fe6-6bea-47dc-b166-c1ac0542313d" />
<br>
<img width="148" height="212" alt="step2" src="https://github.com/user-attachments/assets/77581188-bc02-423e-a96f-f96478ce6f4f" />

Do that for each of the services.
 



