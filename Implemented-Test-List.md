# Currently Implemented Tests (ID3)
Note: due to the merge of react-redux, none of the non-manual tests actually work despite being implemented properly/mostly properly (CardDetail needs to be changed to ShowCard, for example, and probably needs slight changes to work, but the idea is still the same)

**All tests are found in the <rootfolder>/src/__tests__ ,where <rootfolder> is whatever folder the git pulls the entire project to.**

## UI Tests:

### Button - renders correctly
File: Button.test.js
* A snapshot test to see if a button renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### ShowCard - renders correctly
File: ShowCard.test.js
* A snapshot test to see if an individual card renders as expected.
* First it constructs a card with some specified details.
* Then it attempts to render it.
* If the card is defined and what is rendered is exactly what the snapshot specifies it was a success.

### CardSectionStyle - renders correctly
File: CardSectionStyle.test.js
* A snapshot test to see if a particular section of a card renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### ListItem - renders correctly
File: ListItem.test.js
* A snapshot test to see if an item in a list of cards renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### CardStyle - renders correctly
File: CardStyle.test.js
* A snapshot test to see if the form a card takes renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### Header - renders correctly
File: Header.test.js
* A snapshot test to see if the Header renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### Input - renders correctly with some random test input
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'TestInput'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

### Input - renders correctly with some Japanese character test input
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'ドラゴンツリー'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

### Input - renders correctly with some Arabic character test input
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'البلوط العظيم'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

### Input - renders correctly with some character input with spaces
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'The Quick Brown Fox Jumped Over the Lazy Dog'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

### Input - renders correctly with some hyphenated character input
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'Anne-Marie'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

### Input - renders correctly with some input with symbols
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'$$@!&*(^)%%'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.
**Note: This might need to be checked and discussed more with Mo and Dr.Osgood -- Is it good to leave all symbols in? Are certain symbols potentially dangerous and unneeded, and maybe should NOT pass the input test? This is definitely a test worth revisiting, and looking into myself if I get time.**

## Functional Tests:

### Button - Button Press works
File: Button.test.js
* A test that first mocks TouchableOpacity into a mock Button.
* Then we use a mock of the function to put in the onPress of the Mocked Button.
* Then we render the mocked Button.
* Finally we directly call the onPress function in the prop and see if it's been called.
* If it was called once it was a success.

### ShowCard - it puts each item in the card properly
File: ShowCard.test.js
* A test that first creates a constant with some defined values for a card.
* We then apply the values to a card and mount it.
* We then get the props of whatever is mounted.
* Then we make a constant of those props for each prop, and show the prop we're getting is what we expect.
* Finally we check if the each of the props of our constant props is what we expected.
* If everything matches to what we expected then it was a success.
**Note: Currently this fails due to image being set to a static string due to it not working; this is a known issue and is an expected FAILURE. When the image is implemented and works, we can use this test to make sure the image testing works properly!**

### ListItem- it puts each item in the card properly
File: ListItem.test.js
* A test that first creates a constant with some defined values for a list item (in this case, a card).
* We then apply the values to a list item ( in this case, we apply the name, bio and profession) and mount it.
* We then get the props of whatever is mounted (except bio, in this case, which is needed to mount but isn't used by ListItem explicitly).
* Then we make a constant of those props for each prop, and show the prop we're getting is what we expect.
* Finally we check if the each of the props of our constant props is what we expected.
* If everything matches to what we expected then it was a success.

### AuthReducer- it should have an initial state
File: AuthReducer.test.js
* A test that uses a created initial state, and then creates an undefined state to 'set' the initial state of the reducer
*We then apply that initial state and check if it equals our created state

### AuthReducer- it should not affect state
File: AuthReducer.test.js
* We make sure our fetch reducer is given a type that doesn't exist 
*We then apply that initial state and check if it equals our created state, as the state that doesn't exist shouldn't change our state.

### FetchReducer- it should have an initial state
File: FetchReducer.test.js
* A test that uses a created initial state, and then creates an undefined state to 'set' the initial state of the reducer
*We then apply that initial state and check if it equals our created state

### FetchReducer- it should affect state
File: FetchReducer.test.js
* We make sure our fetch reducer is given a type that doesn't exist 
*We then apply that initial state and check if it equals our created state, as the state that doesn't exist shouldn't change our state.


## Manual Tests:

### Test 1: Logging in without using an email (just a user name)
**Variables:** **email**: Username **password**: 123

**What was done:** In the log in screen, type in no email but a Username instead with a password.

**Expectation:** Fail to login

**What Happened:** Failed to login

### Test 2: try to log in with valid Email that has already been registered with a valid password
**Variables:** A Valid email and password; for this example; **email:** test@test.com and **password:** password

**What was done:** In the log in screen, type in test@test.com into the email area and password into the password area.
both of these are tests for the database to show they work

**Expectation:** successfully login

**What Happened:**  Successfully logged in

### Test 3: try to log in with an already registered email with the wrong password
**Variables:**  **User:** test@test.com , **password:** 123

**What was done:** In the log in screen, type in test@test.com into the email area and 123 instead of password into the password area.

**Expectation:**  To not be allowed to log in, to fail with an error

**What Happened:**  The user was not able to login,was told the login was invalid.

### Test 4: try to sign in with an email that hasn't been yet been registered or put into the database
**Variables:** **email:** molham@kaadan.com **password:** password

**What was done:** In the log in screen, type in molham@kaadan into the email area and password into the password area.
(As this was done, if you wanted to manually test this you would have to explicitly go into the database and find an account that wasn't added and add it: ie: email: test2@test.org with password: qwerty)

**Expectation:** The email is put into the database with the password given, the user is created with that email and password

**What Happened:**  The user goes to the next screen with no cards added, showing they are now in the app and the user has been added to the database

### Test 5: Tap on a small sub-card/card preview to show the info of the full card

**Variables:** None (directly)

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). When in this screen with a 'card preview' in it, we will test that we can go to the card by pressing it.

**Expectation:** Go to a new screen with more info on the card.

**What Happened:** Went to new screen for the full card

### Test 6: Add a card with symbols in the text fields
**Variables:** **name:** "Okay!" **bio:** "I am okay!" **pro:** "Doctor"

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). In this area there is a button they can click to add professionals. In this, we fill in the fields, such as the profession, the bio of the person, and their name. We will add "Okay!" as the name, with some filler info and press the button to save the professional.

