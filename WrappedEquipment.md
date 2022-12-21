# Expected interface

The **_LAST_** **API** wraps the following ``LAST_OCS`` classes:
* [obs.mount]()
* [obs.camera]()
* [obs.focuser]()
* [obs.unit]()

The wrapper expects the wrapped classes to provide the following items:

## The ``Connected`` property

```matlab
properties(GetAccess=public,SetAccess=public)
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

The **API** wrapping code [dispatcher](https://github.com/blumzi/LAST_Api/blob/de3cbe469608e9c4e6fdfcda044673b1669e1b61/%2Bobs/%2Bapi/ApiBase.m#L222) has a flag whether to check if the wrapped object is ``Connected``, on a per-method basis.
