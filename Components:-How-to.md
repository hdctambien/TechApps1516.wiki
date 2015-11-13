# How to make your own Component

Components are objects used to provide variables and functionality to entities. Entities can have as many components as they need. An example of a Component is the PositionComponent, with posX and posY variables. All components are subclasses of the class 'Component', which provides some standard functionality for all components. For components to be available to all clients and the server, they need to be placed in the project folder 'GameClient'. So far, all components have been placed in the package 'spacegame.map.components'. For every independent piece of functionality an Entity could have, it should have a component. Do not combine multiple pieces of unrelated variables and functionality into one component. An example of this is the PowerComponent and PhysicsComponent. Imagine that they were combined into one component, the PhysicsAndPowerComponent for the original purpose of including them in an Entity representing a ship. While an Entity representing a ship would need both power and physics, another developer wants to make an asteroid entity with physics behavior and adds a PhysicsAndPowerComponent. This component gives their asteroid a ton of power variables and methods it doesn't need, because asteroids don't have power systems. Combining the needs of two components into reduces entities' modularity and increases bloat and debugging complexity (any bug in power would effect physics and vica versa). Initially in this repository, HeadingComponent was part of PhysicsComponent, but it was split off because stationary entities might want to be oriented a certain way (heading) but don't need to be able to move (physics). In this how-to guide, we will use the PhysicsComponent class to illustrate all pieces required for a basic component.

**It is very important that you DO NOT name your variables with the same names as others. I just fixed a bug with heading not being set correctly. The root cause was when we took it out of the PhysicsComponent we neglected to remove it from the hasVariable() method. Thus, the entity would tell the PhysicsComponent to set heading (which it didn't have) and skip HeadingComponent. Make sure no two variables in different components are referred to with the same name. Have specific but concise names.**

## Step 1, Create the class
Create a class that extends the superclass 'Component'. Your constructor shouldn't need any arguments.

    package spacegame.map.components;
    import spacegame.map.Entity;
    public class PhysicsComponent extends Component
    {
        public PhysicsComponent()
        {
        }
    }

##Step 2, Add variables
Add the variables your component needs. PhysicsComponent has xVel, yVel, xAcc, and yAcc for representing the velocity and acceleration of an Entity. Some components, like those that extend UpdateComponent, may not use any variables, and just provide update functionality.

    public class PhysicsComponent extends Component
    {
    	private double xVel;
        private double yVel;
        private double xAcc;
        private double yAcc;
        ...
    }

##Step 3, implement required methods
Component has some abstract methods that it requires you to implement. They are `void sync(Component)`, `Component clone(Entity)`, `boolean hasVariable(String)`, `String getVariable(String)`, `boolean setVariable(String)`, and `String serialize()`. In addition I highly recommended you implement `boolean equals(Object)`.

###3a: Sync
For the Sync method, you need to set all of your component's variable values to the Component you are given. This component should be the same type of component as yours (but don't rely on that). For the PhysicsComponent, the code is:

    public void sync(Component c) 
    {
        c.setVariable("xVel", Double.toString(xVel));
        c.setVariable("yVel", Double.toString(yVel));
        c.setVariable("xAcc", Double.toString(xAcc));
        c.setVariable("yAcc", Double.toString(yAcc));
    }

###3b: Clone
When you clone, first make a new object of your Component's type. Then set all its variables to equal yours. Next, set its entity to the entity given. Finally, return the component you created. The PhysicsComponent code looks like this:

    public Component clone(Entity entity) 
    {
        PhysicsComponent clone = new PhysicsComponent();
        clone.xVel = xVel;
        clone.yVel = yVel;
        clone.xAcc = xAcc;
        clone.yAcc = yAcc;
        clone.setEntity(entity);
        return clone;
    }

###3c: Has Variable
This method indicates whether your component contains a variable with the given variable name. Return true if you have that variable and false otherwise. Here is the PhysicsComponent code:

    public boolean hasVariable(String varname) 
    {
        switch(varname)
        {
            case "velocityX":
            case "velocityY":
            case "heading":
            case "xAcc":
            case "yAcc":
                return true;
            default: return false;
        }
    }

