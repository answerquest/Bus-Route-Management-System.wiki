## Official docs n Data
* [GTFS Reference] (https://developers.google.com/transit/gtfs/reference/)
* Pune's old GTFS feed, the last one we've gotten from PMPML, dated around 2010: https://drive.google.com/open?id=0B8sY5vZfk1W5Z1dZa2dmTlY4aHc

## Earlier work / study done
https://datameet.hackpad.com/Public-Transport-GTFS-Format-Analysis-soh7vdzRsW5 (will import relevant stuff from there)

## Similar Projects and Related Links
https://github.com/google/transitfeed/wiki <br>
http://nationalrtap.org/supportcenter/Builder-Apps/GTFS-Builder <br>
https://github.com/lamphanviet/gtfs-creator <br>
http://conveyal.com/projects/open-data-tools/ <br>
https://addtransit.com/gtfs-transit-file.php <br>
http://transitapp.com/ <br>

## GTFS related resources on the web
http://transitfeeds.com : Seems like a hub for transit providers. They have a great way of browsing through the data. You can open an operator's GTFS feed, see the routes, stops etc. Example : [Manila, Philippines](http://transitfeeds.com/p/philippines/71/latest). Even shows warnings where the submitted feed file deviates. One point noted : the transit system can introduce additional columns in the data And while browsing this one can really get to learn about the GTFS system.

https://transit.land/playground/ : Visualizes routes and stops by map view in LA, USA

https://groups.google.com/forum/#!forum/transit-developers : Transit Developers : active google group of people from around the world working in this sector

# Study of another transit system's GTFS: 
from [Manila, Philippines](http://transitfeeds.com/p/philippines/71/latest)

### Stops
Most of the stop information is stored in a fairly straightforward way in `stops.txt`. Every stop has a latitude-longitude.

stop_id | stop_code | stop_name | stop_desc | stop_lat | stop_lon | zone_id | stop_url | location_type | parent_station | wheelchair_boarding | stop_direction
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
LTFRB_4988 |  | Tutuban PNR |  | 14.61130477 | 120.9731197 |  |  | 0 |  | 0
LTFRB_4991 |  | Blumentritt PNR |  | 14.62256879 | 120.9845996 |  |  | 0 |  | 0


### Routes
Route information is spread across 4 files : `routes.txt, trips.txt, frequencies.txt and stop_times.txt`.

Taking one route and seeing how it's laid out across these files:

routes.txt:

agency_id | route_short_name | route_long_name | route_desc | route_type | route_url | route_color | route_text_color | route_bikes_allowed | route_id
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
LTFRB |  | Alabang (Starmall) Lagro | South Luzon Expressway / Montillano St Intersection, Muntinlupa City, Manila - Quirino Highway / La Mesa Road Intersection, Calcoocan City | 3 |  |  |  | 0 | LTFRB_PUB1001

So the route's UID is `LTFRB_PUB1001`. The one route expands in `trips.txt` to have 2 trips with their unique `trip_id`.

trips.txt:

route_id | service_id | trip_short_name | trip_headsign | route_short_name | direction_id | block_id | shape_id | wheelchair_accessible | trip_bikes_allowed | trip_id
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
LTFRB_PUB1001 | 724594 |  |  |  |  |  |  | 0 | 0 | 724609
LTFRB_PUB1001 | 881578 |  |  |  |  |  |  | 0 | 0 | 883805

So one route breaks into two trips: `724609 and 883805`.

Basically, a route consists of multiple trips. In the simplest expansion (which we had in Pune's last GTFS), each and every trip a bus carrying that route number makes in a day, is called a 'trip' and each one would have to be listed in `stop_times.txt` (which we'll see further below). But thanks to `frequencies.txt`, the tedium can be avoided if you have a sequence of trips that are identical and happening at a constant frequency.

All the trips under route `LTFRB_PUB1001` have a frequency entry in `frequencies.txt`.

frequencies.txt:

trip_id | start_time | end_time | headway_secs | exact_times
--- | --- | --- | --- | --- | 
724609 | 6:00:00 | 23:00:00 | 600 | 0
883805 | 7:00:00 | 22:00:00 | 1200 | 0

And finally, the biggest file in any GTFS : `stop_times.txt`. Each trip listed in `trips.txt` is expanded here into a sequence of stops. (So one line for first stop, another line for second stop, and so on)

stop_times.txt:

trip_id | stop_sequence | stop_id | arrival_time | departure_time | stop_headsign | route_short_name | pickup_type | drop_off_type
--- | --- | --- | --- | --- | --- | --- | --- | --- | 
724609 | 1 | LTFRB_2622 | 0:00:00 | 0:00:00 |  |  | 0 | 0
724609 | 2 | LTFRB_2619 | 0:06:00 | 0:06:00 |  |  | 0 | 0
724609 | 3 | LTFRB_2616 | 0:12:27 | 0:12:27 |  |  | 0 | 0
724609 | 4 | LTFRB_2614 | 0:16:13 | 0:16:13 |  |  | 0 | 0
724609 | 5 | LTFRB_2613 | 0:18:09 | 0:18:09 |  |  | 0 | 0
 | .. | | | | | | |
724609 | 121 | LTFRB_790 | 3:26:09 | 3:26:09 |  |  | 0 | 0
724609 | 122 | LTFRB_789 | 3:27:26 | 3:27:26 |  |  | 0 | 0
724609 | 123 | LTFRB_788 | 3:28:54 | 3:28:54 |  |  | 0 | 0
883805 | 1 | LTFRB_2622 | 0:00:00 | 0:00:00 |  |  | 0 | 0
883805 | 2 | LTFRB_2619 | 0:06:00 | 0:06:00 |  |  | 0 | 0
883805 | 3 | LTFRB_2616 | 0:12:27 | 0:12:27 |  |  | 0 | 0
883805 | 4 | LTFRB_2614 | 0:16:13 | 0:16:13 |  |  | 0 | 0
883805 | 5 | LTFRB_2613 | 0:18:09 | 0:18:09 |  |  | 0 | 0
 | .. | | | | | | |
883805 | 122 | LTFRB_789 | 3:27:26 | 3:27:26 |  |  | 0 | 0
883805 | 123 | LTFRB_788 | 3:28:54 | 3:28:54 |  |  | 0 | 0

The timings under the columns `arrival_time` and `departure_time` (kept identical here) start with a generic 0:00:00 (hr:min:sec format) for first stop and then are incremented by some minutes and seconds at every subsequent stop. This is not actual time-of-day, but rather it is like a stop-watch and shows the time it takes to travel from one stop to the next. The actual times in the day are decided by values in `frequencies.txt`, namely `start_time, end_time, headway_secs`. (last field being frequency in seconds.)

Since majority of bus routes in Pune and other cities operate on a similar pattern, its probably a good idea to go with provisioning `frequencies.txt` in our GTFS.

Note: For the time being, I'm not being able to find a trip under this route going in the reverse direction. In cities like Pune, the return trip can have a different set of stops than the onward trip because of one-way roads, diversions etc. My guess at this time is that we have to provision another set of `trip_id`'s for the same route in `trips.txt` and `frequencies.txt`, and in `stop_times.txt` lay out that trip with the return sequence of stops.