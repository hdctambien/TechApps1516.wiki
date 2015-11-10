# How to set up a Client
In this tutorial we will go through the spacegame.client.DebuggerClient code to show how to set up your client to connect with the server. It would be helpful to read the code in DebuggerClient and see how it all works together.
##Required references and imports
You will either need to reference the GameClient project or the GameClient.jar file in the Lib folder. Classes imported will be in the packages spacegame.map and spacegame.client.
##Initializing Client and Protocols
Create a Client, ProtocolAggregator, and any other protocols you would like to use. Also start Threads with the Client and ProtocolAggregator, which both implement Runnable. You will want to implement AbstractProtocol if you want to make your own protocol, however, that is probably unnecessary. Here is the code in DebuggerClient that does this (surrounded in a try-catch for IOExceptions):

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
 
##Setting basic information about your client
Next, tell the server your client's name, job, and, for convenience, ship. You may prompt your user for a name. (Example: name="George", job="DebuggerClient", ship="Ship.1"). For DebuggerClient, the name is obtained from the user and the string SHIP_NAME is defined `public static final String SHIP_NAME="Ship.1";` In DebuggerClient, the code looks like this:

	//Basic name and job setup
	client.sendMessage("set name "+name);			
	client.sendMessage("set job DebuggerClient");
	client.sendMessage("set ship "+SHIP_NAME);

##Obtaining and deserializing a GameMap, setting up additional map protocols
Ask for a map from the server by sending the message "get map" (client.sendMessage() sends messages to the server). Then deserialize the map obtained by your SerialProtocol and create a ClientUpdater (which updates the map) and MapUpdateProtocol (which schedules changes to the map given from the server). ClientUpdater also implements Runnable and needs to have its own Thread started. The DebuggerClient code is split into two parts (because it has a constructMap() method).

	constructMap(serial, client);
	updater = new ClientUpdater(map);
	MapUpdateProtocol update = new MapUpdateProtocol(client, updater, SHIP_NAME, serial);
	aggregator.addProtocol(update);
	updaterThread = new Thread(updater);
	updaterThread.start();

Here is the definition for construct map (which gets and deserializes the GameMap from the server):

	public static void constructMap(SerialProtocol serial, Client client){
		client.sendMessage("get map");
		System.out.println("Getting Map...");
		while(!serial.hasSerial()){
			try {
				Thread.sleep(100);
			} catch (InterruptedException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
		System.out.println("Building Map...");
		System.out.println("HAS SERIAL: "+serial.hasSerial());
		map = serial.getMapFromSerial();
		System.out.println("Map obtained!");
	}

