# How to set up a Client
In this tutorial we will go through the spacegame.client.DebuggerClient code to show how to set up your client to connect with the server. It would be helpful to read the code in DebuggerClient and see how it all works together.
##Required references and imports
You will either need to reference the GameClient project or the GameClient.jar file in the Lib folder. Classes imported will be in the packages spacegame.map and spacegame.client.
##Initializing Client and Protocols
Create a Client, ProtocolAggregator, and any other protocols you would like to use. You will want to implement AbstractProtocol if you want to make your own protocol, however, that is probably unnecessary. Here is the code in DebuggerClient that does this (surrounded in a try-catch for IOExceptions):

	Client client = new Client(ipaddress, PORT);
	BasicProtocol basic = new BasicProtocol(client);
	SerialProtocol serial = new SerialProtocol(client);
	aggregator = new ProtocolAggregator(client);
	aggregator.addProtocol(basic);
	aggregator.addProtocol(serial);
	
	clientThread = new Thread(client);
	clientThread.start();
	protocolThread = new Thread(aggregator);
	protocolThread.start();
 