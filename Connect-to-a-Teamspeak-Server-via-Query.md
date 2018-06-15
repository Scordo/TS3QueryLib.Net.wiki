## Variables / Parameters
You need 4 variables or parameters. The first one, ```string host``` is the hostname or IP Adress of your TS-Server. The second one `port` is the port for the query. By default it is `10011`. The third variable is the username of your query client, by setting up your teamspeak you will get the default or first query user `serveradmin` with a generated password.
```c#
string host = "ts.teamspeak.com"; // hostname or IP of your server
ushort port = 10011; // thats the query port for teamspeak
string username = "web"; // the query client username
string password = "123456"; // the query client password
```

## How to log in to the server and finally connect
The first line creates a new Query Runner which connects with the hostname and the port to your server. The second line logs the query client in with the above given credentials. And the last line uses the first virtual server which should be the one you created. If you have more than one virtual teamspeak server than the number my change.
```c#
// ... the code before
QueryRunner queryRunner = new QueryRunner(new SyncTcpDispatcher(host, port));
queryRunner.Login(username, password);
queryRunner.SelectVirtualServerById(1);
```

## Final code snippet
```c#
string host = "ts.teamspeak.com"; // hostname or IP of your server
ushort port = 10011; // thats the query port for teamspeak
string username = "web"; // the query client username
string password = "123456"; // the query client password

QueryRunner queryRunner = new QueryRunner(new SyncTcpDispatcher(host, port));
queryRunner.Login(username, password);
queryRunner.SelectVirtualServerById(1);
```