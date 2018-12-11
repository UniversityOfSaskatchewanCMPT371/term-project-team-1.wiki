# Currently Implemented Tests (ID3)
Note: due to the merge of react-redux, none of the non-manual tests actually work despite being implemented properly/mostly properly (CardDetail needs to be changed to ShowCard, for example, and probably needs slight changes to work, but the idea is still the same)

** tests are found in either <rootfolder>/src/components/__tests__  or <rootfolder>/src/reducers/__tests__  where <rootfolder> is whatever folder the git pulls the entire project to. **

## UI Tests:

### Button - renders correctly -- Matrix ID 120
File: Button.test.js
* A snapshot test to see if a button renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### ShowCard - renders correctly -- Matrix ID 140
File: ShowCard.test.js
* A snapshot test to see if an individual card renders as expected.
* First it constructs a card with some specified details.
* Then it attempts to render it.
* If the card is defined and what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### CardSectionStyle - renders correctly -- Matrix ID 122
File: CardSectionStyle.test.js
* A snapshot test to see if a particular section of a card renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### ListItem - renders correctly -- Matrix ID 141
File: ListItem.test.js
* A snapshot test to see if an item in a list of cards renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### CardStyle - renders correctly -- Matrix ID 119
File: CardStyle.test.js
* A snapshot test to see if the form a card takes renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Header - renders correctly -- Matrix ID 117
File: Header.test.js
* A snapshot test to see if the Header renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some random test input -- Matrix ID 142
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'TestInput'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some Japanese character test input  -- Matrix ID 143
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'ドラゴンツリー'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some Arabic character test input  -- Matrix ID 144
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 'البلوط العظيم'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some character input with spaces -- Matrix ID 145
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'The Quick Brown Fox Jumped Over the Lazy Dog'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some hyphenated character input  -- Matrix ID 146
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'Anne-Marie'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Input - renders correctly with some input with symbols  -- Matrix ID 147
File: Input.test.js
* A snapshot test to see if input renders the input value correctly given, in this case 
'$$@!&*(^)%%'
* If what is renders is exactly what is specified by the value in the snapshot, this is successful.
**Note: This might need to be checked and discussed more with Mo and Dr.Osgood -- Is it good to leave all symbols in? Are certain symbols potentially dangerous and unneeded, and maybe should NOT pass the input test? This is definitely a test worth revisiting, and looking into myself if I get time.**

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

## Functional Tests:

