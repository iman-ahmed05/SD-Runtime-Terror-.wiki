## INITIAL MEETING WITH PRODUCT OWNER

Date: 24 February 2020

Time: 12:15 - 12:30

Location: MSL – UG17
### Attendees
* Ritesh Ajoodha
* Aaliya Makda
* Craig Sevell
* Iman Ahmed


### Discussion
* Project is a web-application that reads in data from a spreadsheet and stores it in a database
* Student data from 2010 – Courses, marks, progression outcome, etc.
* Produce graphs from the data
* Include filter functionality – produce graphs from specific data
* Can use any framework
* Can prioritize backlog to our discretion



## BACKLOG REFINEMENT MEETING

### Project Backlog:
(These are items which the software development team envision to be complete at the end of the course)
* The system must be able to read in data provided on a spreadsheet to store it in a database
* The system must have a professional looking, user friendly dashboard for ease of use by users
* The dashboard must display graphs of the given data for interpretation
* The system must have login features to prevent unwanted access of the data
* The graphs must have a key to distinguish between specified categories of students 
* The dashboard must have filter functionality for the user to be able to find specific data
* The software development team must document every section of the project for management and maintenance of the system
* The software development team must follow test driven development to prevent bugs in the code





## SPRINT PLANNING MEETING

### Sprint 1 Backlog:
*** Documentation of the project**
 
  USER STORY 1: As the software development team, we need to create higher architectural diagrams for management of the system 

* * System must be able to take data in a spreadsheet format and must be able to store it in an automatically updatable database

  USER STORY 2: As the software development team, we want to create a relational database to prevent duplicate records 

  USER STORY 3: The system must be able to read a CSV file and store the data in the already created database to display on the dashboard 

*** Professional looking, user friendly dashboard **

  USER STORY 4: As a user, I want to be able to view data in graph format to see excluded students 

*** Software development team to follow test driven development **

  USER STORY 5: As the software development team, we want to set up J-Unit testing to follow test driven development practices 

### TASKS for the team to accomplish above user stories (larger tasks)

USER STORY 1: 
* Document view points
* Logical view diagrams
* Development view diagrams 
* Process view diagrams 
* Physical view diagrams
* Proof of daily scrum text file 

USER STORY 2: 
* Obtain spreadsheet of data from Ritesh 
* Creating the database in Access

USER STORY 3:
* Reading in the data into the database (to run CSV file) 

USER STORY 4: 
* Creating the dashboard (VAADIN framework use online template) 

USER STORY 5:
* Write J-Unit tests for string handling of CSV file 




## DAILY SCRUM MEETINGS

[2020/02/24, 8:12:23 PM] Craig Sevell: Goals for tomorrow:
Finalize project backlog 
Finalize sprint 1 backlog 
Add all to Taiga 
Add Ritesh to Taiga
Send Ritesh an email explaining what we plan to do (both product backlog and sprint 1 backlog) and request data 
Assign tasks

[2020/02/25, 12:06:15 PM] Iman Ahmed: TO DO BY TONIGHT 
- Email Ritesh about spreadsheet + our backlog 
- email ritesh about TAIGA 
- split tasks into smaller tasks maybe?? 
- assign tasks 
- add sprint 1/ user stories to TAIGA 
- Allocate tasks to TAIGA 
- project backlog + sprint 1 on WIKI
[2020/02/25, 6:40:11 PM] Craig Sevell: Hey team, so I'm just making the document that Iman sent a little more user friendly and changing up some terms. 
An artifact refers to an object that was created by a human. Scrum has 3 artifacts:
The product/project backlog. 
The sprint backlog 
And the product increment.
‎[2020/02/25, 6:57:47 PM] Craig Sevell: Backlog.docx ‎document omitted
[2020/02/25, 6:59:37 PM] Craig Sevell: Thats the updated backlog file, please read it and then we can discuss who gets which task. After all is assigned, i will email Ritesh and get the data so we can start working on the database and creating the actual software project.
 [2020/02/25, 7:04:09 PM] Iman Ahmed: Totally happy! 
Could I do document viewpoints and logical view diagrams? As my tasks for User Story 1?
[2020/02/25, 7:04:38 PM] Iman Ahmed: And then I’ll choose something else once everyone gets a say
[2020/02/25, 7:05:27 PM] Banica Manga: I don't mind creating a database in access👀
[2020/02/25, 7:05:48 PM] Iman Ahmed: I’m happy to help with that as well ☺
[2020/02/25, 7:05:55 PM] Banica Manga: When we get the data... We must just discuss what tables and stuff and I'll get right on it
[2020/02/25, 7:06:00 PM] Uwais: I’ll do the “recording” of the daily scrum meetings
[2020/02/25, 7:06:02 PM] Uwais: Same
[2020/02/25, 7:06:13 PM] Banica Manga: Ok cool☺
[2020/02/25, 7:06:33 PM] Iman Ahmed: So if there’s a few of us working on this, we can get together to discuss the tables and then split it up amongst us?
[2020/02/25, 7:06:36 PM] Uwais: And I don’t mind doing the reading of the CSV file into the database
[2020/02/25, 7:07:14 PM] Banica Manga: There are 5 views and 5 of us... Should be distribute the tasks of that to each person?
Or want to see who picks what and delegate tasks that are left over?
 [2020/02/25, 7:07:54 PM] Craig Sevell: Let's each get 1 view??
