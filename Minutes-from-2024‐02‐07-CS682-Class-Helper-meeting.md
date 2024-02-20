Minutes from 2024-02-07 CS682 Class Helper meeting
John P. Rouillard <rouilj@cs.umb.edu>
Wed 07/02/2024 16:20
​BharathPrakashReddy Kanama <B.Kanama001@umb.edu>;​Nikunj Thakkar <Nikunj.Thakkar001@umb.edu>;​MalavPrashantbhai Patel 21 <M.Patel021@umb.edu>​
​Kenneth K Fletcher <Kenneth.Fletcher@umb.edu>​
These are the minutes of the 2024-02-07 meeting for the CS682 class
helper enhancement project. It's continuing mission is described at:

 https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.cs.umb.edu%2F~rouilj%2FCS682%2Fspring2024%2Fclasshelper_enhancement.html&data=05%7C02%7CM.Patel021%40umb.edu%7C072f85f07e834dcd3ed408dc2822959c%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638429376225518427%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=IRpxrjPGoKE6wVap3fKhv3E%2BRb2wgxc6i9Gr81uh3KA%3D&reserved=0

Attendees: John, Malav, Bharath, Nikunj

All three developers have a working demo tracker. They did not have
any major issues using the
https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Froundup-tracker.org%2Fdocs%2Finstallation.html%23for-the-really-impatient&data=05%7C02%7CM.Patel021%40umb.edu%7C072f85f07e834dcd3ed408dc2822959c%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638429376225527047%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=IAobcXzVco%2B2WwECEjsole774onBhDSFM%2B%2FuPt%2FKb%2F8%3D&reserved=0
directions.

Discussion about dev platforms. Bharath and Malav are on Ubuntu 21 and
Nikunj is being brave and using windows 11 8-). All seem to use VSCode.

There was a discussion on how to handle internationalization
(i18n). Because i18n in done in the Roundup python code, John
suggested using a lookup table for any strings that appear in the
interface. This should permit easier translation at some later
date. John suggested using a json key:value structure to start
with. At some point a JavaScript function can be built to lookup the
keys and display them.

Discussion about not using a modal for the class helper and using a
popup in a separate top level browser window/tab. The user should be
able to access the underlying page. While a popup can be done in pure
JS, being able to drag it out of the way (or collapse/reopen it) is
not trivial. John believes using the OS window management/browser
window management is simpler.

Since nobody in the group has deep knowledge for some of the
challenges facing us, we need to do a little risk mitigation.  To
reduce risk, John suggested taking a spike on this sprint and prepare
the following examples for next week:

  1) Make a simple web component from scratch using vanilla JS. It
     should interact with something in the demo tracker page.
     Functionality TBD.

  2) Investigate using the REST interface from JavaScript. Access may
     depend on permissions. Admin user should have permissions. demo
     user may as well. Explore the @verbose, @sort, @search, and
     pagination functions.

  3) Create JavaScript that opens a new top level window, and
     populates it with HTML and a little JavaScript. (John forgot to
     mention that the JavaScript should access the original window via
     window.opener.document to allow cross window communication.)

The development group can decide on assignments as nobody expressed a
preference.  Each person will become the domain expert for their
task.

Next week's meeting will include a 5 minute explanation/demo for each
of the three spikes. The person working on the spike is expected to do
the presentation, so sharing desktops to each participant may be needed.

The team has a GitHub organization and has cloned the roundup repo to
it. John suggested creating a copy of the demo tracker as a repo. This
will provide the shared code base of the team member to collaborate
on. The config.ini may have to be customized for the dev environment
(or test deployment environments).  So it should not be included in the
GitHub repo. Checking in a sample config.ini as config.ini.sample
can provide a starting spot for deployment.

Directions on how to access the roundup IRC channel and it's archive
via the web were demonstrated. This will provide a place for
lightweight real time exchanges between John and the team as needed.

John doesn't expect the roundup mailing list to be used. John will
post a summary of the project to the mailing list before next week's
meeting. Accessing the archive of mailing list posts was also shown on
the contact page.

Also discussed were documentation expectations for git commits. An
example from the Roundup repo was shown. The goal is to allow John to
follow development so he can help if needed. The development team is
self organizing and can determine how they want to use the repo:
feature branches, trunk development etc.

A brief walk through of a tracker and the templating of HTML was also
done. (See also:
https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Froundup-tracker.org%2Fdocs%2Freference.html%23trackers-in-a-nutshell&data=05%7C02%7CM.Patel021%40umb.edu%7C072f85f07e834dcd3ed408dc2822959c%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638429376225532581%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=4CYFkvfUXHRrdCjDqQHjy6v%2F0hpEgdIk7jIX3DJngYA%3D&reserved=0)

Issues:

Zoom doesn't play well with John's Ubuntu 22 computer. He had to fall
back to his laptop with a dodgy camera. Malav's Ubuntu 21 system had
issues sharing the desktop. Sharing the main browser window worked
however.

