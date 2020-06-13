## BACKLOG REFINEMENT MEETING
These are the remaining items which the software development team will have complete by the end of this project:

* The system must have signup functionality to allow for new users to be able to access the program
* The system must have login/logout features to prevent unwanted access of the data
* The system must have a welcome page in order to familiarize users with the system
* The dashboard must have multiple filter functionality for the user to be able to find specific data


## SPRINT PLANNING MEETING

### Sprint 4 Backlog:

USER STORY 1: As a new researcher, I would like to create an account so that I am able to access the platform.

_ACCEPTANCE TEST: When I create an account, I am logged into the platform and can access all tabs._

USER STORY 2: As a user, I would like to log in to the dashboard to access my profile.

_ACCEPTANCE TEST: When I enter the correct credentials, I am taken to the welcome page._


USER STORY 3: As a new user, I would like to be taken to a welcome page upon sign-up in order to familiarize myself with the system.

_ACCEPTANCE TEST: When the user signs up, they are redirected to a welcome page._


USER STORY 4: As a researcher, I would like to select multiple attributes to filter for specified graphs.

_ACCEPTANCE TEST: When I select multiple attributes to filter, graphs with the requested attributes are displayed._


### TASKS for the team to accomplish above user stories (larger tasks)


USER STORY 1: 
* Front-end signup view
* Back-end signup authentication

USER STORY 2: 
* Front-end login view
* Back-end login authentication

USER STORY 3: 
* Welcome page design

USER STORY 4: 
* Front-end multiple filter view
* Back-end multiple filter queries


## DAILY SCRUM MEETINGS

[2020/06/01, 2:05:52 PM] Uwais: Hi guys 😎
Do you want to perhaps have a call sometime today to discuss our progress and what still needs to be done?
[2020/06/01, 2:10:51 PM] Iman Ahmed: Hi ☺️ Yes definitely!
[2020/06/01, 2:43:26 PM] Craig Sevell: Heyo🥳
Yeah sure, everyone good with 7pm?
[2020/06/01, 2:47:37 PM] Iman Ahmed: Yes! 😄
[2020/06/01, 2:48:44 PM] Aaliya Makda: Sounds good 👍🏼
[2020/06/01, 3:01:11 PM] Uwais: Perfect
[2020/06/01, 3:02:27 PM] Craig Sevell: Google meet or whatsapp?
[2020/06/01, 4:05:06 PM] Iman Ahmed: Google meet
[2020/06/01, 4:05:13 PM] Iman Ahmed: So we can attach proof of scrum
[2020/06/01, 4:10:15 PM] Craig Sevell: Cool 💪🏼
[2020/06/01, 6:41:10 PM] Iman Ahmed: Can we please do like 19:15? 😅
[2020/06/01, 6:45:10 PM] Craig Sevell: Yeah perfect😅 I'll send the meeting request at 19:15
‎[2020/06/01, 8:21:59 PM] Craig Sevell: ‎image omitted
‎[2020/06/01, 8:22:40 PM] Iman Ahmed: ‎image omitted
‎[2020/06/01, 8:23:54 PM] Craig Sevell: ‎image omitted
[2020/06/01, 11:46:08 PM] Uwais: Latest push to GitHub includes filtering using the radio buttons
But for now, the user has to select an option from each of the 4 filters. 
For certain filters, where there’s no data, an error message will appear on the graph
[2020/06/01, 11:52:38 PM] Banica Manga: Thank you✨🥺
[2020/06/02, 9:23:20 PM] Uwais: Hey everyone
With the filter option, the the user can now select either 3 or 4 filters. Its quite challenging to allow for them to select any number of filters. An error message also displays if they select less than 3
[2020/06/02, 9:25:19 PM] Craig Sevell: That's awesome, thank you🥳
With regards to testing, I've managed to link a testing project finally but didnt change or do anything different it just worked. A blank test runs and a simple test runs fine but I'm still working on testing data retrieval
‎[2020/06/04, 11:42:59 AM] Craig Sevell: ‎image omitted
[2020/06/04, 11:43:09 AM] Craig Sevell: Why do we have to write at the end of the year😭
[2020/06/04, 11:44:36 AM] Banica Manga: 😭😭
[2020/06/04, 11:45:04 AM] Banica Manga: It's going to be hectic. Especially with all the other courses in the second semester 😪
[2020/06/04, 11:48:26 AM] Craig Sevell: Exactly 😭
[2020/06/04, 2:12:29 PM] Banica Manga: Hey✨