[2020/02/25, 7:08:13 PM] Craig Sevell: And then the other user stories we all split it according to what our strengths are or what we wanna learn?
[2020/02/25, 7:08:35 PM] Craig Sevell: I'm happy to work out the dashboard and learn how to import templates into Vaadin
[2020/02/25, 7:09:17 PM] Uwais: Yeah that’s cool with me
[2020/02/25, 7:09:33 PM] Banica Manga: Same here✨
[2020/02/25, 7:13:19 PM] Iman Ahmed: Sounds perfect!
[2020/02/25, 7:13:44 PM] Iman Ahmed: So I’ll do logical view then only
[2020/02/25, 7:13:57 PM] Craig Sevell: But then we all decide whether its yes or no for the view. So if I do it, and its wrong then everyone says so and we redo it
[2020/02/25, 7:13:59 PM] Iman Ahmed: This makes sense
[2020/02/25, 7:14:08 PM] Iman Ahmed: Perfect!
[2020/02/25, 7:14:46 PM] Iman Ahmed: I’ll get cracking on logical view tonight even
[2020/02/25, 7:15:12 PM] Craig Sevell: Wait we dont know our architecture yet😅 that's what I forgot to ask today
[2020/02/25, 7:15:39 PM] Iman Ahmed: Architectural pattern?
[2020/02/25, 7:16:46 PM] Iman Ahmed: What do you mean by architecture?
[2020/02/25, 7:16:55 PM] Craig Sevell: https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013
[2020/02/25, 7:17:03 PM] Craig Sevell: We must choose one for our project
[2020/02/25, 7:17:55 PM] Iman Ahmed: Oh this! We should all read this and let’s say by around 8pm come back with what we think?
[2020/02/25, 7:18:38 PM] Craig Sevell: Deal😁
[2020/02/25, 7:19:01 PM] Iman Ahmed: Thank you for the link it’s great 😄
[2020/02/25, 7:20:33 PM] Craig Sevell: It's a pleasure, I'll always send some things on here which I read and find useful ✌🏼
[2020/02/25, 8:01:04 PM] Craig Sevell: Okay so I'd suggest a layered or MVC pattern. Which one are you guys comfortable with or want to learn
[2020/02/25, 8:01:38 PM] Aaliya Makda: I think mvc is good
[2020/02/25, 8:02:10 PM] Aaliya Makda: https://vaadin.com/docs/v8/framework/advanced/advanced-architecture.html
[2020/02/25, 8:02:24 PM] Aaliya Makda: Also I found this and it looks a lot like mvc
[2020/02/25, 8:02:41 PM] Iman Ahmed: I was also thinking MVC since it’s specifically web applications
[2020/02/25, 8:03:45 PM] Iman Ahmed: Let me go read on this 😄
[2020/02/25, 8:04:28 PM] Uwais: I’m good with both
Would MVC be better option to use?
[2020/02/25, 8:05:51 PM] Craig Sevell: I love MVC cause its complete separation. Meaning we can work on views while someone deals with the model. It's great for projects like this
[2020/02/25, 8:08:19 PM] Banica Manga: So mvc it is? 👀
[2020/02/25, 8:09:23 PM] Craig Sevell: If everyone agrees yup 🥳
[2020/02/25, 8:09:30 PM] Iman Ahmed: I’m happy ✨🔥
[2020/02/25, 8:09:39 PM] Aaliya Makda: Same
[2020/02/25, 8:09:53 PM] Uwais: Perfect
[2020/02/25, 8:10:03 PM] Craig Sevell: Okay cool, and now has everyone seen the tasks and chosen what they would like to do?
[2020/02/25, 8:10:46 PM] Iman Ahmed: I’m still happy with logical view + creating database
[2020/02/25, 8:11:20 PM] Banica Manga: I can do process view and the creating of the database
[2020/02/25, 8:11:42 PM] Iman Ahmed: And I don’t mind writing the J unit tests with someone..? It’s totally new to me so I’m not sure I’d manage alone 🤣
[2020/02/25, 8:12:29 PM] Banica Manga: I was just looking at that 👀😂maybe the person coding the. Csv file can help because it links up basically 👀
[2020/02/25, 8:12:56 PM] Iman Ahmed: True true
[2020/02/25, 8:13:00 PM] Uwais: Creating of the database
Read CSV file and store data in database 
Recording of daily sprint meetings
[2020/02/25, 8:13:08 PM] Aaliya Makda: I can do physical view
[2020/02/25, 8:13:14 PM] Uwais: Yeah I have no clue how that works 😂
But we’ll have to figure it out
[2020/02/25, 8:14:46 PM] Iman Ahmed: Those of us creating the database, when would you like to meet to discuss tables? Hopefully we get the spreadsheet sometime tomorrow
[2020/02/25, 8:15:21 PM] Craig Sevell: As soon as I get the spreadsheet I'll upload it to either GIT or a drive and then everyone has access to it
[2020/02/25, 8:15:33 PM] Iman Ahmed: Awesome!
[2020/02/25, 8:16:00 PM] Craig Sevell: I'm good with whatever view remains and starting the dashboard. Gotta learn how to import templates. So basically I'll start working on the view in MVC
[2020/02/25, 8:16:51 PM] Aaliya Makda: I can help with csv reading and creating the dashboard and creating the database if needed
[2020/02/25, 8:16:58 PM] Iman Ahmed: So there’s documenting view points (not sure what this is tbh) 
and development view left
[2020/02/25, 8:17:32 PM] Craig Sevell: Okay I'll do development view and figure our what documenting view points entails 😅
‎[2020/02/25, 8:18:09 PM] Iman Ahmed: ‎image omitted
[2020/02/25, 8:18:56 PM] Iman Ahmed: I’ll also go do some reading in the slides it must be in there somewhere 🙄😂
[2020/02/25, 8:19:34 PM] Craig Sevell: Okay this isn't too bad, I think basically I'll have to gather all diagrams and put them neatly together for understanding purposes. But I'll also just read up on it some more and start ASAP
[2020/02/25, 8:20:02 PM] Iman Ahmed: So all the diagrams that we’re doing in each view?
[2020/02/25, 8:20:10 PM] Iman Ahmed: Maybe it’s just how we present all these diagrams as you’re saying
[2020/02/25, 8:20:28 PM] Craig Sevell: I think this makes the most sense

 [2020/02/26, 6:40:02 PM] Craig Sevell: If you have eclipse already go to market place 
