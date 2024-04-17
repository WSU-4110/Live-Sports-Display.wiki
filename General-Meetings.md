# January 19th, 2024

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

<br><br><br>

# January 26th, 2024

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

<br><br><br>

# February 2nd, 2024
**Group Research Review**
- API: Using free trial to integrate API within python.
- OCR: Develop OCR capabilities in python.
- Hardware: Progress nearly complete, focusing on LED display functionality. 

**Goals for sprint 1**
- API: Develop functionality to accept array of player last names and respond corresponding data from API using python.
- OCR: Implement OCR functionality in python to extract player names from images.
- Webserver: Aim to finalize the tutorial within this month.
- Hardware: Achieve display of words on hardware setup.

<br><br><br>

# March 7th, 2024

- Need all requirements done by the end of spring break.
- Need the web server to be fully functional. 
- Trying to figure out the best way to use SSH with raspberry pi.
- Need to make sure the names and stats will be called.
- Need to figure out if it would be best to send the API calls as an object or string.