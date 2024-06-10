Starting with Flex V2.3, you can publish an MQTT topic of `flex/who/is`. The Flex services will then reply with a `flex/who/iam` that displays what Flex services are on that machine with version number and listening IP address.


Example using MQTT explorer to send topic:
![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/40eaa98c-57be-453e-9728-14021ac03db0)


Example `flex/who/iam` response:
![image](https://github.com/acresecurity/oo-flex-api-samples/assets/2382302/e7065955-6af2-4889-b9fe-f8a01398cb50)