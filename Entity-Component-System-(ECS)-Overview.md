The ECS (Entity Component System) architecture is a design pattern commonly used in game development. It promotes a modular and data-driven approach to managing game entities and their behaviors. Below is an overview of how the ECS system functions.

Key Concepts
- Entities: Unique identifiers that represent objects in the game world.
- Components: Data containers that hold properties of entities. Components do not contain logic.
- Systems: Logic that operates on entities with specific components.
EntityManager
- The EntityManager is responsible for creating and managing entities and their components. It also interacts with the SystemManager to update systems.