### Button - Button Press works -- Matrix ID 123
File: Button.test.js
* A test that first mocks TouchableOpacity into a mock Button.
* Then we use a mock of the function to put in the onPress of the Mocked Button.
* Then we render the mocked Button.
* Finally we directly call the onPress function in the prop and see if it's been called.
* If it was called once it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### ShowCard - it puts each item in the card properly -- Matrix ID 124
File: ShowCard.test.js
* A test that first creates a constant with some defined values for a card.
* We then apply the values to a card and mount it.
* We then get the props of whatever is mounted.
* Then we make a constant of those props for each prop, and show the prop we're getting is what we expect.
* Finally we check if the each of the props of our constant props is what we expected.
* If everything matches to what we expected then it was a success.
**Note: Currently this fails due to image being set to a static string due to it not working; this is a known issue and is an expected FAILURE. When the image is implemented and works, we can use this test to make sure the image testing works properly!**

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### ListItem- it puts each item in the card properly -- Matrix ID 148
File: ListItem.test.js
* A test that first creates a constant with some defined values for a list item (in this case, a card).
* We then apply the values to a list item ( in this case, we apply the name, bio and profession) and mount it.
* We then get the props of whatever is mounted (except bio, in this case, which is needed to mount but isn't used by ListItem explicitly).
* Then we make a constant of those props for each prop, and show the prop we're getting is what we expect.
* Finally we check if the each of the props of our constant props is what we expected.
* If everything matches to what we expected then it was a success.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### AuthReducer- it should have an initial state -- Matrix ID 149
File: AuthReducer.test.js
* A test that uses a created initial state, and then creates an undefined state to 'set' the initial state of the reducer
*We then apply that initial state and check if it equals our created state

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### AuthReducer- it should not affect state -- Matrix ID 150
File: AuthReducer.test.js
* We make sure our fetch reducer is given a type that doesn't exist 
*We then apply that initial state and check if it equals our created state, as the state that doesn't exist shouldn't change our state.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### FetchReducer- it should have an initial state -- Matrix ID 151
File: FetchReducer.test.js
* A test that uses a created initial state, and then creates an undefined state to 'set' the initial state of the reducer
*We then apply that initial state and check if it equals our created state

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### FetchReducer- it should affect state  -- Matrix ID 152
File: FetchReducer.test.js
* We make sure our fetch reducer is given a type that doesn't exist 
*We then apply that initial state and check if it equals our created state, as the state that doesn't exist shouldn't change our state.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM


## Manual Tests:

### Test 1: Logging in without using an email (just a user name) -- Matrix ID 127
**Variables:** **email**: Username **password**: 123

**What was done:** In the log in screen, type in no email but a Username instead with a password.

**Expectation:** Fail to login

**What Happened:** Failed to login

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 2: try to log in with valid Email that has already been registered with a valid password -- Matrix ID 128
**Variables:** A Valid email and password; for this example; **email:** test@test.com and **password:** password

**What was done:** In the log in screen, type in test@test.com into the email area and password into the password area.
both of these are tests for the database to show they work

**Expectation:** successfully login

**What Happened:**  Successfully logged in

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 3: try to log in with an already registered email with the wrong password --Matrix ID 126
**Variables:**  **User:** test@test.com , **password:** 123

**What was done:** In the log in screen, type in test@test.com into the email area and 123 instead of password into the password area.

**Expectation:**  To not be allowed to log in, to fail with an error

**What Happened:**  The user was not able to login,was told the login was invalid.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 4: try to sign in with an email that hasn't been yet been registered or put into the database -- Matrix ID 129
**Variables:** **email:** molham@kaadan.com **password:** password

**What was done:** In the log in screen, type in molham@kaadan into the email area and password into the password area.
(As this was done, if you wanted to manually test this you would have to explicitly go into the database and find an account that wasn't added and add it: ie: email: test2@test.org with password: qwerty)

**Expectation:** The email is put into the database with the password given, the user is created with that email and password

**What Happened:**  The user goes to the next screen with no cards added, showing they are now in the app and the user has been added to the database

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 5: Tap on a small sub-card/card preview to show the info of the full card -- Matrix ID 130

**Variables:** None (directly)

**What was done:** After the user logs in, they will be taken to a set of cards (if they have any cards added). When in this screen with a 'card preview' in it, we will test that we can go to the card by pressing it.

**Expectation:** Go to a new screen with more info on the card.

**What Happened:** Went to new screen for the full card

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 6: Click on login without adding anything -- Matrix ID 132
**Variables:**  None

**What was done:** In the login scene, we click the login button without entering either an email or password.

**Expectation:** We expect the login to fail and to be told it fails and to not go past the login screen

**What Happened:**  The login fails, the user is told it was an invalid login and user is kept on the login screen.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 7: Make sure Login button click works! -- Matrix ID 134
**Variables:**None

**What was done:** On the Login screen, there is a login button; To test we press the button on the login screen to make sure it does the right functionality 

**Expectation:** The button should not allow users to login if the sign in is illegal (password incorrect, not an email, nothing put, no email put) and the user should be able to sign in if legal (either a new account is created and logged in, or an already registered account is logged in) on press.

**What Happened:** All these expected functionalities are working as expected (illegal sign ins aren't allowed, legal ones are.)

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 8: Enter Non-English Characters in email field -- Matrix ID 137
**Variables:**** email:** شجرة البلوط @test.com **password:**dragon 

**What was done:** In the login scene, we click the login button with a name with Arabic email and a standard English password inputted.

**Expectation:** Expect the user to be created or logged in if they are already in the database

**What Happened:** The Arabic text cannot even be inputted into the login field for the screen in the emulator **Test failed** This would be good to add automated tests both UI and functionally to see if it's a functional problem or a problem with the UI.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

### Test 9: Scan QR Card Not in Database (On Android) --Matrix ID Code 5
Variables: QR Code created with QR Code generator: given URL of 'www.google.ca'
**What was done:** On the Card screen, there is an add button; To test we press the add button which takes us to a QR code scanner to add a card, then Scan a QR code (in our case, the one created with a QR code generator)

**Expectation:** ON QR Code scan, the Scanner should tell us the item is not in the database and take us back to the cards without any changes

**What Happened:** On QR scan, it vibrates, letting you know a scan happened. You must then manually go backwards and then you will see that all your cards have been removed. On restart, the cards are still there, so they haven't been removed from the database, just visually.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

This will be worth testing automatically in the future if possible through E2E testers or testers like appium, if possible.

### Test 10: Scan Item similar to but not a QR code (On Android) --Matrix ID Code 3
Variables: None
**What was done:** On the Card screen, there is an add button; To test we press the add button which takes us to a QR code scanner to add a card, and we scanned a barcode instead (in this case, a bar code from a bottle of soda, or in my case, a bottle of rubbing alcohol)

**Expectation:** ON QR Code scan, the Scanner should tell us the item is illegal or not in the database and take us back to the cards without any changes

**What Happened:** On QR scan, it vibrates, letting you know a scan happened. You must then manually go backwards and then you will see that all your cards have been removed. On restart, the cards are still there, so they haven't been removed from the database, just visually.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM

This will be worth testing automatically in the future if possible through E2E testers or testers like appium, if possible.

### Test 11: User Closes app intentionally (On Android) --Matrix ID Code 65
Variables: None 
**What was done:** At any point, while logged in or out, the user closes the app by going into their app tray and swiping it out, which removes the app from memory.

**Expectation:** The app should open up on next use, starting you at the login screen

**What Happened:** After the app closed, the user opens the app and is sent back to the login screen.

**Last Tested:** Tuesday December 11, Approximately 1:30 PM




## Other Tests: