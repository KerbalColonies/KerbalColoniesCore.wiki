# Facility config files

A facility config contains two parts, the root node and the level nodes.

All facilities have default parameters, some are required and some are optional.<br>
Facilities often contain additional parameters, please look at the wiki page of the respective facility.<br>

## Root node
A root node must be named "KCFacilityConfig" and may be placed anywhere in the gamedata folder.<br>

### REQUIRED parameters:
* name (string): the name of the facility refered to in the configs, it **must** be unique
* displayName (string): the name of the facility shown to the player ingame, while it's recommended to keep it unique it can be duplicated
* type (string): the name of the type

### Optional parameters:
* category (string): changes the "type" that is displayed in the CAB and production facility lists. It is used to show a proper display name there instead of the c# class name and it's also useful to group different facilities together, e.g. all of the commnet/groundstation facilities have the same category.
* hidden: if this parameter is in the node then this facility won't be visible in the production facility and thus can't be built normally. The value of this parameter does not matter, only if it is there. It was intended to prevent legacy facilities from being built.

### types:
the types are the name of the c# class, KC itself has the following types available:
* KC_CAB_Facility
* KCStorageFacility
* KCCrewQuarters
* KCResearchFacility
* KCMiningFacility
* KCProductionFacility
* KCResourceConverterFacility
* KCHangarFacility
* KCLaunchpadFacility
* KCCommNetFacility
* KCGroundstationFacility
* KCECStorageFacility
* KCWindturbineFacility
* KCFuelCellFacility
* KCFissionReactor
* KCFusionReactor

### level node:
A facility config must have an level node containing nodes with the level as name (referred to as subnodes), level 0 is required and used for creating the facility.
Normally facilities can be upgraded when aditionall level nodes are available.

Parameters:
* basegroupName (string): the name of the KK base group that gets copied when creating it, any KK group might be used for this, even custom ones, the requirement is that the basegroup **must** be on kerbin
* upgradeType (string): how the facility gets upgraded, currently supported types:
  * withoutGroupChange: (default if not defined) no change to the facility groups
  * withGroupChange: replaces the last group
  * withAdditionalGroup: adds an additional group to the facility
* resources: a node containing the required resources  for this level, it has the resouce config name as name (string) and the amount as value (double), see the example below
* Funds (double): the required funds for this level (if funds are available), can be a decimal number
* upgradeTime (double): how long it'll take to build/upgrade this level
* minCABLevel (int): The minimum CAB level, please refer to the CAB page for more information
* resourceUsage: same as resources but for active usage
* (deprecated) ~~ECperSecond (double): the EC consumption. For most facilities this is a fixed value but not for all, please refer to the facility pages for more information~~
* techNodes (string list): list of required tech nodes
  * description (string): custom description for the tech tree, default "Kerbal Colonies Facility"
  * manufacturer (string): default "MPW"
  * author (string): default "AMPW"
  * iconPath (string): relativ to GameData, default: KC.jpg

The level 0 node requires the basegroupName parameter.
The resources, the funds and the upgradetime have 0 as default value.

Example:

    KCFacilityConfig
    {
        name = CAB
        displayName = Colony Assembly Building
        type = KC_CAB_Facility

        level
        {
            0
            {
                basegroupName = KC_Base_CAB_T1
                resources { RocketParts = 10000 }
            }
            1
            {
                basegroupName = KC_Base_CAB_T2
                resources { RocketParts = 10000 }
                upgradeTime = 10000

                upgradeType = withGroupChange
            }
            2
            {
                basegroupName = KC_Base_CAB_T3
                resources { RocketParts = 15000 }
                upgradeTime = 25000

                upgradeType = withGroupChange
            }
            3
            {
                basegroupName = KC_Base_CAB_T4
                resources { RocketParts = 20000 }
                upgradeTime = 50000

                upgradeType = withGroupChange
            }
        }

        defaultFacilities
        {
            KCFuelcellFacility = 1 // 800
            KCECStorage = 1 // 2000
            KCBarracksFacility = 1 // 1000
            KCProductionFacility = 1 // 1500
            KCSimpleStorageFacility = 1 // 800
            KCLaunchpadSmallFacility = 1 // 500 + 10000 ore
            // 6600 rocketparts
        }
    }
