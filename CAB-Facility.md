The colony assembly building is the core of a colony and as such each colony must have exactly one CAB.<br>
If more than one CAB config was found then the user can choose which one to build, if none was found then this mod can't work.

# defaultFacilities and priorityDefaultFacilities
A CAB facility should contain default facilities that are free and instantly placed when a colony is built.<br>
Both are config nodes that are in the root node and contain the config names of other facilities alongside their quantity.<br>
The only difference is that the priorityDefaultFacilities are placed BEFORE the CAB is placed and the defaultFacilities AFTER the CAB is placed.

# CAB upgrades and levels
With the v1.1 upgrade CABs can be upgraded and other facilities might need a higher CAB level to be built/upgraded.<br>
Our configs are made to have 3 upgrades for the CAB so the max CAB level requirement for facilities is also 3.

If you want to offer higher level CABs for the colony creation you can do this by having 0 upgrade time, cost and funds for the higher level.<br>
The basegroup from the highest free level is used but the resource cost from level 0!!!

# Example:
This would create a level 1 CAB with the group "KC_Base_CAB_T2"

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

