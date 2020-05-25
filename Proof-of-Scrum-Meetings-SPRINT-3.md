## BACKLOG REFINEMENT MEETING
(These are the remaining items which the software development team envision to be complete at the end of the course)

_As per sprint review meeting, having multiple graphs per filter will be prioritised._

* The system must have a professional looking, user friendly dashboard for ease of use by users
* The graphs must have a key to distinguish between specified categories of students
* The dashboard must have filter functionality for the user to be able to find specific data
* The system must have login features to prevent unwanted access of the data


## SPRINT PLANNING MEETING

### Sprint 3 Backlog:


  USER STORY 1: As a designer, I would like to connect a database to the system to access the data in the dashboard.

_ACCEPTANCE TEST: When the system starts up, the database is connected and the system can access the data._


  USER STORY 2: As a user I need to have a user friendly dashboard to propose research questions.

_ACCEPTANCE TEST: The dashboard is easy to navigate and use for research questions._


USER STORY 3: As a researcher, I would like to submit queries that return graphs for research questions.

_ACCEPTANCE TEST: When I submit a query, a graph with the results is returned_

USER STORY 4: As a researcher, I would like to have general graphs on display to identify research questions.

_ACCEPTANCE TEST: When a user enters the system, a page with graphs is present._


### TASKS for the team to accomplish above user stories (larger tasks)



USER STORY 1: 
* Link the Database to the new application 

USER STORY 2: 
* Login and signup pages
* Graph page (general dashboard)
* Query page (used for filters)

USER STORY 3: 
* Back-end query filter
* Front-end query page design

USER STORY 4: 
* Back-end query design
* Front-end graph page

## DAILY SCRUM MEETINGS

[2020/05/11, 12:40:53 PM] Banica Manga: Hey guys.

I was just looking on the Software Development forum and this guy said sprint 3 is due on the 25 of May
‎[2020/05/11, 12:41:22 PM] Banica Manga: ‎image omitted
[2020/05/11, 12:42:53 PM] Iman Ahmed: Hi hi! 😄
Ahh that’s in 2 weeks exactly...
[2020/05/11, 12:43:04 PM] Banica Manga: Yeah...
[2020/05/11, 12:48:04 PM] Craig Sevell: Hi hi✨
Yeah 2 weeks seems like enough time to figure stuff out and get it together. If we put in between 2-4 hours a day we can produce something along the lines of what Ritesh wants minus the machine learning
[2020/05/11, 1:09:47 PM] Banica Manga: Sounds like a plan✊🏽

Did anyone get the jave beans thing👀
[2020/05/11, 1:14:59 PM] Craig Sevell: I haven't found any useful tutorials yet that helped me out 🙈 I used the Vaadin starter app tutorial to figure them out
[2020/05/11, 1:15:18 PM] Craig Sevell: But haven't linked to the app as of yet, just working on the dashboard at the moment
[2020/05/11, 1:16:31 PM] Banica Manga: I haven't found much either...
[2020/05/11, 1:16:33 PM] Banica Manga: ✊🏽✨
[2020/05/11, 9:21:56 PM] Banica Manga: https://docstore.mik.ua/orelly/java-ent/jnut/ch09_01.htm
[2020/05/11, 9:22:02 PM] Banica Manga: Hopefully it helps...
[2020/05/11, 9:30:30 PM] Craig Sevell: This is awesome thank you🥳
[2020/05/12, 9:34:07 PM] Banica Manga: https://www.i-programmer.info/ebooks/134-modern-java/5041-building-a-java-gui-containers.html
[2020/05/12, 9:39:26 PM] Iman Ahmed: Thank youuu!
[2020/05/12, 9:45:20 PM] Banica Manga: I hope it helps✨
Any luck so far?
[2020/05/12, 10:08:22 PM] Banica Manga: https://www.developer.com/java/data/how-to-use-the-javabean-api-library.html
‎[2020/05/12, 10:24:58 PM] Banica Manga: 4_5897963165198583616.pdf • ‎60 pages ‎document omitted
[2020/05/13, 7:01:25 AM] Craig Sevell: This is a lot of good information thank you🥳 read most during cardio this morning.. if anyone working on the graphs and queries vets the link right by next Wednesday I think we gonna be all set
[2020/05/13, 9:27:04 AM] Banica Manga: I'm working on the graphs but it doesn't seem to work...

