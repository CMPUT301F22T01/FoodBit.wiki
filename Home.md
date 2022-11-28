# Welcome to the FoodBit wiki!
The homepage to our Foodbit app.

##  Team Members
### CCID                  [Github Username]
1. haobin4                   [hobielee42]
2. asahmed2                   [a-s-ahmed]
3. gjzhu                         [ggracez]
4. hrjackso                     [hr-jackson]
5. fanbang                       [Bon-Y]
6. richeek                     [richeek05]

##  Project Part 1 
* The team textfile is linked here: https://github.com/CMPUT301F22T01/FoodBit/blob/main/doc/team.txt
* The name of our project is **FoodBit**

## Project Part 2
* The Product Backlog deliverable can be found here: https://github.com/orgs/CMPUT301F22T01/projects/1/views/1
  > User Stories, along with their risk level and story points. It is currently sorted by To do, Working, Waiting, and Done categories.

  > Each User Story contains a description of its Expected Behaviour.

  > The Storyboard Sequences and CRC Cards were assigned as separate tasks and then Refined/Finalized and put together. Each Storyboard/CRC Card contains a reference to the relevant User Story suitable to its functionality. 

* The User Interface Mockups and Storyboard Sequences can be found here: https://github.com/CMPUT301F22T01/FoodBit/wiki/Storyboard
* The CRC cards following the Object-Oriented Analysis can be found here: https://github.com/CMPUT301F22T01/FoodBit/wiki/CRC-Cards

## Project Part 3
* Changes made based on Project Part 2 Feedback:
  > CRC Card for Database Controller made and updated.

* Deliverables for Project Part 3

**Please be sure to check your run configurations and ensure the Activity is set to Default, not Select Activity**
  1. Addressing Feedback: 
      > Please see changes made above this section pertinent to what was asked from TA feedback. Particularly the use of a database controller
  2. Code Base of Prototype:
      > Our Project's code base is in the root of our repository(FoodBit). As per our User Stories project board, We have mostly achieved our goals for the midway point, with some partial work being done for the remaining User Stories. For a "done" user narrative, all necessary functionality is present; however, the overall appearance and feel of the application will be customized as we go forward to better match our storyboards.
  3. Code Documentation:
      > Every code file has comments where necessary. Comments are made within the code so that the Javadoc interface documentation can be created by the TA as required.
  4. Test Cases:
      > **Unit Testing:**
          >To enable unit testing, we have fully developed our model classes. Despite the fact that the methods for our Firestore database interaction belong to a model class, Firestore's restrictions prevent us from unit testing Firestore's functionality. As a result, our app's fields and views are integrally linked to Firestore's functionality so that Intent testing can be used to test it.

      > **Intent Testing:**
          >All of our control classes have undergone thorough Intent testing to test a wide range of edge cases during development. This has proven to be very helpful when making significant changes to the project because it allows you to rerun all of the Intent testing to ensure that nothing has been broken. There is a corresponding Intent test class for each control class. For instance there is a RecipeTests() method in the class which calls another 3 testing methods which test adding a recipe, viewing it's detail, and deleting it respectively. This ensures all of 3 tests are run together everytime we run a UI test, to ensure consistency
  5. Object Oriented Design:
      > The UML Class Diagrams are updated on the Wiki Page: https://github.com/CMPUT301F22T01/FoodBit/wiki/UML-Class-Diagram
  6. Product Backlog:
      > Our Project Boards for User Stories and Backlogs have been updated consistently as we made progress. User story completion is being tracked in the User Stories Progress Board, along with relevant pull requests being linked. Any additional work that needed to be done for the project that was unrelated to a specific user story will have either been documented in a separate pull request or in the project board Backlogs.
  7. User Interface Mockups and Storyboard Sequences:
      > Our UI Mockups and Storyboard Sequences are always updated as needed and can be found on our wiki, under Storyboard: https://github.com/CMPUT301F22T01/FoodBit/wiki/Storyboard
  8. Sprint Planning and Reviews:
      > Apart from our weekly meetings during the lab session with our TA, we coordinated over Discord to discuss and assign tasks, and track our progress.

      > User Stories to be completed were tracked on our Project Board User Stories. We maintained communication and coordinated almost daily over Discord. Tasks were assigned individually and pairwise, our practice involved working in our respective branch and then merging to main branch when the
required functionality is achieved. Often another team member will come in to resolve any merge conflicts and merge the pull request, so the team is looped in at all times, even when someone was facing any issues we discussed over Discord or during our meetings to resolve that at the earliest. In this way, whatever code-base on main is always the most recent functioning version of our app, so steady progress can be easily and effectively tracked. As also shown in commit and pull request history, we tried to complete riskier requirements earlier. 
  9. Demonstration:
       > To be done after reading week.
 
       > App Demo will be done in presence of the TA, with the current progress.

  10. Tool Use:
       > This project was created using GitHub in its entirety, including GitHub Projects, GitHub Actions for our continuous integration, GitHub Wiki for our bookkeeping, and much more.

