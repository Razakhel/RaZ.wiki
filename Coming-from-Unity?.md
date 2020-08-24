This page is made to ease the use of RaZ, in case you already know how to write scripts with Unity.

Unity uses something close to an ECS. This [can't really be called an ECS](https://answers.unity.com/questions/669643/entity-component-system.html?childToView=1076793#answer-1076793), since it doesn't have any accessible system. But aside from this (and obviously the editor), it does not have much difference with how RaZ can be used.

## GameObject

The concept of Unity's game objects is actually _entities_. In an ECS, an entity is an aggregate of components, just like a GameObject is. Keep in mind though that unlike Unity, RaZ's entities do not automatically possess a Transform component when created.

```cpp
// Raz::Application app;
// Raz::World world = app.addWorld(...);

// Here's your GameObject!
Raz::Entity entity = world.addEntity();
entity.addComponent<Raz::Transform>();
```

## Components

There's not much to be said here, since Unity uses the exact same principle: any component can be added to an entity/game object, which define what the entity is and does.

Creating a Unity script is really like creating your own component with specific actions and attributes. In RaZ, this is the same: you can create any component you want, as long as they inherit from `Raz::Component`.

```cpp
class CustomComponent : public Raz::Component {
public:
    int getValue() { return m_value++; }

private:
    int m_value = 0;
};
```

## Update method

Unlike Unity, RaZ's components do not implement an update method. Components are meant to be only data, while the entire logic is made in _systems_. Like components, you can create any system you want as long as they inherit from `Raz::System`.

The update() function receives a parameter: `deltaTime`. This is exactly the same as Unity's [Time.deltaTime](https://docs.unity3d.com/ScriptReference/Time-deltaTime.html).

Also, update() returns a boolean. This indicates if the system is still active or not: it should return false when the system has finished working, and will never be executed again in the same application run. If no remaining system is active in any world, the application stops by itself.

```cpp
class CustomSystem : public Raz::System {
public:
    CustomSystem() {
        // A system must be told which components to accept. All entities containing (at least)
        //  one of these components can be processed in update()
        // If all the accepted components are removed from an entity, it will be
        //  automatically unlinked from this system
        m_acceptedComponents.setBit(Raz::Component::getId<CustomComponent>());
    }

    // This update function MUST be reimplemented
    bool update(float deltaTime) override {
        for (Raz::Entity* entity : m_entities) {
            const int val = entity->getComponent<CustomComponent>().getValue();
      
            // If val equals 10, stop the system
            if (val == 10)
                return false;
      
            std::cout << val;
        }

        return true;
    }

protected:
    // Optionally, entity link/unlink can be overridden as well, if something must be made at that moment

    void linkEntity(const Raz::EntityPtr& entity) override {
        std::cout << "Entity linked" << std::endl;

        // ALWAYS remember to call the actual System one, otherwise your entity won't be linked!
        System::linkEntity(entity);
    }

    void unlinkEntity(const Raz::EntityPtr& entity) override {
        std::cout << "Entity unlinked" << std::endl;

        // Again, always call the System one
        System::unlinkEntity(entity);
    }
};

// Now that you have your own system, let's add it to the world so that it can actually be executed!
world.addSystem<CustomSystem>();

// Let's also add our custom component to our entity:
entity.addComponent<CustomComponent>();
```

If we run our application, we get the following output:
```
Entity linked
0123456789
```

## Enjoy!

If you're coming from an Unity background, I hope this has been helpful to you! As always, never hesitate to tell me whether you feel something is unclear or have suggestions about something that should be explained.