**Expectation:** This Professional should not be allowed as we should not have symbols in names.

**What Happened:** The card was created and no error was thrown, **Test failed**: this is worth automated testing in future milestones!

### Test 7: Click on login without adding anything
**Variables:**  None

**What was done:** In the login scene, we click the login button without entering either an email or password.

**Expectation:** We expect the login to fail and to be told it fails and to not go past the login screen

**What Happened:**  The login fails, the user is told it was an invalid login and user is kept on the login screen.


### Test 8: Adding a card with all correct information
**Variables:** **name:** "Ruth", **bio:** "I have a wonderful husband, three lovely children and a super awesome dog", 
**pro:** "Doctor"

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). In this area there is a button they can click to add professionals. In this, we fill in the fields, such as the profession, the bio of the person, and their name. We will add "Ruth" as the name, with the given bio inserted and the default profession chosen.

**Expectation:** The card is added and shown in the mini-card list view, and when we click the card it has all the information.

**What Happened:** Displays that card into the view

### Test 9: Create a card with no info
**Variables:** None

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). In this area there is a button they can click to add professionals. In this, we do not fill in any fields and simply push the 'add' button.

**Expectation:** The card should not be made, and should state that there are missing fields, specifically the Name field.

**What Happened:** The card is created and takes up space on the screen with nothing written in it; if we click it, it has no items in it (other then doctor) but fields still show up and take space. **Test failed**: This is worth automated testing in future milestones!

### Test 10: Make sure Login button click works!
**Variables:**None

**What was done:** On the Login screen, there is a login button; To test we press the button on the login screen to make sure it does the right functionality 

**Expectation:** The button should not allow users to login if the sign in is illegal (password incorrect, not an email, nothing put, no email put) and the user should be able to sign in if legal (either a new account is created and logged in, or an already registered account is logged in) on press.

**What Happened:** All these expected functionalities are working as expected (illegal sign ins aren't allowed, legal ones are.)

### Test 11: Add Button Works Expectedly
**Variables:** None

**What was done:** On the card-preview list screen after logging in, there is an add button; To test we press the button on the add screen to make sure it takes us to the page to actually add a new professional. 

**Expectation:** On pressing the button, the user is moved to the form to fill out information of the professional.

**What Happened:** Button is working as expected and the user is successfully taken to the form screen.

### **Test: 12** Save Button Works Expectedly
**Variables:** None

**What was done:** When the user is in the form to add the card, they press the save button to save the professional being added.

**Expectation:** If the user is legal, the card should be saved and added; if the card is missing required fields or one of the required fields is illegal in some way, the card should not be saved

**What Happened:** The button works, but it's functionality isn't perfect: Currently, the button saves any card made, whether or not the fields are legal. **Test failed**: Many components of this button are looking perfect for automated tests in future!

### Test 13: Enter Non-English Characters in email field
**Variables:**** email:** شجرة البلوط @test.com **password:**dragon 

**What was done:** In the login scene, we click the login button with a name with Arabic email and a standard English password inputted.

**Expectation:** Expect the user to be created or logged in if they are already in the database

**What Happened:** The Arabic text cannot even be inputted into the login field for the screen in the emulator **Test failed** This would be good to add automated tests both UI and functionally to see if it's a functional problem or a problem with the UI.

### Test 14: Drop down for doctors or other professions
**Variables:** None

**What was done:** In the form to add a professional, Press the drop down menu for professions to check to make sure the drop down has all the values and that they can be changed.

**Expectation:** Displays all options for professionals, and each option can be clicked to change the profession

**What Happened:** Does actually display all options when clicked, and when clicked on a specific profession again, does select the right profession.

### Test 15: Create a card with 'Other' Profession
**Variables:** **name:** "Jeff", **bio:** "I love to play the guitar and sit with my 3 cats", **pro:** "Other"

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). In this area there is a button they can click to add professionals. In this, we fill in the fields, such as the profession, the bio of the person, and their name. We will add "Jeff" as the name, with the given bio inserted and instead of using the default "Doctor" Profession, we use the "Other" profession.

**Expectation:** The card is added and shown in the mini-card list view, and when we click the card it has all the information.

**What Happened:** Displays that card into the view, and when clicked shows all the information, including the "Other" Profession.



## Other Tests: