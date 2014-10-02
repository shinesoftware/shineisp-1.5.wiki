The Base module helps to maintain all the common features of the ShineISP project. For instance we need in all the modules the localization module, so we have created a "language" service. The status value like active, disabled, of the records distributed in all the modules have to be handled by the Base module too.

These are the common services shared in the whole project modules:

* [Country](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L143)
* [Region](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L163)
* [Province](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L153)
* [Language](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L133)
* [Settings](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L173)
* [Status](https://github.com/shinesoftware/shineisp2/blob/master/module/Base/Module.php#L183)

In each module you can use these features by calling the service.