## Project Part 4
* Changes made based on Project Part 3 feedback:  
  > Product Backlog:


Renamed some ambiguous classes for better clarity, ie. Main.class -> MainActivity.class
Color coded UML diagram to further clarify some ambiguities between Entity classes, GUI classes, etc.
And as for the deliverables for Project Part 3:

  1. Addressing Feedback
  Please see changes made above this section pertinent to what was asked from TA feedback.

Code Base of Prototype
Our Android Studio project code base is in the root of our repository. As per our User Stories project board, our goals for completion have been met! All user stories are completed and have functionality present within the app.

Code Documentation
All code files are commented where necessary, each with a header containing a description of the file, but additionally a changelog to see which team member made what change and when to a particular file. Javadoc interface documentation has been provided for our model classes and their public methods as required. Since some changes were made in this project part to some model classes, Javadoc documentation has been updated accordingly.

Test Cases

Intent testing: comprehensive Intent testing has been created using Robotium upon all of our control classes to test a wide array of edge cases in development, and has proven very useful when making big changes to the project being able to rerun all of the Intent testing making sure nothing has broken in the process. Each control class has an accompanying Intent test class. For example, our LogIn class now has an accompanying LogInTest class, which tests many aspects of logging in: entering a correct username and a correct password, entering a correct username and incorrect password, entering an incorrect username with any password, leaving the username field empty but something in the password field, vice versa, as well as leaving both fields empty, and attempting a log in. For this project part, more Intent testing was created, particularly for Profile, Feed, and Location functionality. Due to Robotium limitations, the camera functionality cannot be tested.
Unit testing: we have fleshed out our model classes as much as necessary to allow for unit testing. Due to Firestore limitations, we are not able to test the functionality of Firestore through unit testing, despite the methods for our Firestore database interaction belonging to a model class. Therefore, we have intrinsically tied the fields and the views of our app to work with Firestore, so that it can be tested through Intent testing. For example, if a user adds a new habit, it should populate in the All Habits frame -- and the ListView on the All Habits frame will only populate from the Firestore database -- meaning if a habit was successfully added, it will appear in the All Habits ListView. Throughout the development of our project, we have found more use for model class methods and have written additional unit tests accordingly, as much as possible.
Object-oriented Design

Our updated UML class diagram can be found on our wiki, under UML Class Diagram.

Project Backlog
Both our project boards for User Stories and Backlogs have been consistently updated as we progress. User story completion is being tracked in the User Stories progress board, alongside relevant pull requests being linked, and any other kind of work that needed to be done for the project unrelated to a specific user story will have either been documented in a pull request of its own, or in the project board Backlogs (like setting up the navigation bar, for example). More documentation was done in the User Stories board, as the Backlog board was for more misc. items.

UI Mockups and Storyboard Sequences Our updated UI Mockups and Storyboard Sequences are always updated as needed and can be found on our wiki, under UI Mockups and Storyboard Sequences.

Sprint Planning and Reviews

On top of our weekly meetings on Wednesdays with our mentor TA, our team also hosted sprint meetings each Sunday over Discord voice chat to discuss. These team meeting notes can be found in the Wiki, under Weekly Sprint Planning. Please refer to this in addition to our Project Board for specific assignments of tasks over the course of each week. User stories to be tackled by each group member is documented as shown on our project board User Stories. Additionally, we maintained communication nearly daily throughout our Discord server text chat. Should further documentation be required, we can share our Discord communication. Our practice typically involves work done by a pair or an individual, and then when their functionality is ready to be merged with the main code base, another team member will come in to resolve any merge conflicts and merge the pull request, so the team is looped in at all times (this is documented as per our pull request history). In this way, whatever code-base on main is always the most recent functioning version of our app, so steady progress can be easily and effectively tracked. As also shown in commit and pull request history, riskier requirements were done earlier. For example, Firestore related functionality and navigation bar functionality was set up much earlier in the project development, as to assure access to the database and core frame navigation to each team member when working on their own tasks. Additionally, continuous integration was setup through GitHub Actions to help with testing.

Demonstration
To be done this week. Will demo the app to our lab, with each of our team members!

Tool Use
GitHub was comprehensively used for the creation of this project, with the use of GitHub Projects, GitHub Actions for our continuous integration, GitHub wiki for our bookkeeping, and much more.

Known Issues
We were having last-minute troubles with our backend implementation of Notifications and Pending Requests, since they provide two ways to follow other users, and don't communicate updates in pending following requests properly. For the Part 4 submission, we have hidden notifications from the UI but the functionality is still baked in underneath. Perhaps in a later commit we will try to tidy it up, but thankfully it's not required for the end of the project -- users can still add one another through the Profile frame.

  Attribution:
* <a href="https://www.flaticon.com/free-icons/donut" title="donut icons">Donut icons created by Freepik - Flaticon</a>
* <a href="https://www.flaticon.com/free-icons/pencil" title="pencil icons">Pencil icons created by Freepik - Flaticon</a>