I'm going to try writing down some queries we can use in the mean time👀
[2020/05/15, 1:05:24 PM] Craig Sevell: Hey guys ✨ 
So @27711040870 and @27825046511 came up with a suggestion and I agree 100% 😅 the suggestion is that we migrate over to Visual Studio and start writing the program in C# using the ASP.NET core framework. Developing web applications with this is much easier, there is a lot more support than with Vaadin and we'd be able to build a really nice dashboard and have all functionality required by Ritesh. 
We wanted to call tonight at 7pm, if everyone else is free cold we do that on Google Meet?? We can discuss this and the way forward
[2020/05/15, 1:09:38 PM] Banica Manga: Sounds good✨

Will it connect nicely to the database?
[2020/05/15, 1:09:43 PM] Iman Ahmed: Really think it’ll be a lot easier and there’s a lot of help available with Visual Studio 😍
[2020/05/15, 1:09:46 PM] Iman Ahmed: So easily!!!
[2020/05/15, 1:10:28 PM] Banica Manga: I agree. I was searching queries and stuff with mysql and java and I couldn't find much. Most of it was in php and what not.
[2020/05/15, 1:10:32 PM] Banica Manga: Perfect ✨
[2020/05/15, 1:10:50 PM] Iman Ahmed: If you even just google connect MySQL to visual studio... it’s a few steps 
And the queries are the same for when we want to pull data from the DB
[2020/05/15, 1:11:11 PM] Banica Manga: Ok great✊🏽
[2020/05/15, 1:11:27 PM] Banica Manga: Vaadin wasn't getting us anywhere
[2020/05/15, 1:28:22 PM] Craig Sevell: I kept running into the same problem with Vaadin which was get a pro licence and then everything works. So I think this is best for the project and makes our lives easier
[2020/05/15, 1:30:57 PM] Aaliya Makda: Sounds like a great plan 👍🏼
[2020/05/15, 5:57:52 PM] Craig Sevell: Instead of a call, how about we chat about the way forward? 

The following steps need to be followed and I think if we start tomorrow we should be all good 😁 

1) Understand what ASP.NET core is. We will be using the MVC framework still. 

2) Create a new blank ASP.NET core MVC web application. The blank project comes with a template. This template is split into folders (model, views and controllers)

3) The model folder needs to contain all the classes contained in our DB. The views folder will contain all views we require. These can be the screen's in the dashboard (Home view, filter view, graph view, etc). The controllers hold all logic that controls the model and views. 

4) DB needs to be connected to the program from the get go else it becomes complicated. The web app should be designed around the model so that will happen when program is created. @27825046511 could you please do this🙏🏼just create the base program and the connect the DB, then push to Github and we will all download and work from there

5) Testing needs to be done too. X-unit testing works well with C# so that should be looked into when the first program is uploaded.
[2020/05/15, 5:59:49 PM] Aaliya Makda: I'll start looking into the testing
[2020/05/15, 6:03:29 PM] Craig Sevell: Okay cool beans, I'm trying to get some videos for you guys about MVC ASP.NET CORE that I used back in 3rd year, just waiting for a friend to reply
[2020/05/15, 6:06:50 PM] Banica Manga: My visual studio is taking seriously long to install...how long did it take for you guys?
[2020/05/15, 6:07:09 PM] Banica Manga: To install everything like asp.net core and what not
[2020/05/15, 6:09:37 PM] Craig Sevell: Like 3 hours 🙈
[2020/05/15, 6:10:45 PM] Banica Manga: ..... damn.
Ok...thank you☺️
[2020/05/15, 6:12:19 PM] Craig Sevell: https://youtu.be/E7Voso411Vs
[2020/05/15, 6:12:38 PM] Craig Sevell: This is a good video that shows a cool dashboard and how to build from scratch
[2020/05/15, 6:15:45 PM] Uwais: Yep took quite some time for me as well...
[2020/05/15, 6:45:48 PM] Uwais: ‎You deleted this message.
[2020/05/15, 7:00:56 PM] Banica Manga: I think my internet is also really slow😅
[2020/05/15, 7:08:27 PM] Craig Sevell: We dont have to rush programming tonight so dont stress, let's start looking at the tutorial videos and plan what we all wanna do. Then tomorrow we can come back once everything is installed and we can get started
[2020/05/15, 9:56:05 PM] Banica Manga: https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/working-with-sql?view=aspnetcore-3.1&tabs=visual-studio
[2020/05/15, 9:57:54 PM] Craig Sevell: This is the tutorial I used too🙏🏼
[2020/05/15, 10:00:29 PM] Uwais: I was seeing there’s also a tutorial for Razor pages
Razor pages seemed to have a few advantages over MVC, and looked slightly simpler
Although I’m not too sure what’s the difference
[2020/05/15, 10:01:38 PM] Craig Sevell: Its basically just MVC done for us but we wont have the same control. Also We would have to change a lot of our documents to fit the project
[2020/05/15, 10:03:35 PM] Uwais: Okay okay I see 🙏🏾
[2020/05/15, 10:12:45 PM] Banica Manga: https://canvasjs.com/asp-net-mvc-charts/chart-data-from-database/
[2020/05/16, 1:00:05 AM] Banica Manga: ‎This message was deleted.
[2020/05/16, 10:42:31 PM] Banica Manga: Hey✨
What type of charts are we going to use for the proj? 

