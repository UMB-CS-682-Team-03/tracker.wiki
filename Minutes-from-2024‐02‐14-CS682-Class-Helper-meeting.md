These are the minutes of the 2024-02-14 meeting for the CS682 class at the helper enhancement project. 

Its continuing mission is described at:
https://teams.microsoft.com/l/meetup-join/19%3ameeting_NGUyNjA2NzYtYjkxMy00Yjc5LWEwYTQtMzQ3NWI4MDU3ZjUx%40thread.v2/0?context=%7b%22Tid%22%3a%22b9718871-1ee9-4425-953c-1ace1373eb38%22%2c%22Oid%22%3a%22a31f175e-e173-4e25-8318-855a409f92fb%22%7d

Attendees: John, Malav, Bharath, Nikunj

John was describing about the script 'data.py' in the tracker directory which helps to populate a bunch of users or to create statuses and all the rest of the stuff programmatically.

Malav, Bharath, and Nikunj demonstrated their last week's spike demos.

Nikunj created a web component using vanilla JS and got an issue displaying superseded IDs in the UI.

So, he got up with a solution Instead of merely displaying the selected IDs in the UI, he decided to create an event triggered by the "apply superseded" action. This event would dispatch the relevant information, including the selected issue area, allowing for a more dynamic and effective solution.

Now, Malav can access this event and utilize the information to make the necessary changes according to the specific requirements. This approach ensures a more robust and user-friendly solution to the problem.

Malav discussed about the integration of a new pop-up window, injecting code provided by Nikunj. The injected code triggers web component events upon user interaction. Although the implementation is currently hardcoded for demonstration purposes, efforts are underway to make it more dynamic. He highlighted challenges faced with Firefox and explored design choices related to the visibility of the URL in the pop-up. Further work is needed to address issues specific to Firefox, and plans are outlined for designing the API, creating function sets, and collaborating on front-end development with Nikunj. He emphasized the need for dynamic handling of API calls and suggested potential improvements for the current setup.

Bharath explored REST API and created a demo function in JS on how REST API works in fetching data by assigning some parameters in a function and calling the function with requires values. He got an issue in multilink transversal while doing the transitive searching. He will be creating set of functions or a module based the project requirements where other Project can use those functions and fetch data.  


John discussed progress on the web component, emphasizing the need for it to wrap the original URL and parse its information. The goal for the next week is to capture a click on the link, inherit information from the URL, and display the proper fields. Considerations were raised regarding read-write access to fields and handling pop-ups in read-only mode based on conditions. The importance of documenting issues, using the Kanban board, and tracking progress on GitHub was emphasized. John also introduced Fossil as an alternative to GitHub and highlighted the value of retrospective analysis to improve coding processes.

John asked to have all future meetings in Microsoft Team as all developers had no issues with it unlike Zoom.

The developer's said their next sprint tasks as continuation of the spikes with the changes to made (details in Tasks section)

The meeting concluded with a reminder to share meeting minutes and address any issues with the communication platform.

Tasks:

- Developer 1 (Bharath) -  will continue to working on REST API interfacing with the webcomponent and design a simple abstraction over the using data
- Developer 2 (Nikunj) - will continue working over the webcomponent and figure out the requirements for the webcomponent to be 100 feature matching with the current class helper interface
- Developer 3 (Malav) - work on parsing the classhelper link to get the information needed for the webcomponent, if webcomponent are not available in client browser then fallback to class helper must be tested, he has to investigate testing strategy for the new webcomponent
- Developers - Make use of Github Issues to track spikes
- Malav - Save the artifacts (minutes email) in Github Wiki
- Malav - Make a repository only for a tracker and not the roundup source code
- Malav - set up the next meeting on 10 AM Wednesday 02/21 on Microsoft Teams
- Developers - think about the integration of the spikes of using git branch and pull request (merges) and make use of this to have the first 3 task up to date in a single branch
- Developers - Make use of Kanban board for planning

Agenda for next week:

- Bharath, Malav and Nikunj will Discuss / Demonstrate the progress made towards the spike each one of them have undertaken.
- Review the Design and demonstrate the prototype for webcomponent that will replace the current class helper markup
- Team will Discuss / Propose the testing strategy for the webcomponent
- Discuss the goal for the next sprint


If there is anything I left to mention in here,
Please feel free to reply to this mail.



-----
Thanks & Regards,
Bharath Kanama.