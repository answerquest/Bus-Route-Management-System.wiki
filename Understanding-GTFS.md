## Official docs n Data
* [GTFS Specifications] (https://developers.google.com/transit/gtfs/)
* Pune's old GTFS feed, the last one we've gotten from PMPML, dated around 2010: https://drive.google.com/open?id=0B8sY5vZfk1W5Z1dZa2dmTlY4aHc

## Earlier work / study done
https://datameet.hackpad.com/Public-Transport-GTFS-Format-Analysis-soh7vdzRsW5 (will import relevant stuff from there)

## Similar Projects
https://github.com/google/transitfeed/wiki

## GTFS related resources on the web
http://transitfeeds.com : Seems like a hub for transit providers. They have a great way of browsing through the data. You can open an operator's GTFS feed, see the routes, stops etc. Example : [Manila, Philippines](http://transitfeeds.com/p/philippines/71/latest). Even shows warnings where the submitted feed file deviates. One point noted : the transit system can introduce additional columns in the data And while browsing this one can really get to learn about the GTFS system.

https://transit.land/playground/ : Visualizes routes and stops by map view in LA, USA

## Study of another transit system's GTFS: 
from [Manila, Philippines](http://transitfeeds.com/p/philippines/71/latest)

### Stops
Most of the stop information is stored in a fairly straightforward way in `stops.txt`. Every stop has a latitude-longitude.

### Routes
Route information is spread across 4 files : `routes.txt, trips.txt, stop_times.txt and frequencies.txt`.
