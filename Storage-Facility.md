Used to store item in a colony

Currently lists **ALL** items in the partResourceLibrary

## type: KCStorageFacility

## Required parameter in the levelnode
* maxVolume (double): the volume of the storage facility, determines how many items can be stored.

The maxVolume parameter **needs** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.