When you pull the stuff...please pull the database as well. I didnt seed the database since I had to change the entire table👀
[2020/06/04, 2:14:41 PM] Banica Manga: After you login and signup  it will direct you to the Graphs View...if that's ok. I'm not sure how to restrict the access to the other tabs in the navigation bar when you on the login screen
[2020/06/04, 2:16:25 PM] Iman Ahmed: 🥳❤️
[2020/06/04, 4:42:23 PM] Craig Sevell: I figured this out but now I cant get it to show upon login 🤦🏻‍♂️
[2020/06/04, 4:42:47 PM] Craig Sevell: Also added that logout button finally, just looking for a nice logout icon
[2020/06/04, 4:44:45 PM] Banica Manga: What you mean👀
[2020/06/04, 4:44:54 PM] Banica Manga: ✨
[2020/06/04, 4:45:38 PM] Craig Sevell: It hides fine but when the user logs in it's still hidden. I'm fixing it now, hopefully it comes right
[2020/06/04, 4:52:07 PM] Banica Manga: Oh I see I see
‎[2020/06/04, 7:10:02 PM] Uwais: ‎image omitted
[2020/06/04, 7:10:43 PM] Craig Sevell: Wtf😭 I literally dont know what's going on, I haven't changed anything except the shared layout
[2020/06/04, 7:10:53 PM] Craig Sevell: But apparently it doesn't show my changes
‎[2020/06/04, 7:12:55 PM] Uwais: ‎image omitted
[2020/06/04, 7:13:50 PM] Craig Sevell: I didnt change anything in there 👀
[2020/06/04, 7:14:20 PM] Uwais: But this file didn’t exist before your commit... 👀
[2020/06/04, 7:14:40 PM] Uwais: Oh no wait it did
[2020/06/04, 7:14:44 PM] Uwais: Let me see what changed
[2020/06/04, 7:15:17 PM] Craig Sevell: Banica said nothing changed but I added a logout button and hid the links 🙈
[2020/06/04, 7:17:36 PM] Banica Manga: Yeah I kept pulling it but I get the previous version...I was telling Uwais about it after he uploaded his stuff. So I thought it was something off with my side😅
[2020/06/04, 7:18:17 PM] Craig Sevell: Previous version? What was the last addition that anyone noticed? We can track the issue that way
[2020/06/04, 7:22:06 PM] Banica Manga: Previous version like there wasn't graphs yet😅

But then uwais checked again and I redownloaded it and it was there...then I updated stuff earlier today...

But when I pull that one off github it goes back to the version where there wasn't graphs again😅
[2020/06/04, 7:23:50 PM] Uwais: So what I did was, I’ve taken version which Banica uploaded earlier today, and copied your changed code into the shared view files

