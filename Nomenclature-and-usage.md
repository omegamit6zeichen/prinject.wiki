# Handler
The Dependency Handler is implemented in a Singleton Pattern to allow injection for program wide dependencies. It is also possible to create a local dependency handler in order to manage sub-dependencies which should not be shared across the system.

# Dependency

A Dependency is an object which can be requested by a subscriber. The dependency will be stored in a dictionary, mapped to the specified dependency type. If another object is subscribed for a particular type, all subscriber properties will be updated. A dependency can also be uninstalled by calling the uninstall method of the DependencyHandler. In this case all dependencies will be set to null. It is highly recommended not to uninstall Dependencies if they are replaced by another object, because this will lead to unnecessary overhead. The base class for dependencies is implemented using the IDisposable interface. If the object is disposed, it will check all dependencies for which it is used and, if it is still the installed dependency, deinstall itself.  

 
# Subscriber

A Subscriber is an object requesting one or more dependencies from the Handler. A subscribed object is stored as a weak reference in the DependencyHandler. The weak dependency will only be resolved if a dependency changes. If the subscriber does not exist anymore, the it will be removed from the subscriber list. Due to this mechanism subscriber don´t need to be unsubscribed and can still be collected from the garbage collector.
A Subscriber can either be subscribed by using the apropriate baseclass (ASubscriber) or directly by calling the DependencyHandler´s Subscribe method.  
