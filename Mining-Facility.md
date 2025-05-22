Used to gather ore and metalore locally.

Currently has fixed rates and only supports ore and EL metalore, a rework is planned.

## type: KCMiningFacility

## Required parameters in the levelnode
* maxOre (double): the maximum amount of ore that can be stored in a miningfacility
* maxMetalOre (double): the maximum amount of metal ore that can be stored in a miningfacility
* oreRate (double): how much ore each engineer mines per kerbin day
* metalOreRate (double): how much metal ore each engineer mines per kerbin day

All of these parameters **need** to be present in the level 0 node but may be left empty in higher levels, then the lower level value is used.