On the login page you now can’t access the other tabs, but afer logging in, the tabs still aren’t visible and the you can’t see the logout button
[2020/06/04, 7:23:57 PM] Uwais: So I’m not quite sure what the issue is
[2020/06/04, 7:24:35 PM] Banica Manga: I cant see Craig's changes 😢😢
[2020/06/04, 7:24:53 PM] Banica Manga: This is weird
[2020/06/04, 7:25:15 PM] Craig Sevell: Yeah that was my issue too🙈 it's not using the user authentication/identified to make the tabs visible again and I dunno why
[2020/06/04, 7:25:21 PM] Uwais: Click on the commit on github and it’ll show you all the changes
[2020/06/04, 7:26:20 PM] Uwais: Okay so technically there aren’t any issues with this version? 
Should I push it to github and then it might run for everyone else
[2020/06/04, 7:26:25 PM] Banica Manga: I did that...he said there is an if statement in the layout view line 6
[2020/06/04, 7:26:32 PM] Craig Sevell: Cause if you remove shared layout from login, it still won't hide the tabs, but if you use "if user.identity.isauthenticated" itll hide tabs until the user is authenticated
‎[2020/06/04, 7:26:36 PM] Banica Manga: ‎image omitted
[2020/06/04, 7:27:22 PM] Craig Sevell: But it still isn't showing tabs after logging in and I'm not sure why
[2020/06/04, 7:27:57 PM] Banica Manga: I wanted to take a look at it but I dont have that version to play around with😅
[2020/06/04, 7:28:04 PM] Banica Manga: Yes please🥺
[2020/06/04, 7:31:05 PM] Craig Sevell: Is there something that holds the user Id when logging in?
[2020/06/04, 7:35:39 PM] Uwais: I’m still getting the same error after pushing this and then pulling and trying to run it
[2020/06/04, 7:35:57 PM] Uwais: Should I upload it to a drive instead?
[2020/06/04, 7:36:15 PM] Craig Sevell: Does it run at all?
[2020/06/04, 7:36:29 PM] Uwais: No.. build error
[2020/06/04, 7:36:52 PM] Uwais: But this runs
[2020/06/04, 7:37:30 PM] Craig Sevell: So the changes run? But not if you push it?
[2020/06/04, 7:37:48 PM] Craig Sevell: I'm trying to see if it builds my side
[2020/06/04, 7:38:03 PM] Uwais: Yeah
[2020/06/04, 7:39:07 PM] Craig Sevell: That's so weird, I'm gonna undo my commits then and it should work
‎[2020/06/04, 7:43:37 PM] Craig Sevell: ‎image omitted
[2020/06/04, 7:44:23 PM] Banica Manga: Same here
‎[2020/06/04, 7:44:37 PM] Craig Sevell: ‎image omitted
[2020/06/04, 7:45:10 PM] Banica Manga: I tried I still get the build error I dont know why😅
‎[2020/06/04, 7:46:35 PM] Craig Sevell: ‎image omitted
[2020/06/04, 7:47:09 PM] Banica Manga: Let me try again
[2020/06/04, 7:47:13 PM] Craig Sevell: @27825046511 can you maybe push the code Banica uploaded earlier so there is a stable version on Github?
[2020/06/04, 7:48:58 PM] Banica Manga: @27829463167 can you upload your stuff to google drive
[2020/06/04, 7:49:15 PM] Craig Sevell: Okay I'll do that now
[2020/06/04, 7:49:25 PM] Banica Manga: Thank you✨
[2020/06/04, 7:49:31 PM] Banica Manga: Your one or ?
[2020/06/04, 7:52:22 PM] Uwais: So I think this fixes the error
‎[2020/06/04, 7:53:30 PM] Uwais: ‎image omitted
[2020/06/04, 7:54:30 PM] Banica Manga: Oh my word😶
[2020/06/04, 7:56:13 PM] Craig Sevell: But now why did it get removed cause I didnt touch that😂
[2020/06/04, 7:58:55 PM] Banica Manga: Ok it builds✊🏽✊🏽

Let me play around with it👀
[2020/06/04, 7:59:22 PM] Uwais: I’ve fixed this on git
So any pulls will build successfully
[2020/06/04, 7:59:51 PM] Craig Sevell: Okay and the logout still there?
[2020/06/04, 8:01:42 PM] Banica Manga: Thank you✨✨
[2020/06/04, 8:02:09 PM] Banica Manga: No logout
[2020/06/04, 8:03:04 PM] Uwais: Same here
[2020/06/04, 8:05:44 PM] Banica Manga: Quick question
[2020/06/04, 8:05:52 PM] Banica Manga: Do you guys have 2 shared folders?
‎[2020/06/04, 8:06:09 PM] Banica Manga: ‎image omitted
[2020/06/04, 8:07:00 PM] Uwais: Yeah...
‎[2020/06/04, 8:09:54 PM] Craig Sevell: ‎image omitted
[2020/06/04, 8:10:51 PM] Uwais: So what the issue was... you pushed the shared folder to git but into the main directory. Not under the views folder
[2020/06/04, 8:11:06 PM] Uwais: But I’ve corrected it so its all good 😅🤞🏾
[2020/06/04, 8:12:18 PM] Craig Sevell: 🤦🏻‍♂️ stupid mistake sorry guys
[2020/06/04, 8:23:35 PM] Banica Manga: I got it to display ✨
[2020/06/04, 8:23:45 PM] Iman Ahmed: 😱😱
[2020/06/04, 8:23:47 PM] Banica Manga: The other tabs
[2020/06/04, 8:23:49 PM] Iman Ahmed: How?
[2020/06/04, 8:24:48 PM] Banica Manga: Let me just change a few things and I'll have it on github😅
[2020/06/04, 8:25:27 PM] Craig Sevell: Was about to push too but lemme rather not cause I clearly have a bug 😂
[2020/06/04, 8:25:48 PM] Craig Sevell: Could you please remove the home link from the nav bar in the shared layout🙏🏼
[2020/06/04, 8:29:16 PM] Banica Manga: Will do✨
‎[2020/06/04, 8:30:02 PM] Banica Manga: ‎audio omitted
[2020/06/04, 8:30:53 PM] Banica Manga: Oh and once you sign in it will take you back to the login page where you have to login with the account you just created and then it takes you to the welcome page😅
[2020/06/04, 8:31:28 PM] Iman Ahmed: Oh my word brilliant 😱
[2020/06/04, 8:31:42 PM] Iman Ahmed: Okay wait you lost me a bit about the welcome page...?
[2020/06/04, 8:32:06 PM] Iman Ahmed: So the welcome page is what displays 
And then the user must go to the graphs tab?
[2020/06/04, 8:33:14 PM] Craig Sevell: Okay so if you create the account I think we should rather login immediately cause you've already created the password and confirmed? I think having the welcome page is cool, especially with the user name
[2020/06/04, 8:35:42 PM] Banica Manga: Done.
[2020/06/04, 8:36:17 PM] Banica Manga: I made it go to the graphs page...