Tasks:

  - developer1 - spike: web component (as described above)

  - developer2 - spike: REST (as described above)

  - developer3 - spike: popup window (as described above)

  - developers - thinking about tasks to be done in following two
                 sprints If some are obvious schedule in the GitHub
                 kanban board.

  - developers - get a copy of a demo tracker into a GitHub repo

  - John - Summary of project to roundup mailing list

  - Malav - set up 10 AM next Wednesday 2/14 for 1 hour zoom call. I
    think we can probably bring this back to 1/2 hour once we get into
    a rhythm.

  - developers - make sure that each of you can display your desktops
    in a zoom meeting. Presenting a demo will require each of you to be
    able to display your desktop.

  - all - consider other possible high risk points in the project that
    might need spikes in the future.

Agenda items for next week:

  - 5 minute spike demos
  - identify/plan sprint tasks/deliverables for next two weeks (also
    discuss possible spikes)
  - decide who will be taking minutes for next meeting 8-)

Guys, did I leave anything out?

Also is there a place artifacts like this can be placed/preserved?

--
                                -- rouilj
John Rouillard
===========================================================================
My employers don't acknowledge my existence much less my opinions.

## Follow up from Malav
Hello John;

There is nothing left out in minute notes.

We had a conversation last night and each of us chose the following spike

  - Nikunj - spike: web component (as described above)

  - Bharath - spike: REST (as described above)

  - Malav - spike: popup window (as described above)

Each of us will work on this issue for the next 2 days and explore the documentation then have
prepared a demo, On Monday we will review this between us (making necessary changes) and 
plan deliverables for the next two weeks and update them in Kanban to review in the next meeting.

I have scheduled a Microsoft Teams meeting as we had Issues with Zoom.

https://teams.microsoft.com/l/meetup-join/19%3ameeting_NGUyNjA2NzYtYjkxMy00Yjc5LWEwYTQtMzQ3NWI4MDU3ZjUx%40thread.v2/0?context=%7b%22Tid%22%3a%22b9718871-1ee9-4425-953c-1ace1373eb38%22%2c%22Oid%22%3a%22a31f175e-e173-4e25-8318-855a409f92fb%22%7d

We will get to you in case we have any questions or queries.

Next meeting minute notes will be taken by Bharath B)

Best Regards,
Malav Patel

## Follow up from John

Hi Malav:

In message
<BL0PR01MB51864DDD4A723C911F8239EAC6442@BL0PR01MB5186.prod.exchangel
abs.com>, MalavPrashantbhai Patel 21 writes:

>We had a conversation last night and each of us chose the following spike
>
>  - Nikunj - spike: web component (as described above)

I think there are some resources listed on the project page that you can use.

>  - Bharath - spike: REST (as described above)

The Roundup REST documentation:

  https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Froundup-tracker.org%2Fdocs%2Frest.html&data=05%7C02%7CM.Patel021%40umb.edu%7Cd2d101e0eea04416d33908dc28dbc342%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638430171582073165%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=sVK81j0J79Bxna3EGaPsgV1JEW80hnCZToFdpfTSLFk%3D&reserved=0

should get you started.

>  - Malav - spike: popup window (as described above)

   https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fstackoverflow.com%2Fquestions%2F17682025%2Fbetter-way-to-pass-many-form-input-values-from-child-to-parent-window&data=05%7C02%7CM.Patel021%40umb.edu%7Cd2d101e0eea04416d33908dc28dbc342%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638430171582083372%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=pFZsh1EHL78J1CG7mltmH8SVPwIF12n9PFjFTDqjOnU%3D&reserved=0

and

   https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fashokaon.tech%2Fblog%2Faccess-parent-window-from-child-window-or-access-child-window-from-parent-window-using-javascript%2F&data=05%7C02%7CM.Patel021%40umb.edu%7Cd2d101e0eea04416d33908dc28dbc342%7Cb97188711ee94425953c1ace1373eb38%7C0%7C0%7C638430171582089567%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=MlMKF5L4Hft6ZvdKcTGVPBZgggX9MhmRsHqeiW10oNA%3D&reserved=0

might provide some background. MDN is a little sparse on how to
actually work with window.opener or window.open. Hopefully the
problems with firefox from one of the 14 year old articles has been
fixed in the meantime 8-).

>Each of us will work on this issue for the next 2 days and explore
>the documentation then have prepared a demo, On Monday we will review
>this between us (making necessary changes) and plan deliverables for
>the next two weeks and update them in Kanban to review in the next
>meeting.

Sounds good. What's the link for your github origanization?

>I have scheduled a Microsoft Teams meeting as we had Issues with Zoom.

Cool.

>We will get to you in case we have any questions or queries.

Fine. Also you can (and should) bounce questions off each other
if I am unavailable.

>Next meeting minute notes will be taken by Bharath B)

+1 8-).

Have a great weekend guys.