Note that the string variable names aren't necessarily the same as the private variable that PhysicsComponent contains. These variable names were set in our protocol document and the developer who wrote this wrote shorter private variables as a convenience. The fact that acceleration is shorter is because we hadn't depended or specified its names at the time this was written. This may be refactored at a certain point. Just know that the String variable names are whatever it is going to be serialized over the network as and referred to by code wanting to access the variables. It is important to be consistent with the String varnames.

###3d: Get Variable
This method should return the String value of a variable in your component (named by the `String varname`) or null, if you don't have the variable requested. The PhysicsComponent code looks like this:

    public String getVariable(String varname) 
	{
		switch(varname)
		{
			case "velocityX": return Double.toString(xVel);
			case "velocityY": return Double.toString(yVel);
			case "xAcc": return Double.toString(xAcc);
			case "yAcc": return Double.toString(yAcc);
			default: return null;
		}
	}

###3e: Set Variable
This method should set the named variable to the value given by a String. If your variable type isn't a String, you will need to obtain a value for it by parsing the string. Some common parse methods are `Integer.parseInt()` and `Double.parseDouble()` If you have the variable and successfully set it to a new value, return true, otherwise, return false. Don't worry about catching exceptions from parsing a value, just let them bubble up to whoever gave the bad input. Here is the PhysicsComponent code for this:

	public boolean setVariable(String varname, String value) 
	{
		switch(varname)
		{
			case "velocityX": xVel = Double.parseDouble(value); return true;
			case "velocityY": yVel = Double.parseDouble(value); return true;
			case "xAcc": xAcc = Double.parseDouble(value); return true;
			case "yAcc": yAcc = Double.parseDouble(value); return true;
			default: return false;
		}
	}

###3f: Serialize
This method returns a String that represents all of the data in your component. It is very important that you format your serial String the right way so that the `Component` superclass can successfully deserialize your component without you having to write special parsing code. Make a string out of each variable and its value in a pattern like "variable:value" with each variable-value pair separated by a space. Then return the String. For the PhysicsComponent, this looks like:

	public String serialize() {
		return "velocityX:"+xVel+" velocityY:"+yVel+" xAcc:"+xAcc+" yAcc:"+yAcc;
	}

###3g: Equals
Have your component return whether it is equal to another Component (of your type). This is the way the PhysicsComponent equals method was implemented:

	public boolean equals(Object obj){
		if(obj instanceof PhysicsComponent){
			boolean equal = true;
			PhysicsComponent p = (PhysicsComponent) obj;
			equal = equal && (xVel == p.xVel);
			equal = equal && (yVel == p.yVel);
			equal = equal && (xAcc == p.xAcc);
			equal = equal && (yAcc == p.yAcc);
			return equal;
		}else{
			return false;
		}
	}

##Step 4, adding update functionality
Now we will add some methods that can be used by an UpdateComponent to update the variables as the game progresses. Note that a subclass of UpdateComponent will have to be written to call these methods. For a physics object, we are concerned with updating the position, velocity, and acceleration of the entity, using the inputs `long timeElapsed` (in nanoseconds) and `double throttle`. In addition, the physics object will ask its entity for  a position component and a heading component, and get the values `posX`, `posY`, and `heading`. The PhysicsComponent is dependant on a PositionComponent and a HeadingComponent to work properly. It uses the method of its superclass `getEntity()` to get the entity it belongs to, and then get component it needs. Your component may have no dependencies, or it might require the variables of another component. UpdateComponents will have ready access to the `long timeElapsed` in the update loop, so you may use it as an argument for any method that requires adjusting variables based on a time amount. The PhysicsComponent uses some constant value fields for its methods. These are the functionality methods in the PhysicsComponent:

	public final double MAX_ACCELERATION = 10; //Pixels / second
	public final double NANO = 1_000_000_000.0;
	//...
	public void move(long timeElapsed) 
	{
		Component position = getEntity().getComponent("Position");
		position.setDouble("posX", position.getDouble("posX") + timeElapsed/(NANO) * xVel );
		position.setDouble("posY", position.getDouble("posY") + timeElapsed/(NANO) * yVel );
	}
	
	public void accelerate(long timeElapsed)
	{
		xVel += timeElapsed/(NANO) * xAcc;
		yVel += timeElapsed/(NANO) * yAcc;
	}
	
	public void throttleAcceleration(double throttle)
	{
		Component head = getEntity().getComponent("Heading");
		double heading = head.getDouble("heading");
		xAcc = (throttle/100 * MAX_ACCELERATION) * Math.cos(heading*Math.PI/180);
		yAcc = (throttle/100 * MAX_ACCELERATION) * Math.sin(heading*Math.PI/180);
	}