For now I have a logout link😅 the button wasn't working unless you can sort that out then yay😂
[2020/06/04, 8:37:00 PM] Banica Manga: Ok I made it so once you sign in it will take you to the graph view

Same thing with login
[2020/06/04, 8:37:15 PM] Banica Manga: I'm  going to push it now to github
[2020/06/04, 8:37:43 PM] Iman Ahmed: 🥳🥳🥳
[2020/06/04, 8:39:06 PM] Craig Sevell: Okay I'll try get the logout button to work 😅
[2020/06/04, 8:40:17 PM] Craig Sevell: I wouldve used images of graphs and queries on the welcome page as links to the various pages to fill the space and give another option instead of just the links but no stress, graphs page works  😅
[2020/06/04, 8:41:40 PM] Banica Manga: You sure it would be easy to add those I think. But the graphs view even gives the system a nice write up👀
[2020/06/04, 8:42:02 PM] Iman Ahmed: I think right now this is perfect ❤️
[2020/06/04, 8:42:37 PM] Craig Sevell: Looking at the graphs view I think it's a great app landing page, welcome is unnecessary right now🙈
[2020/06/04, 8:42:49 PM] Uwais: Same 🥳
[2020/06/04, 8:42:50 PM] Craig Sevell: I was just making extra work unnecessarily 🤦🏻‍♂️
[2020/06/04, 8:43:03 PM] Iman Ahmed: I will look into this! It’s more of an aesthetic thing right now 😄
[2020/06/04, 8:43:05 PM] Banica Manga: Yeah I was testing with welcome😂 both goes to the graph view
[2020/06/04, 8:44:10 PM] Craig Sevell: So youd use an "a" tag with reference to the page youd like to navigate to and an image tag with reference to the image you wanna use😅 if you still wanna check it out
‎[2020/06/04, 9:02:59 PM] Uwais: ‎image omitted
[2020/06/04, 9:04:03 PM] Banica Manga: ✊🏽 good thinking😂
[2020/06/04, 9:07:00 PM] Craig Sevell: I've fixed it without adding blank nav🙈 just use pull-right
[2020/06/04, 9:07:45 PM] Banica Manga: Ok cool✊🏽
Are we going to leave it as a tab or going to out a button?
[2020/06/04, 9:07:53 PM] Banica Manga: *put
[2020/06/04, 9:09:02 PM] Craig Sevell: I'm trying to put a button, but the button link isn't working using the normal asp action method so I'm trying a work around
[2020/06/04, 9:30:31 PM] Uwais: I’ve managed to code the log out button
I’ve also left the one which Banica created so you guys can choose whichever one looks best
[2020/06/04, 9:31:01 PM] Craig Sevell: Same👀😂
[2020/06/04, 9:33:09 PM] Craig Sevell: Found out how to make the buttons work without using asp-controller so gonna change the back button on the query views
[2020/06/05, 9:33:17 AM] Craig Sevell: Good morning guys ✨
Is everyone still okay to meet at 3pm?
[2020/06/05, 9:36:57 AM] Banica Manga: Yes✨
[2020/06/05, 11:09:13 AM] Uwais: That’s good with me
[2020/06/05, 11:23:27 AM] Iman Ahmed: All good with me
[2020/06/05, 11:50:25 AM] Aaliya Makda: 👍🏼
‎[2020/06/05, 4:33:00 PM] Iman Ahmed: ‎image omitted
[2020/06/05, 4:33:37 PM] Craig Sevell: 😭 I'll request that we get marked next Wednesday if you guys are okay with that??
[2020/06/05, 4:34:34 PM] Iman Ahmed: I don’t think we can request that
[2020/06/05, 4:34:58 PM] Iman Ahmed: He’s stating that the marking date is now 15 June
[2020/06/05, 4:35:03 PM] Uwais: Why Wednesday?
[2020/06/05, 4:38:08 PM] Craig Sevell: We usually have lectures Wednesday so it was just a thought 😅
[2020/06/05, 4:38:10 PM] Banica Manga: Cant he mark Monday and the people who arent ready send an email and get marked on the 15 June...


