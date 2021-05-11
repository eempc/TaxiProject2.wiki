Questions have been allocated to each team member.

16.26 - KM
16.27 - AQ
16.28 - EC

### Exercise 16.26 (Kimberley)
Add assertion and exception-throwing consistency checks within each class, to guard against inappropriate use. For instance, ensure that a Passenger is never created with pickup and destination locations that are the same; ensure that a taxi is never requested to go to a pickup when it already has a target location; etc. 

Identified the following possible places to insert more asserts and exceptions:

* Passenger constructor to do the thing - Done
* Prevent negative number of taxis - This can't happen as vehicles is a linked list.
* Assert coordinates are not negative in addition to the exceptions - Location already does this but added test.
* Anything else you can be bothered with - I think I'm out of ideas.

### Exercise 16.27 (Alexander)
Report on the statistical information that is being gathered by taxis and the passenger source; also on taxi idle time and missed pickups. Experiment with different numbers of taxis to see how the balance between these two sets of data varies. 

* First stage print out idle times per taxi then see what values occur with different numbers of taxis (may need large sample number)
* Subsequent ideas are to output a log file which could then be read to generate graphs and stuff
* Anything else that takes your creative liberty

### Exercise 16.28 (Evelyn)
Adapt the vehicle classes so that records are kept of the amount of time spent traveling to pickup locations and passenger destinations. Can you see a possible conflict here for shuttles?

* The task is opposite of counting idle time, i.e. counting transit time, firstly with print statements
* Same future ideas, maybe an output log file and fancy charts
* Waffle something about the implications for shuttles (not sure yet)
