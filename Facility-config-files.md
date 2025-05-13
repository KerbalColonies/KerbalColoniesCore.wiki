# Facility config files

A facility config contains two parts, the root node and the level nodes.

All facilities have default parameters, some are required and some are optional.<br>
Facilities often contain additional parameters, please look at the wiki page of the respective facility.<br>

## Root node
A root node must be named "KCFacilityConfig" and may be placed anywhere in the gamedata folder.<br>

### REQUIRED parameters:
* name: the name of the facility refered to in the configs, it **must** be unique
* displayName: the name of the facility shown to the player ingame, while it's recommended to keep it unique it can be duplicated
* type: the name of the type

### types:
the types are the name of the c# class, KC itself has the following types available:
* KC_CAB_Facility
* KCStorageFacility
* KCCommNetFacility
* KCHangarFacility
* KCLaunchpadFacility
* KCCrewQuarters
* KCMiningFacility
* KCProductionFacility
* KCResourceConverterFacility
* KCResearchFacility

### level node:
A facility config must have an level node containing nodes with the level as name (referred to as subnodes), level 0 is required and used for creating the facility.
Normally facilities can be upgraded when aditionall level nodes are available.

Parameters:
* basegroupName: the name of the KK base group that gets copied when creating it
* upgradeType: how the facility gets upgraded, currently supported types:
  * withoutGroupChange: (default if not defined) no change to the facility groups
  * withGroupChange: replaces the last group
  * withAdditionalGroup: adds an additional group to the facility
* resources: a node containing the required resources for this level, it has the resouce config name as name, see the example below
* Funds: the required funds for this level (if funds are available), can be a decimal number
* upgradeTime: how long it'll take to build/upgrade this level

The level 0 node requires the basegroupName parameter.
The resources, the funds and the upgradetime have 0 as default value.

Example:

    KCFacilityConfig //the root node
    {
        name = CAB
        displayName = Colony Assembly Building
        type = KC_CAB_Facility
    
        level
        {
            0
            {
                basegroupName = KC_Base_CAB_T1
                resources { RocketParts = 5000 }
            }
        }
    
        defaultFacilities
        {
            KCBarracksFacility = 1
            KCProductionFacility = 1
            KCStorageFacility = 1
            KCLandingZoneSmallFacility = 1
        }
    }

# Kerbal Facilities

Most of the facilities can have/require kerbals to work.
These facilities have a "maxKerbals" parameter as additional requirement for the level 0 node, it gets passed over to higher level if not defined there.
The following facilities are kerbal facilities:
* KCCrewQuarters
* KCMiningFacility
* KCProductionFacility
* KCResourceConverterFacility
* KCResearchFacility