Search vaadin and click install
Itll take some time just wait a bit. 
Then create new project and locate vaadin 7 (just the TUT I worked from)
Once you enter the project name, itll start downloading everything for the project
[2020/02/26, 6:40:56 PM] Craig Sevell: If you are working with Windows, make sure that your preferences are set to using the JDK you downloaded rather than a JRE
[2020/02/26, 6:41:51 PM] Uwais: Perfect, thanks 👌🏾
[2020/02/26, 6:45:16 PM] Craig Sevell: Also, I find it easier to just clone and download projects directly from Github rather than using the terminal so if anyone else will be doing the push and clone that will be awesome 😁
[2020/02/26, 6:48:23 PM] Uwais: I’ve actually downloaded the Github desktop.
It’s also super easy to use. You can pull and push directly from there instead of the terminal
[2020/02/26, 6:50:51 PM] Craig Sevell: As long as we have push and pull requests then we shall get the marks😁
[2020/02/26, 6:51:48 PM] Banica Manga: I'll try downloading all of that... I did get the download plug in on eclipse is it the same thing?
[2020/02/26, 6:55:48 PM] Craig Sevell: It is the same yeah but for the first application you create it has to install a whole lot of maven and Apache dependencies
[2020/02/26, 6:56:17 PM] Banica Manga: Ok I'm busy with that now👀
[2020/02/26, 6:57:38 PM] Craig Sevell: If everyone does that and creates like a hello world application, we should all be up to speed with Vaadin. I'll be working on the template tonight for as long as I can to get it right
[2020/02/26, 6:58:11 PM] Banica Manga: Ok cool. I'll try✨✨
[2020/02/26, 6:58:37 PM] Banica Manga: Please check this... Like it's not the write symbols just a rough draft
[2020/02/26, 6:58:52 PM] Iman Ahmed: Will work on it a bit later 😄finishing an Infos lab 🤦‍♀
‎[2020/02/26, 6:59:41 PM] Banica Manga: ‎image omitted
‎[2020/02/26, 6:59:44 PM] Banica Manga: ‎image omitted
[2020/02/26, 7:00:06 PM] Banica Manga: Am I supposed to go more in depth...?
[2020/02/26, 7:00:23 PM] Craig Sevell: This is the process view correct?
[2020/02/26, 7:00:30 PM] Banica Manga: Yes
[2020/02/26, 7:00:34 PM] Craig Sevell: It's a broad explanation so I think it looks good
[2020/02/26, 7:00:46 PM] Craig Sevell: Its basically an activity diagram I like it😁
[2020/02/26, 7:00:59 PM] Banica Manga: Ok cool✨ anything else to add? Like the functionality...
[2020/02/26, 7:02:29 PM] Craig Sevell: So for sprint 1 I think it looks great for the sole purpose that we shouldn't have all the details. The purpose of the course is progress and learning the SCRUM process and that means us adding more and getting it perfect as we go along. If everything is perfect from the get go we dont have a sprint 2 and 3
[2020/02/26, 7:03:17 PM] Banica Manga: Ahhh I see👀👀 ok cool☺ Thank you✨
[2020/02/26, 7:16:34 PM] Banica Manga: Wow it really takes long😢😂
[2020/02/26, 7:18:17 PM] Craig Sevell: It does hey😂 but I've figured out the UI class and it's pretty chilled to add everything from there. Just wanna see how to import templates and then play around with the css class. There's a template folder so It may be as easy as adding it to the template directory and then adding it to the dependencies file
[2020/02/26, 7:22:08 PM] Banica Manga: I'll play around once its done downloading 👀
[2020/02/26, 8:06:33 PM] Banica Manga: Did you guys think of names for our web application 👀
[2020/02/26, 8:12:56 PM] Craig Sevell: I'm thinking Student reporting Dashboard or something dashboard
[2020/02/26, 8:39:49 PM] Iman Ahmed: Hey guys! Sorry to be messaging so late 🙈
[2020/02/26, 8:39:56 PM] Iman Ahmed: So for logical view it’s a UML diagram right
[2020/02/26, 8:40:08 PM] Iman Ahmed: And there’s apparently 6 relationships
[2020/02/26, 8:40:15 PM] Iman Ahmed: At this stage should I include all these relationships
 [2020/02/26, 8:41:04 PM] Iman Ahmed: Or rather do this in the next sprint and do a more generalized UML
[2020/02/26, 8:42:15 PM] Iman Ahmed: Also a UML could be an activity diagram or a use case diagram 🙄it totally varies
[2020/02/26, 8:42:59 PM] Uwais: I think for now rather do a more generalized one
[2020/02/26, 8:43:12 PM] Uwais: To be honest I don’t even know what all these relationships are
[2020/02/26, 8:43:23 PM] Iman Ahmed: Same 😱😂
[2020/02/26, 8:47:49 PM] Craig Sevell: To be honest, I don't know what they want for any view except the physical and process view. So far both look good. 
In terms of the logical view, I dont know if we should include it. Is it better to leave something out or just add it even if it's wrong?
[2020/02/26, 8:48:21 PM] Iman Ahmed: So I’ve been googling logical view
[2020/02/26, 8:48:31 PM] Iman Ahmed: And the “definition” is essentially
[2020/02/26, 8:48:52 PM] Iman Ahmed: A structural breakdown of the computational, communicational and behavioral responsibilities
[2020/02/26, 8:49:29 PM] Iman Ahmed: There’s numerous diagrams that can represent this, the most basic of them all is this Box and Arrow diagram and then of course UML class model diagram
[2020/02/26, 8:50:01 PM] Iman Ahmed: So I’m going to learn how to do a basic UML diagram and I think that should be correct..? I hope 🙈
[2020/02/26, 8:51:19 PM] Craig Sevell: Okay if everyone agrees, we add it 😅  I just hope we get some sort of feedback from this retrospective meeting that's useful and we have a better idea for sprint 2
[2020/02/26, 8:52:06 PM] Iman Ahmed: Awesome! 😄
Yes I hope so too!! Cause right now we’re just hoping this is what they want 😂
[2020/02/26, 8:53:26 PM] Banica Manga: Same
[2020/02/26, 8:54:34 PM] Banica Manga: Wait while I was searching for process view I saw a link... Let me see if I can find it😢
[2020/02/26, 8:58:42 PM] Iman Ahmed: Ahh thank you so much 🥰
[2020/02/26, 8:58:57 PM] Iman Ahmed: There’s apparently also logical entity model OR logical process model
[2020/02/26, 8:59:03 PM] Iman Ahmed: And I dunno which one we need 🤦‍♀
[2020/02/26, 9:01:51 PM] Craig Sevell: The sad thing is they require all this but dont teach it to us. They say Google but then Google give us multiple definitions 🙄
[2020/02/26, 9:03:51 PM] Iman Ahmed: Yes exactly 🤦‍♀
[2020/02/26, 9:04:49 PM] Iman Ahmed: I’m going to do a UML class diagram, seems most suitable 
Our classes would be:
Student
Lecturer 
Head of school 
Graph 
??
[2020/02/26, 9:07:05 PM] Craig Sevell: I wouldn't say graph but the others 100%
[2020/02/26, 9:07:26 PM] Craig Sevell: Student 
Lecturer 
HOS 
Admin
‎[2020/02/26, 9:07:33 PM] Iman Ahmed: ‎image omitted
[2020/02/26, 9:07:40 PM] Iman Ahmed: Oh awesome!
[2020/02/26, 9:08:11 PM] Craig Sevell: I guess we'd have a user's class for validation purposes (lecturer, admin, HOS) and then a student class for details about the student
[2020/02/26, 9:08:34 PM] Craig Sevell: Yes that seems like an appropriate diagram for our web application
[2020/02/26, 9:08:49 PM] Iman Ahmed: Cool beans
[2020/02/26, 9:28:25 PM] Banica Manga: I can't find it😢 I was in the labs today and searching 😢😢
[2020/02/26, 9:29:09 PM] Banica Manga: 👌🏼 Looks right to me👀
[2020/02/26, 9:32:44 PM] Banica Manga: https://youtu.be/qUBt8k4pQgQ
[2020/02/26, 9:33:02 PM] Banica Manga: Like check the display at 1:15
[2020/02/26, 9:33:10 PM] Banica Manga: Like that's literally what we need😂😂😂😂
[2020/02/26, 9:34:42 PM] Iman Ahmed: No worries at all! ☺
[2020/02/26, 9:34:59 PM] Iman Ahmed: I’m gonna watch it a bit later 😄
[2020/02/26, 9:35:39 PM] Craig Sevell: Its part of the templates I was searching and sent earlier 😅
[2020/02/26, 9:35:46 PM] Iman Ahmed: Do lecturers and students have the same access to the dashboard?
[2020/02/26, 9:35:56 PM] Iman Ahmed: They can both only view/ filter graphs?
[2020/02/26, 9:35:59 PM] Craig Sevell: They do, but lecturers can add data
[2020/02/26, 9:36:01 PM] Iman Ahmed: Only HOS can change things around
[2020/02/26, 9:36:04 PM] Iman Ahmed: Ohh okay
[2020/02/26, 9:37:21 PM] ‎Banica Manga changed this group's icon
[2020/02/26, 9:37:38 PM] Banica Manga: When do you guys want the views by?
[2020/02/26, 9:39:39 PM] Craig Sevell: Let's say views by Thursday evening
[2020/02/26, 9:39:46 PM] Craig Sevell: Then friday to sunday we finalize the rest
[2020/02/26, 9:39:59 PM] Banica Manga: Ok cool no problem 👌🏼
[2020/02/26, 9:40:09 PM] Craig Sevell: Cause I'm still waiting for the spreadsheet. I'll have to send another email tomorrow
[2020/02/26, 9:41:48 PM] Iman Ahmed: Cool cool 😄
[2020/02/26, 9:43:16 PM] Banica Manga: Hopefully we get it soon😅
[2020/02/26, 9:45:54 PM] Craig Sevell: By the way I like the profile picture 🥳😂
[2020/02/26, 9:46:56 PM] Banica Manga: I felt we needed something😂😂
[2020/02/26, 9:51:34 PM] Uwais: So I just realized there’s no Microsoft Access available for Mac 🤦🏾‍♂‍
But I don’t think it’s such a problem. I just won’t be able to access the it
[2020/02/26, 9:52:37 PM] Iman Ahmed: Same😄😄
[2020/02/26, 9:53:39 PM] Craig Sevell: You have to pay for it🙈 I dont think its worth it so dont stress at all
[2020/02/26, 9:54:21 PM] Iman Ahmed: If you want to we can meet for like 30 mins on Friday to create some tables?
[2020/02/26, 9:54:53 PM] Iman Ahmed: Otherwise I can do it from home so I don’t mind 
And @27815683276 if you want to maybe meet on Friday so we can all discuss how we’ll split up tables? ☺
[2020/02/26, 9:55:02 PM] Iman Ahmed: We need this spreadsheet first tho😂
[2020/02/26, 9:55:41 PM] Craig Sevell: If I have to call him I will
‎[2020/02/26, 10:08:37 PM] Iman Ahmed: Logical view.pdf • ‎1 page ‎document omitted
[2020/02/26, 10:08:49 PM] Iman Ahmed: Don’t stress about looking at it now!
[2020/02/26, 10:09:27 PM] Banica Manga: No problem 👀 when are you free?
[2020/02/26, 10:09:32 PM] Iman Ahmed: But i just want to see that my classes/ entities are on the right track 
I’ll fill in relationships tomorrow (one to one) and then by sprint 2 also show inheritance relationships etc...
[2020/02/26, 10:09:41 PM] Iman Ahmed: The stuff in red is what I’m not sure about
[2020/02/26, 10:10:00 PM] Banica Manga: This 😂

