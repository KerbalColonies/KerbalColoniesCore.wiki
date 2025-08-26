Generates EC based on the atmosphere density at it's location.<br>
The ECperSecond parameter is used to calculate the production.

## type: KCStorageFacility

## Optional parameters in the levelnode
* Maxproduction (double)
* Minproduction (double)

E.g.

    KCFacilityConfig
    {
        name = KCWindturbine
        displayName = Wind turbine
        type = KCWindturbineFacility
        category = EC generators

        level
        {
            0
            {
                basegroupName = KC_Base_Fusion
                resources { RocketParts = 3000 }

                upgradeTime = 400

                ECperSecond = 450
                Maxproduction = 800
                Minproduction = 0
            }
        }
    }