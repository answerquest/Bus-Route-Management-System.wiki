Welcome to the Bus-Route-Management-System wiki!

# Narrowing Down
* Making any city's public transport system IoT-ready
* Making bus routes management stop-centric
* Putting stops and bus routes on the map

# Roadmap:
![roadmap](http://i.imgur.com/xLwUH2Ol.jpg)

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

## [[Display stops]]

## [[Create / Edit Stop]]
Enter unique stop code
Set location on map
Proximity check

To explore : one stop, as entered in PMPML data, is usually two stops on either side of a street. Or for big junction like Swargate or PMC it could even be 4 to 8 different locations, and different bus routes use diff locations. So we could build in a way to disaggregate between these.

Bulk upload stops data: detect & resolve duplicates

Expiry date on a stop to decommission it : post that date, the stop may automatically disappear from routes it was listed on. -> Possibility of a replacement stop

## [[Display Routes]]

## [[Create/Edit Route]]
Enter unique Route num/code

Stops sequence : Relationship of stops


# Other sites:
http://narasimhadatta.info/bmtc_query.html
