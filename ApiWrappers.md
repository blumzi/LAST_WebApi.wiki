# **API** Wrappers

These [objects](https://github.com/blumzi/LAST_Api/blob/30edeafbefe95871df682544e2b904f1a2d58ad4/%2Bobs/%2Bapi/Wrapper.m#L3) are automatically generated when ``makeApi`` (see the [API Usage](https://github.com/blumzi/LAST_WebApi/wiki/ApiUsage)) is called.

* The class to be wrapped (one of ``obs.mount``, ``obs.camera``, ``obs.focuser`` or ``obs.unit``) is deduced from the API ``Location``
* If the respective ``obs.api.wrapper.{mount,camera,focuser,unit}`` (in ``~/matlab/LAST/LAST_Api/+obs/+api/+wrappers/{mount,camera,focuser,unit}.m``) does not exist, it is created
* If the wrapper exist but is _out-of-date_ (any of the wrapped class` sources are newer than the wrapper), it is re-made
* The properties and methods within the wrapped class that have been designated for ``api`` (see [decorations](https://github.com/blumzi/LAST_WebApi/wiki/WrappedEquipment#decorations)) are wrapped in code that
  * When the equipment resides on the current machine, the relevant property or method accesses to the local object is bracketed by calls to a semaphore ``acquisiton/release`` mechanism.
  * When the equipment is on another machine, the call is forwarded via HTTP to the remote server and the results are given back to the caller.

_NOTE_: The **API** WebServer uses the same ``makeApi`` mechanism to get handles to its local equipment objects.