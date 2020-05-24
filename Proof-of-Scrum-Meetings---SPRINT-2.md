## BACKLOG REFINEMENT MEETING
(These are the remaining items which the software development team envision to be complete at the end of the course)

_As per sprint review meeting, login and additional admin will be lower prioritised._

* The system must have a professional looking, user friendly dashboard for ease of use by users
* The dashboard must display graphs of the given data for interpretation
* The graphs must have a key to distinguish between specified categories of students
* The dashboard must have filter functionality for the user to be able to find specific data
* The system must have login features to prevent unwanted access of the data





## SPRINT PLANNING MEETING

### Sprint 2 Backlog:


  USER STORY 1: As a researcher, I would like to find out the total registrations for each year from the given data in order to track student enrolment growth

  ACCEPTANCE TEST: A pie chart id displayed with all registrations in percentage format to track enrolment growth

  USER STORY 2: As a researcher, I would like to see the number of students based on their outcome status between the years 2008 and 2018 to track the rate of exclusions

  ACCEPTANCE TEST: A bar graph is displayed that separates students based on their status for each year from 2008 to 2018


### TASKS for the team to accomplish above user stories (larger tasks)

USER STORY 1: 
* Build the graphs and UI
* Display the queries on the graphs

USER STORY 2: 
* Connect the MySQL database to the system
* Create queries for the relevant filters

## DAILY SCRUM MEETINGS

[2020/04/29, 5:42:35 PM] Craig Sevell: Hey guys, I hope you're all well 😄 
We are gonna have a shit ton of work to do between tomorrow and monday cause our sprint 2 is due during the lab time🤦🏻‍♂️ 
I'm gonna read through what I required from us and set out a plan for the few days we have to do it in. Are we all happy to do a call tomorrow sometime and discuss the plan?
[2020/04/29, 5:45:07 PM] Banica Manga: I just read the email 😳 yeah no time.

I'm up for the call tomorrow
[2020/04/29, 5:49:51 PM] Craig Sevell: What time??
[2020/04/29, 6:02:49 PM] Iman Ahmed: Hi hi! Very keen to call 
Can’t believe it’s due on Monday 🤦‍♀️🤦‍♀️
[2020/04/29, 6:05:21 PM] Uwais: Yeah we’ve definitely got to call tomorrow 😳
[2020/04/29, 6:08:21 PM] Aaliya Makda: Any time for me , what would you guys prefer?
[2020/04/29, 6:10:26 PM] Craig Sevell: How about we set up a meeting for 11am? Everyone should be awake by then😅
[2020/04/29, 6:23:23 PM] Banica Manga: Sounds good
[2020/04/29, 6:29:33 PM] Uwais: You’d be surprised 😂
But that’s good with me
[2020/04/29, 6:30:23 PM] Craig Sevell: 😂 tomorrow will be an early day for most then
[2020/04/29, 6:31:52 PM] Aaliya Makda: I'm good with that too
[2020/04/29, 6:32:34 PM] Iman Ahmed: 😂😂😂
[2020/04/29, 6:32:37 PM] Iman Ahmed: 11 is perfect
[2020/04/29, 6:32:56 PM] Iman Ahmed: But they said this project won’t count nearly as much so maybe they’re not expecting tooo much done by sprint 2...?
[2020/04/29, 6:33:57 PM] Iman Ahmed: Ignore this there’s a whole guideline for what’s due 🤦‍♀️😂
[2020/04/29, 6:35:30 PM] Craig Sevell: Yeah I'm looking at it now 😂 We can discuss tomorrow what's gonna get done by when but I'm thinking we should have it completed by Sunday evening?
‎[2020/04/29, 6:36:20 PM] Iman Ahmed: ‎image omitted
[2020/04/29, 6:36:22 PM] Craig Sevell: Also, we wont be able to set up a meeting with Ritesh this last minute so we'll just explain that to the tutor
[2020/04/29, 6:36:38 PM] Iman Ahmed: Agreed defs by Sunday evening!
[2020/04/29, 6:37:08 PM] Iman Ahmed: We’ll just have to meet with Ritesh after the retrospective (like how we did for sprint 1 even though it’s not advisable)
[2020/04/29, 6:37:44 PM] Banica Manga: Should we email ritesh? After we talk tomorrow and know what we need to do...we can maybe send him an email just to keep him up to date.🤷🏽‍♀️
[2020/04/29, 6:40:16 PM] Craig Sevell: This whole varsity online is a new thing for all of us so I'm sure they wont mind us not being able to set up meeting last minute 🙈 we will definitely email Ritesh after our meeting so we have some sort of communication proof
[2020/04/30, 10:36:17 AM] Craig Sevell: Good morning team🥳
Is everyone cool to meet on Google Meet?
[2020/04/30, 10:39:52 AM] Banica Manga: Yeah it will help to get familiar with it👀
[2020/04/30, 10:40:02 AM] Uwais: Do you have to download an app?
[2020/04/30, 10:41:56 AM] Craig Sevell: Not at all, just sign into your student email and I'll create a meeting link
[2020/04/30, 10:42:03 AM] Craig Sevell: Please send your emails 😊
[2020/04/30, 10:42:20 AM] Uwais: 1825613@students.wits.ac.za
[2020/04/30, 10:42:24 AM] Iman Ahmed: Good morning☺️
[2020/04/30, 10:42:35 AM] Iman Ahmed: 1849279@students.wits.ac.za
[2020/04/30, 10:43:17 AM] Banica Manga: 1824399@students.wits.ac.za
[2020/04/30, 10:45:56 AM] Aaliya Makda: 1608125@students.wits.ac.za
[2020/04/30, 10:48:31 AM] Craig Sevell: Email sent, just click the link and you'll join 🥳
[2020/04/30, 10:55:03 AM] Banica Manga: My internet is acting up so might be slow😪
[2020/04/30, 10:57:18 AM] Craig Sevell: No worries, we gonna cover a few topics then get to work🥳
‎[2020/04/30, 10:57:50 AM] Craig Sevell: ‎image omitted
[2020/04/30, 11:01:23 AM] Iman Ahmed: Be there soon!
‎[2020/04/30, 12:06:00 PM] Craig Sevell: ‎image omitted
[2020/04/30, 12:13:25 PM] Banica Manga: @27825046511 