You may have noticed the convenience methods `double getDouble(String varname)` and `boolean setDouble(String varname)`. These are optional for making a component, but make it a lot easier for developers referencing your component during an update (and also increases the update speed, because numbers aren't converted to Strings and then parsed back). They are optional because the superclass, `Component` has dummy method bodies for them. In addition to the methods listed above, Component also has the convenience methods `boolean hasDouble(String varname)`, `int getInt(String varname)`, `boolean setInt(String varname)`, and `boolean hasInt(String varname)`. These methods operate functionally similar to their analogous raw String required methods (hasVariable(), getVariable(), and setVariable()). If you want to reference a component this way, check to make sure it actually supports these convenience methods first.

##Step 5, Integrating the component into the system
Now we must add some code elsewhere to have your new component actually used.
First open up the class `spacegame.map.EntityFactory`. This is where Entities are created. Add a `public static final String` variable to the list. These Strings are used as keys for the Components when they are added to an Entity's component map. The style syntax (unenforceable, but please follow the pattern) for an ExampleComponent would be `public static final String EXAMPLE = "Example";`
Here is what this looks like in the EntityFactory file:

    package spacegame.map;
    import spacegame.map.components.*;
    public class EntityFactory {
        public static final String POSITION = "Position";
        public static final String PHYSICS = "Physics";
        public static final String POWER = "Power";
        public static final String FUEL = "Fuel";
        public static final String UPDATE = "Update";
        public static final String ASTEROID_UPDATE = "AsteroidUpdate";
        public static final String SHIP_UPDATE = "ShipUpdate";
        public static final String RENDER = "Render";
        public static final String HEADING = "Heading";
        //the way to add your ExampleComponent reference
        public static final String EXAMPLE = "Example";
        //...
    }

Then add your component to any entity creation methods. This will cause a ship entity or an asteroid entity to contain your component. You can also [add a new Entity](https://github.com/hdctambien/TechApps1516/wiki/How-to-Add-an-Entity) and add your component to that. The Asteroid entity creation method with an added ExampleComponent looks like 

	public Entity createAsteroid(){
		Entity asteroid = new Entity("Asteroid."+ufid,ufid++);
		asteroid.addComponent(POSITION, new PositionComponent());
		asteroid.addComponent(HEADING, new HeadingComponent());
		asteroid.addComponent(PHYSICS, new PhysicsComponent());
		asteroid.addComponent(UPDATE, new AsteroidUpdateComponent());
		asteroid.addComponent(RENDER, new RenderComponent("MayMime.png"));
		//The added ExampleComponent
		asteroid.addComponent(EXAMPLE, new ExampleComponent());
		return asteroid;
	}

Now open up `spacegame.map.Entity` and go to the unserialize() method. Add your entity to the `switch(key)...case` statement like this:

				switch(key){
					case EntityFactory.PHYSICS: c = new PhysicsComponent(); break;
					case EntityFactory.FUEL: c = new FuelComponent(); break;
					case EntityFactory.POSITION: c = new PositionComponent(); break;
					case EntityFactory.POWER: c = new PowerComponent(); break;
					case EntityFactory.RENDER: c = new RenderComponent(null); break;
					case EntityFactory.HEADING: c = new HeadingComponent(); break;
					//newly added ExampleComponent
					case EntityFactory.EXAMPLE: c = new ExampleComponent(); break;
					case EntityFactory.UPDATE:
					//...
				}

At this point, test to make sure your component serializes properly. Look at where you put it in the EntityFactory. If you added it to a Ship or Asteroid, you won't need to change any more code. If you added it to an Entity that is not created in `spacegame.test.SerialTest.createTestMap()`, then go to that method and add the entity that has your component. The reason it needs to be in the test map is because that is the map used by the SerialTest Unit tester to test map serialization and subsequent deserialization. Then run the SerialTest. If any of the tests fail, it is most likely because one of your component's methods is not implemented properly (unless the SerialTest runs with failed tests without your component in the map). Note that the Unit test will fail in testing the clone and equals methods if you didn't implement the equals method. It is important that you implement the equals method. Here is an example of adding an entity to the `SerialTest.createTestMap()` method:

	private GameMap createTestMap(){
		GameMap map = new GameMap();
		EntityFactory factory = new EntityFactory();
		map.addEntity(factory.createAsteroid());
		map.addEntity(factory.createShip());
		//adding another entity, depends on what you did in the EntityFactory
		map.addEntity(factory.createExampleOtherEntity());
		return map;
	}
Finally, if your entity contains methods that should be called during an update cycle, then add them to an UpdateComponent (Or your can [create your own UpdateComponent](https://github.com/hdctambien/TechApps1516/wiki/How-to-make-an-UpdateComponent), but that is beyond the scope of this how-to). In the code below, I add ExampleComponent methods `foo()` and `bar(long timeElapsed)` to the AsteroidUpdateComponent (since ExampleComponent was added to the Asteroid entity). Note that every UpdateComponent has an update() method, and this is where you add your code. Ordering is important in the update method, make sure you plan out the order you want methods called (accelerating before or after moving, for example).

	public void update(long timeElapsed) {
		PhysicsComponent physics = (PhysicsComponent) getEntity().getComponent("Physics");
		physics.accelerate(timeElapsed);
		physics.move(timeElapsed);
		//Now the new ExampleComponent methods
		ExampleComponent example = (ExampleComponent) getEntity().getComponent("Example"); //<-whatever EnitityFactory.EXAMPLE is, in fact, probably should be that
		example.foo();
		example.bar(timeElapsed);
	}

Congratulations! You have successfully added a component to the Entity-Component System. The last step is optional.

##Step 6, Implementing convenience methods [Optional]
As mentioned previously, Component has 6 convenience methods for variables (and we could add more at any time for other variable types). The methods are `boolean hasDouble(String varname)`, `double getDouble(String varname)`, `boolean setDouble(String varname, double value)`, `boolean hasInt(String varname)`, `int getInt(String varname)`, and `boolean setInt(String varname, int value)`. Another benefit of using convenience methods when possible is that it reduces the chances of getting a parsing error (usually in the form of a NumberFormatException). Feel free to use this part of the tutorial to add optional convenience to a component that you have made or to one that you wished had convenience methods. First, lets look at what `Component` actually defines these methods as.

	public boolean hasDouble(String name){return false;}
	public double getDouble(String name){return Double.NaN;}
	public boolean setDouble(String name, double value){return false;}
	
	public boolean hasInt(String name){return false;}
	public int getInt(String name){return Integer.MIN_VALUE;}
	public boolean setInt(String name, int value){return false;}

These default 'dummy' methods will get overridden when you implement them in your subclass. Please implement all methods in a trio if you choose to do so. Saying you have a double called 'heading' and then returning NaN for when someone asks for your double 'heading' or false when someone sets 'heading' with a double is quite deceitful. Only implement the double method trio if your Component contains doubles and the int method trio if your Component has ints, otherwise the default functionality provided in `Component` is fine. Here is an example of implementing the double trio methods from the `PositionComponent`:

	@Override
	public boolean hasDouble(String varname){
		switch(varname){
			case "posX": case "posY": return true;
			default: return false;
		}
	}
	
	@Override
	public double getDouble(String varname){
		switch(varname){
			case "posX": return posX;
			case "posY": return posY;
			default: return Double.NaN;
		}
	}
	
	@Override
	public boolean setDouble(String varname,double value){
		switch(varname){
			case "posX": posX = value; return true;
			case "posY": posY = value; return true;
			default: return false;
		}
	}

The `@Override` is a java annotation and is not required for overriding/implementing these methods. Also, for the get methods, if you don't know what to return (as a bad value because you don't have the variable), just use the line `return super.getDouble(varname)` or `return super.getInt(varname)`  Here is an example of the int trio in a hypothetical ExampleComponent:

	@Override
	public boolean hasInt(String varname){
		switch(varname){
			case "foo": case "bar": return true;
			default: return false;
		}
	}
	
	@Override
	public int getInt(String varname){
		switch(varname){
			case "foo": return foo;
			case "bar": return bar;
			default: return super.getInt(varname);
		}
	}
	
	@Override
	public boolean setInt(String varname,int value){
		switch(varname){
			case "foo": foo = value; return true;
			case "bar": bar = value; return true;
			default: return false;
		}
	} 