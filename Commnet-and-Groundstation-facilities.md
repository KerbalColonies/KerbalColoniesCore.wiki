Used to create a commnet node for communicating with your vessels.

<br>

## KCCommNetFacility

Required parameter:<br>
* range (double): The range for the commnet node for this level<br>
Each KK group gets its own commnet node.

Does not require a KK groundstation facility in the basegroup anymore.

<br>

## KCGroundstationFacility

The manned version of the Commnet facility

Required parameters:<br>
* range (double)
* kerbalRange (double)
* kerbalMultiplier (double)

The range for each node from this facility is calculated the following way:
(range + kerbalRange * kerbals) * (1 + kerbalMultiplier * kerbals)
The range, kerbalrange and kerbalMultiplier are from the nodes level