Chart.js or canvasjs or the razor syntax one...or something else👀
[2020/05/16, 10:42:44 PM] Banica Manga: At least we have viable option's for the charts😂
[2020/05/16, 10:59:28 PM] Iman Ahmed: Hii☺️no clue... I think play around with whichever one seems friendly 
Trying to setup DB connection in the meantime and figure out how to even create an interface 😄
[2020/05/16, 11:02:14 PM] Banica Manga: Ok cool🙈 I have been trying a few. Just also trying to get familiar with everything 🙈🙈
[2020/05/17, 6:58:47 AM] Craig Sevell: Hi🥳
I think for now before deciding on a set package, play around with all and get familiar with the framework🙏🏼 can we have a group meeting on Monday either during the lab time or mid day and discuss our tasks for the week and also if we gonna set up a meeting with Ritesh on Friday and what we will be showing him?
[2020/05/17, 11:24:21 AM] Iman Ahmed: Morning ☺️Yes definitely!
[2020/05/17, 10:02:41 PM] Banica Manga: https://developer.okta.com/blog/2019/08/02/build-a-simple-crud-app-with-aspnetcore-mysql-and-twilio
[2020/05/18, 10:31:17 AM] Craig Sevell: Hey guys, I sent you all a shared drive which has the videos I used to understand MVC and also has 2 pdfs for 3rd year IS which give links to the Microsoft tutorials to creating a web app using MVC
[2020/05/18, 10:32:08 AM] Banica Manga: Thank you✨☺️
[2020/05/18, 3:05:28 PM] Iman Ahmed: Thank you! ☺️
[2020/05/18, 3:05:41 PM] Iman Ahmed: Shall we call this evening maybe? Around 7ish or whenever everyone is free
[2020/05/18, 3:28:27 PM] Craig Sevell: I'm good with that 🙏🏼
[2020/05/18, 4:41:03 PM] Uwais: Likewise 👌🏾
[2020/05/18, 4:44:28 PM] Aaliya Makda: Cool👍🏼
[2020/05/18, 4:45:12 PM] Banica Manga: 👌🏽
[2020/05/18, 6:39:54 PM] Craig Sevell: Just watching a series finished 😅 will create a meeting on google meet and send an email link to all of you🙏🏼 like 7:15 latest
[2020/05/18, 6:40:12 PM] Iman Ahmed: No rush 😄 enjoy!
[2020/05/18, 8:35:54 PM] Craig Sevell: I cant seem to delete the master branch so I've create a new branch and I'm uploading the files now
‎[2020/05/18, 8:54:05 PM] Banica Manga: ‎image omitted
[2020/05/18, 8:54:25 PM] Uwais: Amazing 😭😭😭😭
[2020/05/18, 8:54:29 PM] Banica Manga: I just need to figure out how to actually use it to code with it but it's there!
‎[2020/05/18, 8:57:03 PM] Banica Manga: ‎audio omitted
‎[2020/05/18, 9:02:19 PM] Banica Manga: ‎image omitted
[2020/05/18, 9:02:55 PM] Uwais: Gonna try it shortly!
[2020/05/18, 9:05:41 PM] Craig Sevell: This is great news 🥳 
Could the model classes be uploaded to Github and then I'll try connect the DB on my side tomorrow as well
[2020/05/18, 9:12:55 PM] Banica Manga: https://www.youtube.com/watch?v=fPlcOK0lgcc&t=496s
‎[2020/05/18, 9:26:11 PM] Banica Manga: ‎audio omitted
‎[2020/05/19, 10:48:46 AM] Craig Sevell: ‎image omitted
‎[2020/05/19, 10:48:47 AM] Craig Sevell: ‎image omitted
[2020/05/19, 10:48:53 AM] Craig Sevell: Working on the home screen now
[2020/05/19, 10:56:54 AM] Banica Manga: Oh wow looking really good✨
‎[2020/05/19, 12:18:36 PM] Craig Sevell: ‎image omitted
[2020/05/19, 12:21:17 PM] Iman Ahmed: Awesome! 😍
[2020/05/19, 12:21:33 PM] Banica Manga: 😱
[2020/05/19, 12:22:51 PM] Craig Sevell: When the views are done we just need the logic 😅🥳
‎[2020/05/19, 12:50:50 PM] Craig Sevell: ‎image omitted
[2020/05/19, 9:18:48 PM] Uwais: Hey guys
Visual studio for Mac is quite limited with certain things so I’ve installed in on a Windows pc at home
So we could also try using Access if it’s going to make things any easier
[2020/05/20, 1:51:17 PM] Craig Sevell: Hey hey
Access would be easier.. limited in what way?
[2020/05/20, 3:24:40 PM] Craig Sevell: Hey team✨
The folder I have uploaded to Github didnt contain some of the files required to run the application properly. I have just uploaded the project I've been working on to the shared drive I sent earlier in the week. It's in a folder called BID-E. Please look at the view templates I have designed. If you guys are okay with them, we can decide on a general filter grid, graphs to display, etc. 
The functionality in the controllers need to be implemented (pulling data from the models) so that they can be displayed on the views properly. The Login method can be left out until the graphs and filtering are completed, if push comes to shove we can have authentication left for sprint 4. The dashboard itself is looking clean and professional so far
[2020/05/20, 3:27:11 PM] Iman Ahmed: Hi 🥰Thanks so much Craig! 
Will work on the controllers tonight (might need to chat to you for a bit of clarity... but it’ll defs be before 10 😄) 

