Welcome to the Bus-Route-Management-System wiki!

Project lead : Nikhil VJ, Contact : nikhil.js [at] gmail.com

## Concept Diagram
![concept diagram](http://i.imgur.com/Q4hmBHj.jpg)

## Updates
27.6.16: Overall design is ready, specifics being put in place. Nothing coded as of now.
<br>5.7.16: Basic working prototype for demonstrating stops and routes linkage created here: <http://busroutes.freewebsitehosting.cu.cc/>. Login with id: test, pw: test to explore it from the inside.
<br>13.7.16: Achieved reverse relationship linking between routes and stops. So now when we see a stop's profile, we get a list of the routes that pass by it. [Example](http://busroutes.freewebsitehosting.cu.cc/stop/sadhu-vaswani-chowk/)
<br>25.7.16: Built in timings/schedule fields for routes in the wordpress prototype. 
<br>25.7.16: Am seriously considering the option of building this completely inside wordpress itself.

## Narrowing Down
* A tool to help a public transit system like Pune's, digitize and easily manage their stops, routes and schedules data.
* Making any city's public transport system IoT-ready
* Putting bus stops and  bus routes on the map

### On technical side
* Making bus routes management stop-centric
* Make routes uniquely reference a central list of stops
* Automate GTFS creation from a database of stops and routes

### Join us for this project! Skills we're looking for:
* PHP (or a better way to put it all on cross-platform web browser interface!)
* MySQL (or a better way to store, retirieve and edit the data!)
* Mapping on the web, using leaflet.js or Mapbox (or better!)
* Javascript programming (or better!)
* Web interface design: CSS, Bootstrap, HTML (or better!)

> You don't have to have all these skills or perfection in any, if you just know the basics, that's enough. The most important skill is the ability to find code snippets online for what we want to do, and adapt them to our use case.


## Roadmap
![roadmap](http://i.imgur.com/xLwUH2Ol.jpg)

## Quick Links
* [Original design doc] (http://nikhilsheth.blogspot.in/2016/05/project-to-make-managing-bus-routes.html)
* [Some FAQs] (http://nikhilsheth.blogspot.in/2016/05/faqs-about-bus-routes-management-system.html)
* [GTFS specifications] (https://developers.google.com/transit/gtfs/)

# Sections:

## System-wide functions
[[Unique code/ID function]] 

Unique code/ID function : scan through existing db, should be unique, auto-generate with prefix if user chooses (like STOP1 STOP2... R01, R02...)

function unique( code_to_check, stop/route) 
first param is text string of user-entered code.
second param tells whether this is for stop or for route (and based on that function scans the stops or routes database)
returns : yes/no to say unique or not,
and suggested unique code if not.

Note: In addition to user-assigned unique code, system could also assign a permanent unique id which will never change for that stop while user-decided unique code might change. This system unique code should be created by system itself when new stop/route is created, not by this unique code function. Eg: the way wordpress assigns a unique id number to anything created, whatever the post type etc be.

[[Multilingual]]

Multilingual support : to discuss language tool : specific to PHP
Different strategies:
1. Just have 2 languages, default English & Marathi, so each text input has an -EN and -MR field.
2. At system-wide level we define the languages we are using, keep a language switcher, and systems takes text/descr field input in that language. Keep a default for fallback in case text hasn't been entered for a lang. eg: gTranslate plugin in wordpress. At view side also, there would be a language switcher.

### Phase 1 : Stops Management
[[Stops]]

[[Display stops]]

[[Create or Edit a Stop]]

### Phase 2 : Routes Management
[[Routes]]

[[Display Routes]]

[[Create or Edit a Route]]

### Phase 3 : GTFS Creation
[[Understanding GTFS]]

[[GTFS creation]]

### Phase 4,5 : Bells and Whistles; wrapping in a container like Wordpress plugin

## Other sites:
http://narasimhadatta.info/bmtc_query.html

https://transit.land/

http://transitfeeds.com/

## Paid Services:
[AddTransit] (https://addtransit.com/gtfs-transit-file.php) <br>
[Trillium] (http://trilliumtransit.com/gtfs/gtfs-manager/)