Can you please resend the details to access your database,  my phone wiped and I didnt backup WhatsApp 😪
[2020/04/30, 12:14:35 PM] Uwais: I had to recreate the tables in my own DB when transferring the data. 
Quite a few fields had to have slightly different data types. But I still need to correct some data types which I forgot to do after transferring the data through

s1825613@lamp.ms.wits.ac.za

Password for lamp & mySQL:
mysqlpass
[2020/04/30, 12:14:55 PM] Uwais: But I’m not sure if it’s the new password they sent
[2020/04/30, 12:14:59 PM] Uwais: I’ll try accessing and see
[2020/04/30, 12:15:28 PM] Banica Manga: Ok cool thank you☺️
[2020/04/30, 12:15:38 PM] Banica Manga: Just let us know👌🏽
‎[2020/04/30, 12:22:02 PM] Uwais: ‎image omitted
‎[2020/04/30, 12:26:30 PM] Banica Manga: ‎image omitted
[2020/04/30, 12:26:55 PM] Banica Manga: Did you get an email with your credentials?
[2020/04/30, 12:27:03 PM] Uwais: I’m gonna try with the wits VPN
[2020/04/30, 12:27:18 PM] Uwais: Yep. These are the details I used to connect to the wits cluster
[2020/04/30, 12:27:28 PM] Banica Manga: Ahh I see.
[2020/04/30, 12:27:32 PM] Banica Manga: Ok🤞🏽
‎[2020/04/30, 12:33:32 PM] Uwais: ‎image omitted
‎[2020/04/30, 12:33:47 PM] Uwais: ‎image omitted
[2020/04/30, 12:39:47 PM] Craig Sevell: Did you use the password provided by Shun? 
If you did, try your original password again else we have to email him and ask what's wrong
[2020/04/30, 12:43:35 PM] Uwais: I used the new details
[2020/04/30, 12:43:44 PM] Uwais: But I’ve sent him an email so I’ll let you guys know
[2020/04/30, 12:50:14 PM] Banica Manga: We are sticking to eclipse right? 
Would netbeans be easier?
[2020/04/30, 12:50:50 PM] Craig Sevell: The IDE wont really matter, just depends what you're more comfortable with😅
[2020/04/30, 2:35:42 PM] Banica Manga: JFreeCharts is good for netbeans

And JavaFX is good for eclipse for the graphs👀
[2020/04/30, 2:42:41 PM] Craig Sevell: Thank you for this🥺
[2020/04/30, 3:16:57 PM] Banica Manga: I'm trying the JavaFX but its giving me an error because of the version😪
‎[2020/04/30, 3:18:55 PM] Craig Sevell: ‎image omitted
[2020/04/30, 3:19:41 PM] Craig Sevell: Version issue has been my problem all day too 😒 I gave up and began working on the development view. Gonna try UI again after a break
[2020/04/30, 3:20:30 PM] Banica Manga: Same here😢


I'll send my views to check with you guys soon
[2020/04/30, 3:21:35 PM] Banica Manga: Looks good👀
[2020/04/30, 3:22:10 PM] Craig Sevell: Thank you 😄 will wait for everyone else's views too
[2020/04/30, 3:27:12 PM] Banica Manga: The process view I'm doing have two diagrams. The activity diagrams and  sequence diagram...
Let me know if I need to change anything. 


I kept the sequence diagram simple because we can always add elements to our program 

And since we dont have to have the lecturer put in an excel spreadsheet. 
We did say we might add that functionality later but for right now keeping it simple
‎[2020/04/30, 3:27:30 PM] Banica Manga: ‎image omitted
‎[2020/04/30, 3:27:54 PM] Banica Manga: ‎image omitted
[2020/04/30, 3:29:49 PM] Aaliya Makda: It all looks good 👌🏼
[2020/04/30, 3:30:43 PM] Iman Ahmed: All looks good guys 😄😄
[2020/04/30, 3:33:14 PM] Craig Sevell: Both look perfect 🥳
[2020/04/30, 3:34:01 PM] Uwais: Great stuff 😅
[2020/04/30, 3:34:17 PM] Banica Manga: Thank you🙈
[2020/04/30, 3:34:31 PM] Craig Sevell: Gonna start drawing the component diagram on word now🥳
[2020/04/30, 5:21:39 PM] Banica Manga: Ok...I had to update my jdk...I domt know if it messes up anything else but no errors so far...

I'm going to try use javaFX and see how it goes
‎[2020/04/30, 7:14:21 PM] Uwais: ‎image omitted
[2020/04/30, 7:22:49 PM] Craig Sevell: I have no idea🙈 can't remember that right now from so long ago
[2020/04/30, 7:23:13 PM] Craig Sevell: @27744037905 what was that trick you used to insert the picture on Github 😅
[2020/04/30, 7:27:47 PM] Banica Manga: No clue...😅
[2020/04/30, 7:29:18 PM] Banica Manga: Go to issues. Say new issue and drag your picture on the text box to get the url and the copy that to the wiki text box👀


I think that's how she did it...if I remember 😅
[2020/04/30, 7:34:05 PM] Banica Manga: https://www.javaguides.net/2019/07/registration-form-using-javafx-with-mysql-database.html
[2020/04/30, 7:37:01 PM] Craig Sevell: Genius 😂
[2020/04/30, 7:37:51 PM] Craig Sevell: Okay so I've created a new wiki with Software Architecture as the title. On this page we will have all the views as I've listed them so just paste your images under your views once you're complete 🥳
[2020/04/30, 7:40:52 PM] Craig Sevell: This is perfect 😭 are we gonna create from scratch then or just add dependencies to the application I uploaded to Github?
[2020/04/30, 7:42:31 PM] Iman Ahmed: This guide is awesome! So easy to understand
[2020/04/30, 7:46:14 PM] Banica Manga: We can👀 it depends
[2020/04/30, 7:46:55 PM] Banica Manga: It has the register and login...we just need to change it to show graphs 👀 I found a nice one hold up let me send
[2020/04/30, 7:48:23 PM] Craig Sevell: Majority vote wins 😅 I'm okay with starting over if everyone else is.. as long as we are able to connect a DB
[2020/04/30, 7:49:33 PM] Craig Sevell: Maybe let's first try connecting the DB to our existing application using the steps here. If it doesn't work then we have to restart and just follow the steps as is to get the software going
[2020/04/30, 7:50:42 PM] Banica Manga: https://www.developer.com/java/data/working-with-javafx-chart-apis.html
[2020/04/30, 7:51:02 PM] Banica Manga: This is super simple. We can copy paste😂😂 just need to code the database section
[2020/04/30, 7:52:21 PM] Craig Sevell: I agree, the code is right here for the graphs 😅
[2020/04/30, 7:52:41 PM] Banica Manga: I saw one youtuber use sqlite...and connected it. He opened it on a firefox plugin to create his tables and then connected that but I'm not sure if they want mysql specifically
‎[2020/04/30, 7:52:49 PM] Banica Manga: ‎image omitted
[2020/04/30, 7:53:44 PM] Craig Sevell: We dont have to use MySQL if there's an easier way.. we just used that cause you guys created the tables in a MySQL DB already 🙈
[2020/04/30, 7:54:08 PM] Banica Manga: Yeah I know. Let's hope we come right with the connection 🤞🏽
[2020/04/30, 7:55:10 PM] Craig Sevell: Let's discuss this tomorrow? After all diagrams are uploaded tonight we can close off for today
[2020/04/30, 7:56:41 PM] Craig Sevell: Agenda for tomorrow: 

