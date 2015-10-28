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

