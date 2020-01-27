[Replicator](../) provides GameObject pooling for Unity projects. Pooling can improve performance where an object would be Instantiated and Destroyed repeatedly. To facilitate this, Replicator operates using operations analogous to Instantiate and Destroy, namely Spawn and Recycle.

**Contents**:
 - [Basics](#basics)
 - [Getting Started](#getting-started)
 - [ObjectPool]
    - [Configuration](#configuration)
    - [Use](#use)
 - [MultiObjectPool](#multiobjectpool)
 - [Cleanup](#cleanup)

## Basics

An object pool is a collection of inactive GameObjects which will be needed for creation. These are (usually) pre-loaded to avoid costly runtime `Instantiate()` calls. Spawning an object gets an available inactive GameObject from the pool, and prepares it for use. Recycling an object avoids the performance costs associated with `Destroy()` calls, by deactivating an object and returning it to the pool for re-use.

The core of Replicator is based around the asset, [ObjectPool]. These pools are assets in your Unity project, making them simple to manage. ObjectPools provide Spawn and Recycle functionality for pooled objects, with a similar set of options available as via Unity's built-in Instantiate and Destroy methods.

To assist in handling components that require cleanup, Replicator provides [cleanup] scripts.

## Getting Started

To make use of pooling for a prefab, you'll need to create an [ObjectPool] in your project. These can be created through Unity's asset creation menus, in the toolbar or the project window.

![Assets menu, Create, Object Pool; this is grouped next to Prefab Variant](https://github.com/ettmetal/Replicator/blob/master/screenshots/create-object-pool.png)

Once the pool is configured (refer to [ObjectPool] below), it can be used in your scripts with a public (or otherwise serialized) field, allowing the assignment of the project asset:

```csharp
public ObjectPool pool;
```

![Component showing an ObjectPool field in the Unity inspector](https://github.com/ettmetal/Replicator/blob/master/screenshots/object-pool-component.png)

## ObjectPool

An ObjectPool is both a runtime pool of GameObjects which can be used for spawning / recycling GameObjects and the project asset which represents the pool.

### Configuration

ObjectPools contain the following options:

- **Prefab**: a GameObject, the prefab that the pool will spawn
- **Pre Load**: a checkbox
  - when checked, the objects will be instantiated when the pool becomes active
  - when unchecked, the objects will not be instantiated until an object is spawned and none are available
- **Capacity**: an integer, the maximum capacity of the pool
  - When overridden by Grow, and preload is checked, this is the number of objects which will be preloaded
- **Grow**: a checkbox, determines if the pool should be allowed to grow - this overrides capacity

![Object pool configuration showing all options](https://github.com/ettmetal/Replicator/blob/master/screenshots/object-pool.png)

### Use

To spawn and recycle a GameObject from the pool:

```csharp
using Replicator;

public class MyScript : MonoBehaviour {
    public ObjectPool pool;
    
    void Update() {
        GameObject clone = pool.Spawn(Vector3.zero, Quaternion.identity);
        pool.Recycle(clone);
    }
}
```

For more information on the ways to spawn / recycle GameObjects, please refer to the [[API Reference|API]].

## MultiObjectPool (from [0.2.0-alpha])

A variant of [ObjectPool]. Allows multiple prefabs to be pooled, and when spawned will choose one at random. Configuration is the same [as for ObjectPools](#configuration), with the addition of an array editor to provide multiple source prefabs. Use is [identical to ObjectPool](#use)

## Cleanup

Replicator provides cleanup scripts to reset components after recycling for the following components:

- Rigidbody
- Rigidbody2D
- ParticleSystem (from [0.2.0-alpha])

These can be found in the Add Component menus in Unity

![The Pooling components listed in the Add Component menu, Rigidbody Cleanup and Rigidbody 2D Cleanup](https://github.com/ettmetal/Replicator/blob/master/screenshots/cleanup-components.png)

For adding your own handlers to scripts for spawning and recycling, see the API reference for the [ISpawned], [IRecycled] and [IPooled] interfaces.

[ObjectPool]: #objectpool
[cleanup]: #cleanup
[ISpawned]: ../API#ispawned
[IRecycled]: ../API#irecycled
[IPooled]: ../API#ipooled
[0.2.0-alpha]: ../../releases/tag/0.2.0-alpha