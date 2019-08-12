Table of Contents
Home page
1.1. General
1.2. Design
1.3. Functionality
Navigation bar
2.1. General
2.2. Design
2.3. Functionality
Registration
3.1. Redirect
3.2. Design
3.3. Functionality
3.4. Error Design
3.5 Success Message Design
Login
4.1. Redirect
4.2. Design
4.3. Functionality
4.4. Error Design
4.5. Success Message Design
Create Event
5.1. Redirect
5.2. Design
5.3. Functionality
5.4. Error Design
5.5. Success Message Design
Create Group
6.1. Redirect
6.2. Design
6.3. Functionality
6.4. Error Design
6.5. Success Message Design
1. Home page

1.1. General
Base URL: https://coop-client.herokuapp.com/
Once user enters base URL, he/she gets redirected to home page.
Favicon.ico:

Page level title: "Cooperator" (you can see it as the name of an opened tab in a browser).
The app has Navigation bar and Container with all functional parts in it below.
The app should work without any layout issues in any resolutions.

1.2. Design
Header:

Application name is displayed
Application name is left-aligned
Font-size: 20px
Font-weight: 500
Font-family: SF Pro Display,SF Pro Icons,Helvetica Neue,Helvetica,Arial,sans-serif
Navigation-bar is displayed
Navigation-bar is right-aligned
Image:

Image is displayed
Image is left-aligned
Text "Home":

Font-family: SF Pro Display,SF Pro Icons,Helvetica Neue,Helvetica,Arial,sans-serif
Font-size: h1 (48px)
Font-color: #333333
Font-weight: 500
Slogan "WHATEVER YOU DO, DO IT WITH SOMEONE":

Font-family: SF Pro Display,SF Pro Icons,Helvetica Neue,Helvetica,Arial,sans-serif
Font-size: h5
Font-color: #333333
Font-weight: 500
Slogan "RELATE-COOPERATE-CREATE":

Font-family: SF Pro Display,SF Pro Icons,Helvetica Neue,Helvetica,Arial,sans-serif
Font-size: h2 (34px)
Font-color: #333333
Font-weight: 500
Intro Text "Join a local group...":

Font-family: SF Pro Display,SF Pro Icons,Helvetica Neue,Helvetica,Arial,sans-serif
Font-size: 20px
Font-color: #212529
Font-weight: 300

1.3. Functionality
Upon clicking on Cooperator from Login, Registration, Create Group, Create Event pages, user gets redirected back to home page
Upon clicking on Create Event, user gets redirected to create event page
Upon clicking on Create Group, user gets redirected to create group page
Upon clicking on Login, user gets redirected to login page
Upon clicking on Register, user gets redirected to registration page

2. Navigation bar

2.1. General
Navigation bar is always visible.
Navigation bar is 100% of the application width, located a the top of the page.
Navigation Bar contains site name, version, three navigation links (Create Event, Create Group, Login) and navigation button (Register).
"Create Event" and "Create Group" buttons are disabled for unregistered and unlogged users (not ready yet, out of scope for testing for now).

2.2. Design
Navigation Bar
Alignment: the bar is right aligned
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif; (stacked font-family was used to broader browser compatibility)
Font-size: 17px
Font-weight: 400
Font-color: #212529
Navigation Links:
Font color: #f8f9fa
Font family: as NavBar
Font size: 17px
Font weight: 400
Text color: #333
Text align: left
Once user clicks any Navigation Link, the text color is grey.
Navigation Button (disabled state)
Font color: #f8f9fa
Border color: #0052cc
Font family: as NavBar
Font size: 17px
Font weight: 400
Text color: #0052cc
Text align: center
Navigation Button (hover state, when a user moves a mouse over the button)
Hover text color: #fff
Hover background-color: #0052cc
Hover border-color: #0052cc
Once user clicks Navigation Button, shadow-box appears:
Shadow-box: rgba(0, 82, 204, 0.5)

2.3. Functionality
User is able to click on each menu bar option and get redirected to the corresponding page
Navigation bar collapses when browser window is resized
Upon clicking on collapsed navigation bar, dropdown appears

3. Registration

3.1. Redirect
Once Register button clicked, user sees Registration page with: 'Register' text, 'Email address' text, Email text field, 'Password' text, Password text field, 'Phone' text, Phone text field, 'Name' text, Name text field, Submit button.