Decide whether or not we gonna restart the application and use a different Database. 

Based on the decision above, we start programming and breaking away into groups. UI picks two graphs and works on that. DB works on queries. Testing works on testing for queries. Then we push to Github
[2020/04/30, 7:58:02 PM] Banica Manga: Sounds good✨
[2020/04/30, 7:59:12 PM] Craig Sevell: Just shout when everyone has put the diagrams up on Github under the software architecture wiki page 😌
[2020/04/30, 8:17:56 PM] Banica Manga: Mines are up
[2020/04/30, 8:20:54 PM] Craig Sevell: We gonna make this deadline guys 🥳
[2020/04/30, 8:26:52 PM] Banica Manga: https://satyajitmollick.blogspot.com/2016/10/
[2020/04/30, 8:27:13 PM] Banica Manga: This works with mysql
[2020/04/30, 8:29:52 PM] Craig Sevell: Its using the JDBC connection we tried with spring boot and it didnt work🙈
‎[2020/04/30, 8:31:20 PM] Uwais: ‎image omitted
[2020/04/30, 8:32:50 PM] Craig Sevell: They dont communicate with each other well enough to help students 🤦🏻‍♂️
[2020/04/30, 8:33:34 PM] Banica Manga: Geez🤦🏽‍♀️
‎[2020/04/30, 9:25:45 PM] Uwais: ‎image omitted
‎[2020/04/30, 9:28:59 PM] Uwais: ‎image omitted
[2020/04/30, 9:31:14 PM] Craig Sevell: I was gonna ask earlier if your local machine's DB is set up cause when I created a DB with MySQL I could access it through a random application
[2020/04/30, 9:31:44 PM] Craig Sevell: But I couldn't connect using JDBC cause of version and connection issues for some reason but not the same as you were getting
[2020/04/30, 9:34:30 PM] Banica Manga: We did ask the tutor about it when he marked our sprint 1...he did t refer us to anyone about giving us access to the VM
[2020/04/30, 9:37:22 PM] Craig Sevell: So here it says you aren't able to connect to local server which means your own PC. This might be due to the root password not being used or the root user not giving other users access. When you download MySQL, you set up root user and password as well as DB admin and password. I set mine up to be both the same so access for DB admin is root and I can connect. I assumed you were having issues connecting the DB to the application itself and not connecting to the DB🙈
[2020/04/30, 9:39:12 PM] Iman Ahmed: Feeling very lost and confused about this whole local connection thing 🥴😂
‎[2020/04/30, 9:39:16 PM] Iman Ahmed: ‎image omitted
[2020/04/30, 9:40:19 PM] Iman Ahmed: This is my class diagram 
I created methods for only getting and setting marks/ outcomes 
As for sprint 2 these are the tests we will probs run... 
will later on add the other methods (ie for sprint 3)
[2020/04/30, 9:41:35 PM] Uwais: Yes so I was having trouble connecting the DB to the actual application 
I’m going to try it locally and let you know what happens
[2020/04/30, 9:41:56 PM] Uwais: This looks perfect!
[2020/04/30, 9:42:09 PM] Craig Sevell: Looks goooood🥳
[2020/04/30, 9:42:42 PM] Banica Manga: ✊🏽✨
[2020/04/30, 9:43:22 PM] Craig Sevell: Maybe the trouble is cause the local set up is trying to use root password instead of password provided. I think that's where our connection issue lies. The application will use the password and username provided, but usually requires the root password
[2020/04/30, 10:06:04 PM] Banica Manga: What time are we going to have a google meet tomorrow?👀
[2020/04/30, 10:06:27 PM] Banica Manga: This connection is giving us problems from the start😢
[2020/04/30, 10:10:26 PM] Craig Sevell: Maybe we try group call on whatsapp😅
[2020/04/30, 10:10:31 PM] Craig Sevell: I say 11am again?
[2020/04/30, 10:10:58 PM] Banica Manga: Cool👌🏽
[2020/04/30, 10:11:05 PM] Banica Manga: I'm good with that
[2020/04/30, 10:23:04 PM] Iman Ahmed: Awesome 😄
[2020/05/01, 10:36:10 AM] Uwais: Morning guys
I’m so sorry but please could we do the call at 11:30
I’m just running some errands and won’t be back in time
[2020/05/01, 10:44:28 AM] Craig Sevell: Morning 🥳 yeah sure no rush, we got the whole day
[2020/05/01, 11:14:23 AM] Craig Sevell: If everyone is free at 2pm, I think that would be a better time for us all?
[2020/05/01, 11:14:53 AM] Uwais: That’s good with me
[2020/05/01, 11:18:14 AM] Aaliya Makda: I'm good too
[2020/05/01, 11:18:29 AM] Banica Manga: Ok cool✨
[2020/05/01, 2:02:39 PM] Banica Manga: Everyone ready?👀
[2020/05/01, 2:03:43 PM] Craig Sevell: So everyone needs to update their WhatsApp else we can group call🙈
[2020/05/01, 2:04:04 PM] Iman Ahmed: Let me check if mine is updated 🤦‍♀️😂
[2020/05/01, 2:04:06 PM] Uwais: Okay will do
[2020/05/01, 2:04:13 PM] Banica Manga: Mine is updated✨
[2020/05/01, 2:04:35 PM] Uwais: I think mine is too
[2020/05/01, 2:04:36 PM] Craig Sevell: Just @27711040870 and @27825046511 needs to update 😅 didnt allow me to call you guys
[2020/05/01, 2:04:57 PM] Iman Ahmed: Done ☺️
‎[2020/05/01, 2:05:02 PM] Uwais: ‎image omitted
‎[2020/05/01, 2:06:34 PM] Craig Sevell: ‎image omitted
[2020/05/01, 2:07:15 PM] Uwais: Sorted
[2020/05/01, 2:07:18 PM] Uwais: Should work now
[2020/05/01, 2:42:18 PM] Banica Manga: For UI are you guys going to use JAVAFX or Jfree?👀
[2020/05/01, 2:43:04 PM] Craig Sevell: Im looking at this now..
[2020/05/01, 2:43:35 PM] Craig Sevell: We gonna have to delete all classes in that program i developed and create new classes for the tables in the DB
‎[2020/05/01, 2:43:38 PM] Banica Manga: ‎image omitted
‎[2020/05/01, 2:44:09 PM] Banica Manga: ‎image omitted
[2020/05/01, 2:44:16 PM] Craig Sevell: Gonna look at all classes @27711040870 draw up and Ill start creating 2 of them and test random data passed through for graphs
[2020/05/01, 2:45:58 PM] Banica Manga: I can help create the classes. Just getters and setters right for each table?
[2020/05/01, 2:46:34 PM] Craig Sevell: Yup that's correct, which classes would you like to create?
[2020/05/01, 2:48:41 PM] Banica Manga: I already did age and student. I can do Mark's and registrations?
[2020/05/01, 2:50:11 PM] Craig Sevell: Okay cool, lemme do Course Home and Enrollment
[2020/05/01, 3:00:22 PM] Craig Sevell: Just checking something now, should the enrollment not be related to the student seeing as it contains student number? At the moment it is only linked to the course in the class diagram? Just checking 😅
[2020/05/01, 3:02:53 PM] Banica Manga: It should yes
[2020/05/01, 3:03:30 PM] Banica Manga: I still have the diagram with the link...just check it. Some info has changed in the actual tables but I'm just using for reference
‎[2020/05/01, 3:03:38 PM] Banica Manga: ‎image omitted
[2020/05/01, 3:07:18 PM] Craig Sevell: Thank you 😁
[2020/05/01, 3:12:40 PM] Iman Ahmed: Sorry I’ll fix this! 🤦‍♀️🤦‍♀️
[2020/05/01, 3:15:13 PM] Craig Sevell: Its okay dont even stress about it just something I picked up😅
[2020/05/01, 3:22:11 PM] Craig Sevell: I've just uploaded the Research Dashboard app I'm currently working on. It's got 3 classes

