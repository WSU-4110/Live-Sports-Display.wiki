# Meeting Minutes
## January 26th, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell, Ayman

## January 19th, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell

## February 2nd, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell, Ayman

## February 9th, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell

## February 16th, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell

## February 23rd, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell

## February 29rd, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Mitchell, Ayman

## March 7th, 2024
**Attendees** - Jordan, Tim, Najib, Mitchell, Ayman

## March 29th, 2024
**Attendees** - Jordan, Tim, Najib, Rory, Ayman

## April 5th, 2024
**Attendees** - Jordan, Tim, Rory, Ayman, Mitchell


# Sprints
## Sprint 1 Check-Ins

**OCR**
- Parsing text is being worked on more with good progress in image processing.
- Pre-processing has not been used but is needed, as some of the text is different from what it should be but is overall in the right format.

**API**
- Mitchell has successfully implemented API calls, displaying data in JSON format from current game rankings. Live data integration for displaying players during the game is in progress.
- Rory is setting up API calls in Python and working on getting live calls functional.

**Hardware**
- Tim has both displays working as intended with a required library for his specific hardware.
- Jordan is facing issues with the current display and plans to wipe and flash it for a complete setup.

**Github Requirements**
- All individual branches have been created.
- Code reviews will be conducted during future meetings.

**Individual Stories for Assignment 3**

- **Use Cases for the System**
  - Must be collaboratively developed.

- **Distributed Specific Stories**
  - **Najib** - FR15 Roster database for checking OCR Parsing
  - **Rory** - FR4 Working API
  - **Tim** - FR13 Formatting words on display, actions of words
  - **Jordan** - FR7 Hardware Networking Function General
  - **Ayman** - FR8 Inform user on image upload requirements



## Sprint 1 Hard Check-Ins

**OCR**
- Najib and Ayman are currently looking into a database to store data and will be looking into Django for that. 

**API**
- Mitchell and Rory have finished their tasks for sprint 1.
- Django web server is properly working and is functional, python functions are needed to be added.

**Hardware**
- Jordan and Tim had got their tasks done for sprint 1 and are properly displaying information on their LED matrices.

**Presentation 2 debrief**
- Will be looking into making videos to show what our code does and how it is working.
- PowerPoint presentation will be created and made and worked on after today.

**Django Workshop**
- Jordan had shown us how to work Django and what we needed to do for it to work on our own computers. 
- Installing a virtual machine to run Django is necessary.





## Sprint 2 Check-Ins

**Discussion for sprint 2**

**Code Review**
- Code review is in the process as each member has to look over slides on it.
- Members need to watch videos on pull requests and merge properly without deletion.
- Jordan will be finding videos on how to collaborate better to clean up with the branches.
- Must review in each branches and make sure their up to date.

**Wiki Page Clean-Up**
- We must start working on cleaning up the wiki page and not get behind and fix the readme.md.

**Can everyone run the website locally?**
- Jordan and Tim have ran the website locally and are working it.
- Rory has it up but not running at the moment.
- Ayman, Mitchell, and Najib do not have it set up yet.

**Hardware**
- Tim will keep working on formatting the string names within the matrix so it will be ready for when OCR is ready. 
- Display cases need to be fully functional and set up.
- Raspberry pi’s will be set up within the web server and to determine what display the user wants to connect to. 
- Working on the live string that is sent from the API.

**OCR**
- OCR will try to implement a file conversion so it will be able to use any type of file.
- Team will focus on editing current code and figuring out how to format the string with the best way to send it to the API.

**API**
- Need to be able to get strings to the OCR to API to web server, and finally to the hardware.
- The API team will need to make a page for all the other related statistics in the future.
- Web Server will need to have a selection within the API page to select specific players to display stats.


## Sprint 2 Soft Check-in

**OCR**
- Sprint 2 is going good, focusing on file types to be processed. 
- We want the other test images working as intended. 
- Manual input for player is needed to be implemented.

**Hardware**
- Hardware cases about to be done.
- Need to work on networking. 

**API**
- Time issues for making calls during game, may need to use the other API.
- Mitchell changing to NFR1, manual input of players and teams for API calls.
- Discussed how the json is doing to be formatted for class.

**Web Server**
- New html doc to be made with javascript to select players or teams to display. 
- Research to be done over next two days about hosting with the internet.

**GitHub**

- Learning Git more is needed.

## Sprint 2 Review

**Get hardware more sorted out for deployment** 

**API and OCR team will focus on the website mainly now**

**Website Needs**
- How to video or steps.
- Documentation and display versions.
- Contact us page.

**Game schedule page - Rory and Mitchell**

**Navigation and roster page - Ayman and Najib**

**Home page - Jordan and Tim**

**Heroku explanation**



***



## Sprint 3 Check-Up

**Code Review**
- Went over it briefly for assignment due and to get everyone up to date on how to do it.

