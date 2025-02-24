The place where developers discuss the implementation of this project.

# Storing the Scene

## Requirements

Storing the scene in memory requires much thought, as there are many different things to consider:
- Updating the scene in accordance with user-provided logic
  - This means that each component has to be looked at
  - Several thousand components could be present, each updating fast
  - This update process should happen concurrently
- Rendering the scene in accordance with engine-provided logic
  - This means that there will have to be multiple passes (e.g. a geometry pass for lighting)
  - Only those components which can be rendered should be looked at
  - The scene should be iterated in such a way that there are little switches in shader programs, textures etc.
  - In OpenGL, as rendering happens on a single thread, iterating this graph should have a high density of OpenGL calls

Both updating and rendering cannot be reconciled in an efficient manner. The only suitable solution is to store two different graphs.
For user-logic, ECS is used, for rendering, a custom Scene Graph is used.

## ECS
Generally, the Lini engine works with the well-known concept of the Entity-Component-Systems.

Entities are mostly syntactical elements with little semantic meaning from the renderer perspective. They are simply a collection of components.
Components are just data aggregations. Each component may be instantiated multiple times and each instantiation is attached to a specific entity. Every entity may only have one component of a given type.
Systems operate on entities and components and can make changes to any data. Each system specifies on which components and entities it operates.



## Scene Graph