the UI class which is blank and we will add the graph code here

The course class

The Home class
[2020/05/01, 3:22:35 PM] Craig Sevell: @27815683276 please could you add your classes to this so that I may use the student class for the enrollment class 🙏🏼
[2020/05/01, 3:26:58 PM] Banica Manga: Will do👌🏽
[2020/05/01, 3:31:13 PM] Craig Sevell: Thank you🥳
[2020/05/01, 3:31:51 PM] Banica Manga: It's there. Just busy with the registration class
[2020/05/01, 3:33:15 PM] Craig Sevell: Thank you 😁
[2020/05/01, 3:34:16 PM] Banica Manga: Is it there👀 not 100% sure what I did👀
‎[2020/05/01, 3:35:35 PM] Craig Sevell: ‎image omitted
[2020/05/01, 3:38:07 PM] Banica Manga: Ok yay✊🏽😂
‎[2020/05/01, 3:47:54 PM] Banica Manga: ‎image omitted
[2020/05/01, 3:50:11 PM] Craig Sevell: I like the queries 🥳
[2020/05/01, 3:58:33 PM] Craig Sevell: We cant use javafx with vaadin 😭 they use different dependencies and libraries
[2020/05/01, 4:02:20 PM] Banica Manga: Ah crap...
[2020/05/01, 4:04:59 PM] Craig Sevell: We can still use Vaadin charts though, I've found the dependencies required so hopefully they install
[2020/05/01, 4:05:22 PM] Banica Manga: I'll check them out too
[2020/05/01, 4:40:05 PM] Craig Sevell: If you're able to add the add-ons to your application and it runs please tell me what version 🙏🏼 cause at the moment my add-ons aren't working and I've given up updating it😭
[2020/05/01, 4:42:17 PM] Banica Manga: I have been trying with the add ons. It's not working either😪
[2020/05/01, 4:42:29 PM] Banica Manga: Try version 3.2.0
[2020/05/01, 4:43:49 PM] Banica Manga: This seems to be working!
[2020/05/01, 4:43:56 PM] Banica Manga: Fingers crossed 😭
[2020/05/01, 4:43:57 PM] Craig Sevell: I think we need a license to use certain charts though
[2020/05/01, 4:44:57 PM] Craig Sevell: Used version 4.0.5 and it updates the project and build is fine but I cant import any charts to the UI cause of some license issue
[2020/05/01, 4:45:06 PM] Banica Manga: Probably...I tried looking for jar file thinking it would be easier to add on
[2020/05/01, 4:46:11 PM] Craig Sevell: I'm gonna try something else a little later on and let you guys know. Hoping the DB is going well🙏🏼
[2020/05/01, 4:46:34 PM] Banica Manga: Ok yeah that other version also
[2020/05/01, 4:49:45 PM] Craig Sevell: Let's keep playing around and if either finds a solution we share 😌
[2020/05/01, 5:15:17 PM] Banica Manga: We can use the vaadin trial version....otherwise we can try a different api for charts
[2020/05/01, 5:16:38 PM] Banica Manga: Apex charts is compatible...
‎[2020/05/01, 5:16:55 PM] Banica Manga: ‎image omitted
[2020/05/01, 5:21:08 PM] Craig Sevell: I also saw Apex Charts, it looks promising and itll be better than a trial version. Cause the trial will end before our final presentation I think
[2020/05/01, 5:29:45 PM] Banica Manga: Or should we use JFree chart
[2020/05/01, 5:32:00 PM] Banica Manga: I think Apex Charts uses javascript
[2020/05/01, 5:36:17 PM] Craig Sevell: https://appreciated-collection.herokuapp.com/apexcharts/
[2020/05/01, 5:36:30 PM] Craig Sevell: It does use javascript but its compatible with Vaadin
[2020/05/01, 5:40:12 PM] Banica Manga: ✨ this is good
[2020/05/01, 5:41:20 PM] Craig Sevell: Let's definitely use Apex then or at least try it out
[2020/05/01, 5:47:49 PM] Banica Manga: Have you installed it?
[2020/05/01, 5:47:55 PM] Banica Manga: Does it work👀👀
[2020/05/01, 5:55:36 PM] Craig Sevell: I haven't installed it yet, just going through some other work🙈
[2020/05/01, 6:11:24 PM] Banica Manga: It builds nicely 🙈
[2020/05/01, 6:20:52 PM] Craig Sevell: With the current program uploaded?
[2020/05/01, 6:40:51 PM] Banica Manga: Yes. It built with no errors. I never check it further than that
[2020/05/01, 6:49:12 PM] Craig Sevell: Okay perfect, that's our solution then 🥳
[2020/05/02, 9:38:20 AM] Banica Manga: Hey Guys☺️