Oh and when you email... Maybe just ask what database... Or if access is ok?
[2020/02/26, 10:10:20 PM] Iman Ahmed: Friday at 12 by any chance...? Or even 11
[2020/02/26, 10:10:41 PM] Banica Manga: I have a lecture from 10 to 12👀
[2020/02/26, 10:10:45 PM] Iman Ahmed: Or when can you do I can make a plan? I just write at 15:15
[2020/02/26, 10:10:49 PM] Iman Ahmed: Will do!
[2020/02/26, 10:11:51 PM] Banica Manga: By edit data... Like upload excel files to store into database or...? 👀
[2020/02/26, 10:12:15 PM] Iman Ahmed: I was referring to marks...
[2020/02/26, 10:12:22 PM] Craig Sevell: So I dont think it matters what database cause in the end the system will run. We should decide which works better with our framework. Access is easier for us to use so we should stick with it😅
[2020/02/26, 10:12:35 PM] Iman Ahmed: I just think there’s so many more classes than just student/ HOS/ lecturer etc
[2020/02/26, 10:12:55 PM] Banica Manga: Ok cool. Just thinking if we set it up and he decides to change it👀
[2020/02/26, 10:13:22 PM] Iman Ahmed: I can change it to EditMarks
[2020/02/26, 10:13:37 PM] Craig Sevell: I shall ask if you guys want😅 although I'm kinda nervous cause he'll definitely say MySQL
[2020/02/26, 10:13:39 PM] Banica Manga: Ahh I see🙈
[2020/02/26, 10:14:13 PM] Iman Ahmed: But there’ll definitely need to be a method that does this
[2020/02/26, 10:14:20 PM] Banica Manga: Ok then don't ask.. We should be ok... He did say we can do anything 👀
Just praying he doesn't say no to it once he sees it👀
[2020/02/26, 10:15:14 PM] Iman Ahmed: I just don’t know what class I’d put it under 🤦‍♀ 
I think when we know what tables we’re going to have, it’ll make doing this diagram a bit easier
[2020/02/26, 10:15:21 PM] Iman Ahmed: And we’ll know that when we get the spreadsheet
[2020/02/26, 10:15:30 PM] Craig Sevell: We wouldn't show him the DB yet😅 let's get everything sorted and show him graphs so he's happy
[2020/02/26, 10:15:30 PM] Uwais: Maybe we should ask. In case he isn’t happy with it and asks us to redo it in mySQL. 
It’s a bit of a catch 22 idk 😂
[2020/02/26, 10:15:38 PM] Banica Manga: On the web app👀 how would the lecturer edit marks unless we have to create that option to do directly on the web page?


Just asking because I need to change my process view a bit👀
[2020/02/26, 10:16:16 PM] Iman Ahmed: Oh yes true... are we definitely going to have that function? That will let the lecturer change marks
[2020/02/26, 10:16:51 PM] Banica Manga: I'm not sure that's why I'm asking 👀👀