Would you like us to rather have an access DB? Will have to work on that first I think...? Before touching controllers
[2020/05/20, 3:29:26 PM] Banica Manga: Thank you✨
[2020/05/20, 3:29:48 PM] Banica Manga: Let us know about which database we will be using✨
[2020/05/20, 3:33:18 PM] Craig Sevell: Yeah we can chat tonight 😌 
I think Access will be easier just from a whole Microsoft point of view 🙈 Microsoft likes Microsoft. If you're comfortable with that we can migrate?
[2020/05/20, 3:37:34 PM] Uwais: I created a mock DB in access to see if accessing the data from there is easier than with MySQL
If anyone has any luck with access, I’ll migrate the whole DB into access and will share it so everyone can connect their application to it
[2020/05/20, 3:40:36 PM] Craig Sevell: Okay cool, I'll play around with a mock DB in access too later on and if it's easier with the graphs then we can migrate. If anyone else wants to also try, just download the project from that shared drive and add the access DB to the same folder when attempting anything with models
[2020/05/22, 11:17:12 AM] Banica Manga: Hey guys✨

Should we push the proj that is on google drive on github because if they want to look at how often we pushed onto github it's not going to be much👀
[2020/05/22, 11:18:37 AM] Craig Sevell: If anyone figures out how to delete the main branch and replace it with the new BID-E project, please go ahead 😅
[2020/05/22, 8:12:43 PM] Craig Sevell: Hey team✨
So there is some issue with Github, doesn't allow me to upload the project as a whole due to the limited amount of files allowed to be pushed/uploaded. Because of this the project wont run on your side. So we can use our shared drive to upload new files and the working program. The latest version is "BID-E with database latest". Just upload new files, such as controllers, views, models, test, to that folder
[2020/05/22, 8:18:28 PM] Banica Manga: When they mark on Monday...and they want to see testing are you just going to show circle CI that the tests are successful or...how will that work?
[2020/05/22, 8:20:22 PM] Craig Sevell: I'm still trying to think of a solution for that🙈 
My best solution at the moment is to show that tests work on our local machines. So when the tests run, the build is successful and it shows tests passed in the console. We can just show that
[2020/05/22, 8:31:58 PM] Uwais: I’ve managed to upload the “BID-E with database latest” to github which runs perfectly. 
Had to push via github desktop as the website has a file limit for some odd reason
[2020/05/22, 8:32:49 PM] Banica Manga: 🙏🏼
[2020/05/22, 8:32:59 PM] Craig Sevell: Thank you 😭 
Been struggling with Github desktop, I downloaded the wrong application so I'm downloading it now from the github website
‎[2020/05/22, 8:46:42 PM] Uwais: ‎image omitted
[2020/05/22, 8:47:09 PM] Banica Manga: The tests work!✊🏽
[2020/05/22, 8:48:32 PM] Craig Sevell: When something works 😭
[2020/05/22, 8:57:03 PM] Uwais: @27744037905 this site has a good tutorial on how to add unit testing to the program