**Homepage**
- Homepage has been updated by Jordan and is now more sleek.

**Result and Upload Page**
- Najib and Ayman will be focused on setting this up fully and working with any png file with names.
- Implement Najib’s code into website/merge your codes.

**Navigation Bar**
- Navigation bar fix for all html document.

**Stats Page**
-Will be implementing Rory’s code into Jordan’s display.
- Is the page calling too many api calls?

**SSH Implementation**
- Will be using pytunnel to get a proper SSH.
- No longer have to celery or Redis for asynchronous tasks, as there were problems with SSH. 

**Closing Remarks**
- Overall going well, the project is coming together well.
- Keep up with the GitHub collaboration. 



***


## Sprint 3 Review

**Final things that need to be done**
- Things on websites that need to be changed comment about it.
- Case has been finished.
- Small things need to be touched up with source code for Jordan’s hardware.
- Need to add homepage pictures for finished display.
- Navigation needs to be fixed for responsiveness.
- Repository needs to be cleaned up.

**Stats Page**
- Do not have opacity throughout the page at all.
- Use Containers throughout the style.
- Need to have all things for not playing to be padded into the middle of the page.
- Make the league standings and game schedule two buttons on one line under the typed input.
- Make the game schedule to be in 12 hour format and add EST.
- Add input validation for stats.

**Upload Roster Page**
- Need to look at text parsing to determine any errors on why some names aren’t picked up.
- Navigation bar needs to be fixed and routed properly.
- Fix up formatting and styling for the page mainly.
- Change button wording to be more precise.

**GitHub**
- Add more in for the technology stack, and create a how to instead of the home page for the wiki.

**Presentation**
- Finish the final presentation documentation and fix any issues that may have issues with it.
- Video of the stats working on both website and hardware.
- Jordan will do the overview of the project and explanation of how the overall project worked out.
- Mitchell and Rory will explain the meeting minutes.
- Jordan and Tim will still SSH into the displays and show it working directly with the website and code.
- Ayman and Najib will go over their OCR code and will explain their process.


***


# General Meetings

## January 19th, 2024 ##

**Team Overview**
- Hardware Team
  - Discussed purchasing options.

- API Team
  - Explored potential for integrating football and basketball APIs into the chat.
  - Noted that football API incurs charges at a point.
  - Expressed willingness to invest in quality APIs
  - Suggested tracking game times to minimize unnecessary API calls during off game hours.

- Webserver Team
  - Discussed the possibility of using Django for the use of webserver.

- OCR Team
  - Investigated a website for OCR capabilities.
  - Conducted tests with capture2text.
  - Determined that it's free and might require webserver integration.

**General Team Meeting**
- Discussed project timeline.
- Aim to complete the project by spring break, followed by a debugging phase.
- Emphasized the importance of early completion to allocate more time for other classes.

**Presentation Planning**
- Assigned roles for the upcoming presentation.
- Each member is required to prepare a slide as part of presentation.
- Members are encouraged to add a research slide.


## January 26th, 2024 ##

**Stakeholders & Features**
- Clients:
  - WiFi Connectivity.
  - Connection to webserver.
  - LED display functionality.
  - Power to the system.
  - Working API for live data.
  - Error handling.
  - Image upload requirements info
  - Processor connection selections.
  - Manual data input.
  - OCR data read back & confirmation.
  - Game selection for player override. 

- Providers:
  - Power and WiFi connectivity.

- General Requirements:
  - Image preprocessing
  - Formatting words on display.
  - Hardware networking function.
  - Case for hardware
  - Special animations.
  - Live string formatting.
  - Hardware environment.
  - Identifying hardware IP address.
  - Game checker.
  - OCR parsing roster database.

**Research Roles**
- API: Still testing, I/O requirements, number of calls, latency.
- OCR: Testing preprocessing requirements, postprocessing ideas, priority.
- Webserver(Django): Learned about configuring Django and running code on server, priority.
- Hardware: Display and bonnet coming soon, priority, boot RPI's, configure, research best OS, power supply research.

**Git Responsibilities**
- Established team Git.
- SRS forms upload.

## February 2nd, 2024 ##
**Group Research Review**
- API: Using free trial to integrate API within python.
- OCR: Develop OCR capabilities in python.
- Hardware: Progress nearly complete, focusing on LED display functionality. 

**Goals for sprint 1**
- API: Develop functionality to accept array of player last names and respond corresponding data from API using python.
- OCR: Implement OCR functionality in python to extract player names from images.
- Webserver: Aim to finalize the tutorial within this month.
- Hardware: Achieve display of words on hardware setup.

## March 7th, 2024 ##

- Need all requirements done by the end of spring break.
- Need the web server to be fully functional. 
- Trying to figure out the best way to use SSH with raspberry pi.
- Need to make sure the names and stats will be called.
- Need to figure out if it would be best to send the API calls as an object or string.