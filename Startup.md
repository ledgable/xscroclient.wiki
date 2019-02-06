# Starting up XSCRO

XSCRO requires a chain and device to be defined via Ledgable (https://www.ledgable.com) - From this process you will require the DEVICEID and PIN code to start an instance of the service

To start the service at the command prompt (in the xscro directory) type

`python3 srv.py -d DEVICEID -p PINCODE -o 8080 --debug`

Pressing CONTROL-C will terminate the service

This will start an instance of the service with the information to connect to Ledgable and download the configuration. Note that you require to send an email to connect@xscro.com providing your USERNAME, DEVICEID and CHAINID of the system to run XSCRO's datanode service

`DEVICEID = 12345`
`CHAINID = 56789`
`USERNAME = joebloggs`

For security reasons, these details are required to sent via email

Note you require an active DATANODE with either a yearly or ENTERPRISE subscription

Shortly after receipt, the CHAIN will then be updated with the record definitions for XSCRO_TRANSACTION and XSCRO_TRANSACTION_ACK - You will then receive a confirmation email that the action has been performed

After such, restart the service (CONTROL-C to terminate) and the configuration will be activated for the datanode

