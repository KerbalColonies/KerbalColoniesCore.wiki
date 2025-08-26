Used to gain science at a colony

Currently has a fixed rate.

## type: KCResearchFacility

## Required parameters in the levelnode
* scienceRate (double): science points per researcher per kerbin day
* maxScience (double): maximum science points that can be stored in the facility

All of these parameters **need** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.

## EC consumption
The ECperSecond is multiplied with the current kerbal count