Hows it going with the database? Did you manage to link it?
[2020/05/02, 9:41:43 AM] Craig Sevell: Good morning ✨

I was thinking, in order for all of us to test the program and work on it, we will need that DB you've created. We'll have to do a dump and create a database on our side too
[2020/05/02, 10:23:40 AM] Uwais: Morning guys 😁

Managed to import the dump into mysql workbench. Still figuring out how to grant access to other users, and then will be able to test the connection with the program
[2020/05/02, 10:23:55 AM] Uwais: Should I send the dump through in the meantime?
[2020/05/02, 10:59:22 AM] Banica Manga: Yes please✨
‎[2020/05/02, 11:27:57 AM] Uwais: SD.sql ‎document omitted
[2020/05/02, 2:09:10 PM] Craig Sevell: Guys I'm actually so pissed with this Vaadin framework cause it requires a license for every little thing 🤦🏻‍♂️ I honestly cant get a graph to display on the UI form and I have no idea why not. The application builds perfectly fine but no charts display and I cant import any add ons. 
Tried the Apexcharts, nothing. 
Tried Vaadin Charts, nothing. 
Tried Java plot, nothing. 
I am gonna try develop the program from scratch again and maybe I missed some installation or something and let you know.
[2020/05/02, 2:19:18 PM] Banica Manga: I tried every think too. It suggested fusion charts but also needs a license🤦🏽‍♀️🤦🏽‍♀️


I'm going to try jfree charts
[2020/05/02, 2:22:39 PM] Iman Ahmed: Oh no... 😕but to develop from scratch is also just going to take up your time
[2020/05/02, 2:22:53 PM] Banica Manga: With apexcharts.
It builds I just have an error with jetty which I dont know how to fix
[2020/05/02, 2:23:02 PM] Banica Manga: If I can get that right maybe it might work
‎[2020/05/02, 2:23:14 PM] Banica Manga: ‎image omitted
[2020/05/02, 2:27:55 PM] Craig Sevell: Can I see your compiler settings?
[2020/05/02, 2:28:20 PM] Craig Sevell: If it's our last option I'll do it🙈
‎[2020/05/02, 2:30:11 PM] Banica Manga: ‎image omitted
[2020/05/02, 2:31:31 PM] Banica Manga: Can I add this pie chart class I'm working on, onto the git file. Just check if it runs on your side
[2020/05/02, 2:31:52 PM] Craig Sevell: Yes you may😊
[2020/05/02, 2:32:15 PM] Craig Sevell: Have you changed your workspace to the current java project cause that looks like the issue
[2020/05/02, 2:33:06 PM] Banica Manga: The java project is in the workspace...I didnt change anything 👀👀
[2020/05/02, 2:33:15 PM] Banica Manga: At least I dont think I did
[2020/05/02, 2:34:01 PM] Banica Manga: Ok I uploaded it...its called PieChart.

Dont worry about the databases for now. Just check if the apexcharts work👀
[2020/05/02, 2:34:39 PM] Craig Sevell: I'm updating my software now, it might be a version issue cause Apexcharts works on Vaadin 14. But lemme download your class now and check my side
[2020/05/02, 2:35:54 PM] Craig Sevell: Is it on the main branch?
[2020/05/02, 2:36:23 PM] Banica Manga: It should be in the research dashboard folder with the other classes
[2020/05/02, 2:43:24 PM] Craig Sevell: Same issue ☹️
[2020/05/02, 2:43:48 PM] Banica Manga: This issue?
[2020/05/02, 2:51:00 PM] Craig Sevell: It cant locate add-ons on my side, even though I've installed add-ons and added it to the dependencies list. Wont allow me to import Apexcharts
[2020/05/02, 2:52:14 PM] Banica Manga: Ah damn😅
[2020/05/02, 2:53:19 PM] Craig Sevell: I'm running these updates now so I'll see after everything installs again🙈
‎[2020/05/02, 3:50:50 PM] Banica Manga: ‎image omitted
[2020/05/02, 3:53:10 PM] Craig Sevell: Select the workspace you're using so ResearchDashboard
‎[2020/05/02, 3:53:15 PM] Uwais: ‎image omitted
[2020/05/02, 3:54:16 PM] Banica Manga: Thankx✨
[2020/05/02, 4:10:27 PM] Banica Manga: Yeah...I changed the workspace and everything I'm still getting an error with jetty
[2020/05/02, 4:10:48 PM] Banica Manga: @27829463167 is it working on your side? 

I also updated vaadin
[2020/05/02, 4:12:17 PM] Craig Sevell: Nothing working on my side @27815683276 ☹️ I even signed up to Vaadin and got a trial license key. For some reason it wont register the key and I cant import chart add-ons to the program. I'm thinking of just creating some shitty HTML script to display random graphs for presentation 🤦🏻‍♂️
[2020/05/02, 4:13:06 PM] Banica Manga: Its getting a bit frustrating now🤦🏽‍♀️😪 
Nothing is working 🤦🏽‍♀️
[2020/05/02, 4:15:02 PM] Craig Sevell: I'm taking a break before I break my laptop🤦🏻‍♂️ 
The license is directly from the Vaadin website but isn't working. I've downloaded the key and followed every step but no luck yet
[2020/05/02, 4:49:06 PM] Uwais: Still having issues connecting the DB to the app... 
I’ve followed quite a few tutorials so far, but I’m gonna keep trying 🤒
[2020/05/02, 5:02:56 PM] Craig Sevell: We'll get this right guys🙏🏼
[2020/05/02, 7:54:53 PM] Banica Manga: So I ran the code...
‎[2020/05/02, 7:55:12 PM] Banica Manga: ‎image omitted
[2020/05/02, 7:55:54 PM] Banica Manga: Even on a simple hello world program. 


