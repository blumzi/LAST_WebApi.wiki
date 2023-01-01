# API Usage

To create an **API** object, one uses ``makeApi`` and specifies an **API** ``Location`` in one of three ways.

## Using a ``Location`` string
```matlab
mount = makeApi('Location', 'LAST.1.2');
```

## Using a ``Locator``
If you already have a ``Locator`` you can use it, as in:
```matlab
loc = Locator('LAST.1.4w');
...
mount = makeApi('Locator', loc);
```

## By specifying the location components
```matlab
camera = makeApi('Project', 'LAST', 'NodeId', 1, 'MountId', 4, 'EquipType', 'cam', 'EquipId', 2);
```

## Forcing a remote API
If a ``Location`` results in a ``Local`` access (i.e. direct access to ``obs.mount`` on the current machine) we can force the **API** access to go throught the API-Web-Server (i.e. be encapsulated into an HTTP access) by adding the ``ForceRemote`` arguments.

For example, assuming the process is running on host ``last03e``, the ``Location`` **LAST.1.3.cam1** will result in directly calling the ``obs.camera`` object.  To force an HTTP acces use:

```matlab
camera = makeApi('Location', 'LAST.1.3.cam1', 'ForceRemote', true);
```