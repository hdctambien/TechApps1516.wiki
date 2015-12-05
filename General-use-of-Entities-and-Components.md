# Entities and Components
This tutorial presents usage of methods involving the Entity and Component classes for getting variables and other functionality for those of us programming at the high-level. These methods can be used in writing components, as well as getting variables from Entities and Components in order to draw them or otherwise graphically display their value. This tutorial also discusses some of the common components and what variables they contain. Not all Component and Entity methods are discussed, only those pertaining to high-level usage will be mentioned. sync(), serialize(), and others are only used by the update loop and networking code and should be left alone by GUI code.

## Part 1: Component level methods

We will start with component methods and proceed to Entity methods, because some of the Entity methods will make more sense. You can get a Component (in this example, a PositionComponent) from an Entity entity by writing `entity.getComponent(EntityFactory.POSITION)`. Once you have a Component, you can...
* `Entity getEntity()` This method will return the Entity the Component belongs to.
* `boolean hasVariable(String varname)` will return whether or not a component has a variable with the given name
* `String getVariable(String varname)` will return a String representation of the variable with given name, if the component has that variable. Otherwise, it will return null.
* `boolean setVariable(String varname, String value)` will set a component's variable with the given name to the given String value if (a) it has that variable (if it doesn't the method will return false) and (b) the value given can be parsed into whatever the actual type of the variable is.
Component also contains some optionally implemented methods that may or may not work:
* `boolean hasDouble(String varname)` analogous to hasVariable except it only returns true if the component has a double of that name.
* `double getDouble(String varname)` will return the double value of the variable named, or Double.NaN if it doesn't have that double variable.
* `boolean setDouble(String varname,double value)` will set the given double variable to the given double value, provided that the component has that double variable. It will return the same boolean value as hasDouble(varname) would return.
* `boolean hasInt(String varname)` analogous to hasDouble except with ints.
* `int getInt(String varname)` analogous to getDouble except it will return Integer.MIN_VALUE if it doesn't have the int.
* `boolean setInt(String varname, int value)` analogous to setDouble except with ints.

## Part 2: Entity level methods

The Entity class has methods for entity specific properties, getting Components, and getting the variables of components without even asking for a specific component (and more stuff that is used behind-the-scenes in the low-level networking an update code). The Entity methods used at a high-level are:
* `String getName()` returns the name of the entity.
* `int getUFID()` returns the unique factory identifier of the Entity
* `Component getComponent(String key)` returns a component stored under the specified key, or null if it doesn't have one under that key. Use the public static final Strings in EntityFactory as the keys like EntityFactory.POSITION or EntityFactory.PHYSICS.
* `boolean hasComponent(String key)` returns whether or not the Entity has a component stored under the specified key
* `Component[] getComponents()` returns an array of all of the components the Entity has.
* `boolean hasVariable(varname)` returns true if any of its components has the variable specified.
* `String getVariable(varname)` returns the String value of the variable specified held by one of its components. Note that if the entity has multiple components both holding a variable with the same name, only one of them will return that variable. This shouldn't happen because Component writers are instructed not make Components with the same variable names, but that doesn't mean that it won't happen at some point. It has happened in the past when heading was taken out of the PhysicsComponent and put in the HeadingComponent and the PhysicsComponent wasn't modified correctly.
* `boolean setVariable(varname)` loops through its components, if the component has a variable, it calls the components set variable method and returns its response. If none of the components have the variable it will return false.

These are all the Entity and Component methods you need to know about!
