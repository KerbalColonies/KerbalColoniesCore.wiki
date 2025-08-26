An early and inefficient way of producing EC

## type: KCFuelCellFacility

## Required parameter in the levelnode
* ECProduction (double): the EC/s when this facility is running<br>
does not support production throttling

The ECProduction parameter **needs** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.

## Optional parameters in the levelnode
* ResourceConsumption (node): consumption per second, same format as the "resources" node


E.g.
    KCFacilityConfig
    {
        name = KCFuelcellFacility
        displayName = Fuelcell Facility
        type = KCFuelCellFacility
        category = EC generators

        level
        {
            0
            {
                basegroupName = KC_Base_FuelCell_T1
                resources { RocketParts = 800 }

                upgradeTime = 400

                // Stock: 400 ec / 0.45lf + 0.55ox
                // KC: 450 ec / 0.45lf + 0.55ox
                // KC is more efficient because no space and weight concers or something like that
                // Or just choose any other reason
                ECProduction = 900

                ResourceConsumption
                {
                    LiquidFuel = 0.9
                    Oxidizer = 1.1
                }
            }
            1
            {
                basegroupName = KC_Base_FuelCell_T2
                resources { RocketParts = 400 }

                upgradeTime = 450
                upgradeType = withGroupChange
                ECProduction = 1350

                ResourceConsumption
                {
                    LiquidFuel = 1.35
                    Oxidizer = 1.65
                }
            }
            2
            {
                basegroupName = KC_Base_FuelCell_T3
                resources { RocketParts = 400 }

                upgradeTime = 675
                upgradeType = withGroupChange
                ECProduction = 1800

                ResourceConsumption
                {
                    LiquidFuel = 1.8
                    Oxidizer = 2.2
                }
            }
        }
    }