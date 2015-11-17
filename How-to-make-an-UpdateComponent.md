#How to make an UpdateComponent
An UpdateComponent is a specialized component used in an Entity to update it when called by the update loop. An UpdateComponent should expect an Entity to have certain components that it can modify through calling methods and getting and setting variables. All update components should extend `spacegame.map.components.UpdateComponent` which itself extends `spacegame.map.components.Component` (the superclass of all components). To learn about how to make a regular Component, use [this tutorial](https://github.com/hdctambien/TechApps1516/wiki/Components:-How-to). In this tutorial we will go through the AsteroidUpdateComponent code to see how an UpdateComponent updates an Entity. You should have in mind all of the components required by the Entity you are writing an UpdateComponent for before you start. For example, an asteroid has a PositionComponent, HeadingComponent, PhysicsComponent, and a RenderComponent.
##Step 1: Create the class
Make a class that extends UpdateComponent (prefferably in the package `spacegame.map.components`). Put the name of the entity type it updates in front like AsteroidUpdateComponent or ShipUpdateComponent. Here is an example:

     package spacegame.map.components;
     public class AsteroidUpdateComponent extends UpdateComponent {
    	
     	public AsteroidUpdateComponent(){
		
     	}
	
     	public AsteroidUpdateComponent(Entity entity) {
		super(entity);		
    	}
        //...
     }

##Step 2: implement required UpdateComponent methods
One of the unique features of an UpdateComponent is that it shouldn't contain any variables. The superclass, `UpdateComponent` implements some of the abstract methods of Component, which makes UpdateComponent quite light-weight compared to other components. Right now, we will focus on the 3 methods still required by Component, namely clone(), serialize(), and equals(). All instances of your subclass of UpdateComponent should be equal because they hold no variables. For clone all you need to do is return a new instance of your subclass of UpdateComponent, and for equals return true if the given object is and instance of your subclass of UpdateComponent. The UpdateComponent serialize() method returns slightly differently than other Component serialize() methods return. Instead of returning variables and values (for you have none) just return the name of your component as listed in the EntityFactory. You will first need to create this variable as a public static final String. naming conventions are ASTEROID_UPDATE for the variable name and "AsteroidUpdate" for the String value. EntityFactory should look like this:

	public static final String ASTEROID_UPDATE = "AsteroidUpdate";
	public static final String SHIP_UPDATE = "ShipUpdate";

 