Do we need the extra time?😅
[2020/06/05, 4:38:38 PM] Craig Sevell: I dont think we need extra time 😂 I can always email Steven tomorrow and ask what he thinks?
[2020/06/05, 4:38:44 PM] Iman Ahmed: We defs don’t need the extra time but I’m not sure we have a choice... we can try ask
[2020/06/05, 4:38:45 PM] Banica Manga: Love working with you guys but hai this proj not leaving us alonee
[2020/06/05, 4:38:54 PM] Uwais: The extra time could be of some help in terms of sorting out the testing/coverage 100%
[2020/06/05, 4:38:56 PM] Iman Ahmed: Otherwise we just los the project till Monday the 15th
[2020/06/05, 4:38:59 PM] Iman Ahmed: Nothing extra to do
[2020/06/05, 4:39:24 PM] Craig Sevell: Okay let's leave it and use the extra time to get testing 100%
[2020/06/05, 4:39:38 PM] Craig Sevell: We dont need to change anything else 🤷🏻‍♂️
[2020/06/05, 4:40:40 PM] Banica Manga: Yeah maybe if we dont come right with those null graphs
[2020/06/05, 4:40:52 PM] Banica Manga: Then literally we done just testing right😅
[2020/06/05, 4:42:31 PM] Craig Sevell: Let's vote then?
Not email for monday marking 👎🏼
Keep marking date as is 👍🏼
[2020/06/05, 4:43:46 PM] Iman Ahmed: Do you mean yes email for Monday marking...? Vs keep marking date as is (ie 15th...?)
[2020/06/05, 4:44:09 PM] Banica Manga: Depends on testing thou.
[2020/06/05, 4:44:34 PM] Banica Manga: @27744037905 and @27829463167 what you think
[2020/06/05, 4:45:27 PM] Uwais: Agreed. We shouldn’t email today asking for marking on Monday if we aren’t confident on having the tested sorted by Monday
[2020/06/05, 4:46:56 PM] Craig Sevell: 👍🏼 means yes we mark monday 