3.2. Design
Text 'Register':
Text 'Register' is located above registration form (above Email address field).
Text 'Register' is left-aligned
Font-color: #333333
Font-size: 48px
Font-weight: 500
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Text 'Email address':
Text 'Email address' is displayed
Text 'Email address' is located above email input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Email input field:
Email text field has a placeholder “Enter email” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Password':
Text 'Password' is displayed
Text 'Password' is located above password input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Password input field:
Password text field has a placeholder “Enter password” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Phone':
Text 'Phone' is displayed
Text 'Phone' is located above phone input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Phone input field:
Phone text field has a placeholder “Phone” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Name':
Text 'Name' is displayed
Text 'Name' is located above name input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Name input field:
Name text field has a placeholder “Name” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Button 'Submit':
disabled state:
Font-color: #fff
Background-color: #0052cc
Border-color: #0052cc
Font-size: 17px
Font-weight: 400
Text-align: center
Button Align: flex-start
hover state (when all fields are not empty):
color: #fff
background-color: #0043a6
border-color: #003e99
Once user clicks Submit button, shadow-box appears:
shadow-box: rgba (38, 108, 212, 0.5)
3.3. Functionality
Email field:
Email field accepts all numbers, letters and special characters in the part BEFORE @. After @, it accepts all numbers and letters. Part after . accepts accepts all numbers, letters. Entered email must contain @ and . symbols.
If format of the email is incorrect => error message after Submit "User was not created. Email: Incorrect email format."
Email must be unregistered before. If the email provided was registered before => error message after Submit "User was not created. Email: User with this email already exists."
If the email field is empty the Submit button is deactivated and user account cannot be created.
Password field:
Entered password must contain minimum 1 letter, 1 digit and be 6-124 characters in length.
If format of the password is incorrect => error message after Submit "Password must contain at least one letter, one digit and be 6-124 characters in length."
If the password field is empty the Submit button is deactivated and user account cannot be created.
Symbols in password field are replaced by bullets.
Copy/Cut is disabled from password field.
Phone field:
Phone field must accept only digits.
Entered phone number has 11 digits.
If the format of the phone number is incorrect => error message after Submit "User was not created. Phone: Incorrect phone format."
If the phone field is empty the Submit button is deactivated and user account cannot be created.
Name field:
Name field must contain only letters.
Entered name must consist of 2 capitalized words split by a space. Each word must be 1-30 characters in length.
If the format of the name is incorrect => error message after Submit "User was not created. Name: Incorrect name format."
If the name field is empty the Submit button is deactivated and user account cannot be created.
Submit button:
The submit button is deactivated until all fields are filled.
When all fields are filled, the submit button becomes activated and has a hover state.
If user enters valid credentials and clicks “Submit”, he/she is successfully logged in and sees “User was created successfully. Please check and verify your email” message.
3.4. Error Design
Error message is located between 'Register' text and 'Email address' text.
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color: #852335;
Background-color: #ffdae0;
Border-color: #ffcbd4;
Text-align: left
Font-size: 17px
Font-weight: 400
3.5 Success Message Design
The message “User was created successfully. Please check and verify your email” is located between 'Register' text and 'Email address' text.
Font-color: #136848
Background-color: #d3f4e8
Border-color: #c2f0df
Text-align: left
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif

4. Login

4.1. Redirect
Once Login button clicked, user sees Login page with: 'Login' text, 'Email address' text, Email text field, 'Password' text, Password text field, Submit button.
4.2. Design
Text 'Login':
Text 'Login' is located above registration form (above 'Email address' text)
Text 'Login' is left-aligned
Font-color: #333333
Font-size: 48px
Font-weight: 500
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Text 'Email address':
Text 'Email address' is displayed
Text 'Email address' is located above email input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Email input field:
Email text field has a placeholder “Enter email” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Password':
Text 'Password' is displayed
Text 'Password' is located above password input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Password input field:
Password text field has a placeholder “Enter password” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Button 'Submit':
disabled state:
Font-color: #fff
Background-color: #0052cc
Border-color: #0052cc
Font-size: 17px
Font-weight: 400
Button Align: flex-start
hover state (when all fields are not empty):
color: #fff
background-color: #0043a6
border-color: #003e99
Once user clicks Submit button, shadow-box appears:
shadow-box: rgba (38, 108, 212, 0.5)
4.3. Functionality
Email field:
If email is not registered in the system, user gets an error after Submit with text: “User with this email does not exist”
If the email field is empty the Submit button is deactivated and user cannot access their account.
Password field:
If user enters incorrect password => error message after Submit "Auth fail. Incorrect password"
If the password field is empty the Submit button is deactivated and user cannot access their account.
Symbols in password field are replaced by bullets.
Copy/Cut is disabled.
Correct credentials:
If user enters valid credentials and clicks “Submit”, he/she is successfully logged in and sees “Auth successful” message.
4.4. Error Design
Error message is located between 'Login' text and 'Email address' text.
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color: #852335;
Background-color: #ffdae0;
Border-color: #ffcbd4;
Text-align: left
Font-size: 17px
Font-weight: 400
4.5 Success Message Design
The message “Auth successful” is located between 'Login' text and 'Email address' text.
Font-color: #136848
Background-color: #d3f4e8
Border-color: #c2f0df
Text-align: left
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif

