## Exercise 16.26 (Kimberley)
Add assertion and exception-throwing consistency checks within each class, to guard against inappropriate use. For instance, ensure that a Passenger is never created with pickup and destination locations that are the same; ensure that a taxi is never requested to go to a pickup when it already has a target location; etc.

Added new exception within Passenger to ensure that pickup and offload were not the same place.
Added a test to ensure that Location could not be negative numbers.


## Exercise 16.27 (Alexander)
Report on the statistical information that is being gathered by taxis and the passenger source; also on taxi idle time and missed pickups. Experiment with different numbers of taxis to see how the balance between these two sets of data varies.

Added functionality to ensure that number os taxis could not be zero or a negative number.
** AQ to provide details on experiment effect on idle times **
** Log idle times for taxis **

## Exercise 16.28 (Evelyn)
Adapt the vehicle classes so that records are kept of the amount of time spent traveling to pickup locations and passenger destinations. Can you see a possible conflict here for shuttles?

Implemented transit time count.
Added the ability to count time spent travelling to the passenger and to the passenger's destination.
Added print statements.
Assert that company is not equal to null.