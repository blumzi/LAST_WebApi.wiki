# Expected interface

The **_LAST_** **API** wraps the following ``LAST_OCS`` classes:
* [obs.mount]()
* [obs.camera]()
* [obs.focuser]()
* [obs.unit]()

# Decorations
The **API** automatically produces object wrappers for the above named objects. Only properties and methods that have been designated as **API** elements will be wrapped.  We use the 'Description' attribute, which is a free form text field, as a ``tags`` container.  The 'Description' may contain a comma separated list of the following ``tags``:
* ``api`` - the element (property or method) is designated as an **API** element.  It will be wrapped for remote access.
* ``display`` - the property is marked for display.  By default the **API** will mark wrapped properties as ``Hidden`` (to prevent costly intrinsic getting of remote properties when the _MATLAB_ workspace displays the object).  The ``display`` decoration instructs the **API** not to hide the specific property (i.e. remote getting of the property will occur when the workspace displays the object)
* ``must-be-connected`` - Access to the element (either property or method) will be allowed iff the 'Connected' property is ``true``.  If a property or method were decorated with the ``must-be-connected`` tag the **API** wrapper:
  * Checks at wrapper-generation-time that the class has a ``Connected`` property (must have ``Description='api'``)
  * Checks at runtime that ``Obj.Connected == true`` when the property getter/setter or the method are called

## Property decorations
Properties that share the same list of ``tags`` will be declared within the same ``properties`` block.

Example:
```matlab
classdef mount < LAST_Handle
   properties(Description='api,display,must-be-connected')
      RA  double
      Dec double
   end

   properties(Description='api')
      Lat  double
      Long double
   end
   ...
end
```

## Method decorations
Methods can be decorated in the same way as properties.  The difference is that a method's implementation can reside in a separate file.  In this case the method must be declared in a ``methods`` block within the ``classdef``, with the appropriate decorations.

Example: The method implementation is in a separate file.  The ``classdef`` is in ``mount.m``:
```matlab
classdef mount < LAST_Handle

    methods(Description='api,must-be-connected')
       goToTarget(Obj, Long, Lat)
    end

   ...
end
```
and the method ``goToTarget`` in the ``goToTarget.m`` file:
```matlab

   function goToTarget(Obj, Long, Lat)
      ...
   end
```


The wrapper expects the wrapped classes to provide the following items:

## The Constructor
The wrapped class' constructor will be called and passed a single argument of type ``obs.api.Locator`` (see properties [here](https://github.com/blumzi/LAST_Api/blob/146c7787a4e2056fadb7012ecb7aee517e84bc3c/%2Bobs/%2Bapi/Locator.m#L26)).

The wrapped class' constructor may use the ``Locator``'s properties for things like:
* Build a configuration file name using either the pre-made field:
  * ``Locator.Location``

  or the separate fields:

  * ``Locator.ProjectName``
  * ``Locator.NodeId``
  * ``Locator.MountId``
  * ``Locator.EquipId``

## The Logger
When the wrapped class' constructor is called, it gets an ``obs.api.Locator``-type argument.  This ``Locator`` will already have a ``Logger`` field (of type ``obs.api.ApiLogger`` (see [here](https://github.com/blumzi/LAST_Api/blob/146c7787a4e2056fadb7012ecb7aee517e84bc3c/%2Bobs/%2Bapi/ApiLogger.m#L1)).

A typical use would be:

```matlab
classdef MyClass

  properties
     Logger obs.api.ApiLogger
  end

  methods
    function Obj = MyClass(Locator)
      Obj.Logger = Locator.Logger;
      ...

      Obj.Logger.log(LogLevel.Info, "Hello world");
    end

    ...
  end

end
``` 

More about the ``ApiLogger`` [here](Wrapped#the-apilogger)

## The ``Connected`` property

**_NOTE_**  If the class has a ``Connected`` property, it **_MUST_** be declared (it is not enough to create it implicitly in the code).  When the ``obs.api.Wrapper`` mechanism is asked to implement the ``must-be-connected`` decoration, it will check that the property exists, upfront.

```matlab
properties(GetAccess=public,SetAccess=public,Description='api')
    Connected logical = false
end
```

### Reasoning

Most of the wrapped objects need quite a few resources in order to operate
* Serial port connections (mount, focuser)
* Library handles (QHY cameras)
* Configuration files

The objects are usually operative _if-and-only-if_ they succesfully acquired these resources. They usually do this in their ``connect()`` method.

### Guidelines
* Initially ``Connected`` is ``false``
* If ``connect()`` succeds in acquiring all the required resources ``Connected`` becomes ``true``
* Once ``Connected`` is ``true`` it can only be set to ``false`` (not ``true``).. This guards against aquiring the resources again.
* During operations (in the methods code) something may go wrong (a serial or USB cable was pulled out).  If the code detects that it can no longer talk to its equipment it should set ``Connected`` to ``false``.
* The ``Connected`` setter should call ``disconnect()`` when ``Value == false``.
* The ``disconnect()`` method reverses the work done by ``connect()`` by releasing _ALL_ the acquired resources in a manner that allows ``Connected`` to be set again to ``true``.
* The object's destructor (``delete(Obj)``) should call ``disconnect()`` to properly release the resources.
* (overkill, not now) The ``Connected`` getter should do its best to check that the object's methods can operate. It should return ``false`` otherwise.  It may even test if the equipment actually replies with a non-destructive interaction.

The **API** wrapping code [dispatcher](https://github.com/blumzi/LAST_Api/blob/de3cbe469608e9c4e6fdfcda044673b1669e1b61/%2Bobs/%2Bapi/ApiBase.m#L222) has a flag whether to check if the wrapped object is ``Connected``, on a per-method/property basis.

## The ``Digest`` property
Objects wrapped by the **API** **MUST** have a property named ``Digest``.

### Reasoning
In the near future we'll use this property to minimize the number of accesses to a wrapped object in order to get the properties shown in the MATLAB workspace.

For the time-being the ``Digest`` property may be just declared and left empty.

# Guidelines for wrapped methods and properties
## Arguments
* **MUST** not use ``arguments`` blocks, only **_positional arguments_**.
* Should not use ``varargin``
* Should not interact with the user (there's no user when wrapped by a web server :-)