👎🏼 means no we leave the date as the 15th
[2020/06/05, 4:47:00 PM] Craig Sevell: 😂
[2020/06/05, 4:47:32 PM] Craig Sevell: I think let's just leave the date as is🙈 nothing we can do about it and it gives us time for testing to be 100% done so we get all 10 Marks
[2020/06/05, 4:47:43 PM] Aaliya Makda: I think we should leave the date as is, if we asked to get marked earlier we'd need to be certain that everything is perfect
[2020/06/05, 4:48:43 PM] Craig Sevell: Then we just leave it as is 😌
‎[2020/06/06, 6:58:50 PM] Iman Ahmed: ‎image omitted
[2020/06/06, 6:59:00 PM] Iman Ahmed: Hey guys! Let me know if you’re happy with this
[2020/06/06, 6:59:19 PM] Iman Ahmed: Secondly, I think I’ve fixed the issue of the disappearing nav bar...
[2020/06/06, 6:59:26 PM] Iman Ahmed: It seems to be all good now
‎[2020/06/06, 6:59:44 PM] Iman Ahmed: ‎image omitted
‎[2020/06/06, 7:00:02 PM] Iman Ahmed: ‎image omitted
[2020/06/06, 7:00:43 PM] Uwais: This is amazing! 🥳🥳
‎[2020/06/06, 7:00:56 PM] Iman Ahmed: ‎image omitted
[2020/06/06, 7:01:50 PM] Banica Manga: This looks so good!
Thank you🥺🥺
[2020/06/06, 7:02:24 PM] Iman Ahmed: Going to push it to git now 
Let me know if the disappearing nav bar is sorted on everyone’s side 😄❤️
[2020/06/06, 7:03:33 PM] Aaliya Makda: It looks amazing 👏🏼
[2020/06/06, 7:05:08 PM] Banica Manga: Will do✨
[2020/06/06, 7:10:18 PM] Craig Sevell: Really cool🥳
[2020/06/06, 7:12:17 PM] Craig Sevell: I'm gonna be hated for this🙈can we left align the text but keep the images as center aligned? Just so there's consistency across all pages for professionalism 🙏🏼
[2020/06/06, 7:13:35 PM] Iman Ahmed: Sure!
[2020/06/06, 7:14:30 PM] Craig Sevell: Unless you wanna leave it as is, majority vote counts, just my opinion 😅
‎[2020/06/06, 7:15:52 PM] Iman Ahmed: ‎image omitted
[2020/06/06, 7:15:56 PM] Iman Ahmed: Okay team let’s vote
[2020/06/06, 7:16:06 PM] Iman Ahmed: Here’s left aligned
[2020/06/06, 7:16:44 PM] Craig Sevell: Could you send a pic of the graphs page too please 🙏🏼
‎[2020/06/06, 7:17:27 PM] Iman Ahmed: ‎image omitted
[2020/06/06, 7:17:30 PM] Iman Ahmed: This?
[2020/06/06, 7:18:01 PM] Craig Sevell: Here's my reasoning behind left align:

