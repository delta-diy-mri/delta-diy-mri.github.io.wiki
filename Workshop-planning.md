# 2026 DIY MRI workshop: Meeting 4 - 07/07/2026
### 1. Funding updates
* Committed - NIH, Medirays, Multiwave, PMX
* Committed and not obtained - Philips, GE

### 2. Participant-related
* Travel stipends - 10 students - Sebastian - [GitHub discussions/announcements](https://github.com/delta-diy-mri/delta-diy-mri.github.io/discussions/categories/announcements) - need to be done by tomorrow. SG can do both GitHub and website.  
* Assignment to 7 teams - all by Friday - Eventbrite Excel Spread Sheet will be emailed to all by SG. There may be some dropouts but we also have a waitlist and friends who might not have registered 

### 3. Mock build - 07/16 
* Magnet - Ivan - quick update (3 - 5 min.) - 0.25T, 4mT inhomogeneity, 7cm. DSV
* Passive shimming - Rachel - next week
* RF - Charlotte - coil/electronics - TX/RX switch, TX amp, Preamp, Coil. 
* Gradients - Sebastian - after site visit - planar gradients (may not be for July 16th)

### 4. Housekeeping - time permitting
* Logistics - Charlotte and Jon travel
* New discussion forums - please engage with your teams - at least one meeting prior to the workshop
* Committees and leads - NIH-mandate/oriented - Safety, Outreach, Resource sharing, Sustainability, Reporting    
* Registration committee - Zinia lead ($1700+)
 
<img width="1295" height="636" alt="image" src="https://github.com/user-attachments/assets/dc683ff2-43d7-4d3c-aa64-3be6cbabaad5" />




# 2026 DIY MRI workshop: Meeting 3 - 03/11/2026

### 1. Funding updates 
* Score
* Timeline - Advisory council on the 03/16 
* Safety committee - still open - SG shared document on Whatsapp - Jon/Leo/Sebastian
* Budget committee - needs to be formed - including stipends - input on mentors or speakers - speakers preferred - cheque payments preferred- accounts - Jordan to be consulted - SG to follow - 
* Code of conduct review - any input, please fork and PR. - add language from the safety plan related to the institution [Hopkins] policy 
* Philips - under review -5K 

### 2. File standard updates and scanner specifications
* Three components: Configurator, Simulator, Scanner 
* Timeline - 03/31 - designs fixed and captured in scanner.yaml
* SG to work one-on-one next week - setup times during call
* Phantom backlog - sorry @charlotte and @zinia
- Edit [demo file](https://github.com/imr-framework/open-mri/blob/main/src/openmrd/demo_openmri_Ctype.py) for your subsystem. Also look into [models.py](https://github.com/imr-framework/open-mri/blob/main/src/openmrd/models.py) to edit
- Default package/scanner.yaml
* Interfaces between subsystems - scanner.yaml specifications
* Electronics - RFA, TR switch, LNA, GPA - FHDO  - discuss with Sebastian if this works

### 3. Workshop logistics
* Budget committee items: Registration packet, travel, housing - Zinia, Ajay, ... 
* Teams formation: Eventbrite - 46/50 - reach out - please confirm - once we hit 50, ensure no dropout or have a waitlist ready - - 
painstaking exercise - first or second week of April - BINGO idea/game oriented and adds fun/color to the workshop
* Stipend applications need to be announced - Notice of award from NIBIB/NINDS
* Timelines for activities as we did for the 2025 workshop - first week of April - SG to draft an initial version 
* GitHub Discussions or Element/matrix - prefer GitHub Discussions to have all of it in one place.


# 2026 DIY MRI workshop: Meeting 2 - 01/07/2026


* Participants: Ivan, Sebastian, Charlotte, Jon, Ajay, Dinil, Zinia and Sairam

### 1. File standard updates 
* Three components: Configurator, Simulator, Scanner 
* First goal: Configurator - Magnet example
* Task 1 - All participants:
- Edit [demo file](https://github.com/imr-framework/open-mri/blob/main/src/openmrd/demo_openmri_Ctype.py) for your subsystem. Also look into [models.py](https://github.com/imr-framework/open-mri/blob/main/src/openmrd/models.py) to edit


### 2. Subsystem-wise tasks before 01/31
* Magnet - Ivan: To upload step files, supply sheep brain dimensions and pictures to @charlotte
* Gradient - Sebastian: To identify library (coilgen) for biplanar gradients
* RF - Charlotte: To explore coil options for sheep brain 
* Console - Jon/Sairam: To explore bSSFP/DWI (SE-TSE) for potential above and beyond existing 3D TSE 
* Spectrometer - Sairam: 122.5 will continue
* Acquisition - Leo/Jon/Sairam: To update library to Pypulseq 1.5.1
* Reconstruction - Dinil/Ajay: To integrate Dinil's pipeline into the yaml file also as part of Item 1

### 2. Other points
* System phantom - Charlotte and Zinia to collaborate on phantom design and use; webpage to be updated
* 3D printing - Charlotte and Ivan can collaborate on the "Quick start" session. Charlotte has material from before that could be useful
* Git fundamentals - Leo, Jon and Sairam can share - webpage to be updated

### 3. Logistics
* Travel and hotel - support the three mentors from out of state
* Venue - Book MRB-G01 for July 15th: mock build, one or two days before the event - 14th September onwards
* Food - Budgeting for 65 participants
* Welcome packet - TBD on R13 outcome

Next meeting - First week of February





# 2026 DIY MRI workshop: Meeting 1 - 09/25/2025


* Participants: 

### 1. Introductions and background (5 min.)
* Workshop background/structure/overview - our workshop [website](https://delta-diy-mri.github.io/)
* Previous workshop learning 


### 2. Broad workshop goals (30 min.)
* Scientific goal - Image a sheep brain (ex vivo) - C-shape 9 cm.; Brain like in vitro phantom; ex vivo samples - @Zinia; 
* Technical goal - Establish and demonstrate an open-source file standard for low-field MR scanner design, fabrication, and characterization
- Try Y - all; 
* Educational goal - Expand participants' access to MR tools - 
- KomaMRI on Julia - MR simulator - Dinil/Leo/Jon uses it 

### 3. Pre-meeting preparation - Logistical roles/committees/volunteering (25 min.)
* R13 proposal sharing - SG 
* Budgeting - 20K 
* Fundraising - 8K + others; Philips; Zinia - 
- Sebastian -> List of tools and materials; passive shims - ?
- Charlotte -> List available 
* Booking the room - big rooms in Traylor ground floor - Sairam; Ajay
* [Bill of material](https://github.com/delta-diy-mri/delta-diy-mri.github.io/wiki/Bill-of-material-%E2%80%90-Delta-1-%E2%80%90-Sheep-brain-imaging) - Ivan
* Food - Zinia -> Chinese buffet -> Dinil; polls 
* T-shirt design and shopping - Zinia; Dinil; Feb - March
* Social Media comprehensive strategy (focused and scientific only) - Ajay Sharma, Leo, Sairam, Jon, Arnold Campbell - Subtle   
* 3D printing and CNC machining - Ivan, Sebastian, Charlotte - 
* Software installation - M1 - M3 chipset -> VM 
* Prizes - 
* Time keeping - 
* Publishing materials including Flyer - 
* Add one more quick start sessions - add CNC machining 
* March for 2 days - pre-workshop build; 
* Eventbrite signups status - 13/50; 
* 
<img width="741" height="223" alt="image" src="https://github.com/user-attachments/assets/391bccf8-4817-45d6-981f-27dcd4ad1c71" />



----------------------------------------------------------------------------------

# 2025 DIY MRI workshop notes end here

#manuscript Meeting 2 - 06/13/2025

Progress
Tasks

change of title: Building a Low-Field MRI System in Three Days:  Hands-On Approach  # 6/14/2025

**Ivan**: 
1. Introduction
2. magnet construction(results)
3. Discussion
4. figures
5. Supplementary material.

**ZM**

1. summarise the preparation and planning
2. feedback

**SG**
 
1. Coil calibrattion
2. phnatom scans
3. conclusion
4. screenshot of x and y gradient design and simulation

**Ajay**

Acknowledgment; 6/14/2025





#manuscript Meeting 1 - 06/2/2025

Progress
Tasks
zinia: workshop structure
ivan : spectrometor
SG: Data acquisition
ajay: education outcomes and feedback
Joe O'Reilly 

goals
image quality
llm acknowledgement
structure of subsystem





Tasks
1. SG- Add Aruna singh (faruna1@jhmi.edu), Gizeaddis Simegn (gsimegn1@jh.edu) to Teams
- Remove Aaron and Jose from the Teams.
- Create 4 groups for the different groups in the Teams channel and add the respective team members along with us.

# Meeting 12 - 04/25/2025
1. SG - ZM laptop, screenshots - add, G-code, May 2nd - Silicon Steel, Food - Monday 
2. ZM - All Wiki pages updated with MRI QA 👍, steps 6/7, Outline/structure of the poster - across 4 teams, Sharing this poster with the relevant participants ahead of time, evolution in some sense (digital posters)
3. IEO - C/H magnet materials done, Wiki 
4. AS - 
a. Feedback on the Dev. Environment - add to Wiki; 
b. how to restart the VM; Posters with ZM; 
c. Help with gradients 

5. <b> Wiki pages </b>:
* Home - SG
* Bill of Material - Prices/IEO
* Field Mapping Robot - Script names/IEO
* Hardware educational resources - Formatting/IEO
* Passive shimming - outputs from slides IEO poster/SG
* Planar gradients - update design - SG/ update integration - IEO; test design now; updated design by 2 PM; evening trial etch, Saturday night or Sunday evening - etch other plates --> 6 plates in all
* RF coils and phantoms - Updates required IEO/ZM (Mon/Tue)
* Scanner packaging - AS - 1 hour's job
* Scanner software - Pulse sequences for this workshop - SG (Mon)
* Dev. env - feedback from AS, ZM and SG to update
6. IEO/ZM - T-shirts 😺 
7. AS - Social media aspects of the workshop - X, LinkedIn, Update GitHub webpage with images and the like. ZB should announce guidelines.


# Meeting 11 - 04/18/2025
1. Work so far
* SG - Env set, needs to be tested on AS/ZM laptops, screenshots; * Wiki - software sequence examples - Monday screenshots *; G-code given; Food - Go but needs to be ordered Monday, T-shirts - Ivan to follow up with Jordan about the cart - informed earlier; 
* ZM — Some Wiki pages are pending, and more resources will be added. On Monday, test out the Pypulseq PowerPoint. 
* Review the A3 posters—AS will participate; SG will remind. 
* IEO - Did not attend - exams/daughter sick


# Meeting 10 - 04/11/2025
1. Work so far - 
* SG - Env, Wiki, Gradients prints G-code
* IEO - Material on C-magnet, H-magnet --> 2 parameters changes within Opera, Jig, solidworks - files 
* ZM - Q/A MRI, Post on Teams - VS Games link, Slides review and decluttering
* AS - Wiki on this workshop - did not make sense, too confusing, tricky to follow, slides review and decluttering
* Logistics - T-shirts, 3D printed scanner - IEO, Food, Jordan Meeting - SG to schedule and inform
* A3 poster contents - ZM and AS will suggest bullets

2. Sprints - Tuesdays/Fridays
12 to 2 PM

3. 04/21 --> Week for demo to ZM/AS


# Meeting 9 - 03/28/2025 [School of education]
1. Work so far - Games, Class demo 01/27 
2. DIY workshop - evaluation, addition to Teams channel, *05/05 - 05/07*; Joe likely to attend --> email; 
3. DELTA symposium - 05/01 - material by end of day 
4. Knowledge gains - in each of the four areas
5. Did the group produce the MRI as desired as part of a rubric?
6. Will all work products - reproducibility/success - criteria? 


# Meeting 8 - 03/28/2025

## Logistics
1. T-shirts: size and number needs to be finalized on Tuesday 
2. Food - communicate to Jordan and figure receipts related to coffee: SG
3. Teams channel - get started 
4


## Scanner related
### Time-critical
1. SW setup deadline - 04/10: a demo to ZM and AS
2. Xometry - update by EOD - IEO
3. Magnet Jig - IEO

### Second-level
1. Wiki: SG - Gradient, shims, software (including field mapping)  - 04/15 
2. Wiki: IEO - Magnet and field mapping (hw), RF and holder - 04/15
3. Wiki: ZM - MR Q/A, a critical review with posts as issues - 04/20 
4. Wiki: AS - MR Q/A - 04/20 
5. VM setup and teething issues: SG demo session time/day to be planned (tentative - last week of April)
6. Relaxometry phantom: ZM - 04/01 

### Third level 
1. Website - load: SG

### Social - AS
1. Website - TODO: SG
2. Linkedin - ZM to create
3. X - mri4all handle 
4. Content moderator - ZM
5. Announcements in the workshop - opening remarks - Zaver; daily reminder 

# Meeting 7 - 03/21/2025
:mega: Flyer shared with PIs on Friday evening, announced via mail server through Peggy (thanks ZM 👏 ) on Monday morning. Sold out by noon!

## Teams 18 participants - excel sheet imr 
1. Sorted the participants to four teams
2. Email needs to go out --> ZM by next Friday 03/28/2025
3. T-shirt size 
4. 3D prints - 25 
5. Amazon cart - next Tuesday 03/25
6. Logo - TODO 

## Pre-workshop materials
1. Development environment: SG - **TIME CRITICAL**
2. Xometry order: IEO - Order initiated
3. Wiki fill out: all
4. Magnet, RF: IEO
5. Gradient and shim SW: SG
6. Gradient and shim HW : IEO
7. Pulse sequence programming, Marcos setup and console: SG
8. Link QA MRI materials to all Wiki pages: ZM
9. Aluminum shield - IEO 
10. Power cable for NUC, Keyboards (2), Mice (2), Monitor (1) - small 

## Logistics:
1. Food: ZM
2. 3D printed scanner models: IEO need 25 quantity - need to check design for balancing quality and material
3. T-shirts - sizes, cost and timeline: ZM
4. One simple relaxometry phantom: ZM 
5. Co-ordination with Jordan/accounts payable: SG
## Updated flyer below:
![image](https://github.com/user-attachments/assets/92855118-23de-4019-9cd9-de6ae6f66448)

[Delta_workshop_flyer.pdf](https://github.com/user-attachments/files/19361793/Delta_workshop_flyer.pdf)

# Meeting 6 - 03/14/2025
* Session 1 - all 
* Sessions 2/3 - Break (RF lab access)


* Session 4 - EOD sync 
* Manuals for each team/session A - sim/design, B - build needs to be prepared
* Who does what? 
1. IEO: Design and simulation - Magnet, RF; Build - Magnet, gradient, shims, RF
2. SG: Design and simulation - Gradient, Shims; SW integration - Pulse sequence programming, recon, Console, scanner calibration, first image scans, Dev. environment
3. ZM: Phantoms, SW environment setup --> vm using vagrant, pictures, 
4. AS: SW environment setup --> vm using vagrant, social media updates, 
* Pre-workshop materials -- GitHub Wiki --> Day1.Session1
* Send PDFs via email - first workshop!


# Meeting 5 - 03/07/2025
* SG: Booking, Flyer, website: 04/15 - 3 hour job, procrastinating 
* ZM - TODO: Update budget - https://tinyurl.com/4nt8cvh8
* IEO - TODO: Update budget and update schedule
* Tuesday next meeting - WhatsApp text from ZM 
* Phantoms - to be tabled later 

# Meeting 4 - 03/04/2025
* Phantom suite: items 1 and 2 are for 03/17 deadline, item 3 for 04/29
1. Lauterbur phantom - 2 tubes - IEO - 1D SE; 2D radial 
2. Relaxometry phantoms (2) - multi-tube, single tube - ZM  - 3cm. - RF-SE; 2D-SE 
3. Later - JHU phantom: JHU letters or a mascot/logo (TBD)

# Meeting 3 - 02/28/2025
* Last meeting action items - SG: Booking, flyer, themes; IEO - Magnet open source - FreeCAD, Magnets; ZM - GitHub joining, resource listing 
* Flyer draft - IEO image of Delta1 by next Friday (Magnet, Yoke, Pole, Gradient, Shims, RF, phantom holder, amplifiers, housing, ...)
![Delta_workshop_flyer](https://github.com/user-attachments/assets/0311f4b9-6bdd-4827-890d-ff37f3e3e6cb)
* Website templates
1. https://jekyll-themes.com/CreatEDHack/2018 - Winner 
2. https://jekyll-themes.com/SouthEugeneRoboticsTeam/SouthEugeneRoboticsTeam.github.io
* AV charges - dates/times - AV return - by 4 PM.
* Schedule - SG: day-by-day and IEO: hour-by-hour
* Budget - IEO: Scanner; ZM: Logistics

### Action items
* Scanner:
1. SG: Prescans, Z-gradient, Wiki 
2. IEO: Mechanical housing, Delta 1 drawing, pre-workshop materials (refer Excel sheet - Delta_project_details)
3. ZM: Phantoms (?), Pypulseq on a browser, 

* Logistics:
1. SG: Website ready, flyer print out samples (after IEO shares drawing)
2. IEO: Delta1 - comprehensive drawing, scanner BOM budget, timeline, schedule 
3. ZM: Logistics budget, timeline, worksheet of resources/contacts



# Meeting 2 - 02/21/2025


### Logistics:
* Workshop locations - walk through with ZM - Monday 930 at Turner concourse: (ZM/SG/IEO)
* Magnet, Gradient initial work that may be considered unsafe - 120A
* Software - Turner concourse/waterfall (GR01)
* RF and related - RF lab (IEO to provide room number) 
* Website and flyer - potential designs - SG to present and discuss with all next week
* Volunteers - 4 one per team + 1 for logistics; Wong, Raj, Africa DSI,  
* Fundraising - Zaver, Barker, Van Zijl, Lu, JHTV, Ross, Morrison, SOE 
* PR material - Tees, Stickers, Scrolls, ...
* Budget - DELTA


### Scanner/teams
* Magnet simulation software - replacement for Opera - open-source
* Gradient and shimming - SG
* RF coil - move items
* Software:: console, pypulseq, recon, UI - FID
* Create resources



# Meeting 1

### Logistics
* When: 04/29 to 05/02
* Where:?
* What: Workshop (instead of hackathon)
* Goal - acquire one image of the phantom
* Participants: 20

### Scanner
* Simulation software install - SG: done on the workstation, if possible, do it on laptop
* Delta DIY website - Jekyll theme - SG: TBD 
* Scanner build name - Delta 2

### Teams: 
* Magnet - IEO (Opera substitute) 
* Gradient and passive shimming - SG
* RF coil - IEO
* Software - console, psd, recon, UI - SG/ZM

### Ideas:
* Poster(s) of what to do - ZM
* Volunteers












