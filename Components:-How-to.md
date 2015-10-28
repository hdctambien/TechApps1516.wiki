# How to make your own Component

Components are objects used to provide variables and functionality to entities. Entities can have as many components as they need. An example of a Component is the PositionComponent, with posX and posY variables. All components are subclasses of the class 'Component', which provides some standard functionality for all components. For components to be available to all clients and the server, they need to be placed in the project folder 'GameClient'. So far, all components have been placed in the package 'spacegame.map.components'. In this how-to guide, we will use the PhysicsComponent class to illustrate all pieces required for a basic component.

## Step 1, Create the class
Create a class that extends the superclass 'Component'. Your constructor shouldn't need any arguments.

    package spacegame.map.components;
    import spacegame.map.Entity;
    public class PhysicsComponent extends Component{
        public PhysicsComponent(){
        }
    }
