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