Anyone else?
[2020/02/26, 10:17:04 PM] Iman Ahmed: Craig? 🙈
[2020/02/26, 10:17:08 PM] Banica Manga: Yeah I'm scared he is going to make us redo
[2020/02/26, 10:18:12 PM] Iman Ahmed: Also thinking we should just ask...
‎[2020/02/26, 10:18:16 PM] Craig Sevell: ‎audio omitted
[2020/02/26, 10:18:26 PM] Iman Ahmed: Since he said he’s going to be a nice client I’m hoping he’ll be fine with access 😂
[2020/02/26, 10:19:26 PM] Banica Manga: Yeah that was my thoughts exactly 👀👀
[2020/02/26, 10:19:40 PM] Iman Ahmed: Okay so there’ll be no editing/ changing of any of the data we’ve put in? And no deleting of it? As in the lecturers etc cannot make any adjustments
[2020/02/26, 10:19:46 PM] Iman Ahmed: Okay cool cool now I’m understanding
[2020/02/26, 10:19:48 PM] Iman Ahmed: I’ll take that out
[2020/02/26, 10:20:16 PM] Iman Ahmed: This is going to be one hella complicated diagram 😂but I’ll keep it a little basic and see what they say on Monday
[2020/02/26, 10:20:49 PM] Banica Manga: They can... But on the csv file so when they upload that file it automatically updates(edits) any changes to the database but yeah no editing directly on the web page 👀
[2020/02/26, 10:21:13 PM] Craig Sevell: Also with regards to the DB. All a DB is technically is a container used to store and access data. The way we structure it and access it is up to us. So I think it's cool we use access cause it's a type of DB we can do well
[2020/02/26, 10:21:24 PM] Iman Ahmed: Yeah! So it won’t need to appear in this diagram then I think...?
[2020/02/26, 10:21:47 PM] Craig Sevell: Nope not on the diagram 😅
[2020/02/26, 10:21:57 PM] Iman Ahmed: Great 😄
[2020/02/26, 10:22:04 PM] Iman Ahmed: I’ll polish it up
[2020/02/26, 10:22:48 PM] Banica Manga: Question... How we going to get the web application to access the Access database... Like we need the server or...

We can just Google that right it should come up?
[2020/02/26, 10:24:28 PM] Uwais: That’s what I’m busy trying to figure out
There’s so many different ways so I’m trying to see what’s the best/easiest way to do it
[2020/02/26, 10:24:48 PM] Uwais: Also, I’m still busy waiting for the vaadin stuff to download in eclipse before I try anything 😂
[2020/02/26, 10:26:01 PM] Banica Manga: I was doing that and my virtual box was like no... You have insufficient space🤦🏽‍♀🤦🏽‍♀

I then spent the next 1 hour trying to add space to it because I didn't want to create a new one since I downloaded everything on there 🙄🙄🙄
[2020/02/26, 10:27:10 PM] Iman Ahmed: Oh shame 🙈🙈🙈😂that’s such a hack
[2020/02/26, 10:28:25 PM] Banica Manga: Honestly 😪
[2020/02/26, 10:30:15 PM] Craig Sevell: Okay so quick explanation:
Model
View 
Controller 

Vaadin is the framework which allows us to make web applications. The web app runs on our local host for now using the Apache tomcat server. When accessing the web app, open your browser and type localhost:8080

When we create this web app, we follow the MVC pattern which states that models controllers and views are defined separately. 
In vaadin, the views or rather central view is called myUI. This is where the layout is set and we display everything. But we also have classes that define the views of different graphs 

The controllers are also classes and they define how we access data and how its displayed on the view 

The model/s are classes that define the tables/entities in our DB and are accessible by controllers not views
[2020/02/26, 10:31:13 PM] Banica Manga: Oh my
[2020/02/26, 10:31:19 PM] Banica Manga: Thank you ✨🥺
[2020/02/26, 10:32:24 PM] Iman Ahmed: You should actually take over the SD lectures 🙄❤
[2020/02/26, 10:32:28 PM] Iman Ahmed: Thank you!
[2020/02/26, 10:32:44 PM] Craig Sevell: It's a pleasure ☺️ that's like very basic and I'm missing out a lot🙈 I'm still kinda learning how to use all together in Vaadin but the MVC pattern itself is not too bad to understand
[2020/02/26, 10:33:11 PM] Banica Manga: Ill go do my research on all that☺☺
[2020/02/26, 10:33:12 PM] Craig Sevell: No ways😂 I still have so much to learn
[2020/02/26, 10:34:16 PM] Banica Manga: Oh another thing... If Ritesh says no to access the lamp server is down and this sprint 1 is due in Monday so we needed to use something else for the database😁
[2020/02/26, 10:34:35 PM] Iman Ahmed: Ahh perfect 🤣
[2020/02/26, 10:34:48 PM] Craig Sevell: Im hoping we can just write a function to pull data from the csv and insert into an access DB that's stored in our project folder
[2020/02/26, 10:35:32 PM] Banica Manga: I'm sure because the import function is there in access👀 we can just code a way to import it
[2020/02/26, 10:36:33 PM] Craig Sevell: You're a genius 😂
[2020/02/27, 7:44:01 AM] Craig Sevell: Morning guys🥳
@27711040870 could you perhaps email Ritesh on the email chain you have with him already requesting the data. I dont think he's seen the new emails but because you have a chain with him, he might reply sooner
[2020/02/27, 8:07:21 AM] Iman Ahmed: Sure thing
[2020/02/27, 8:07:40 AM] Craig Sevell: Thank you☺️
[2020/02/27, 8:25:54 AM] Iman Ahmed: Oh and good morning sorry 🙈☺
[2020/02/27, 10:32:12 AM] Iman Ahmed: Heyo!
[2020/02/27, 10:32:20 AM] Iman Ahmed: He sent through the spreadsheet 🥳🥳🥳
[2020/02/27, 10:32:47 AM] Banica Manga: Yay✨✨
[2020/02/27, 10:48:39 AM] Banica Manga: Hi @27711040870 do you want to go over the tables after the lecture for FLA?

