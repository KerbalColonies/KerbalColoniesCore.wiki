Used to store item in a colony

## type: KCStorageFacility

## Required parameter in the levelnode
* maxVolume (double): the volume of the storage facility, determines how many items can be stored.

The maxVolume parameter **needs** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.

## Optional parameters in the levelnode
* resourceWhitelist (string list, "," used as seperator): defines the resources that are allowed to be stored in this facility
* resourceBlacklist (string list, "," used as seperator): defines the resources that are forbidden from being stored in this facility
* range (float): how close the player has to be to a calculation node, default: 150
* RangeTypes (string list, "," used as seperator): the facility types that are used as additional nodes
* RangeFacilities (string list, "," used as seperator): the facility config names that are used as additional nodes
* UseGravityMultiplier (bool): multiplies the range with the gravity at the facilities location. Useful on high gravity planets because landing accuratly there is much more difficult
  * MinGravity (float): Minimum gravity multiplier, default 1
  * MaxGravity (float): Maximum gravity multiplier, default 1


## Range calculations
The own facility will **always** be used to calculate if the player is near it and the same range is used for all calculations.<br>
All facilities (except the CAB) may be used as nodes.<br>
The RangeTypes and RangeFacilities are used in a XOR configuration, so a facility must only be in one of the lists to be used as node.


E.g.

    0
    {
        basegroupName = KC_Base_Fuel_T1
        resources { RocketParts = 200 }

        upgradeTime = 200
        maxVolume = 250000

        resourceWhitelist = RocketParts,Ore
    }
    1
    {
        basegroupName = KC_Base_Fuel_T2
        resources { RocketParts = 500 }

        upgradeTime = 300
        maxVolume = 500000
        upgradeType = withGroupChange

        resourceBlacklist = Oxidizer
    }