If we center align, everything else needs to be centered including the nav bar. Else it looks lost on the page and we have white space both left and right of the screen.
[2020/06/06, 7:18:06 PM] Craig Sevell: Perfect 🙏🏼
[2020/06/06, 7:18:41 PM] Iman Ahmed: But it’s an equal white space 🙄
[2020/06/06, 7:19:22 PM] Iman Ahmed: Also only reason I center aligned is because it’s the welcome page 
It’s meant to be eye catching and stand out
[2020/06/06, 7:19:32 PM] Uwais: I’m leaning more towards this...
[2020/06/06, 7:19:38 PM] Craig Sevell: Just speaking from design from industry experience 🙈 
If we center align, all pages and the nav bar needs to be centered
[2020/06/06, 7:19:52 PM] Craig Sevell: It's cool, we leave it as is then
‎[2020/06/06, 7:20:26 PM] Iman Ahmed: ‎audio omitted
[2020/06/06, 7:20:39 PM] Iman Ahmed: Not at all
[2020/06/06, 7:20:45 PM] Banica Manga: I think also because the graphs caption also is center aligned it goes👀
[2020/06/06, 7:20:58 PM] Iman Ahmed: There’s no set in stone design Pre requisites
[2020/06/06, 7:21:31 PM] Banica Manga: Oh time out!
[2020/06/06, 7:21:38 PM] Iman Ahmed: As long as Nav bar is consistent I think
[2020/06/06, 7:21:39 PM] Banica Manga: Wait let me check!
[2020/06/06, 7:21:43 PM] Iman Ahmed: Anyways it’s up to team vote
[2020/06/06, 7:21:53 PM] Iman Ahmed: Let me push it quickly then you can try 😄
[2020/06/06, 7:22:16 PM] Banica Manga: Dont stress. Push it when you done the welcome page
[2020/06/06, 7:22:29 PM] Banica Manga: Let me just check on my side quickly
[2020/06/06, 7:22:37 PM] Iman Ahmed: Ok cool! Lemme know
[2020/06/06, 7:22:54 PM] Craig Sevell: Anything is cool
[2020/06/06, 7:24:06 PM] Banica Manga: Ok so go to the startup. Under configure services. 
There is a timeout. Maybe change it to 30 seconds.  Currently it's on 10😅😅
[2020/06/06, 7:24:19 PM] Iman Ahmed: Ohhh😱
[2020/06/06, 7:24:21 PM] Banica Manga: Or I dont know how many seconds 😅
[2020/06/06, 7:24:55 PM] Iman Ahmed: Ummm I’m not sure...
[2020/06/06, 7:25:07 PM] Iman Ahmed: We need it to be active for quite a while I think...?
[2020/06/06, 7:25:15 PM] Banica Manga: Cause the thing is when the tutor runs it's on his side we dont know what's he going to click when he is going to click
[2020/06/06, 7:25:18 PM] Banica Manga: Yeah
[2020/06/06, 7:25:40 PM] Iman Ahmed: Exactly...
[2020/06/06, 7:25:41 PM] Banica Manga: If you comment that timeout line will it still work...then maybe we wont need a timeout
[2020/06/06, 7:26:00 PM] Iman Ahmed: Yes ok I’ll comment it out 
Thank youu☺️
[2020/06/06, 7:26:13 PM] Banica Manga: Let me check if it will still work😅
[2020/06/06, 7:27:04 PM] Iman Ahmed: It does 😱🥳
[2020/06/06, 7:27:17 PM] Banica Manga: Ok yay! Good catch Iman✊🏽
[2020/06/06, 7:27:26 PM] Iman Ahmed: Nav bar is also still there 😂
[2020/06/06, 7:27:35 PM] Banica Manga: When you said it. It clicked because I knew I coded it somewhere 😂😂
[2020/06/06, 7:27:43 PM] Uwais: Lovely! 😎
[2020/06/06, 7:27:44 PM] Iman Ahmed: Ahh 😂
[2020/06/06, 7:27:53 PM] Iman Ahmed: No thank youuu! I’d have never figured out where to go
[2020/06/06, 7:31:58 PM] Craig Sevell: ‎This message was deleted.
‎[2020/06/06, 7:45:11 PM] Uwais: ‎image omitted
[2020/06/06, 7:48:20 PM] Iman Ahmed: 🥳🥳🥳🥳
[2020/06/06, 7:55:20 PM] Banica Manga: ✊🏽✊🏽
[2020/06/08, 11:57:41 AM] Uwais: @27829463167 did you receive any reply from Ritesh yet?
[2020/06/08, 11:58:19 AM] Craig Sevell: Nothing for today guys🤦🏻‍♂️ is everyone free Wednesday?
[2020/06/08, 11:58:47 AM] Iman Ahmed: After 1pm yes! 😄
[2020/06/08, 11:58:55 AM] Banica Manga: Yes🙈
[2020/06/08, 12:00:25 PM] Craig Sevell: Okay cool, maybe if I send him a meeting request itll be better
[2020/06/08, 12:00:55 PM] Aaliya Makda: I'm free after 1:30
[2020/06/08, 12:01:24 PM] Uwais: Okay cool let’s set it for 2PM?
[2020/06/08, 12:01:41 PM] Aaliya Makda: Sounds good
[2020/06/08, 12:03:53 PM] Iman Ahmed: Perfect
[2020/06/08, 12:04:42 PM] Craig Sevell: Perfect 2pm it is
[2020/06/10, 1:37:01 PM] Craig Sevell: Hey guys and girls, did you get the email from Ritesh for our meeting today at 2pm?
[2020/06/10, 1:37:18 PM] Iman Ahmed: Hiii 
Nope 😳
[2020/06/10, 1:37:37 PM] Craig Sevell: I think he forgot to include you all, lemme forward it quickly
[2020/06/10, 1:37:53 PM] Iman Ahmed: Thank youu☺️
[2020/06/10, 1:38:36 PM] Craig Sevell: I've sent it to your student accounts, I'll be joining the meeting at 13:55
[2020/06/10, 1:39:19 PM] Uwais: Got it now, thanks 😁
[2020/06/10, 1:42:13 PM] Banica Manga: Thankx✨
‎[2020/06/10, 3:06:22 PM] Craig Sevell: ‎image omitted
‎[2020/06/10, 3:06:43 PM] Craig Sevell: ‎image omitted
[2020/06/11, 8:15:24 PM] Banica Manga: Hey✨
‎[2020/06/11, 8:15:37 PM] Banica Manga: ‎video omitted
[2020/06/11, 8:15:40 PM] Banica Manga: Is ok?
[2020/06/11, 8:17:28 PM] Uwais: It’s amazing! 👾
[2020/06/11, 8:28:06 PM] Craig Sevell: Genius it's gorgeous
[2020/06/11, 8:29:38 PM] Banica Manga: Thank you✨
[2020/06/11, 8:32:12 PM] Banica Manga: Is the colour scheme fine?...my friend said it reminded her of google🙃
[2020/06/11, 8:50:02 PM] Craig Sevell: It does look like google 🤣 I think it looks cool
[2020/06/11, 8:51:01 PM] Banica Manga: I think we will leave the colour scheme ...all the graphs have those colours also🙈
[2020/06/11, 8:51:06 PM] Aaliya Makda: Aaaahh it's so cool 🙊👌🏼✨
[2020/06/11, 8:57:02 PM] Banica Manga: Thank you✨
‎[2020/06/11, 9:02:41 PM] Uwais: ‎image omitted
‎[2020/06/11, 9:02:41 PM] Uwais: ‎image omitted
‎[2020/06/11, 9:02:42 PM] Uwais: ‎image omitted
[2020/06/11, 9:02:52 PM] Uwais: Which layout do you guys prefer?
[2020/06/11, 9:03:27 PM] Craig Sevell: This looks cool 👏🏼
[2020/06/13, 2:41:55 PM] Iman Ahmed: Hey everyone ☺️ hope you’re all having a great weekend 
I uploaded the stuffs for the loading page... please can someone pull the project and just see that it all runs fine on their side
Thank youu 🥰
[2020/06/13, 2:42:19 PM] Iman Ahmed: Also am I center aligning the welcome page or just leaving it as is...?
[2020/06/13, 2:48:52 PM] Banica Manga: It runs on my side✊🏽
[2020/06/13, 2:55:22 PM] Uwais: Same here 👌🏾
[2020/06/13, 2:55:37 PM] Uwais: I prefer center... but it’s up to what everyone agrees on
[2020/06/13, 2:56:15 PM] Craig Sevell: It works 🥳
[2020/06/13, 2:56:22 PM] Craig Sevell: Center is cool if everyone else agrees
[2020/06/13, 2:59:25 PM] Iman Ahmed: Also our classes are structured a bit different now in that we have all the classes basically under one class - “General” ... so I think I should change that class diagram...? Or not?
[2020/06/13, 3:00:35 PM] Banica Manga: We have general and login
[2020/06/13, 3:00:41 PM] Banica Manga: Um I'm not sure hay
[2020/06/13, 3:00:51 PM] Iman Ahmed: Yes sorry and login
[2020/06/13, 3:02:06 PM] Craig Sevell: I think it should change, the model is represented by the class diagram so if we had multiple classes as shown in the class diagram it could stay. I think we should just have general and login in the class diagram like our model in the system
[2020/06/13, 3:08:27 PM] Iman Ahmed: Great I was thinking the same!
[2020/06/13, 3:08:48 PM] Iman Ahmed: So it’s literally just those two classes (general and login) in the class diagram then? 😄
[2020/06/13, 3:09:12 PM] Iman Ahmed: Well they’ll be pretty big classes with lots of attributes and getters and setters 😂
[2020/06/13, 3:20:57 PM] Craig Sevell: I think so, from a system view it seems only two classes are necessary 🙈
[2020/06/13, 3:34:38 PM] Uwais: Do we need Proof of scrum for this final section, or is the mark on the rubric an overall for the previous sprints?
[2020/06/13, 3:37:13 PM] Craig Sevell: The rubric still mentions proof of scrum
[2020/06/13, 3:38:23 PM] Uwais: Okay so what do we call these past two weeks? Because technically it’s not sprint 4
[2020/06/13, 3:40:29 PM] Craig Sevell: It is actually sprint 4 according to the rubric 😅 well the mark breakdown shows sprint 1-3 as a project and then sprint 4 as the final marking and then exam as our 50%



## SPRINT RETROSPECTIVE MEETING

### What did we accomplish:
* More efficient usage of views in order to speed up application
* User authentication and security
* Multiple filters to be selected at once

### What we are struggling with:
* Unit testing with code coverage

### What can we improve on:
* Entire team is happy with the final outcome


## SPRINT REVIEW MEETING

Date: 10 June 2020

Time: 14:00 - 14:15

Location: Google Meet

### Attendees
* Ritesh Ajoodha
* Aaliya Makda
* Banica Manga
* Craig Sevell
* Iman Ahmed
* Uwais Suliman


### Discussion
* Presented final project to product owner
* Product owner extremely happy with the final outcome of the project
* Suggestion was made for a welcome page, which was then created
* Overall success with all expectations met