https://docs.travis-ci.com/user/languages/csharp/
[2020/05/22, 9:10:11 PM] Aaliya Makda: Thank you
[2020/05/22, 9:10:46 PM] Craig Sevell: @27825046511 thanks for closing those issues 🙏🏼
[2020/05/22, 10:23:43 PM] Banica Manga: https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/complex-data-model?view=aspnetcore-3.1
[2020/05/22, 10:37:25 PM] Craig Sevell: This part of the tutorial in the drive I shared ☺️ it's a good tutorial
[2020/05/23, 4:13:04 PM] Craig Sevell: Hey guys, so I just finished the admin stuff on Taiga, assigned tasks to everyone and put them in the relevant states. I'm also doing the development view over cause it changed now that we have a new system. 
Can we please have a meeting tomorrow afternoon to discuss what still needs to be completed before monday 🙏🏼
[2020/05/23, 4:50:33 PM] Banica Manga: Thank you✨
Sounds good.

We still need a case diagram I think...?
[2020/05/23, 4:50:49 PM] Banica Manga: I can't remember which diagram but the last time we didnt have one
[2020/05/23, 4:53:32 PM] Craig Sevell: We still need a use case diagram yes 🙏🏼
[2020/05/23, 4:55:21 PM] Banica Manga: Can I do it👀
[2020/05/23, 4:55:25 PM] Banica Manga: I don't mind🙈
[2020/05/23, 4:55:29 PM] Craig Sevell: If youd like 😂
[2020/05/23, 4:55:31 PM] Craig Sevell: Sure 😂
‎[2020/05/23, 5:24:11 PM] Banica Manga: ‎video omitted
[2020/05/23, 5:32:20 PM] Iman Ahmed: 😩😩😂love this
‎[2020/05/23, 8:41:57 PM] Banica Manga: ‎image omitted
[2020/05/23, 8:42:37 PM] Banica Manga: Because we arent going to give that feature where the lecturer uploads new data👀
[2020/05/23, 8:42:47 PM] Iman Ahmed: I think that’s it! There’s so little tbh...
[2020/05/23, 8:42:55 PM] Iman Ahmed: In terms of how many views we have
[2020/05/23, 8:43:36 PM] Banica Manga: We can always add. Remember the tutor said we can just update it once you come up with something 👀
‎[2020/05/23, 8:46:01 PM] Banica Manga: ‎image omitted
[2020/05/23, 8:54:46 PM] Craig Sevell: I think leave the Login out for now, but add Queries view
[2020/05/23, 8:55:10 PM] Craig Sevell: Queries is the filter view , graphs is the pre determined queries view
[2020/05/23, 8:55:44 PM] Banica Manga: Ok cool I'll change it✨
‎[2020/05/23, 8:58:19 PM] Banica Manga: ‎image omitted
[2020/05/23, 9:11:41 PM] Craig Sevell: That looks perfect 😌
[2020/05/23, 9:12:35 PM] Banica Manga: Ok cool👌🏽
[2020/05/24, 3:29:04 PM] Uwais: Hey guys 🦦
Let me know what time you guys are free to call this afternoon so we can finalize everything
[2020/05/24, 3:36:30 PM] Craig Sevell: Is everyone free 7pm again?
[2020/05/24, 3:37:56 PM] Banica Manga: Yes sounds good✨
[2020/05/24, 3:40:31 PM] Iman Ahmed: Hi hi! We need you to code some queries buttons instead of radio buttons to link to the graphs... will explain when we call so not sure if you’ll have enough time in the evening...? 😅 
But it’s very basic
[2020/05/24, 3:41:21 PM] Craig Sevell: It makes sense for sure, but why not radio buttons?
[2020/05/24, 3:43:43 PM] Uwais: So for now, we’ve got graphs showing for particular filters (particular provinces/gender/race)
And only one filter can be chosen at a time. 
So having buttons for each filter would be easier so once the button is clicked, it will redirect to the filtered graphs view. Instead of having if statements to identify which radio button was selected and then determining the view based on that
[2020/05/24, 3:47:33 PM] Craig Sevell: Are you and @27711040870 free to chat now quickly?
[2020/05/24, 3:47:53 PM] Uwais: Sure
[2020/05/24, 3:48:23 PM] Banica Manga: Are we having the meeting now then?
[2020/05/24, 3:48:53 PM] Iman Ahmed: I’m free
[2020/05/24, 3:48:59 PM] Iman Ahmed: I think we should...?
[2020/05/24, 3:52:52 PM] Aaliya Makda: Is there a meeting happening now?
[2020/05/24, 4:29:02 PM] Craig Sevell: We can still chat at 7pm☺️
[2020/05/24, 4:29:40 PM] Aaliya Makda: 👍🏼
[2020/05/24, 6:54:01 PM] Banica Manga: Are we WhatsApp calling or google meet?
[2020/05/24, 6:59:03 PM] Craig Sevell: Just sent an email for google meet
[2020/05/24, 8:54:04 PM] Banica Manga: Hey✨