5. Create Event

5.1. Redirect
Once Create Event button clicked, user sees Create Event page with: 'Create Event' text, 'Name of event' text, Name of Event text field, 'Description' text, Description text area, 'Date of event' text, Date of event date picker, 'Location of event' text, Location of event text field, 'Event will be available for' text, 'Event will be available for' drop-down menu, Submit button.
5.2. Design
Text 'Create Event':
Text 'Create Event' is located above the form (above 'Name of event' text)
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: h1 (48px)
Font-color: #333333
Font-weight: 500
Text-align: left
Text 'Name of event':
Text 'Name of event' is displayed
Text 'Name of event' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Name of event input field:
Input field has a placeholder “Enter name of event” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Description':
Text 'Description' is displayed
Text 'Description' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Description text area:
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Text-align: start
Text 'Date of event':
Text 'Date of event' is displayed
Text 'Date of event' is located to the left of the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Date of event date picker input field:
Upon putting a cursor into the field, current month calendar pop-up is displayed either above or underneath the input field
Current date design:
Background-color: #2a87d0
Text-color: #ffffff
'Location of event' text:
Text 'Location of event' is displayed
Text 'Location of event' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Location of event input field:
Location of event text field has a placeholder “Enter location of event” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
'Event will be available for' text:
Text 'Event will be available for' is displayed
Text 'Event will be available for' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
'Event will be available for' drop-down menu:
Once user puts a cursor to the field a drop-down menu pops up with possible selections.
And when user makes a selection:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color:#495057
Background-color: #ffffff
Text-align: start
Button 'Submit':
disabled state:
Font-color: #fff
Background-color: #0052cc
Border-color: #0052cc
Font-size: 17px
Font-weight: 400
Button Align: flex-start
hover state (when all required fields are not empty):
color: #fff
background-color: #0043a6
border-color: #003e99
Once user clicks Submit button, shadow-box appears:
shadow-box: rgba (38, 108, 212, 0.5)
5.3. Functionality
To create a new event user has to:
Be registered and logged into system. Otherwise, user get an error after submit 'Event was not created. User is not logged in'. (make sure you clear all browsing site data before negative testing)
All required fields (Name of Event, Location, Date) must be entered or left default.
Not-required field 'Description' can be left empty.
Submit the form. Otherwise, all entered data will be lost after going to another app page, or page reload, or closing tab or browser, and event will not be created.
'Name of event'(required, unique) text field:
accepts 2-255 symbols, any Latin letters in upper and lower case, special symbols, numbers, spaces.
spaces at the edges of entered event name shouldn't count as meaningful. So, name 'Birdwatching' must be considered as identical to ' Birdwatching' or 'Birdwatching ' or ' Birdwatching '
event name must be unique, unless after submit form user get an error message 'Event was not created. Name must be unique'
If format of 'Name of event' is incorrect => error message after Submit 'Event was not created. Incorrect name format'.
If 'Name of event' field is empty the Submit button is deactivated and user cannot create an event.
'Description' (not required) textarea:
Accepts any text (no char type and length limitation)
Multiple lines (with line breaks)
Can be resized vertically by moving right bottom corner of the textarea.
'Date of event' (required, by default is current date) date picker input field:
Upon putting a cursor into the field, current month calendar pop-up is displayed.
If user does make any selection, the field should display current date.
Date and calendar are displayed in the USA format: mm/dd/yyyy, 1st day of a week - Sunday
Field also accepts manual input with full date but with any dividers like: mm/dd/yyyy, mm.dd.yyyy, mm dd yyyy, etc. and transforms them into default format.
'Location of event' (required) text field:
Accepts any text (no char type and length limitation)
Single line (no line breaks)
If 'Location of event' field is empty the Submit button is deactivated and user cannot create an event.
Correct credentials:
If user enters valid credentials to the required fields and clicks “Submit”, he/she successfully creates a new event and sees “Event has been created” message.
5.4. Error Design
Error message is located between 'Create Event' text and 'Name of event' text.
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color: #852335;
Background-color: #ffdae0;
Border-color: #ffcbd4;
Text-align: left
Font-size: 17px
Font-weight: 400
5.5. Success Message Design
The message “Event created” is located between 'Create Event' text and 'Name of event' text.
Font-color: #136848
Background-color: #d3f4e8
Border-color: #c2f0df
Text-align: left
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
6. Create group

