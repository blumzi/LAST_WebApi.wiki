The **SNIS** project
* [Original features](SNIS.md#original)
* [Our modifications](SNIS.md#Our_modifications)

Concepts
* [API](Api#api)
* [Addressability](Api#addressability)
* [Equipment](Api#equipment)
* [Location](Api#location)
* [Locator](Api#locator)
* [Activities](Activities)

Server side
* [What/Where/When](Server#whereabouts)
* [Starting up](Server#Startup)
* [Accessing](Server#Accessing)
* [URLs](ServerImplementation#urls)
* [Methods](ServerImplementation#methods)
* [Arguments](ServerImplementation#arguments)
* [Replies](ServerImplementation#replies)
* [Error handling](ServerImplementation#errors)
* [Internals - how does it work](ServerImplementation#internals)

Client side
* [API wrappers](ApiWrappers)
* [API Base](ApiBase)
* [Usage](ApiUsage)

Wrapped equipment
* [Method of operation](WrappedEquipment#method-of-operation)
* [What class does ``obs.api.makeApi`` wrap?](WrappedEquipment#what-class-does-obsapimakeapi-wrap)
* [How to fake your hostname](WrappedEquipment#how-to-fake-your-hostname)
* [Decorated methods and properties](WrappedEquipment#decorations)
* [Expected interface(s)](WrappedEquipment#expected)
  * [The Constructor](WrappedEquipment#the-constructor)
  * [The Connected property](WrappedEquipment#the-connected-property)
  * [The Digest property](WrappedEquipment#the-digest-property)
  * [The Logger](WrappedEquipment#the-logger)
* [Logging](Wrapped#logging)
* [Error reporting](Wrapped#errors)

Developing an API for an existent driver class
* [Goals](Development#goals)
* Stages
  * [Select a class](Development#pick_a_class)
  * [Decorate the class](Development#decorate_the_class)
  * [Verify the Locator](Development#verify_locator)
  * [Make an API wrapper](Development#make_an_api_wrapper)
* Testing
  * [Test a Local API](Development#test_local_api)
  * [Test a Remote API](Development#test_remote_api)
* [Guidelines](https://github.com/blumzi/LAST_WebApi/wiki/Development#guidelines)

Observation Control System (OCS)
* [Roles and Objects](OCS#roles_and_objects)
* [Plans](OCS#plans)
* [Scheduler](OCS#scheduler)
* [OCS](OCS#ocs)
* [SuperUnit](OCS#super_unit)

Units
* [API](units#api)
