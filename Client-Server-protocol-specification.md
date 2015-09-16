Basic workflow of logging server operation is as follow:

1. On very start server creates the socket to listen for client connections
2. After socket creation server will scan the log files folder to create a list of instances and their files
3. Except above points server will do nothing until at least one client connection established
4. As soon as client connected, server will start tailing files of instances and will send ALL new logs from that instances to client