I searched the error I think it might be down...please check if it does this on your side...😭
[2020/05/02, 7:56:14 PM] Uwais: I’ll have a look now
[2020/05/02, 7:56:27 PM] Banica Manga: Thank you🥺
[2020/05/02, 7:56:57 PM] Banica Manga: Because if it is down then the apexcharts should work when the server is up and running at least😭😭
[2020/05/02, 7:58:25 PM] Uwais: Okay so it seems to be working on my side 
Just a basic program to test
[2020/05/02, 7:58:54 PM] Banica Manga: Ahhh ok then. Thank you ✨
[2020/05/02, 7:59:24 PM] Uwais: Let’s see your configuration to run on jetty
[2020/05/02, 8:01:37 PM] Craig Sevell: Jetty server is running on my side too but Apexcharts isn't running🙈 I tried your pie chart and it didnt run my side though, no graph displayed 🙈 I honestly think it's just a problem with installing the widget sets for Vaadin and add-ons. But I'll try Apexcharts again and Vaadin Charts
‎[2020/05/02, 8:02:13 PM] Banica Manga: ‎image omitted
[2020/05/02, 8:03:20 PM] Banica Manga: It's weird I tried a simple hello world program and it's not running on the local host either...
[2020/05/02, 8:03:34 PM] Craig Sevell: Is the research dashboard project also added in the source tab?
[2020/05/02, 8:04:35 PM] Banica Manga: What do you mean...can you please send me a picture of yours?✨
[2020/05/02, 8:06:01 PM] Craig Sevell: I'm not at my PC right now 🙈 

But what you do is go the source tab

Click add
Select java project 
Select Reseach Dashboard 
Click apply 
Then run on jetty and it should build
[2020/05/02, 8:07:37 PM] Banica Manga: Its there👀
‎[2020/05/02, 8:07:44 PM] Banica Manga: ‎image omitted
[2020/05/02, 8:10:56 PM] Craig Sevell: I think you need to stop the jetty server, restart your IDE and try again. Might just be mixing builds
[2020/05/02, 8:11:14 PM] Banica Manga: I did that too😪
[2020/05/02, 8:12:45 PM] Craig Sevell: I think the computer science universe is sending us bad luck😭
[2020/05/02, 8:16:38 PM] Banica Manga: I searched the error...it just says the server is temporarily unavailable...
But it works for you guys so I dont understand 😭🤦🏽‍♀️
[2020/05/02, 8:16:49 PM] Banica Manga: Have you tried jfreecharts maybe...?
[2020/05/02, 8:20:22 PM] Craig Sevell: I haven't tried it yet but when I researched it, we gotta add it to our dependencies and then import add-ons too 🙈
[2020/05/02, 9:01:01 PM] Banica Manga: I have all that. I just cant test if the graph displays because of that error...😢 I'm sorry. 

Jfree builds thou
[2020/05/02, 9:05:36 PM] Craig Sevell: All of the chart add-ons/widgets build my side too, I just cant access them in classes for some reason🙈 but I promise we'll get it right or something right by tomorrow
[2020/05/02, 9:06:20 PM] Banica Manga: I had the same problem. 

Download the jar files and the add them to the project. It worked out
[2020/05/02, 9:10:11 PM] Craig Sevell: I did that too 😅 I'm hoping it's just one line of code I'm not seeing
[2020/05/02, 9:10:40 PM] Banica Manga: Umm send me a picture
[2020/05/02, 10:05:21 PM] Uwais: The connection between the DB and the app finally works
So there’s got to be a class for each table right?
What do we need to have in each class?
[2020/05/02, 10:08:11 PM] Banica Manga: Yay!!✊🏽✊🏽Victory!✊🏽😂
[2020/05/02, 10:08:30 PM] Banica Manga: We created the classes...its on git✨
[2020/05/02, 10:17:26 PM] Uwais: Each class will need a separate connection to the DB, which I’ll add to ones which are on git
‎[2020/05/02, 10:17:39 PM] Uwais: ‎image omitted
‎[2020/05/02, 10:17:40 PM] Uwais: ‎image omitted
[2020/05/02, 10:18:24 PM] Banica Manga: Oh you mean like a service class?
[2020/05/02, 10:18:35 PM] Craig Sevell: Whoop whoop 🥳 
I haven't uploaded the enrollment class yet but every other class is on the hub. Just getters and setters
[2020/05/02, 10:18:49 PM] Uwais: Yes yes
[2020/05/02, 10:19:15 PM] Uwais: Would setters be necessary since we aren’t updating the DB?
[2020/05/02, 10:19:37 PM] Banica Manga: True...
[2020/05/02, 10:22:04 PM] Craig Sevell: It's just for good code practice 😅 we have them already, plus we always need setters when creating instances of objects
[2020/05/02, 10:22:28 PM] Craig Sevell: We may never post to the DB but if we need to change something on our side to make the project work we need setters
[2020/05/02, 10:22:30 PM] Banica Manga: Ahh must be great to see it work huh✨😭
[2020/05/02, 10:22:56 PM] Banica Manga: Yeah we have them already...it would be more work to delete😂
[2020/05/02, 10:24:12 PM] Uwais: True 😅 shouldn’t take too long to add either
[2020/05/02, 10:24:22 PM] Uwais: Definitely 😢
[2020/05/02, 10:25:30 PM] Craig Sevell: This is great news for us🥳 tomorrow we will have the graphs working or some solution and we will have a working system!! You've sent us goodluck 😂🤞🏼
[2020/05/02, 10:26:44 PM] Banica Manga: You literally saved our souls. Feeling hella discouraged over here😂😂
[2020/05/02, 10:26:53 PM] Banica Manga: Thank you✨
[2020/05/02, 10:29:20 PM] Banica Manga: http://zetcode.com/java/jfreechart/
[2020/05/02, 10:30:00 PM] Banica Manga: The very last part shows us how to use the graphs with mysql...we can just alter that code if we can get jfreecharts working🤞🏽
‎[2020/05/03, 12:31:22 AM] Iman Ahmed: ‎image omitted
[2020/05/03, 12:32:09 AM] Iman Ahmed: Starting to understand your frustration @27815683276 @27829463167
[2020/05/03, 12:34:04 AM] Banica Manga: What are you using to display graphs😭
[2020/05/03, 12:35:22 AM] Iman Ahmed: Trying JFreeCharts!
[2020/05/03, 12:35:52 AM] Iman Ahmed: Saw I needed some JFreeChartWrapper add on but that didn’t fix it...
‎[2020/05/03, 12:36:13 AM] Banica Manga: ‎image omitted
[2020/05/03, 12:36:49 AM] Iman Ahmed: Will try...
[2020/05/03, 12:37:07 AM] Iman Ahmed: Shame get some rest ❤️
[2020/05/03, 12:37:25 AM] Iman Ahmed: I mean the charts display easily within eclipse when you run it 😂
[2020/05/03, 12:38:13 AM] Banica Manga: Right!😂😂 if push comes to shove we show them that on Monday 😭
[2020/05/03, 11:37:32 AM] Craig Sevell: Good morning guys🥳
@27815683276 I think the issue you had last night might be caused by the JDK. If you've given any default arguments, it wont run on jetty cause it cant find the main. So your preferences should be empty and only have the jdk
‎[2020/05/03, 11:38:23 AM] Craig Sevell: ‎image omitted
[2020/05/03, 11:38:47 AM] Craig Sevell: But graphs still not working unfortunately ☹️ 
Trying something new today and will hopefully have a solution later the afternoon
[2020/05/03, 11:40:39 AM] Banica Manga: How did you get to this👀👀
[2020/05/03, 11:41:14 AM] Banica Manga: I'll let you know as well✊🏽
[2020/05/03, 11:42:32 AM] Craig Sevell: Click window
Then preferences 
Then java 
Installed JREs 
Select your JDK and click edit
[2020/05/03, 11:43:04 AM] Banica Manga: Ah thank you☺️
[2020/05/03, 11:43:31 AM] Banica Manga: Ok mine is empty👀

