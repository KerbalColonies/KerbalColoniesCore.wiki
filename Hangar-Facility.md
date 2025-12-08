Used to store vessels in a colony

The store button can only store the currently active vessel.
Please note that the vessel size during the flight might vary from the editor vessel size.

Vessel can be loaded during the flight or from the ksc.

## type: KCHangarFacility

## Required parameters in the levelnode
* size (node):
  * name (int): dimension (0 indexed)
  * value (double): size

## Required parameters
* dimension >= 4:
  * DimCalculation: how new dimensions are calculated since vessels are 3d objects
    * Fixed: size = 1
    * Sum: sum of all previous dimensions
    * Product: product of all previous dimensions
    * RootProduct: nth root of the product

## Optional parameters in the levelnode
* capacity (int): how many vessels can be stored, default: 2^32 - 1 (int.MaxValue)
* resourceUsagePerVessel: see resourceUsage

All of these parameters **must** be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.