# How To Add An Entity
In this tutorial you will learn how to add a method to the EntityFactory to create a new type of Entity preset with certain components. Creating an Entity from the EntityFactory is relatively straightforward, just call one of its creation methods like `createAsteroid()` or `createShip()`.
##Create the method
First create a method in the EntityFactory that returns an Entity, the signature should look like this: `public Entity createExample()`, replacing Example with the Entity "type" (such as Ship or Asteroid). In addition, add lines for constructing the Entity and returning it. The EntityFactory has a private method for making an Entity with the specified type name, called `private Entity createEntity(String name)`. Use this to construct your Entity because it also gives the Entity a proper ufid that makes it unique from other entities. You bare-bones method should look something like this:

    public Entity createExample(){
        Entity example = createEntity("Example");

        return example;
    }

##Add Components
The next step is to add the desired components for your entity. All components are located in the package `spacegame.map.components`. Some examples of components are PositionComponent, HeadingComponent, PhysicsComponent, and PowerComponent. When you add them, use a constant string field for the key. PositionComponent should be added with the key EntityFactory.POSITION and so forth. Note that some components look at or modify fields of other components. PhysicsComponent requires position and sometimes heading (for some of its methods). If the referenced components aren't present within your entity you may get a NullPointerException during runtime. If you want your entity to be rendered, add a RenderComponent (which tells the image) and a PositionComponent. You can also add a your own custom Component. See [this tutorial](https://github.com/hdctambien/TechApps1516/wiki/Components:-How-to) for details. Here is code for a fictitious Blob Entity with position and heading:

    public Entity createBlob(){
        Entity blob = createEntity("Blob");
        blob.addComponent(POSITION, new PositionComponent());
        blob.addComponent(HEADING, new HeadingComponent());
        return blob;
    }
Congratulations, now you have an entity with components. The following steps are for other, more advanced things you can do with entities.
##Update components
If you would like your components and entity to update, you should add an UpdateComponent. You can either use a preexisting UpdateComponent like ShipUpdateComponent or AsteroidUpdateComponent, or you can write your own. Writing an UpdateComponent is beyond the scope of this tutorial and will be covered later. Only use a preexisting update component if you have all of the other components it requires. For example, AsteroidUpdateComponent requires a PhysicsComponent, which in turn requires a PositionComponent and a HeadingComponent. Add them to an Entity with the field `EntityFactory.UPDATE` as a key.
##Referencing other entities
