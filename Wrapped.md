# Logging

## The ``ApiLogger``

The ``ApiLogger`` is a slightly modified version of the AstroPack's ``MsgLogger``.  The following differ:
* All the log files reside under ``/var/log/ocs/api``
* The log file paths are ``<top><daily><bottom>.log``, where:
  * ``<top>`` is ``/var/log/ocs/api``
  * ``<daily>`` is ``'yyyy-mm-dd'`` and is changed every noon
  * ``<bottom>`` is application specific

Examples:

Assuming today is 2022-12-23 (23 Dec 2022), the daily logs will reside under **``<top><daily>``**=_``/var/log/ocs/api/2022-12-23``_, as follows:
* ``.../wrapper.log`` - for the API wrappers
* ``.../web-server.log``  - for the API server (web-server)
* ``.../local/LAST.1.3.log`` - local API accesses to Location=(project=LAST,node=1,mount=3)
* ``.../remote/LAST.1.5.cam2.log`` - remote API accesses to Location=(project=LAST,node=1,mount=5,camera=2)
* ``.../remote/LAST.1.7.foc3.log`` - remote API accesses to Location=(project=LAST,node=1,mount=7,focuser=3)

_NOTE_: The constructs **``LAST.1.3``**, **``LAST.1.5.cam2``**, **``LAST.1.7.foc3``** are the actual ``Locations`` that were accessed by the **API**.

## Usage

The ``ApiLogger`` has the following constructor:
```matlab
function Obj = ApiLogger(Args)
    arguments
        Args.FilePath   string
        Args.Location   string
        Args.Locator    obs.api.Locator
    end 
    ...
end
```
Only one of the arguments needs to be specified:
* If ``FilePath`` is specified, it becomes the ``<bottom>`` part of the log file name (see above).
* If a ``Location`` is specified, it becomes the ``<bottom>`` part (either under ``local`` or ``remote``)
* If a ``Locator`` is specified, its ``Location`` field is used, as above.
  
# Errors

## Catching

* The wrapped code should do its best to detect errors that prevent further operations.
* (this item was added at my lawyer's request :-) The code should not be too eager in deciding that it became inoperative.  It may do so only after a series of retries to make things work.
* Code that catches exceptions should ``rethrow`` them after they are properly logged.

Example:
```matlab
try
   ...
catch ME
   Obj.Logger.msgLogEx(LogLevel.Debug, ME);
   rethrow(ME);
end
```

## Reporting
The objects wrapped by the **API** should report errors via the ``exception`` mechanism.

To incorporate this in the ``LAST_Handle`` code, the following code is suggested:
```matlab
function reportError(L,varargin)
   ...
   L.report([msg, \n'])
   
   throw(MException("OCS:" + class(L), msg));
```

