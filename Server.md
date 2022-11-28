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
