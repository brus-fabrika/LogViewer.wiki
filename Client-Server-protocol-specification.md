Server passive in this communication - it listens to the commands from the connected clients and reacts appropriately to those commands. Initiator is always a client.

```StartListenInstance(Id)``` - client send this command to server to start listen to defined lxp instance. On receiving this command server should:
- select the last active log file for the pointed lxp instance
- start watching it and pool client on updates

```StartListenFile(Path)``` - client send this command to server to start listen to defined file. On receiving this command server should:
- start watching defined file and pool client on updates

```GetInstanceList()``` - get from server the current instances list with the files, connected to them

```GetFile(FilePath)``` - get the current state of a file (without tailing it, just all current log entries)

```StopListen()``` - disallow server to send updates on the connected file (how to continue?..)