When are you available on Friday if not👀
[2020/02/27, 10:48:51 AM] Banica Manga: File refuses to open on my phone... Too big😂
[2020/02/27, 10:49:45 AM] Iman Ahmed: Hi 😄 we can... I do have a 12:30 lecture though 🙈
[2020/02/27, 10:50:02 AM] Iman Ahmed: On Friday I’m free from 12!
[2020/02/27, 10:50:06 AM] Iman Ahmed: Till 2 basically
[2020/02/27, 10:50:29 AM] Banica Manga: Ummm I'm not available at that time on a Friday 😢
[2020/02/27, 10:50:52 AM] Banica Manga: Ahh... Maybe we can just whatsapp each other then? 👀
[2020/02/27, 10:51:10 AM] Iman Ahmed: Ahh man... we can! Or maybe have a quick call this evening? 😄
[2020/02/27, 10:51:24 AM] Banica Manga: That could work👌🏼
[2020/02/27, 10:51:37 AM] Iman Ahmed: Even a video call so that it’s like a meeting 😂❤
[2020/02/27, 10:51:49 AM] Banica Manga: Yes😂✨
[2020/02/27, 5:18:55 PM] Banica Manga: Hi✨
Please check if this is ok...
I upload this to github am I right? 👀 Or on taiga?
‎[2020/02/27, 5:19:08 PM] Banica Manga: Process View - Sprint 1.pdf • ‎1 page ‎document omitted
[2020/02/27, 5:27:15 PM] Craig Sevell: It looks gorgeous thank you🥳
[2020/02/27, 5:27:21 PM] Craig Sevell: To github please
[2020/02/27, 5:31:48 PM] Banica Manga: Ok cool🙈
[2020/02/27, 5:34:10 PM] Iman Ahmed: Looks so awesome!! 😍
[2020/02/27, 5:35:02 PM] Uwais: Has anyone opened the csv file in access?
[2020/02/27, 5:38:10 PM] Banica Manga: No... Started with the tables thou..
[2020/02/27, 5:38:20 PM] Banica Manga: Have you?
[2020/02/27, 5:49:32 PM] Uwais: Nope. I don’t have access
But I opened the CSV file in excel... it’s not the prettiest
[2020/02/27, 5:49:39 PM] Craig Sevell: It crashed my laptop earlier cause it was huuuge. Gonna try again in a few
[2020/02/27, 5:50:13 PM] Banica Manga: It really isnt...😓
[2020/02/27, 5:52:55 PM] Uwais: I was seeing two of the files in that folder can only be opened up in matlab
Not quite sure what those files entail
[2020/02/27, 5:57:40 PM] Banica Manga: So you can't import it to access since the data in the columns has a comma like its not the right format.. I tried changing the format and doesn't work either
‎[2020/02/27, 5:59:09 PM] Banica Manga: ‎image omitted
[2020/02/27, 5:59:18 PM] Craig Sevell: That's why we need the script to string handle each line in the csv file. Each line is a new string and we separate each field by the comma and read into a variable say Student number for example. Then loop till end of file
[2020/02/27, 5:59:59 PM] Banica Manga: I see...
[2020/02/27, 6:11:40 PM] Banica Manga: Question... When I upload to github... Should I commit directly to branch master that @27825046511 made or create a new branch....
[2020/02/27, 6:12:49 PM] Aaliya Makda: Are we supposed to upload the diagrams to the wiki?
[2020/02/27, 6:13:08 PM] Uwais: I’m not quite sure what a branch master is
I just pushed those badges to GitHub 
I’ll have a look now though
[2020/02/27, 6:13:45 PM] Banica Manga: Oh yeah... So on github I must upload to the wiki... I think that sounds right👀
‎[2020/02/27, 6:16:32 PM] Uwais: ‎image omitted
[2020/02/27, 6:18:06 PM] Banica Manga: So the one you created?
[2020/02/27, 6:18:35 PM] Banica Manga: You can't upload pdf files onto wiki git lab anyways... 👀
[2020/02/27, 6:19:06 PM] Uwais: Yeah
But I’m not entirely sure. I’m still figuring out github tbh
[2020/02/27, 6:19:09 PM] Banica Manga: Or create a new branch and start a new pull request?
[2020/02/27, 6:19:15 PM] Banica Manga: Same 😢
[2020/02/27, 6:22:38 PM] Banica Manga: I think since it is a branch master I can upload there... Otherwise should I create a new branch and that is just for all the documentation ?
[2020/02/27, 6:24:08 PM] Uwais: https://thenewstack.io/dont-mess-with-the-master-working-with-branches-in-git-and-github/
[2020/02/27, 6:25:03 PM] Banica Manga: Thank you ✨
[2020/02/27, 6:25:47 PM] Uwais: So what I gathered from this is that it’s okay to push it to the master branch
Only when we’re all working on code which could clash with someone else’s, theme e should upload to separate branches
[2020/02/27, 6:29:11 PM] Banica Manga: So I can upload view to the branch master👀
[2020/02/27, 6:29:24 PM] Banica Manga: Yeah I saw... But shouldn't like the documentation be separate.. Or no?
[2020/02/27, 6:30:22 PM] Uwais: Okay yeah we can do that
Then the blaster branch will be solely for our code
[2020/02/27, 6:30:50 PM] Banica Manga: Ok cool thank you✨☺
[2020/02/27, 6:44:16 PM] Uwais: https://m.youtube.com/watch?index=2&list=PLcRrh9hGNalkIgvImLRO9u3D0YpmEWuqo&v=o93ofXBIkf8&t=0s
[2020/02/27, 6:44:42 PM] Uwais: I’ve watched the first two videos
Explains how to create a vaadin application and create hello world
[2020/02/27, 6:45:44 PM] Banica Manga: Will check it out thank you✨
[2020/02/27, 6:46:18 PM] Craig Sevell: Hey guys, sorry I've been MIA. Will reply to everything as soon as I'm home. I've started the dashboard and it's coming slowly. Hoping to push to Github tonight and then you can check it out. Seeing as I dont have the data yet, I'm gonna use fake data for display
[2020/02/27, 6:53:40 PM] Iman Ahmed: Hi everyone! So sorry I haven’t been online I only just got home 🤦‍♀
[2020/02/27, 6:53:47 PM] Iman Ahmed: Will read all the messages now and reply
[2020/02/27, 7:31:04 PM] Iman Ahmed: Branch master vs blaster branch...?
[2020/02/27, 7:38:56 PM] Craig Sevell: Okay so Wiki is for our docs and any notes for the project, 

The master branch is basically our final code. The side branches are what we test and until were happy we dont push to the master branch
[2020/02/27, 7:40:02 PM] Iman Ahmed: Ohhh okay okay cool 
So all our diagrams will still go on the wiki?
[2020/02/27, 7:45:13 PM] Craig Sevell: Yeah all diagrams on the wiki. Its basically like our little private wikipedia. All documents and information goes there. Code is pushed to branches
[2020/02/27, 7:45:48 PM] Iman Ahmed: Thank you 😄
[2020/02/27, 7:58:43 PM] Uwais: Our projects are using Maven right?
[2020/02/27, 7:59:24 PM] Craig Sevell: Yup
‎[2020/02/27, 8:02:12 PM] Uwais: ‎image omitted
[2020/02/27, 8:03:08 PM] Iman Ahmed: Please send me that logical view example 🙈
‎[2020/02/27, 8:03:49 PM] Uwais: ‎image omitted
[2020/02/27, 8:04:40 PM] Iman Ahmed: Well that’s defs not what I had 🙈
[2020/02/27, 8:04:48 PM] Iman Ahmed: @27815683276 that looks like your diagram
[2020/02/27, 8:05:43 PM] Iman Ahmed: So if this is logical view then what is process view...?
[2020/02/27, 8:06:31 PM] Uwais: I replied to ask him 
I’ll let you know what he says
[2020/02/27, 8:06:46 PM] Iman Ahmed: Perfect thank you! 
Because there’s so many different diagrams for each view
[2020/02/27, 8:14:05 PM] Craig Sevell: Thank you🥳 he should explain this in the labs
[2020/02/27, 8:15:25 PM] Iman Ahmed: Logical view is made up of a few diagrams from what I’m seeing on google 
A state diagram is merely one of them 
So not sure if I should do a few diagrams then...?
[2020/02/27, 8:21:02 PM] Craig Sevell: We must make sure to add descriptions to the views too. Someone who doesn't understand it can read the description and the diagram will make sense to them
[2020/02/27, 8:21:29 PM] Iman Ahmed: Got it
[2020/02/27, 8:33:05 PM] Banica Manga: It does...
So I searched for process view you use uml diagram and the uml diagram for process view is generally an activity diagram.. Then I searched activity diagram and got the format and structure

