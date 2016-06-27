Welcome to the Bus-Route-Management-System wiki!
## Current status of project:
27.6.16: Overall design is ready, specifics being put in place. Nothing coded as of now.

## Narrowing Down
* A tool to help a public transit system like Pune's, digitize and easily manage their stops, routes and schedules data.
* Making any city's public transport system IoT-ready
* Putting stops and bus routes on the map
### On technical side
* Making bus routes management stop-centric
* Make routes uniquely reference a central list of stops
* Automate GTFS creation from a database of stops and routes

## Roadmap
![roadmap](http://i.imgur.com/xLwUH2Ol.jpg)

# Quick Links
* [Original design doc] (http://nikhilsheth.blogspot.in/2016/05/project-to-make-managing-bus-routes.html)
* [Some FAQs] (http://nikhilsheth.blogspot.in/2016/05/faqs-about-bus-routes-management-system.html)
* [GTFS specifications] (https://developers.google.com/transit/gtfs/)

# Main functions

Unique code/ID function : scan through existing db, should be unique, auto-generate with prefix if user chooses (like STOP1 STOP2... R01, R02...)

function unique( code_to_check, stop/route) 
first param is text string of user-entered code.
second param tells whether this is for stop or for route (and based on that function scans the stops or routes database)
returns : yes/no to say unique or not,
and suggested unique code if not.

Note: In addition to user-assigned unique code, system could also assign a permanent unique id which will never change for that stop while user-decided unique code might change. This system unique code should be created by system itself when new stop/route is created, not by this unique code function. Eg: the way wordpress assigns a unique id number to anything created, whatever the post type etc be.

Multilingual support : to discuss
language tool : specific to PHP
Different strategies:
1. Just have 2 languages, default English & Marathi, so each text input has an -EN and -MR field.
2. At system-wide level we define the languages we are using, keep a language switcher, and systems takes text/descr field input in that language. Keep a default for fallback in case text hasn't been entered for a lang. eg: gTranslate plugin in wordpress. At view side also, there would be a language switcher.


# Sections:

## Phase 1
[[Stops]]

[[Display stops]]

[[Create or Edit a Stop]]

## Phase 2
[[Routes]]

[[Display Routes]]

[[Create or Edit a Route]]

## Phase 3
[[Understanding GTFS]]

[[GTFS creation]]

## Phase 4

# Other sites:
http://narasimhadatta.info/bmtc_query.html

https://transit.land/

http://transitfeeds.com/