I'll figure it out. I'll just try to work on the graphs so long
‎[2020/05/03, 12:11:58 PM] Craig Sevell: ‎image omitted
[2020/05/03, 12:35:49 PM] Banica Manga: Yeah I get that 503 error on the researchdashboard project for a simple hello world but on a new application it seems to display properly. I'm going to test some graphs
[2020/05/03, 12:35:58 PM] Banica Manga: ✊🏽progress
[2020/05/03, 12:36:28 PM] Craig Sevell: Progress too🥳
[2020/05/03, 1:44:26 PM] Banica Manga: I got a graph to display!!!!! Just a random one but!!!!😭
‎[2020/05/03, 1:44:26 PM] Banica Manga: ‎image omitted
[2020/05/03, 1:45:00 PM] Craig Sevell: You're a genius 🥳 well done!!!
[2020/05/03, 1:46:49 PM] Aaliya Makda: 👏 That's amazing
[2020/05/03, 1:46:59 PM] Banica Manga: I created a new application...we can copy over the other classes🤷🏽‍♀️👀
[2020/05/03, 1:47:06 PM] Banica Manga: Thank you😭
[2020/05/03, 1:49:15 PM] Craig Sevell: You're still using Vaadin framework?
[2020/05/03, 1:49:15 PM] Craig Sevell: What charts are you using?
[2020/05/03, 1:57:25 PM] Aaliya Makda: @27829463167 can you please upload the enrollment class so that I can use it to write the tests 😁
[2020/05/03, 2:03:32 PM] Banica Manga: Yes
[2020/05/03, 2:03:39 PM] Banica Manga: JFreecharts
[2020/05/03, 2:05:22 PM] Banica Manga: Or just try to run it on the ResearchDashboard project...maybe I missed something somewhere
[2020/05/03, 2:22:08 PM] Iman Ahmed: Omg Amazing 🥳🥳🥳🥳
[2020/05/03, 2:25:48 PM] Craig Sevell: I'm trying to upload it but it wont upload 😭
[2020/05/03, 2:25:53 PM] Craig Sevell: My server wont even start
[2020/05/03, 2:26:07 PM] Craig Sevell: Gonna restart my wifi now and try again
[2020/05/03, 3:03:12 PM] Uwais: So in order for everyone’s program to work with the DB, you’ll first have to install the MySQL server on your computer. Version 8.0.20 if possible
Then install MySQLWorkbench. 
When setting up MySQLWorkbench, use username “root”, password “mysqlpass” and port “3306”
After that’s been set up, you’ll need to create a New Schema (database) called “SD”. Then you can import the dump which I sent yesterday, into this Schema
[2020/05/03, 3:04:57 PM] Uwais: Dump
[2020/05/03, 3:08:11 PM] Banica Manga: Thank you✨✨
[2020/05/03, 3:08:59 PM] Banica Manga: In the Research dashboard...can I upload the code where I was apply to display the graphs. 
It's also labeled MyUI...so it will replace the one we already have..
[2020/05/03, 3:09:37 PM] Banica Manga: Just check if it runs on the researchdashboard...otherwise we can create a new project and copy the files over🤷🏽‍♀️
[2020/05/03, 3:10:16 PM] Iman Ahmed: I’ll check it soon!
[2020/05/03, 3:10:44 PM] Iman Ahmed: Let me know when it’s up cause I think I just imported the older projects
[2020/05/03, 3:10:48 PM] Iman Ahmed: Project *
[2020/05/03, 3:12:01 PM] Banica Manga: Its up✊🏽
[2020/05/03, 3:12:09 PM] Banica Manga: Ok just keep that as a backup👀
[2020/05/03, 3:14:56 PM] Banica Manga: If it doesn't work on the research dashboard I can upload the project I'm working with. Just let me know
[2020/05/03, 3:15:07 PM] Iman Ahmed: I’ll let you know in a bit ❤️
[2020/05/03, 3:33:07 PM] Craig Sevell: Will download the new part in a bit🙏🏼 just sorting out something
[2020/05/03, 3:57:21 PM] Uwais: When setting up a connection, 
Connection method should be TCP/IP
Not with SSH
And the connection name can be anything
[2020/05/03, 4:41:42 PM] Iman Ahmed: @27744037905 the classes that have the DB connection are uploaded now ❤️
[2020/05/03, 4:45:50 PM] Aaliya Makda: Thank you 😊
[2020/05/03, 5:25:36 PM] Craig Sevell: What did you add to the pom.xml to use jfreecharts cause at the moment it's not working cause it cant find imports
‎[2020/05/03, 5:27:11 PM] Banica Manga: ‎image omitted
[2020/05/03, 5:27:40 PM] Banica Manga: And then I justed added the jar files
‎[2020/05/03, 5:28:21 PM] Banica Manga: ‎image omitted
[2020/05/03, 5:28:33 PM] Banica Manga: Iman sent me this. I added it
[2020/05/03, 5:30:25 PM] Iman Ahmed: Yeah I also saw that this seems to be the problem
[2020/05/03, 5:30:40 PM] Iman Ahmed: Will work on it again a bit later this evening ☺️
‎[2020/05/03, 5:32:02 PM] Craig Sevell: ‎image omitted
[2020/05/03, 5:33:26 PM] Banica Manga: Yess
[2020/05/03, 8:27:45 PM] Craig Sevell: Hey team, @27825046511 what colum/field in the DB relates to Registration ID cause in this class I see it says end_age which is confusing 🙈
[2020/05/03, 8:29:08 PM] Uwais: Registration_ID would be in the registration table
end_age is the age at which they leave wits
‎[2020/05/03, 8:31:26 PM] Craig Sevell: ‎image omitted
[2020/05/03, 8:32:11 PM] Iman Ahmed: Oh whoops sorry
[2020/05/03, 8:32:14 PM] Iman Ahmed: I must’ve made a mistake
[2020/05/03, 8:32:22 PM] Iman Ahmed: It should says “STUDENT_NUM”
[2020/05/03, 8:32:38 PM] Iman Ahmed: And registration ID should have “REGISTRATION_ID”
[2020/05/03, 8:33:01 PM] Iman Ahmed: Sorry yikes 🥴
[2020/05/03, 8:34:40 PM] Craig Sevell: 😅 we're all tired no worries
[2020/05/03, 8:35:04 PM] Iman Ahmed: Let me know if I might’ve made any other stupid mistakes like that 🤦‍♀️😂
[2020/05/03, 8:35:16 PM] Craig Sevell: What I'm doing is creating service classes and taking the SQL methods out the model classes so testing is easier and we actually have controllers for each model class
[2020/05/03, 8:35:37 PM] Craig Sevell: I'll upload this new program folder to Github soon
[2020/05/03, 8:37:24 PM] Banica Manga: Are we going to use the Research dashboard one with the new classes?
[2020/05/03, 8:38:26 PM] Craig Sevell: I think it's the best option right now cause your graphs are working well😊
[2020/05/03, 9:03:27 PM] Craig Sevell: Okay all files uploaded, it is the working program with graphs Banica created. I'm currently working on the UI do that it's all aligned while @27815683276 plays with the DB connection to post the queries onto the graphs
[2020/05/03, 9:07:21 PM] Banica Manga: Thank you✨
[2020/05/03, 9:24:36 PM] Craig Sevell: For our user stories, what were the two queries again? I just wanna write it out professionally and save in a document so we have something for the presentation
[2020/05/03, 9:25:47 PM] Craig Sevell: I've documented the tasks as follows:

