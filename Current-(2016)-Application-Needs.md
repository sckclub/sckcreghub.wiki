#Biggest limitations of the current 2016 system

##Regatta Admin
The main steps in setting up a regatta:
* Setting up regatta name and details
* importing order of events
* creating a custom home page for the regatta  (logo, start/end dates/links to LOC, ..)
* Managing registration fees
are all done manually in Visual Studio and MS SQL Studio.  This can easily eat up 10-20 hrs if the LOC (the local organizing committee who are putting on the regatta) are not clear about their own regatta. 

##Teamboat entries
When entering multiple paddlers in a team boat, we have a reasonable system for K2 and C2 boats, but need to provide the same for C4 and K4 boats.  Currently coaches must use a JRaceman-type approach of assigning common Boatcodes to paddlers in the same boat - this results in many accidentally incomplete boats.
 
##Team Paddler Management
One useful feature of the system is that it makes all paddlers entered in previous regattas available to the coach.  This enables the coach to avoid having to reenter names, birthdays, membership numbers etc for every regatta.  But after 4 years, many clubs lists are full of paddlers no longer with the club, or at least not interested in entering the current regatta.  We need tp provide a mechanism for the coaches to indicate which paddlers are candidates for the current regatta and hide the rest.

##Ease of use
There are a lot of things we can do to speed the coaches progress through the tasks if entering their paddlers in all desired events and helping them check they have done so correctly.  Simple functionality such as custom filters for tables, remembering the discipline of a paddlers, easily tracking the number of events the paddler is already entered in and warning when they approach the regatta's event limits, would all speed up the process a lot. 