I changed some stuff in the Age view, General Model 
Landing View in the Graphs and queries folder

And the query controller.  

If you going to upload new stuff make sure everything is there✨
[2020/05/24, 8:54:17 PM] Banica Manga: I already pushed the changed stuff to github
[2020/05/24, 9:09:41 PM] Craig Sevell: Okay perfect ☺️ thank you
[2020/05/24, 9:50:06 PM] Uwais: I’ve pushed some changes to github
Basically edited the heading for most province graphs and created graphs for each race filter 
And also edited the landing view by adding the gender filter
Changes also made to the queries controller
[2020/05/24, 10:03:32 PM] Craig Sevell: I was just about to push a gender filter addition 😂 
I'll pull all the new changes and add them to my changes
[2020/05/24, 10:04:02 PM] Uwais: Wait don’t pull yet 😂
[2020/05/24, 10:04:10 PM] Uwais: I’m just fixing something
[2020/05/24, 10:04:28 PM] Craig Sevell: Lemme know when I can
[2020/05/24, 10:04:42 PM] Craig Sevell: Or wait, I'll just pull in the morning 🙏🏼
[2020/05/24, 10:05:31 PM] Iman Ahmed: Yes please cause I need to add the pie charts 😂
[2020/05/24, 10:06:59 PM] Uwais: Okay it’s sorted 🙏🏾
[2020/05/24, 10:07:29 PM] Craig Sevell: Perfect, I'll take all updates tomorrow morning 🥳
[2020/05/24, 10:15:19 PM] Uwais: @27829463167 do you think we need to add user stories and acceptance criteria to the tasks on Taiga?
[2020/05/24, 10:16:59 PM] Craig Sevell: I've written them down in my notepad and I just need to transfer them to Taiga.. basically just need to change the user stories to accommodate the new logic we have 🙏🏼
[2020/05/24, 10:17:29 PM] Craig Sevell: I'll change it all in the morning so no need to stress 😅 you guys have done so much already


## SPRINT RETROSPECTIVE MEETING

### What did we accomplish:
* Established data transfer between database and graphs
* Creation of a professional-looking dashboard
* Continuous integration with Travis CI


### What we are struggling with:
* Allowing for multiple filters to be selected at a time
* Unit testing with code coverage

### What can we improve on:
* More efficient usage of views in order to speed up application



## SPRINT REVIEW MEETING

Date: 25 May 2020

Time: 14:45 - 15:15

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
* Login and additional admin to be finally included
* Product owner extremely happy with outcome of Sprint 3
* Should there be extra time, to include trend analysis/ additional functionality

