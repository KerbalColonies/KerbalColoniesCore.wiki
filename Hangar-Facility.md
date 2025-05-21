Used to store vessels in a colony

The store button can only store the currently active vessel.
Please note that the vessel size during the flight might vary from the editor vessel size.

Vessel can be loaded during the flight or from the ksc.

## type: KCHangarFacility

## Required parameters in the levelnode
* x (double): x-size of the hangar in meters
* y (double): y-size of the hangar in meters
* z (double): z-size of the hangar in meters
* capacity (int): how many vessels can be stored

All of these parameters **need** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.