## Kick a single Client from the Channel
```c#
// Variables
uint clientId = 0; // clientid of the client you want to kick
string message = "haha I have kicked you :P"; // Kick Message
string host = "ts.teamspeak.com"; // hostname or IP of your server
ushort port = 10011; // thats the query port for teamspeak
string username = "web"; // the query client username
string password = "123456"; // the query client password

// Connect to Teamspeak via Query
QueryRunner queryRunner = new QueryRunner(new SyncTcpDispatcher(host, port)); // connect
queryRunner.Login(username, password); // login
queryRunner.SelectVirtualServerById(1); // use virtual server with id 1

// Kick the client from server
queryRunner.KickClient(clientId, KickReason.Channel, message);
```

## Kick a single Client from the Server
```c#
// Variables
uint clientId = 0; // clientid of the client you want to kick
string message = "haha I have kicked you :P"; // Kick Message
string host = "ts.teamspeak.com"; // hostname or IP of your server
ushort port = 10011; // thats the query port for teamspeak
string username = "web"; // the query client username
string password = "123456"; // the query client password

// Connect to Teamspeak via Query
QueryRunner queryRunner = new QueryRunner(new SyncTcpDispatcher(host, port)); // connect
queryRunner.Login(username, password); // login
queryRunner.SelectVirtualServerById(1); // use virtual server with id 1

// Kick the client from server
queryRunner.KickClient(clientId, KickReason.Server, message);
```