[2020/02/27, 8:55:24 PM] Uwais: Does anyone know how travis yml flies work? 
I think I’ve found all the necessary lines to add in the file but I’m not sure
[2020/02/27, 8:56:05 PM] Craig Sevell: I'm not too sure to be honest 🙈 I'll check it out after this dashboard 💪🏼
[2020/02/27, 10:51:59 PM] Craig Sevell: I created a sample app with a pre built backend and it works pretty decently. Now I'm gonna figure out how to change it a bit and add some graphs. I'm using sample data in the backend for now until we understand how to use the DB with Vaadin. Apparently a real database backend is implemented with Sprong data JPA (not sure what that is yet🙈)
[2020/02/27, 10:52:17 PM] Craig Sevell: Spring*

[2020/02/28, 5:45:52 PM] Craig Sevell: Hey Team, so for the daily scrum today I just kind of want to let you guys know where I'm at with the dashboard and find out where you guys are at with the DB and any content we may have missed. 
Where I'm at:
I've completed a couple tutorials on Vaadin and creating different types of basic web applications. I'm fairly comfortable with the UI and have started with our dashboard. However, creating the graphs is based off the DB and without the data I can't display anything. As such, I've created a mock class called student (which has a few attributes of students) , studentoutcome class which is an enum and contains a couple outcomes that students go through, and a student service class which is the mock DB. I've also decided to create a grid instead of graphs just to show filtering and until we have the DB up and running. I am working on making the UI a little more professional looking and once complete (and my wifi decides its working) I'll upload to Github.
[2020/02/28, 5:47:27 PM] Craig Sevell: I'm gonna go through the rubric again tonight but I think we should be on track for sprint 1. Remember, all items are due Sunday at 4pm. Hope everyone has a great weekend 🥳
[2020/02/28, 5:48:41 PM] Banica Manga: I started a rough draft for the database tables.
Should I start creating the tables.
@27825046511 is Mysql working better for you than access if so then I can use that
‎[2020/02/28, 5:49:32 PM] Banica Manga: ‎image omitted
[2020/02/28, 5:49:35 PM] Iman Ahmed: I can help with the tables! I will send the logical view diagram on the group soon
[2020/02/28, 5:52:24 PM] Craig Sevell: This looks good, what I'll do is start creating the attributes in the studnet class for all these attributes in your student table. That way when we are up and running, it's not too much typing
[2020/02/28, 5:59:16 PM] Uwais: I’ve been busy with the script to read the data from csv file into the database. 
I think it’s about 75% complete. I want to be done with it by tonight. If I can’t come right, I’ll send my code through to the group and perhaps someone could assist me.
[2020/02/28, 5:59:40 PM] Uwais: From what I was looking at, mysql looked easier to use with java than acces
[2020/02/28, 6:00:14 PM] Banica Manga: Ok cool🙈
[2020/02/28, 6:00:30 PM] Banica Manga: Will we have to use your Mysql account to create the databases?
[2020/02/28, 6:00:41 PM] Banica Manga: Or can I use mine and link it?
[2020/02/28, 6:01:00 PM] Banica Manga: That's pretty good btw😱✊🏽
[2020/02/28, 6:01:27 PM] Uwais: Most probably. 
But on my account I just made a temporary table just to see if my code works. I haven’t made proper tables.
[2020/02/28, 6:01:39 PM] Uwais: So we could use anyone’s account. I don’t mind if we use mine though
[2020/02/28, 6:02:27 PM] Banica Manga: Should I start creating the database tables on my account? Then by the time you done your code then we can hopefully test and link it?
[2020/02/28, 6:02:43 PM] Uwais: Yeah that’s perfect
[2020/02/28, 6:02:43 PM] Banica Manga: Because I can always wait until you done and from there create a database 👀
[2020/02/28, 6:02:44 PM] Craig Sevell: Yeah sure thing🥳 if you need help we are all here
[2020/02/28, 6:02:51 PM] Banica Manga: Ok cool☺☺
‎[2020/02/28, 6:07:36 PM] Banica Manga: ‎image omitted
‎[2020/02/28, 9:46:37 PM] Banica Manga: SD_DatabaseTables.docx • ‎3 pages ‎document omitted
[2020/02/28, 9:46:56 PM] Banica Manga: That's all the tables I managed to come up with🙈
I forgot to view the one table
[2020/02/28, 9:47:16 PM] Banica Manga: Is there anything in the tables I need to take out... Like unnecessary?
[2020/02/28, 9:47:31 PM] Banica Manga: I put whatever I could make sense of from the excel file😢
[2020/02/28, 9:48:18 PM] Craig Sevell: I'll download this tomorrow on my brothers laptop and then I'll start creating the student class with all attributes amd maybe some fake data just so we have something to display 😅
[2020/02/28, 9:48:44 PM] Banica Manga: Ok cool🙈
[2020/02/28, 9:49:48 PM] Banica Manga: I think I will have to put data into the high school subjects table and course table... Like the actual course codes and stuffs...
There is that other excel file with the codes
[2020/02/28, 9:50:16 PM] Uwais: With High_School_Subjects, what’s the subject code field?
‎[2020/02/28, 9:51:26 PM] Banica Manga: ‎image omitted
[2020/02/28, 9:52:19 PM] Craig Sevell: This is the subject code field for high school subjects yeah
[2020/02/28, 9:52:46 PM] Uwais: Oooh yes.. I forgot about that file. 
I’m not sure how we’ll be able to join the data from two separate CSV files though 
Because most of the data is in the output.csv
[2020/02/28, 9:53:26 PM] Banica Manga: That's why I said I'll add in the stuffs for high school subjects... And the course tables👀👀
[2020/02/28, 9:54:25 PM] Banica Manga: Well the course we dont have a nice spread sheet like the Highschool subjects but I'll search the course codes from what I can see from the ugly data and put that in?
[2020/02/28, 9:54:55 PM] Uwais: Sorry I didn’t read this fully...
[2020/02/28, 9:55:14 PM] Uwais: Okay yeah then this makes sense then
[2020/02/28, 9:55:35 PM] Banica Manga: Ok cool ✨ any other unnecessary stuffs? 👀
‎[2020/02/28, 9:58:45 PM] Banica Manga: ‎image omitted
[2020/02/28, 9:59:12 PM] Banica Manga: Because then I have to add extra things... Ah I didn't see that 😪
‎[2020/02/28, 9:59:49 PM] Banica Manga: ‎image omitted
[2020/02/28, 10:00:47 PM] Uwais: Those are the marks for each individual subject. 
Aggregate is just the overall. 
I think we should leave the individual subject marks out. It will make everything 10x more difficult because it’s just all together in one thing.
[2020/02/28, 10:01:08 PM] Banica Manga: Oh thank god😭
‎[2020/02/28, 10:58:54 PM] Uwais: ‎image omitted
‎[2020/02/28, 10:58:55 PM] Uwais: ‎image omitted
‎[2020/02/28, 10:58:55 PM] Uwais: ‎image omitted
[2020/02/28, 10:59:55 PM] Uwais: https://www.codejava.net/coding/java-code-example-to-insert-data-from-csv-to-database
I used this link for assistance. I’ve done everything they’ve done and I’ve also installed the JDBC driver
‎[2020/02/28, 11:10:12 PM] Banica Manga: ‎image omitted
[2020/02/28, 11:10:22 PM] Banica Manga: Maybe you need to change some settings...?
[2020/02/28, 11:11:04 PM] Banica Manga: https://stackoverflow.com/questions/6865538/solving-a-communications-link-failure-with-jdbc-and-mysql
[2020/02/28, 11:13:16 PM] Banica Manga: https://intellipaat.com/community/188/communications-link-failure-com-mysql-jdbc-exceptions-jdbc4-communicationsexception
[2020/02/28, 11:13:42 PM] Banica Manga: I'm sure you checked all this...
[2020/02/28, 11:14:14 PM] Banica Manga: But here it is anyways 🙈😅
[2020/02/28, 11:15:48 PM] Banica Manga: If you maybe put break points and run it...?
Maybe it's a certain line of code where it doesn't connect to.. Maybe it's during those connections states like rollback or commit...
[2020/02/28, 11:16:11 PM] Uwais: Thanks! I’ll check these out
[2020/02/28, 11:16:33 PM] Banica Manga: Oki cool. Let us know how it goes🙈
[2020/02/28, 11:16:37 PM] Uwais: I’ve tried this... 
but I think it’s something small that needs to be done
Because the code makes sense
[2020/02/28, 11:17:05 PM] Banica Manga: Yeah it looks good👌🏼
[2020/02/28, 11:17:19 PM] Banica Manga: It's always the small things🙄😂

