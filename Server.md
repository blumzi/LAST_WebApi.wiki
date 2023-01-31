# Whereabouts

**API** servers live on each-and-every one of the **LAST** machines, including _last0_.

On each of the regular machines (**_last01e .. last12w_**) runs one-and-only-one server that provides access to:
* Physical entities
  * The mount (if the control box is hooked up to this particular machine, otherwise an error is raised)
  * Two focusers
  * Two cameras (only the control **API**, the image files are stored locally - not shipped via **API**)
* Logical entities
  * The unit. This is a higher level entity that orchestrates the physical entities above.

On **_last0_** the server provides access to:
* The environment and infrastructure sensors and controls
* A central safety entity that decides whether conditions are suitable for **LAST** operations or not.

# Starting up

In the development phase we will manualy start the **API** server.

Command:
```bash
cd ~ocs/matlab/LAST/LAST_WebApi
./last-api-server &
```
Output:
```
AstroPack startup addpath count: 25
AstroPack startup done: /home/ocs/matlab/AstroPack/matlab/startup/startup

Starting parallel pool (parpool) using the 'local' profile ...
Connected to the parallel pool (number of workers: 12).
SNIS:Webserver Available on http://0.0.0.0:5000/
```
It may take a while for the MATLAB parpool to start (20-30 seconds), but as soon as the server declares it is available, the **API** can be accessed.

The server listens on port 5000 for connections from any IP address(es).

In the production phase the server will be started and monitored by a Linux service named **_last-web-api_** (same as **_last-pipeline_**)

# Accessing

The **API** will be accessible from within the Weizmann Institute's VPN.  Any valid means of HTTP access can be used, among others:
* The `wget` or `curl` Linux utilities
* MATLAB calls to `webread` or `webwrite`
* Various Python HTTP interfaces
* Any other language or utility that provides HTTP access

## Internals

This section details some points that were adapted within the original **SNIS** platform for the **LAST API** specific needs.

### The flow.
Let's see how the **SNIS** works

* The server is started.  Only one MATLAB process runs on each-and-every **LAST** machine.  The server can run either:
  * In a _single process_.  This is beneficial at the development stages, since it can be debugged via the MATLAB development environment
  * _Multi-process_, via the MATLAB parallel cluster infrastructure.  This will be the default running mode in production.  The downside is that MATLAB cannot debug the separate processes.
* We are using only the _Web API_ aspect of the **SNIS** server.  It also implements Web-Page serving, File serving, Templating and many other features that are of no intereset to us.
* The server initiates _Web API_ ``Applications``. There are actually just two of them:
  * A ``POC`` (Proof Of Concept) API that gets two numbers and performs arithmetic operations on them.
  * The ``OCS`` Application, which deals with our project's Web API.
    * [This](https://github.com/blumzi/LAST_WebApi/blob/main/snisWebSite/%2Bobs/SnisOcsApp.m) is the actual source.
    * The main functionality is the lives [here](https://github.com/blumzi/LAST_WebApi/blob/59b3e1fe6aad53aeb764aa1eef94b2b27a9649c8/snisWebSite/%2Bobs/SnisOcsApp.m#L46).  This is where our main dispatch table is defined.
    * There will be one array of objects per each type of object that will be addressable via the **API**.  
    * The objects (mounts, cameras, focusers, units, etc.) at the various indexes will be addressable via the _URL_.  Let's take, for example, the second camera on the current machine:
      * We use the URL **``http://<host>:5000/ocs/api/v1/camera/2/startExposure?Duration=300``** to address it.
      * The ``OCS`` Application will dispatch the Web request via the MATLAB sentence ``cameras(2).startExposure(300)``
* The server starts listening on all the machine's IP addresses on port 5000 (can be changed [here](https://github.com/blumzi/LAST_WebApi/blob/59b3e1fe6aad53aeb764aa1eef94b2b27a9649c8/snisWebSite/%2Bobs/SnisOCS.m#L19))
* Requests are sent from various machines and are received by the server
* The server uses [this](https://github.com/blumzi/LAST_WebApi/blob/59b3e1fe6aad53aeb764aa1eef94b2b27a9649c8/%2BSimple/%2BNet/%2BHttpHandlers/WebServiceHttpHandler.m#L6) code to check if the request matches any of the Web APIs.  The **LAST API** handles URLs that start with **``ocs/api/v1/equipment``** where **``equipment``** is one of the following valid words are:

```matlab
>> obs.api.Equipment.validWords

ans = 

  1×17 string array

  Columns 1 through 6

    "camera"    "cam"    "c"    "controller"    "ctlr"    "ctl"

  Columns 7 through 13

    "focuser"    "foc"    "f"    "mount"    "mnt"    "m"    "switch"

  Columns 14 through 17

    "sw"    "s"    "unit"    "u"
```