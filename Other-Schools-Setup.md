**Other schools should be able to fork the code and make a few changes to get the script working on their own myschoolapp site.**

To quickly try out the script, follow the installation instructions [here](https://github.com/DeckardLain/ON-Mod-Suite/wiki/Installation-&-Usage) to install our script, then click the Tampermonkey icon, go to Dashboard, then click the Edit icon for ON Mod Suite, make the required changes listed below, and Save (CTRL+S).

If you need assistance, please [let me know](mailto:syoshimura@hanalani.org).  I'll do what I can to help!

## Required Changes
* Row 7 - Change the @match statement to match your school's URL.
> `// @match        https://yourschool.myschoolapp.com/*`
* Main Section (right after the list of features) - change the schoolURL const to match your school's URL.
> `const schoolURL = "https://yourschool.myschoolapp.com/"`

## Recommended Changes
* The Settings page is implemented using a resource board post as a starting point.
  * The resource board post must contain at least one Text element that has bolded text in it.  The script will replace the bolded text with the Settings options.
  * In Main Section, update the settingsResourceBoardID const to match the ID at the end of the URL for the resource board post.
* Remove or modify school-specific functions.  Some examples below.
  * [Remove Connect5 Info] acts automatically to remove any references to Connect5 because we do not use that service.  If your school uses it, you might not want the script to remove that info from contact cards.
  * [ENR-12 Shortcuts] is designed specifically for a form that is used at Hanalani, so there's probably no reason for any other school to keep this function.
  * The GetGradeLevel function returns current grade level based on grad year and current date. For us, grade levels are promoted June 1, but your school might have different timing or different descriptions for each grade level.
  * [Classes Menu Sort Order] uses our specific block names, so would need to be modified to match your school's setup.
  * [Highlight Invalid Attendance] is designed for our specific setup that uses separate codes for daily and class attendance.  Teachers often use the wrong code in the wrong class, and with no way to prevent this, errors must be correct afterward, and this simply helps with that process.
  * [Salutation Formulas] uses our specific addressee/salutation format.
  * Some features use external APIs (Hanalani uses several custom-written Google Web Apps that grab data using SKY API and process it using spreadsheet functions), the URLs for which are configured on the Settings page (see the [For Developers wiki page](https://github.com/DeckardLain/ON-Mod-Suite/wiki/For-Developers) for more info).  If you would like to make use of these features, but need help building the external functions, I can share the code we use so you can create your own versions using your school's credentials.