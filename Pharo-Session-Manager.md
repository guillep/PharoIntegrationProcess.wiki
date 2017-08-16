The session manager is the object responsible of managing how sessions work in Pharo.
A session defines the boundaries of work in the image.

A new session starts when the image starts or when the image is saved.
A session ends when the image quits or it is saved.
There is only one active session at a single point of time.
Saving the image causes the active to stop, and starts a new session.

The current active session is hold by myself, the singleton session manager. It can be accessed by doing:

```smalltalk
SessionManager default currentSession.
```

The most important responsibility of the session manager is to manage how resources and services in the image are started up and shut down at the beginning and end of a session respectively. For example, when the image starts, several initialization routines should be executed to make sure that the image has access to the graphic drivers, the standard input/output file descriptors and so on.

Such initialization happens in the `#snapshot:andQuit:` method. `#snapshot:andQuit:` will:
 1. stop current session
 2. save current image if requested
 3. quit if requested
 4. start a new session
 
When a session is started, all elements registered in the startup list are started up.
When a session is stopped, all elements registered in the shutdown list are shut down.

Users can hook into this mechanism to launch actions at the starting or closing of an image.

## Registering a startup/shutdown action

You can register a session handler as follows:

```smalltalk
SessionManager default
    register: (ClassSessionHandler forClassNamed: self name)
    inCategory: SessionManager default userCategory.
```
    
Or alternatively, by talking to the corresponding category:

```smalltalk
SessionManager default userCategory register: (ClassSessionHandler forClassNamed: self name)
```

This will install in the system an entry in the session manager that will call your class upon a startup or shutdown with the `#startUp:` and `#shutDown:` messages. The former receives as argument a boolean that indicates if the image is booting (true) or if it is a running image that was just saved (false. The latter receives as argument a boolean indicates if the image is quitting (true) or not (false).

> Warning: startup and shutdown actions should be quick and non-blocking. Otherwise, you'll just slow-down the boot of your the system. If you need to do a long/blocking task on startup, create a startup action that launch such long/blocking task in a separate process running in User priority.

## Advanced Startup and Shutdown lists

The startup and shutdown lists can be accessed through the messages:

    SessionManager default startupList.
    SessionManager default shutdownList.

In general terms, the shutdown list is the startup list reversed.

Upon a startup/shutdown, all elements in the startup list are sent the message `#startup:`/`#shutdown:` with a boolean as argument that indicates wether the image is being saved/closed.

Internally, startup and shutdown lists are prioritised. Priorities are managed by startup categories. By default the session manager includes the following categories in decreasing priority order:

- System
- Network
- Graphical User Interface
- Tools
- User

Categories can be accessed as follows:

```smalltalk
SessionManager default categoryNamed: aName.
```
New categories can be registered in the system using the messages:

```smalltalk
SessionManager default createCategory: aCategoryName.
SessionManager default createCategory: aCategoryName after: anotherCategoryName.
```

Finally, to subscribe some resource handler to the startup shutdown lists, we need to subscribe a handler, subclass of `AbstractSessionHandler`.
The most common handler implementation so far is the `ClassSessionHandler`, that allows to subscribe a class for startup and shutdown, keeping backwards compatibility to the old startup mechanism.

```smalltalk
ClassSessionHandler forClassNamed: aClassName
```
## System Category Priorities

A system category internally prioritizes its elements to provide a fine grained control on the startup and shutdown order.
All methods above have variants that allow developers to specify the priority inside the category:  

```smalltalk
SessionManager default
    register: (ClassSessionHandler forClassNamed: self name)
    inCategory: SessionManager default systemCategory
    atPriority: 100.

SessionManager default systemCategory
    register: (ClassSessionHandler forClassNamed: self name)
    atPriority: 100
```

By default, if no priority is specified, a default priority is used. Every category answers to the message #defaultPriority.

## How does an image restart from the point it was before

An important point in the image startup is how does it manage to restart from the point where it was executing when it was saved.

When the image is saved, using the snapshot primitive, the entire image is freezed at the point of the snapshot.
More particularly, the process that invoked the snapshot primitive is freezed at the point of the primitive call.
This works as a (OS) process fork: the running image will return from the snapshot primitive and the saved file will also start from the freezed point.
To differentiate whether we are executing in the running image or in the freshly-saved image, the snapshot primitive returns a boolean indicating it.

Read the comment of #snapshotPrimitive for more details.