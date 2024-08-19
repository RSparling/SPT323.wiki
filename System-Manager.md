The SystemManager manages systems and their associated entities. It ensures that systems are updated in the correct order based on their priority.

Key Methods
add_system: Adds a system to the manager and sorts systems by their priority.
```
entity_manager.add_system(Rc::new(RefCell::new(MovementSystem)));
```
register_entity_to_system: Registers an entity to a specific system type.
```
entity_manager.register_entity_to_system::<MovementSystem>(&player_entity);
```
update_systems: Updates all systems, passing the EntityManager and relevant entity IDs to each system's update method.
```
self.get_entity_manager_mut().update();
```

To create a system, implement the System trait from the crate::ecs::system with the logic stored in the update fn. The update fn of the System trait should only be used to store checks and retrieve any data needed with the implementation of the struct that inherits it having the actual logic of the function.
```
impl System for RenderSystem {
    fn update(&mut self, entity_manager: &mut EntityManager, _entity_id: u32) {
        let mut window_manager = self.window_manager.borrow_mut();

        window_manager.clear();

        for entity in entity_manager.query_entities::<RenderData>() {
            if let Some(render_data) = entity_manager.get_component::<RenderData>(entity) {
                if let Some(transform) = entity_manager.get_component::<Transform>(entity) {
                    // Delegate the drawing task to a separate method
                    self.draw_entity(&mut window_manager, transform, render_data);
                }
            }
        }
    }

    fn priority(&self) -> u32 {
        100
    }

    fn as_any(&self) -> &dyn Any {
        self
    }

    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }
}

```