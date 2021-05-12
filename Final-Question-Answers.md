## Exercise 16.26 (Kimberley)
Add assertion and exception-throwing consistency checks within each class, to guard against inappropriate use. For instance, ensure that a Passenger is never created with pickup and destination locations that are the same; ensure that a taxi is never requested to go to a pickup when it already has a target location; etc.

* Added new exception within Passenger to ensure that pickup and offload were not the same place.
* Added a unit test to ensure that Location could not be negative numbers.

* For the Taxi class, added an assert statement to the Taxi constructor to ensure that the company parameter is not equal to null.
* Added a new exception to the Taxi class's setPickupLocation() method to check that the taxi has no target location when trying to set a new location.

## Exercise 16.27 (Alexander)
Report on the statistical information that is being gathered by taxis and the passenger source; also on taxi idle time and missed pickups. Experiment with different numbers of taxis to see how the balance between these two sets of data varies.

* I conclude, that on the condition that the number of passengers remains the same, as the number of taxis increase - the number of missed pickups will reduce and concurrently, the number of turns sat idle will increase. This is as direct result of the number of taxis available exceeding the demand for bookings. 
* As expected, as the number of taxis decrease - the time set idle will reduce due to a higher demand in each taxi's services, however, the number of missed pickups will also increase due to demand exceeding availability. 
* At exactly 5 taxis there will be no missed pickups and the smallest time idle while meeting that condition, so I believe this could be classed as the "sweet spot". As taxis increase beyond 5, missed pickups remain at 0, however time idle increases.
* This is proven by the test data gathered from running the taxi service with different numbers of taxis which is attached in an email.

## Exercise 16.28 (Evelyn)
Adapt the vehicle classes so that records are kept of the amount of time spent traveling to pickup locations and passenger destinations. Can you see a possible conflict here for shuttles?

* In the Vehicle method, new fields, getters and setters were added to count time spent travelling to the passenger and to the passenger's destination in the same way as the idle count.
* In the taxi's act() method, there is a check for whether target location is set, which means the taxi is not idle. A further if-else check can see if there is a passenger or not. If there is a passenger, then increment the count of travel to destination. If there is no passenger, then increment count of travelling to a passenger.
* Added print statements at the end of the Simulation class's run() method which retrieved the counts for each taxi and displays the figures.

* Re: shuttle conflict. The easiest logic to count a taxi's time spent travelling to collect a passenger is to figure out if it has a target location but passenger is null. To figure out if it is heading to a passenger's destination is when the taxi has both a target location and a passenger. The problem with shuttle is that it can be heading for another pickup but already have a passenger. It keeps a list of destinations without determining whether that is a pick-up location or a drop-off location. A different logic is required, like comparing the target location and going through the list of its passengers to see if it matches a destination.
