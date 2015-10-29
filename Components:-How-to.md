# How to make your own Component

Components are objects used to provide variables and functionality to entities. Entities can have as many components as they need. An example of a Component is the PositionComponent, with posX and posY variables. All components are subclasses of the class 'Component', which provides some standard functionality for all components. For components to be available to all clients and the server, they need to be placed in the project folder 'GameClient'. So far, all components have been placed in the package 'spacegame.map.components'. In this how-to guide, we will use the PhysicsComponent class to illustrate all pieces required for a basic component.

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
