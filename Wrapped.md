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
   CallerObjectName = % TBD
   
   throw(MException("OCS:" + CallerObjectName, msg));
```