Connect the MySQL database to the system 
Create queries for the relevant filters 
Build the Grpahd and UI 
Display the queries on the Grpahs
[2020/05/03, 9:28:50 PM] Banica Manga: Query 1: display the the number of registrations for each year

Query2: display the students status(excluded, qualified,  proceed, not categorized) for the years 2008 to 2018 


Query 2 can be phrased way better I'm sorry
[2020/05/03, 9:31:56 PM] Craig Sevell: Okay perfect thank you, I've stated that the acceptance test for 1 is a pie chart displays the info

And for 2 a bar graph
[2020/05/03, 9:33:25 PM] Banica Manga: 1 is the bar graph...

2 is the pie chart...
[2020/05/03, 9:33:50 PM] Banica Manga: .
[2020/05/03, 9:33:56 PM] Banica Manga: .
[2020/05/03, 9:35:27 PM] Craig Sevell: Oh yes sorry🙈
[2020/05/03, 9:35:30 PM] Craig Sevell: Tired brain
[2020/05/03, 9:35:35 PM] Banica Manga: Is ok🤗
‎[2020/05/03, 10:03:19 PM] Craig Sevell: ‎image omitted
[2020/05/03, 10:04:28 PM] Iman Ahmed: Awesome 😄
‎[2020/05/03, 10:31:40 PM] Uwais: ‎image omitted
[2020/05/03, 10:33:08 PM] Craig Sevell: Change the myapplication to com.example.ResearchDashboard
[2020/05/03, 10:33:14 PM] Craig Sevell: In the MyUI class
‎[2020/05/03, 11:37:00 PM] Craig Sevell: ‎image omitted
[2020/05/03, 11:38:30 PM] Banica Manga: Nice work✨☺️
[2020/05/03, 11:39:00 PM] Banica Manga: I'm struggling with the queries displaying the graphs...hopefully it comes together 🤞🏽
[2020/05/04, 12:07:48 AM] Iman Ahmed: Yayy🥳
[2020/05/04, 12:07:53 AM] Iman Ahmed: Also really struggling
[2020/05/04, 12:11:25 AM] Craig Sevell: We have till 3:30pm cause we present at 4pm tomorrow so no rush right now. Get some sleep and we can look at it early tomorrow 🙏🏼




## SPRINT RETROSPECTIVE MEETING

### What did we accomplish:
* Established connection between the database and app
* Testing has been completed
* Displaying of graphs and UI

### What we are struggling with:
* Using results from MySQL queries for the graphs
* TravisCI build failing for unknown reason

### What can we improve on:
* A better looking UI
* Add filtering and multiple graph options


## SPRINT REVIEW MEETING

Date: 6 May 2020

Time: 16:00 - 16:15

Location: Google Meet

### Attendees
* Ritesh Ajoodha
* Aaliya Makda
* Banica Manga
* Craig Sevell
* Iman Ahmed
* Uwais Suliman


### Discussion
* Multiple filter options required for graphs
* Multiple graphs to be displayed per filter
* Professional-looking dashboard required - user friendly
* Login and additional admin to be left for later sprints
* Product owner happy with outcome of Sprint 2