6.1. Redirect
Once Create Group button clicked, user sees Create Group page with: 'Create Group' text, 'Name of group' text, Name of group text field, 'Description' text, Description text area, 'Group will be available for' text, 'Group will be available for' drop-down menu, Submit button.
6.2. Design
Text 'Create Group'
Text 'Create Group' is located above the form (above 'Name of group' text)
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: h1 (48px)
Font-color: #333333
Font-weight: 500
Text-align: left
Text 'Name of group':
Text 'Name of group' is displayed
Text 'Name of group' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Name of group input field:
Input field has a placeholder “Enter name of group” when field is empty:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Placeholder font-color: #6c757d
Border-color: #ced4da
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Text-align: start
Text 'Description':
Text 'Description' is displayed
Text 'Description' is located above the input field
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-size: 17px
Font-color: #212529
Font-weight: 400
Text-align: left
Description text area:
Once user puts a cursor to the field:
Focus border-color: #4d94ff
Focus highlight color: gba(0, 82, 204, 0.25)
And enters first symbol:
Font-color:#495057
Background-color: #ffffff
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Text-align: start
'Event will be available for' drop-down menu:
Once user puts a cursor to the field a drop-down menu pops up with possible selections.
And when user makes a selection:
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color:#495057
Background-color: #ffffff
Text-align: start
Button 'Submit':
disabled state:
Font-color: #fff
Background-color: #0052cc
Border-color: #0052cc
Font-size: 17px
Font-weight: 400
Text-align: center
Button Align: flex-start
hover state (when all required fields are not empty):
color: #fff
background-color: #0043a6
border-color: #003e99
Once user clicks Submit button, shadow-box appears:
shadow-box: rgba (38, 108, 212, 0.5)
6.3. Functionality
To create а new group user has to:

be registered and logged into system. Otherwise, user gets an error after submit 'Group was not created. User is not logged in'. (make sure you clear all browsing site data before negative testing)
correctly fill all required fields of 'Create Group' form ("Name of group, "Group will be available for").
fill or leave non required fields as empty or default;
submit the form. Otherwise, all entered data will be lost after go to another app page or page reload or close tab or browser, and group will not be created.
Text field 'Name of group' (required, unique):

accepts 2-255 length (not less than 2 symbol and not more than 255)
contains only Latin symbols, digits, spaces and special characters !@#$%^&*()_+-=`~<>,.?/{}[]|\":';.
spaces at the edges of entered group name shouldn't count as meaningful. So, name 'Birdwatchers' must be considered as identical to ' Birdwatchers' or 'Birdwatchers ' or ' Birdwatchers '
group name must be unique. If it was used before => error message after submit 'Group was not created. Group name must be unique'
If format of 'Name of group' is incorrect => error message after submit 'Group was not created. Incorrect name format'.
If 'Name of event' field is empty the Submit button is deactivated and user cannot create an event.
Textarea 'Description' (not required):

Accepts any text (no char type and length limitation)
Multiple lines (with line breaks)
Can be resized vertically by moving right bottom corner of the textarea.
Drop-down list 'Group will be available for':

sets an access type meaning who can see the group and its content
has two available value in the list: all [users] and members
value members is set by default
user can change default value to all choosing from the list but user cannot enter their own value.
Correct credentials:

If user enters valid credentials to the required fields and clicks “Submit”, he/she successfully creates a new group and sees 'Group created' message.
6.4. Error Design
Error message is located between 'Create Group' text and 'Name of group' text.
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
Font-color: #852335;
Background-color: #ffdae0;
Border-color: #ffcbd4;
Text-align: left
Font-size: 17px
Font-weight: 400
6.5. Success Message Design
The message “Group created” is located between 'Create Group' text and 'Name of group' text.
Font-color: #136848
Background-color: #d3f4e8
Border-color: #c2f0df
Text-align: left
Font-size: 17px
Font-weight: 400
Font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, Helvetica, Arial, sans-serif