[2020/02/29, 6:29:10 PM] Aaliya Makda: Hey guys
So what junit tests should I write? Cos to test ui you need vaadin testbench which you have to pay for and when I try to add a junit dependency it doesn't create a src file for tests?
[2020/02/29, 6:30:36 PM] Craig Sevell: Hey hey, 
I think just write for our backend code. The UI in Vaadin is held in the front end so not really necessary to code tests for that now
[2020/02/29, 6:30:45 PM] Craig Sevell: Maybe just for the csv read?
[2020/02/29, 6:51:45 PM] Aaliya Makda: So like if the firt set of values in the excel document is read correctly or like access the database and check?
[2020/02/29, 6:53:10 PM] Craig Sevell: I'd say if the first few sets of data. Then another test would be if the data is in the DB
[2020/02/29, 7:00:12 PM] Aaliya Makda: So I need the csv file first
[2020/02/29, 7:20:20 PM] Aaliya Makda: The code that reads it, I mean
[2020/02/29, 7:24:04 PM] Craig Sevell: Yup🙈 well you could just write the test function that calls the read method and write a test for that. Then when the csv read code is up just add it to the folder and your test code will call the function its testing
[2020/02/29, 11:10:59 PM] Banica Manga: With regards to the data... Do I have to have all(course and high school course) in the database table... I tried importing it but I get this error saying I don't have access or permissions to do that😅😅
So I'm doing it manually and it's taking long... 😢
[2020/03/01, 6:41:35 AM] Craig Sevell: I dont think for sprint 1 its necessary. We can always leave that task as in progress and explain the permissions were not given to us and so we have all the data we need for sprint 1
[2020/03/01, 8:25:25 AM] Banica Manga: What data do we need for sprint 1?
[2020/03/01, 8:28:46 AM] Craig Sevell: I think if we student details like your student table for now that should be good enough to show that the csv file has been read into the DV
[2020/03/01, 8:28:48 AM] Craig Sevell: DB
[2020/03/01, 8:29:58 AM] Banica Manga: Oh I see 👌🏼
[2020/03/01, 9:08:48 AM] Uwais: Morning guys
Yesterday I tried coding the whole CSV thing again using a different approach. Still with no luck as it’s giving me the same error.
[2020/03/01, 9:08:55 AM] Uwais: I think this might be able to fix the problem, but you can’t change the MySQL settings on a Mac. I’ll go to campus this morning and try to do it there and I’ll let you guys know if I come right 😞
[2020/03/01, 9:09:49 AM] Banica Manga: Hopefully 🤞🏼🤞🏼
[2020/03/01, 9:23:36 AM] Craig Sevell: Crossing fingers 🤞🏼
[2020/03/01, 9:27:55 AM] Banica Manga: What is documentation view points? It's not assigned to anyone?
‎[2020/03/01, 9:29:33 AM] Uwais: ‎image omitted
[2020/03/01, 9:33:03 AM] Craig Sevell: All documents are the view points just from different peoples views. Development view will be up today
[2020/03/01, 9:46:11 AM] Banica Manga: Ah I see. Thank you✨
‎[2020/03/01, 12:18:09 PM] Uwais: ‎image omitted
[2020/03/01, 12:19:26 PM] Banica Manga: .... I don't know.... 😓
Maybe we can ask rylen I'm not sure otherwise😢

## SPRINT RETROSPECTIVE MEETING

### What did we accomplish:
* All Views complete 
* Dashboard template
* Database Creation
* We are working really well as a group

### What we are struggling with:
* Reading CSV file into DB (access denied)
* Testing incomplete due to a delay with the csv file

### What can we improve on:
* Better UI for the dashboard
* Fix relations in DB

## SPRINT REVIEW MEETING

Date: 9 March 2020

Time: 12:45 - 13:15

Location: MSL – UG17

### Attendees
* Ritesh Ajoodha
* Aaliya Makda
* Craig Sevell
* Iman Ahmed


### Discussion
* Database does not need to be continuously updated
* Updating of database could be an additional feature
* Consider dependant vs independent variables for graphs, dependent variable being time
* Tabular visualisation not necessary
* Login and additional admin to be left for later sprints
* Product owner happy with outcome of Sprint 1


