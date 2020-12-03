# For Everyone
## Convert Grad Year to Grade Level
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Grade%20Level.png)
* Roster cards can now display current grade level instead of graduation year or both (global setting saved in browser local storage and selectable from a new menu added to roster pages).
## WYSIWYG Editor Improvements
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/WYSIWYG%20Editor.png)
* Default font size in WYSIWYG editors throughout the system is very small and hard to read (10px). Change this default on the script's settings page. Note that this does not change the final font size of the edited item, which is different depending on where this item is displayed. Ex: Announcement default is 15px, while pushpage appears to be 13px if no font size is selected in the editor.
* The (vertical) size of the editor is also very small. Expand button has been added, which can be clicked on to increase the size of the box.  Added in v1.6.1: The starting height of all editor boxes can be customized on the Settings page.
## Automatically Expand All
* When enabled (turn on in Settings), all collapsed areas (identified by the down chevron), such as financial aid will be expanded automatically when the page loads. Also causes the Checklist page to load grouped by milestone.
## Grade Textbox Sizes
* Increased sizes of grade textboxes in Enter Grades by Class and Faculty Record Grades.

***

# For Teachers
## Email all parents of a student from Roster Relationships
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Email%20All%20Parents.png)
* View Relationships from a student's card in a roster now includes a mailto link that includes all emails for this student's parents.
## Roster Student Count
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Roster%20Student%20Count.png)
* Rosters (class, activity, community, and athletic groups) show total members, including teachers/coaches.  This also displays the total number of students in the group, which is a more useful number.
## Manual Attendance Sheet Improvements
* Manual Attendance Sheet report added to roster reports menu and loads the class that you ran the report from.
## Roster Student Select
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Roster%20Student%20Select.png)
* Specific students can be selected on class rosters, and the Send Communication menu then used to email those students, parents of those students, or both.
## Email Multiple Classes
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Email%20Multiple%20Classes.png)
* Classes can be selected on Schedule & Performance page and email sent to students, parents, or everyone in selected classes.
## Classes Menu Sort Order
* Classes menu can be sorted by period instead of the default alphabetical order. See the new Settings page on the resource board or click the link at the bottom of any page on the site.
## Classes Menu Default Page
* The default page that classes open to from the Classes menu can be changed to Topics, Assignments, Schedule, or Roster instead of the default Bulletin Board.
## Reverse Attendance Default
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Reverse%20Attendance%20Default.png)
* Adds option on the Record Attendance screen to set all students to Unexcused Absence, then allowing the teacher to one-click mark students as Present.
## Class Assignments Default Date Filter
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Assignment%20Date%20Filter%20Default.png)
* Set a default date filter (instead of always on Active) for class assignment pages.  Additional option "Current Quarter" pulls dates for the current quarter to fill in the start and end date for custom date range.
## Email Delimiter Default
* If you change the delimiter option in the Send Communication screen, the script remembers your choice and automatically loads it next time.
## Discussion Word Count
![Discussion Word Count](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Discussion%20Word%20Count.png)

***

# For Offices
## User Module Selector
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/User%20Module%20Selector.png)
* Adds links to user pages for quickly switching between module views
## People Finder Quick Select
* Hit enter when searching with People Finder to open the first result
* Use number keys 1-9 to select the nth search result
* Added in v1.6.6 - Click the People Finder button in the navigation bar to put the cursor in the search box, ready to type. Menu will no longer hide as long as the cursor is in the search box. Hit Escape or click the page to cancel and hide the menu.
## Switch Roster to Faculty
* Class rosters opened in Academics are missing the Send Communication menu.  This adds a link to quickly switch between Faculty and Academics view of the roster.  Updated in v0.7.1 - Send Communication menu added directly to academics roster pages.
## Enroll in All
* When editing group enrollments, add all displayed classes/groups.
## Advanced List User Links
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Advanced%20List%20User%20Links.png)
* Advanced lists that include a User ID column will now link the User ID to their profile page.  The module and page it opens to is customizable and saved per list.
## Team Roster Link to Grades
* Team rosters now have a View Grades link for each student, for quick access to Faculty->Progress page for the student.
## Page Number Navigation
* Various Podium pages that contain lists, such as Advanced Lists, have Back/Next and page number links for navigation, but only at the top of the page. This copies the navigation area to the bottom of the page as well.
## Advanced List Favorites
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Favorite%20Lists.png)
* Advanced lists can be individually added to a list of favorite lists that you can Copy or Run from the Core Dashboard.
* Link for each list can be copied and shared with other users, so they don't need to search for your list to run it. Recipients must be running the script for the link to work.
* List IDs are displayed along with other list details, for easier reference when using the API to access lists.
## Highlight Invalid Attendance
* Invalid attendance (class codes in Homeroom or non-class codes in classes) will be highlighted on the Student Attendance page to easily see which attendance entries need to be fixed.
## Official Notes Improvements
* For Admissions Official Notes - options to move unread messages to top of the list and remove notes of type Admissions Only. Candidate names are also now linked to their checklist page.
## Email from Advanced List
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Email%20from%20Advanced%20List.png)
* Advanced lists that contain an "E-Mail" field now have an additional link in the preview's header that can be used to send an email to all addresses in the list. v1.6.8 also added individual mailto links for each address in the table.
## Pushpage Improvements
* Increase Distribution Group List Box Size - When creating or editing a distribution group, increases the size of the list selection box so that it is actually usable.
## ENR-12 Shortcuts
* To improve ENR-12 processing speed, when viewing registries for the ENR-12 form, shortcuts to view contract status or send email to the parent have been added. Also, when opening the contract list from the registration, the student link will open to their Academics->Groups page for adding additional programs.
## Salutation Formulas
![](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Salutation%20Formulas.png)
* When entering address salutations, choose from a drop-down list of options generated from parent names.
* Only first 2 relationships with Parental Access will be used.
* Name prefixes are not available in the relationships panel, so an additional button is available to have the script open the parents' contact cards to grab their name prefixes.
## Admin Field Auto-Add
* When selecting an Admin Viewable Only field, automatically add that field instead of requiring click on "Add Additional Field"
## Highlight Row on Hover
* Hard-to-read lists on podium pages now highlight on mouseover.
## Manage Student Enrollments and List Role Access Keyboard Shortcuts
* When in either of these areas, hover over an item in the list and press a keyboard shortcut to make the corresponding selection without needing to click the radio button.
## Show All Section Sizes
* When editing student enrollments, click a button to show section sizes on the grid next to each section number
![Show All Section Sizes](https://github.com/DeckardLain/ON-Mod-Suite/blob/v2.7.0/Screenshots/Show%20All%20Section%20Sizes.png)
## Impersonation Recent & Pinned
* Show recently impersonated users and enable pinning of any user in the recent/past list for quick access.
## Page Titles
* When viewing a user profile page in Core, Academics, or Enrollment Management, set the page title in the browser to include the name and tab you're on, so you can actually use the browser history to see and navigate where you've been.

![Page Titles](https://github.com/DeckardLain/ON-Mod-Suite/blob/master/Screenshots/Page%20Title.png)