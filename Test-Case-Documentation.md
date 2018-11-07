# Test Case Documentation

This test case documentation is meant to be used as a more in depth understanding of each of the test cases in the text matrix; it is a supplementary document, but should give you enough of an idea of each test case, an idea of the test protocol for each test, and what the expected result of the test should be (as well as what the user should expect in the final application). This document is **subject to change** as requirements are expanded and solidified, and tests will be slightly modified or added as the project continues.

##  Test Case ID 1: Scanning of a QR code that is in the database using Android
### Platform: Android
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold the scanner to a QR code for a few seconds.
### How is it tested: 
Make sure both the scanner’s use of the camera and code work; to do this, automatically allow a phone or emulator to fake a scan in the UI, or alternatively allow the QR scanner to get input in the function.
### What the user should expect: 
The user should expect to be sent directly to the card upon scanning it, getting the Professional’s name, image, and all the other information that is on the card.

##  Test Case ID 2: Scanning of a QR code that is in the database using iOS
### Platform: iOS
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold the scanner to a QR code for a few seconds.
### How is it tested: 
Make sure both the scanner’s use of the camera and code work; to do this, automatically allow a phone or emulator to fake a scan in the UI, or alternatively allow the QR scanner to get input in the function.
### What the user should expect: 
The user should expect to be sent directly to the card upon scanning it, getting the Professional’s name, image, and all the other information that is on the card.

## Test Case ID 3: Scanning of an item that’s similar but not a QR using Android
### Platform: Android
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold their scanner to something that is similar to a QR code (for example, a bar code)
### How is it tested: 
Done in UI by emulate a ‘fake’ barcode scan, or done in code by giving the qr scanning function input that would relate to a barcode being scanned instead.
### What the user should expect: 
User would not expect anything to happen; no error would be thrown to the user and the program should continue to run.

## Test Case ID 4: Scanning of an item that’s similar but not a QR using iOS
### Platform: iOS
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold their scanner to something that is similar to a QR code (for example, a bar code)
### How is it tested: 
Done in UI by emulate a ‘fake’ barcode scan, or done in code by giving the qr scanning function input that would relate to a barcode being scanned instead.
### What the user should expect: 
User would not expect anything to happen; no error would be thrown to the user and the program should continue to run.

## Test Case ID 5: Scan QR Code that is from an item not in the database using Android
### Platform: Android
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold the scanner to a QR code for a few seconds.
### How it is tested: 
Make sure both the scanner’s use of the camera and code work; to do this, automatically allow a phone or emulator to fake a scan in the UI, or alternatively allow the QR scanner to get input in the function.
### What the user should expect: 
The user should expect to be given an error message (toast) saying that the medical personnel is not in the database and to please try a different code.

## Test Case ID 6: Scan QR Code that is from an item not in the database using iOS
### Platform: iOS
### What user does: 
User will be sent directly to the QR code scanner after opening the app (in future deliverables, this may require an occasional login). The user will then hold the scanner to a QR code for a few seconds.
### How it is tested: 
Make sure both the scanner’s use of the camera and code work; to do this, automatically allow a phone or emulator to fake a scan in the UI, or alternatively allow the QR scanner to get input in the function.
### What the user should expect: 
The user should expect to be given an error message (toast) saying that the medical personnel is not in the database and to please try a different code.

## Test Case ID 7: Scanning of an item nothing similar to QR using Android
### Platform: Android
### What user does: 
User sent directly to the QR code scanner after opening the app (in future deliverable, this may require an occasional login). The user will then hold their scanner to something random and attempt to scan it
### How is it tested:
Done in UI by emulate a ‘fake’ scan of a random item that doesn't relate to any code (ie: a picture), or done in code by giving the qr scanning function input that would relate to random junk information being scanned instead. 
### What the user should expect: 
User would not expect anything to happen; no error would be thrown to the user and the program should continue to run.

## Test Case ID 8: Scanning of an item nothing similar to QR using iOS
### Platform: iOS
### What user does: 
User sent directly to the QR code scanner after opening the app (in future deliverable, this may require an occasional login). The user will then hold their scanner to something random and attempt to scan it
### How is it tested:
Done in UI by emulate a ‘fake’ scan of a random item that doesn't relate to any code (ie: a picture), or done in code by giving the qr scanning function input that would relate to random junk information being scanned instead. 
### What the user should expect: 
User would not expect anything to happen; no error would be thrown to the user and the program should continue to run.

## Test Case ID 9: Check Camera has Permission using Android
### Platform: Android
### What user does: 
When app starts on first run, user will be asked to allow the cameras to be used, and asked to accept or deny.
### How is it tested: 
Tested by setting a variable (cameraUsable) to 0 and changing it to 1, then making sure it is changed to 1, also by keeping it at 0 and seeing what happens.
### What the user should expect: 
The user should be allowed to use the app if they accept, and they should be kicked from the app if they deny. If the user clicks again they will be asked to accept/deny again.


## Test Case ID 10: Check Camera has Permission using iOS
### Platform: iOS
### What user does: 
When app starts on first run, user will be asked to allow the cameras to be used, and asked to accept or deny.
### How is it tested: 
Tested by setting a variable (cameraUsable) to 0 and changing it to 1, then making sure it is changed to 1, also by keeping it at 0 and seeing what happens.
### What the user should expect: 
The user should be allowed to use the app if they accept, and they should be kicked from the app if they deny. If the user clicks again they will be asked to accept/deny again.

## Test Case ID 11: Camera Permissions removed while app is running using Android
### Platform: Android
### What user does: 
While app is running, user either intentionally or unintentionally does actions which remove the camera permissions from the app.
### How is it tested: 
Setting a variable (cameraUsable) to 0/False in the middle of the test while it’s running, checking that it is indeed set to 0/False, and seeing what happens when we try another QR read command. This could also be UI tested by removing permissions in the settings while the app is running, and checking the result.
### What the user should expect: 
If the user is out of the app and comes back in, they should expect to have to have an accept or decline prompt when they come back in; if they are already in the app, they should get an immediate ask for permissions, with a note/toast that says “Camera permissions removed -- please give permission”

## Test Case ID 12: Camera Permissions removed while app is running using iOS
### Platform: iOS
### What user does: 
While app is running, user either intentionally or unintentionally does actions which remove the camera permissions from the app.
### How is it tested: 
Setting a variable (cameraUsable) to 0/False in the middle of the test while it’s running, checking that it is indeed set to 0/False, and seeing what happens when we try another QR read command. This could also be UI tested by removing permissions in the settings while the app is running, and checking the result.
### What the user should expect: 
If the user is out of the app and comes back in, they should expect to have to have an accept or decline prompt when they come back in; if they are already in the app, they should get an immediate ask for permissions, with a note/toast that says “Camera permissions removed -- please give permission”

## Test Case ID 13: User tries to use front camera using Android
### Platform: Android
### What user does: 
While in QR reader page, User tries to switch camera while using the QR code to the front camera.
### How is it tested: 
Check ALL cameras are set either to their proper variables, where all cameras except the back facing one should be false.
### What user should expect: 
User should not be allowed to use the front camera and should be given an message that says “Camera cannot be used”, or something similar.

## Test Case ID 14: User tries to use front camera using iOS
### Platform: iOS
### What user does: 
While in QR reader page, User tries to switch camera while using the QR code to the front camera.
### How is it tested: 
Check ALL cameras are set either to their proper variables, where all cameras except the back facing one should be false.
### What user should expect: 
User should not be allowed to use the front camera and should be given an message that says “Camera cannot be used”, or something similar.

## Test Case ID 15: Check Card/Item Pulled from DB Correct using Android
### Platform: Android
### What user does: 
After user scans QR code, user should immediately get sent card with all the information for that specific doctor.
### How is it tested: 
Tested in UI by inspection, but also can be tested in code by Scanning a specific QR code in the database, and comparing all that user’s scanned QR code information to the information another static value that is a clone of that exact information, and make sure it’s correct.
### What user should expect: 
User should expect that the QR code for that specific doctor matches the information for that specific doctor

## Test Case ID 16: Check Card/Item Pulled from DB Correct using iOS
### Platform: iOS
### What user does: 
After user scans QR code, user should immediately get sent card with all the information for that specific doctor.
### How is it tested: 
Tested in UI by inspection, but also can be tested in code by Scanning a specific QR code in the database, and comparing all that user’s scanned QR code information to the information another static value that is a clone of that exact information, and make sure it’s correct.
### What user should expect: 
User should expect that the QR code for that specific doctor matches the information for that specific doctor

## Test Case ID 17: Check Null/Empty QR and what will be given to the user using Android
### Platform: Android
### What user does: 
User scans a QR that leads to no information/and that QR is checked against DB
### How it is tested: 
Functionally link to the database check that there’s no item that’s in the database, and should make sure that no item like that CAN be in the database, as the QR code is the key value for the database.
### What user should expect: 
User should expect to be told that the QR code they scanned was invalid in some way, and to stay on the QR code scanning part of the app.

## Test Case ID 18: Check Null/Empty QR and what will be given to the user using iOS
### Platform: iOS
### What user does: 
User scans a QR that leads to no information/and that QR is checked against DB
### How it is tested: 
Functionally link to the database check that there’s no item that’s in the database, and should make sure that no item like that CAN be in the database, as the QR code is the key value for the database.
### What user should expect: 
User should expect to be told that the QR code they scanned was invalid in some way, and to stay on the QR code scanning part of the app.

## Test Case ID 19: Test UI Transfers from QR Reader to Card Interface using Android
### Platform: Android
###What user does: 
User scans a correct item and should be sent to the card after scanning without any interaction from their part other then scanning
### How it is tested: 
Feed QR reading function a variable with a full set of doctor information, then making sure that it sets the card page to be what we expect it to be, and check that it switches to the screen we expect. With a UI test, this would be done by scanning a QR code and seeing that it leads to the card screen without and extra user input.
### What user should expect: 
User should expect the app to change from the QR code scanner to the Card view after a relatively short time.

## Test Case ID 20: Test UI Transfers from QR Reader to Card Interface using iOS
### Platform: iOS
###What user does: 
User scans a correct item and should be sent to the card after scanning without any interaction from their part other then scanning
### How it is tested: 
Feed QR reading function a variable with a full set of doctor information, then making sure that it sets the card page to be what we expect it to be, and check that it switches to the screen we expect. With a UI test, this would be done by scanning a QR code and seeing that it leads to the card screen without and extra user input.
### What user should expect: 
User should expect the app to change from the QR code scanner to the Card view after a relatively short time.

## Test Case ID 21:  Network drops off during Scan using Android
### Platform: Android
### What user does: 
While user does a QR code scan, phone loses wireless/mobile data connection
### How it is tested: 
Functionally tested by creating a test hook that pretends the app is offline, possibly added in the middle of the scan code. UI, we could scan with the wireless on and then turn it off by macro, though this is unwieldy.
### What user should expect: 
User should be explicitly told that the app is offline and that no scans made past this point will show a card. Any scans made as the network dropped off will be ignored

## Test Case ID 22:  Network drops off during Scan using iOS
### Platform: iOS
### What user does: 
While user does a QR code scan, phone loses wireless/mobile data connection
### How it is tested: 
Functionally tested by creating a test hook that pretends the app is offline, possibly added in the middle of the scan code. UI, we could scan with the wireless on and then turn it off by macro, though this is unwieldy.
### What user should expect: 
User should be explicitly told that the app is offline and that no scans made past this point will show a card. Any scans made as the network dropped off will be ignored

## Test Case ID 23: Network drops off after scan but before DB sends card using Android
### Platform: Android
### What user does: 
After user has finished scanning, but before database got card, phone loses wireless/mobile data connection
### How it is tested: 
Functionally tested by creating a test hook that pretends the app is offline, specifically after we do the scan; After we do the scan, we use the hook and then run the database connection and card sending code. In a UI test, we could scan with the wireless on and then turn it off by macro, though this is unwieldy.
### What user should expect: 
User should be explicitly told that the app is offline and that nothing they can do now will have any effect, but any changes they made as the connection was going offline will be saved/try to be saved when a wireless connection is maintained once again.

## Test Case ID 24: Network drops off after scan but before DB sends card using iOS
### Platform: iOS
### What user does: 
After user has finished scanning, but before database got card, phone loses wireless/mobile data connection
### How it is tested: 
Functionally tested by creating a test hook that pretends the app is offline, specifically after we do the scan; After we do the scan, we use the hook and then run the database connection and card sending code. In a UI test, we could scan with the wireless on and then turn it off by macro, though this is unwieldy.
### What user should expect: 
User should be explicitly told that the app is offline and that nothing they can do now will have any effect, but any changes they made as the connection was going offline will be saved/try to be saved when a wireless connection is maintained once again.

## Test Case ID 25: User DB is full and Scan an extra item using Android
### Platform: Android
### What user does: 
The user scans QR code to add to their gallery as per normal, 
### How it is tested: 
Functionally tested by creating a ‘pretend’ max for the number of values in a database, and having a ‘full’ database, then scanning for the user and adding to their db. We could also do this by having a piece of data that replicates a scanned card, then putting it in the user’s DB.
### What user should expect: 
User should expect card to show up as normal; user should expect oldest card to be deleted.

## Test Case ID 26: User DB is full and Scan an extra item using iOS
### Platform: iOS
### What user does: 
The user scans QR code to add to their gallery as per normal, 
### How it is tested: 
Functionally tested by creating a ‘pretend’ max for the number of values in a database, and having a ‘full’ database, then scanning for the user and adding to their db. We could also do this by having a piece of data that replicates a scanned card, then putting it in the user’s DB.
### What user should expect: 
User should expect card to show up as normal; user should expect oldest card to be deleted.

## Test Case ID 27: DB call to get card times out (takes too long) using Android
### Platform: Android
### What user does: 
The user scans QR code to show card as per normal, 
### How it is tested: 
Functionally tested by creating a test hook that allows us to insert a ‘wait time’ that’s really long, and waiting that amount of time before calling the database as per normal.
### What user should expect: 
User should not expect the card to show up, and when the database connection times out, the user should be told that the network is congested and to try again later.

## Test Case ID 28: DB call to get card times out (takes too long) using iOS
### Platform: iOS
### What user does: 
The user scans QR code to show card as per normal, 
### How it is tested: 
Functionally tested by creating a test hook that allows us to insert a ‘wait time’ that’s really long, and waiting that amount of time before calling the database as per normal.
### What user should expect: 
User should not expect the card to show up, and when the database connection times out, the user should be told that the network is congested and to try again later.

## Test Case ID 29: Expected link for doctor information doesn’t exist/Is null
### Platform: Android/ iOS
### What user Does: 
The user clicks the hyperlink for the doctor’s information on the name on their card
### How it is tested: 
UI test would click the link by macro on the name. Test via test hooks and functions by checking the link in the card being null or blank.
### What user should expect: 
User should expect an error when they click the link saying “link not found”. Alternatively, the UI should not show the link at all.

## Test Case ID 30: 10 People scan QR at the same time
### Platform: Android/ iOS
### What user Does: 
User scans a QR code the same/in very close time frame as 9 other users
### How it is tested: 
Usability tests with a small group of people. Also run this with a test-hook that fakes a small amount of server congestion.
### What user should expect: 
User should expect to get their card to show up, with a decent delay, with a ‘please wait’ message appear after enough time. 

## Test Case ID 31: 500,000 people scan QR at the same time
### Platform: Android/ iOS
### What user Does: 
The user scans a QR code the same/in very close time frame as 
499999 other users
### How it is tested:
 A test-hook that fakes a massive amount of server congestion.
### What user should expect: 
User should expect a timeout with this amount of people attempting to use at once, with a message stating that network is congested and to please try again.

## Test Case ID 32: user tries to create a new card with missing information
### Platform: Android/ iOS
### What user Does: 
When in the card input form, a user forgets to fill in a field
### How it is tested: 
Creating a piece of data with a missing field and attempting to insert it.
### What user should expect: 
User should get an error that says field is empty or missing; all data that was already in the field should still be in the field.

## Test Case ID 33: Scan a Doctor QR code when Database empty using Android
### Platform: Android
### What user Does: 
The user scans a QR code in the QR scanner screen as per usual
### How it is tested: 
Running the QR scanner function with an empty database, linking to the database and trying to get the information from it.
### What user should expect: 
User should expect an error stating that the doctor cannot be found.

## Test Case ID 34: Scan a Doctor QR code when Database empty using iOS
### Platform: iOS
### What user Does: 
The user scans a QR code in the QR scanner screen as per usual
### How it is tested: 
Running the QR scanner function with an empty database, linking to the database and trying to get the information from it.
### What user should expect: 
User should expect an error stating that the doctor cannot be found.

## Test Case ID 35: Provider info inserted for card Without QR
### Platform: Android/ iOS
### What user Does: 
When in the card input form, user fills in the form, but does not get a QR code or key.
### How it is tested: 
Having a piece of data without a QR key code and calling the insert function on it after connecting to the database.
### What user should expect: 
User should get a fatal error, with a message saying “QR code key not found, cannot be added into database, please try again"

## Test Case ID 36: New item inserted in full database
### Platform: Android/ iOS
### What user Does: 
When in the card input form, user inserts a new user into the database
### How it is tested:
Functionally tested by creating a ‘pretend’ max for the number of values in a database, and having a ‘full’ database, then pretending to insert a user with a static piece of data that we test to ‘insert’ on the full database.
### What user should expect: 
User should be told that the doctor database is full and get rid of users before inputting another doctor in the database; the user would still be at the insertion screen.

## Test Case ID 37: Item is attempted to be deleted in empty database
### Platform: Android/ iOS
### What user Does: 
When in the card input form, the user tries to delete a value By given name or ID.
### How it is tested: 
Test connection to an empty database and give it a test piece of information to try to delete, like a random ID string or name string.
### What user should expect: 
User should expect to have an error that says the doctor to be deleted could not be found.

## Test Case ID 38: Names in inserted database have spaces, or hyphens
### Platform: N/A
### What user Does:
A user tries to insert a that has a space in it in either the first or last name in the card input form
###  How it is tested: 
Having a piece of data with a first or last name with a space or hyphen in it, then call the functions to connect and insert into database, and show that the name is way we expect it to be.
### What user should expect: 
User should expect their name to take the form of a spaced name for all purposes.

## Test Case ID 39: Admin inserts a doctor with an image in not accepted format
### Platform: N/A
### What user Does: 
In the card input form, the admin tries to insert a doctor with an image not accepted for the form.
### How it is tested: 
Create piece of data with image that does not fit the right format for the database, then call database connection and insert function, and make sure input is not put into database and that error is given.
### What user should expect: 
User should expect this to fail and to get an error saying that the image is not in the expected format(s) and to choose another image.

## Test Case ID 40: Admin inserts a doctor image larger than maximum size
### Platform: N/A
### What user Does: 
In the card input form, the admin tries to insert a doctor with an image that goes over the height and width requirements.
### How it is tested: 
Create piece of data with a very large image, then call database connection and insert function, input is not put into database and that error is given.
### What user should expect: 
User should expect an error that says that the image is too large to use and to chose another image.

## Test Case ID 41: Admin inserts a doctor with an image smaller than the recommended size
### Platform: N/A
### What user Does: 
In the card input form, the admin tries to insert an image that is smaller than the recommended size requirements.
### How it is tested: 
Create piece of data with a very tiny image, then call database connection and insert function
### What user should expect: 
User should expect a warning message to pop up, warning them that the image will be resized to the recommended size, and may end up in the image looking poorly, then asked to confirm or cancel the add. If they confirm, the data will be added to the database with the image resized; otherwise they will be taken back to the card input form.

## Test Case ID 42: Low Memory on phone QR code scanning + Card Showing using Android
### Platform: Android
### What user Does: 
The user scans a card while having a lot of other apps open at the same time
### How it is tested: 
Via a test hook/emulator which would replicate low memory phone operation, then running the QR code scanning and card showing algorithms.
### What user should expect: 
User should expect it to work, but to work slowly, after an extended period of time, warning should pop up wherever the user is in the app stating that memory is low and to shut down other apps or close the app and try again.

## Test Case ID 43: Low Memory on phone QR code scanning + Card Showing using iOS
### Platform: iOS
### What user Does: 
The user scans a card while having a lot of other apps open at the same time
### How it is tested: 
Via a test hook/emulator which would replicate low memory phone operation, then running the QR code scanning and card showing algorithms.
### What user should expect: 
User should expect it to work, but to work slowly, after an extended period of time, warning should pop up wherever the user is in the app stating that memory is low and to shut down other apps or close the app and try again.

## Test Case ID 44: Item that is not in database is attempted to be deleted
### Platform: N/A
### What user Does: 
When in the card input form, the user tries to delete a value by given name or ID.
### How it is tested: 
Test a connection to a database that does not contain the item to be deleted and give it a test piece of information to try to delete, like a random ID string or name string.
### What user should expect: 
User should expect to have an error that says the doctor to be deleted could not be found.

## Test Case ID 45: Names inputted with invalid characters
### Platform: N/A
### What user Does: 
A user tries to insert a that has invalid characters in it in the card input form.
### How it is tested:  
Having a piece of data with a first or last name with an invalid character (such as @,#,^,etc), then call the functions to connect and insert into database, and test that the value is not added into the database
### What user should expect: 
User should expect an error stating that their name has invalid characters and to try again. All other inputs that were valid should be kept.

## Test Case ID 46: Duplicate item attempted to be added in the database
### Platform: N/A
### What user Does: 
The user tries to insert an item in the database that had already been added in the card input form.
### How it is tested: 
Simple test by using a database with a set of information, then using one of those pieces of data in the database and trying to add it again. Make sure after this that the item is only in the database once.
### What user should expect: 
User should expect an error that says they can not add the same specialist more than once, then be taken back to the card input form page with all the fields cleared of all information.

## Test Case ID 47: Link for doctor clicked in when phone is online using Android
### Platform: Android
### What user Does: 
The user clicks the hyperlink for the doctor’s information on the name on their card.
### How it is tested: 
UI test would click the link by macro on the name. Test via test hooks and functions by checking the link in the card being null or blank. Testing would be keyed to pretend phone is online.
### What user should expect: 
User should expect to be redirected to the doctor’s web page in an internet browser.

## Test Case ID 48: Link for doctor clicked in when phone is offline using Android
### Platform: Android
### What user Does: 
The user clicks the hyperlink for the doctor’s information on the name on their card.
### How it is tested: 
UI test would click the link by macro on the name. Test via test hooks and functions by checking the link in the card being null or blank. Testing would be keyed to pretend phone is offline.
### What user should expect: 
User should expect to be redirected to the doctor’s web page in an internet browser where that app would likely tell them they are offline.

## Test Case ID 49: Link for doctor clicked in when phone is online using iOS
### Platform: iOS
### What user Does: 
The user clicks the hyperlink for the doctor’s information on the name on their card
### How it is tested: 
UI test would click the link by macro on the name. Test via test hooks and functions by checking the link in the card being null or blank. Testing would be keyed to pretend phone is online.
### What user should expect: 
User should expect to be redirected to the doctor’s web page in an internet browser.

## Test Case ID 50: Link for doctor clicked in when phone is offline using iOS
### Platform: iOS
### What user Does: 
The user clicks the hyperlink for the doctor’s information on the name on their card
### How it is tested: 
UI test would click the link by macro on the name. Test via test hooks and functions by checking the link in the card being null or blank. Testing would be keyed to pretend phone is offline.
### What user should expect: 
User should expect to be redirected to the doctor’s web page in an internet browser where that app would likely tell them they are offline.

## Test Case ID 51: User opens app on their Android when online
### Platform: Android
### What user Does: 
The user clicks on app icon on their phone.
### How it is tested: 

### What user should expect: 
App should open to the home screen of the app. App will try to connect to database to update any cards that have been updated there.

## Test Case ID 52: User opens app on their Android when offline
### Platform: Android
### What user Does: 
The user clicks on app icon on their phone.
### How it is tested: 

### What user should expect: 
App should open to the home screen of the app. App will give warning that user is not connected to the internet.

## Test Case ID 53: User opens app on their iOS device when online
### Platform: iOS
### What user Does: 
The user clicks on app icon on their phone.
### How it is tested: 

### What user should expect: 
App should open to the home screen of the app. App will try to connect to database to update any cards that have been updated there.

## Test Case ID 54: User opens app on their iOS when offline
### Platform: iOS
### What user Does: 
The user clicks on app icon on their phone.
### How it is tested: 

### What user should expect: 
App should open to the home screen of the app. App will give warning that user is not connected to the internet.

## Test Case ID 55: User scrolls down through the list of cards in the Binder using Android
### Platform: Android
### What user Does: 
The user swipes their finger upward on the screen when they are in the Binder screen.
### How it is tested: 

### What user should expect: 
List of cards should scroll upward. Stopping when either the finger stops moving or when the screen reaches the bottom of the list of cards.

## Test Case ID 56: User scrolls down through the list of cards in an Event Deck using iOS
### Platform: iOS
### What user Does: 
The user swipes their finger upward on the screen when they are in an Event Deck screen.
### How it is tested: 

### What user should expect: 
List of cards should scroll upward. Stopping when either the finger stops moving or when the screen reaches the bottom of the list of cards.

## Test Case ID 57: User renames an Event Deck’s name using Android
### Platform: Android
### What user Does: 
User changes name that an Event Deck has. The exact procedure to this has yet to be finalised.
### How it is tested:

### What user should expect: 
The name of the Event Deck should be changed to what the user wanted. It should keep that name for all future times the app is opened.

## Test Case ID 58: User renames an Event Deck’s name using iOS
### Platform: iOS
### What user Does: 
User changes name that an Event Deck has. The exact procedure to this has yet to be finalised.
### How it is tested:

### What user should expect: 
The name of the Event Deck should be changed to what the user wanted. It should keep that name for all future times the app is opened.

## Test Case ID 59: User confirms a stay has been completed using Android
### Platform: Android
### What user Does: 
User clicks on “Complete Stay” button on “current stay” page. They then confirm they want to complete the stay on a confirmation window.
### How it is tested:

### What user should expect: 
The current stay should be saved in their Event Decks page. And a new stay will be started in the current stay page.

## Test Case ID 60: User confirms a stay has been completed using iOS
### Platform: iOS
### What user Does: 
User clicks on “Complete Stay” button on “current stay” page. They then confirm they want to complete the stay on a confirmation window.
### How it is tested:

### What user should expect: 
The current stay should be saved in their Event Decks page. And a new stay will be started in the current stay page.

## Test Case ID 61: User Deletes Deck on Android
### Platform: Android
### What user Does: 
While looking at all their decks, the user tries to delete a deck, then confirms that they wish to delete the deck
### How it is tested: 

### What user should expect: 
User's deck should be deleted from the group of decks; the deletion will be unable to be undone.

## Test Case ID 62: User Deletes Deck on iOS
### Platform: iOS
### What user Does: 
While looking at all their decks, the user tries to delete a deck, then confirms that they wish to delete the deck
### How it is tested: 

### What user should expect: 
User's deck should be deleted from the group of decks; the deletion will be unable to be undone.

## Test Case ID 63: User tells Binder to be sorted A-Z on Android
### Platform: Android
### What user Does: 
While looking at the cards in their binder, the user clicks on the filters at the bottom of the page, and selects the ability to filter/sort alphabetically.
### How it is tested: 

### What user should expect: 
User's cards in their albums should be filtered from A-Z.

## Test Case ID 64: User tells Binder to be sorted A-Z on iOS
### Platform: iOS
### What user Does: 
While looking at the cards in their binder, the user clicks on the filters at the bottom of the page, and selects the ability to filter/sort alphabetically.
### How it is tested: 

### What user should expect: 
User's cards in their albums should be filtered from A-Z.

## Test Case ID 65: User tells Binder to be sorted by Profession on Android
## Platform: Android
### What user Does: 
While looking at the cards in their binder, the user clicks on the filters at the bottom of the page, and selects the ability to filter/sort by a specific profession.
### How it is tested: 

### What user should expect: 
User's cards in their albums should be filtered to show all cards from one profession only.

## Test Case ID 66: User tells Binder to be sorted by date acquired on iOS
## Platform: iOS
### What user Does: 
While looking at the cards in their binder, the user clicks on the filters at the bottom of the page, and selects the ability to filter/sort by earliest from latest date acquired.
### How it is tested: 

### What user should expect: 
User's cards in their albums should be filtered to show all cards from date closest to the current date to the date furthest from the current date scanned; from earliest to latest.

## Test Case ID 67: User intentionally closes app on Android
## Platform: Android
### What user Does: 
At any time, when the user uses the app, the user moves away from the app and closes it.
### How it is tested: 

### What user should expect: 
User should expect the app to take them back to the QR Reader screen when they reopen the app; if the user hasn't logged in for a while, they will be taken to the Login Screen instead.

## Test Case ID 68: User intentionally closes app on iOS
## Platform: iOS
### What user Does: 
At any time, when the user uses the app, the user moves away from the app and closes it.
### How it is tested: 

### What user should expect: 
User should expect the app to take them back to the QR Reader screen when they reopen the app; if the user hasn't logged in for a while, they will be taken to the Login Screen instead.

## Test Case ID 69: Phone battery dies on Android
## Platform: Android
### What user Does: 
At any time, when the user uses the app, the battery dies and the phone shuts off, turning off the app.
### How it is tested: 

### What user should expect: 
User should expect the app to take them back to the QR Reader screen when they reopen the app; if the user hasn't logged in for a while, they will be taken to the Login Screen instead.

## Test Case ID 70: Phone battery dies on iOS
## Platform: iOS
### What user Does: 
At any time, when the user uses the app, the battery dies and the phone shuts off, turning off the app.
### How it is tested: 

### What user should expect: 
User should expect the app to take them back to the QR Reader screen when they reopen the app; if the user hasn't logged in for a while, they will be taken to the Login Screen instead.

## Test Case ID 71: User tries to look through deck while offline
## Platform: N/A
### What user Does: 
While the user is offline, the user tries to look through a deck of all cards for a stay
### How it is tested: 

### What user should expect: 
User should expect to see all the cards added before they were offline from their app. If the deck is for the current stay, any cards added just before they went offline or while they were offline will not be shown

## Test Case ID 72: User tries to look through album while offline
## Platform: N/A
### What user Does: 
While the user is offline, the user tries to look through a album of all their scanned cards.
### How it is tested: 

### What user should expect: 
User should expect to see all the cards added before they were offline from their app; any cards added just before they went offline or while they were offline will not be shown until they are able to get back online, however.

## Test Case ID 73: User tries to look at specific card in Event Deck while offline
## Platform: N/A
### What user Does: 
While the user is offline, the user tries to look at a specific card in one of their event decks.
### How it is tested: 

### What user should expect: 
User should expect to be able to look at the card while offline; if they are a doctor, their link will be accessible but will not work while offline. 

## Test Case ID 74: User tries to look at specific card in binder while offline
## Platform: N/A
### What user Does: 
While the user is offline, the user tries to look at a specific card in their binder.
### How it is tested: 

### What user should expect: 
User should expect to be able to look at the card while offline; if they are a doctor, their link will be accessible but will not work while offline. 

## Test Case ID 75: User tries to scan QR code to create new deck before ending an old stay after long time unopen
## Platform: N/A
### What user Does: 
After a long time with the user not using the app, the user tries to scan a QR code before ending a stay
### How it is tested: 

### What user should expect: 
The user should be prompted to let them know that they haven't used the app in a while and that they still have a stay that is unfinished, and asked whether or not they are still on that stay or if this is a new visit. If they say it's a new visit, the current stay stops and a new stay stops, adding the new card scanned in the new deck. Otherwise, we add the new card to the previous deck.

## Test Case ID 76: User Opens app after long time not open (a month +) with unclosed deck
## Platform: N/A
### What user Does: 
After a long time with the user not using the app, the user opens the app with an unclosed deck.
### How it is tested: 

### What user should expect: 
The user should be prompted to let them know that they haven't used the app in a while and that they still have a stay that is unfinished, and asked whether or not they are still on that stay or if this is a new visit. If they say it's a new visit, the current stay stops and a new stay stops. Otherwise, we keep the old deck open.

## Test Case ID 77: User attempts to delete a deck without any decks created
## Platform: N/A
### What user Does: 
The user opens their decks page, which is empty, and tries to delete a deck.
### How it is tested: 

### What user should expect: 
The user should be told that there are no decks to delete, and so this is an invalid operation.

## Test Case ID 78: User attempts to delete a deck without any decks created
## Platform: N/A
### What user Does: 
The user opens their decks page, which is empty, and tries to delete a deck.
### How it is tested: 

### What user should expect: 
The user should be told that there are no decks to delete, and so this is an invalid operation.

## Test Case ID 79: User Tries to name Deck with just spaces
## Platform: N/A
### What user Does: 
The user, while looking at all their decks,clicks on the deck's name and tries to rename it to just spaces.
### How it is tested: 

### What user should expect: 
The user should be told that this is an invalid name, and change the name to what it was previously.

## Test Case ID 80: User Tries to name Deck with invalid character
## Platform: N/A
### What user Does: 
The user, while looking at all their decks,clicks on the deck's name and attempts to rename it using some set of invalid characters. (%,$,^,*)
### How it is tested: 

### What user should expect: 
The user should be told that this is an invalid name, and change the name to what it was previously.

## Test Case ID 81: User Tries to name Deck with another language
## Platform: N/A
### What user Does: 
The user, while looking at all their decks,clicks on the deck's name and attempts to rename it using symbols commonly used in other languages.
### How it is tested: 

### What user should expect: 
The user should be expect that their name of their deck will be successfully changed.

## Test Case ID 82: User Tries to name Deck with another language
## Platform: N/A
### What user Does: 
The user, while looking at all their decks,clicks on the deck's name and attempts to rename it using symbols commonly used in other languages.
### How it is tested: 

### What user should expect: 
The user should be expect that their name of their deck will be successfully changed.

## Test Case ID 83: User Opens list of decks with no decks created
## Platform: N/A
### What user Does: 
The user attempts to look at their decks but have none created as no cards have been scanned
### How it is tested: 

### What user should expect: 
The user should expect to see an empty list of decks.

## Test Case ID 84: User Opens card binder with no cards scanned
## Platform: N/A
### What user Does: 
The user attempts to look at their card binder but there are no cards scanned.
### How it is tested: 

### What user should expect: 
The user should expect to see an empty binder.


## Test Case ID 85: 10 Users go to a deck they've created concurrently
## Platform: N/A
### What user Does: 
10 users attempt to look at their own decks at the same time.
### How it is tested: 

### What user should expect: 
Each user should expect no slowdown as the app should get all the user's individual cards after the first scan or upon opening the app, so going to their decks should change nothing.


## Test Case ID 86: 500,000 Users go to a deck they've created concurrently
## Platform: N/A
### What user Does: 
500,000 users attempt to look at their own decks at the same time.
### How it is tested: 

### What user should expect: 
Each user should expect no slowdown as the app should get all the user's individual cards after the first scan or upon opening the app, so going to their decks should change nothing.

## Test Case ID 87: 10 Users go to their binders concurrently
## Platform: N/A
### What user Does: 
10 users attempt to look at their own binders at the same time.
### How it is tested: 

### What user should expect: 
Each user should expect no slowdown as the app should get all the user's individual cards after the first scan or upon opening the app, so going to their binders should change nothing.

## Test Case ID 88: 500,000 Users go to their binders concurrently
## Platform: N/A
### What user Does: 
500,000 users attempt to look at their own binders at the same time.
### How it is tested: 

### What user should expect: 
Each user should expect no slowdown as the app should get all the user's individual cards after the first scan or upon opening the app, so going to their binders should change nothing.

## Test Case ID 89: User Tries to Delete a Deck While offline
## Platform: N/A
### What user Does: 
While the user is offline, the user goes to their decks and tries to delete a deck.
### How it is tested: 

### What user should expect: 
The user should expect the deck to be deleted, but the change should not be reflected in the database until the user is back online.

## Test Case ID 90: User Attempts to see a Specific Card from their album
## Platform: N/A
### What user Does: 
While the user is in their album/binder, the user clicks on a specific card in their album.
### How it is tested: 

### What user should expect: 
The user should be able to look at that specific card from the album.


## Test Case ID 91: User Attempts to see a Specific Card from their Event Deck
## Platform: N/A
### What user Does: 
While the user is in one of their Event Decks, the user clicks on a specific card in that Deck.
### How it is tested: 

### What user should expect: 
The user should be able to look at that specific card in the deck.

## Test Case ID 92: User Tries to find doctors in Deck where none exist
## Platform: N/A
### What user Does: 
While the user is in their deck, they filter the deck to show only doctors, but no doctors have been scanned into the deck.
### How it is tested: 

### What user should expect: 
The user should be shown an empty group, as there are no doctors in that deck.


## Test Case ID 93: User Tries to find Nurses in Deck where none exist
## Platform: N/A
### What user Does: 
While the user is in their deck, they filter the deck to show only Nurses, but no Nurses have been scanned into the deck.
### How it is tested: 

### What user should expect: 
The user should be shown an empty group, as there are no Nurses in that deck.

## Test Case ID 94: User Scans QR Code for first card in new deck
## Platform: N/A
### What user Does: 
When the user is in on the QR scanner, they scan a card while not having a current stay set up.
### How it is tested: 

### What user should expect: 
The user should have that card scanned, then put that card in a new deck (which will by default be named as the date the deck was created), which is added to the decklist, which they can then rename, look at, etc. 

## Test Case ID 95: Admin adds new health care worker with hyphenated/spaced first name but single word last name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a first name with a hyphen or space, but a single word first name.
### How it is tested: 

### What user should expect: 
The first name should be hyphenated in between the spaced areas if it isn't hyphenated already, and the last name should be left in the state we gave it.

## Test Case ID 96: Admin adds new health care worker with single word first name and hyphenated/spaced last name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a first name with a hyphen or space, but a single word last name.
### How it is tested: 

### What user should expect: 
The first name should be hyphenated in between the spaced areas if it isn't hyphenated already, and the last name should be left in the state we gave it.

## Test Case ID 97: Admin adds new health care worker with first name w/ Illegal characters (eg: %,$,^,*), and single word last name with legal characters
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a first name with characters that aren't allowed in a name, but a single word last name.
### How it is tested: 

### What user should expect: 
The name should not be accepted; the first name field should be cleared, but the last name field should remain as it was.

## Test Case ID 98: Admin adds new health care worker with last name w/ Illegal characters (eg: %,$,^,*), and single word first name with legal characters
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a last name with characters that aren't allowed in a name, but a single word first name.
### How it is tested: 

### What user should expect: 
The name should not be accepted; the last name field should be cleared, but the first name field should remain as it was.

## Test Case ID 99: Admin adds new health care worker with first name w/ other language characters (eg: Chinese, Arabic) but single word English last name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a first name with foreign language characters, but an English single word last name.
### How it is tested: 

### What user should expect: 
The name should be accepted as given; both fields have acceptable characters.


## Test Case ID 100: Admin adds  new health care worker with last name w/ other language characters (eg: Chinese, Arabic) but single word English first name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a last name with foreign language characters, but an English single word first name.
### How it is tested: 

### What user should expect: 
The name should be accepted as given; both fields have acceptable characters.

## Test Case ID 101: Admin adds new health care worker with first name w/ Illegal characters (eg: %,$,^,*), and spaced/hyphenated last name with legal characters
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a first name with characters that aren't allowed, and a Spaced or Hyphenated last name with legal characters.
### How it is tested: 

### What user should expect: 
The name should not be accepted; the first name should be cleared and the last name should be kept there as given.

## Test Case ID 102: Admin adds new health care worker with last name w/ Illegal characters (eg: %,$,^,*), and spaced/hyphenated first name with legal characters
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a last name with characters that aren't allowed, and a Spaced or Hyphenated first name.
### How it is tested: 

### What user should expect: 
The name should not be accepted; the last name should be cleared and the first name should be kept there as given.

## Test Case ID 103: Admin adds new health care worker with last name w/ Illegal characters (eg: %,$,^,*), and spaced/hyphenated first name with legal characters
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a last name with characters that aren't allowed, and a Spaced or Hyphenated first name.
### How it is tested: 

### What user should expect: 
The name should not be accepted; the last name should be cleared and the first name should be kept there as given.

## Test Case ID 104: Admin adds new health care worker with hyphenated/spaced first and last names
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add both a last and first name that is hyphenated/spaced.
### How it is tested: 

### What user should expect: 
The name should be accepted but changed such that there is exactly one hyphen between the spaced words.

## Test Case ID 105: Admin adds a new health care worker with a single word last and first name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a simple single word first and last name with no illegal characters
### How it is tested: 

### What user should expect: 
The name should be accepted as is with no changes.

## Test Case ID 106: Admin adds a new health care worker with a single word last and first name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a simple single word first and last name with no illegal characters
### How it is tested: 

### What user should expect: 
The name should be accepted as is with no changes.

## Test Case ID 107: Admin adds a new health care worker with a single word last and first name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a simple single word first and last name with no illegal characters
### How it is tested: 

### What user should expect: 
The name should be accepted as is with no changes.

## Test Case ID 108: Admin adds new health care worker with different language character eg: Chinese, Arabic) for first and last name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a name that uses foreign characters for both the first and last name.
### How it is tested: 

### What user should expect: 
The name should be accepted as is with no changes.

## Test Case ID 109: Admin adds new health care worker with Illegal characters for both first and last name
## Platform: N/A
### What user Does: 
When the admin is adding a new healthcare worker to the database with the admin privileges panel, they add a name that uses illegal characters for both the first and last name.
### How it is tested: 

### What user should expect: 
The name should not be accepted and both the first and last name fields should be cleared.

## Test Case ID 110: User tries to Flip card around for more information but no extra information is added
## Platform: N/A
### What user Does: 
The user clicks the image on a card to see more information for that person, but none is added
### How it is tested: 

### What user should expect: 
The card should flip around, but the user should see a see text that says "No Extra Information", and a back button to go back to the front of the card.

## Test Case ID 111: User Flips card around for more information and extra information is available
## Platform: N/A
### What user Does: 
The user clicks the image on a card to see more information for that person with extra info for that person on the back.
### How it is tested: 

### What user should expect: 
The card should flip around and show the user the extra information, and a back button to go to the back of the card.

## Test Case ID 112: User tries to sort Binder by occupation but no professionals of that occupation exist in their binder
## Platform: N/A
### What user Does: 
The user, while in the binder, tries to sort the binder by a certain occupation, while none of their scanned cards have that profession.
### How it is tested: 

### What user should expect: 
The user should be told that the sort can't be done as no professionals of that type exist.

## Test Case ID 113: User tries to filter their album while there are no cards in it
## Platform: N/A
### What user Does: 
The user, while in the binder, tries to filter the binder in some way while there are no cards in it
### How it is tested: 

### What user should expect: 
The user should be told that the filter can't be done as there are no cards to do a filter on.

## Test Case ID 114: User Originally wants to rename a deck but later decides against it
## Platform: N/A
### What user Does: 
The user, in the middle of renaming a deck, wishes to go back to the original name
### How it is tested: 

### What user should expect: 
The user should be able to click a reset button to reset the name of the Deck and set the name as that.

## Test Case ID 115: User wants to share deck information with another user, but not add the cards in their deck to the album
## Platform: N/A
### What user Does: 
The user, while looking at their decks, want to share the decks with someone else on a different account
### How it is tested: 

### What user should expect: 
The user should be allowed to select decks that can be shared, and then specify the account that they would like to give access to seeing these decks.

## Test Case ID 116: User wants to share Album information with another user, but not deck information
## Platform: N/A
### What user Does: 
The user, while looking at their album, wants to share the album with someone else on a different account
### How it is tested: 

### What user should expect: 
The user should be allowed to share their entire album, then specify the account that they would like to give access to see their album.

## Test Case ID 117: User wants to share both deck and album information with another user
## Platform: N/A
### What user Does: 
The user wants to share both their deck and album information with another user
### How it is tested: 

### What user should expect: 
The user should be allowed to share their entire album and whatever decks they select, then specify the account that they would like to give access to see their album and the selected decks.

## Test Case ID 118: Admin wants to change the picture for a professional
## Platform: N/A
### What user Does: 
An admin goes into the admin privileges and goes into the update professionals tab, then searches the name of the professional to get a set of possible professionals to change, then selects the correct one to update the professional's picture
### How it is tested: 

### What user should expect: 
An admin should be able to change or update the picture successfully assuming the new picture follows the same restrictions as the old one (size, type, etc).

## Test Case ID 119: Admin wants to change the picture for a professional
## Platform: N/A
### What user Does: 
An admin goes into the admin privileges and goes into the update professionals tab, then searches the name of the professional to get a set of possible doctors to change, then selects the correct one to get the picture field to update
### How it is tested: 

### What user should expect: 
An admin should be able to change or update the picture successfully assuming the new picture follows the same restrictions as the old one (size, type, etc). The QR should be updated accordingly.

## Test Case ID 120: Admin wants to re-access QR image to replace old QR image on name-tag
## Platform: N/A
### What user Does: 
An admin goes into the admin privileges and goes into the get QR tab, then searches the name of the professional to get a set of possible doctors to get a QR from, then selects a possible one and confirms that is the QR they want.
### How it is tested: 

### What user should expect: 
An admin should be able to successfully get the new QR image to print or otherwise replace it.


## Test Case ID 121: Admin wants to change last name of a professional
## Platform: N/A
### What user Does: 
An admin goes into the admin privileges and goes into the update professionals tab, then searches the name of the professional to get a set of possible doctors to change, then selects the correct one to get the last name field to update
### How it is tested: 

### What user should expect: 
An admin should be able to change or update a professional's last name successfully assuming the new last name follows the same restrictions (no illegal characters). The QR should be updated accordingly.

## Test Case ID 121: Admin wants to change last name of a professional
## Platform: N/A
### What user Does: 
An admin goes into the admin privileges and goes into the update professionals tab, then searches the name of the professional to get a set of possible doctors to change, then selects the correct one to get the last name field to update
### How it is tested: 

### What user should expect: 
An admin should be able to change or update a professional's last name successfully assuming the new last name follows the same restrictions (no illegal characters). The QR should be updated accordingly.

## Test Case ID 122: User creates new deck and immediately ends stay
## Platform: N/A
### What user Does: 
The user scans a card to create a new deck, then immediately ends the stay
### How it is tested: 

### What user should expect: 
The user should expect to see a deck with only one card in it.

## Test Case ID 123: Header Component of Card renders correctly with the proper title value
## Platform: N/A
### What user Does: 
The user goes to the card and shows the header of that card
### How it is tested: 
 This is tested in Jest using enzyme shallow rendering and setting the title prop to a test value, such as 'Test'.
### What user should expect: 
The user should expect the Header component to render properly with the expected title value.

## Test Case ID 123: CardDetail Component of Card renders correctly
## Platform: N/A
### What user Does: 
The user goes to look at a card
### How it is tested: 
 This is tested in Jest using enzyme shallow rendering of the component, with a bunch of test values for each part of the card.
### What user should expect: 
The user should expect this component to render properly,with each piece of the card being the value they expect.

## Test Case ID 124: CardDetail Component of Card renders correctly
## Platform: N/A
### What user Does: 
The user goes to look at a card
### How it is tested: 
This is tested in Jest using enzyme shallow rendering of the component, with a bunch of test values for each part of the card.
### What user should expect: 
The user should expect this component to render properly,with each piece of the card being the value they expect.

## Test Case ID 125: CardStyle component renders properly
## Platform: N/A
### What user Does: 
The user goes to look at a card
### How it is tested: 
This is tested in Jest using enzyme shallow rendering of the component
### What user should expect: 
The user should expect this component to render properly and the component to be styled depending on the card style.

## Test Case ID 126: The Button Component for the Card renders properly with the proper text value
## Platform: N/A
### What user Does: 
The user goes to the card which has a button which goes to the doctor's link.
### How it is tested: 
This is tested in Jest using enzyme shallow rendering of the component with a test text value which is checked against the other value.
### What user should expect: 
The user should expect the button to render properly and the text value should be shown and rendered properly.

## Test Case ID 127: The Button Component for the Card renders properly with the proper text value
## Platform: N/A
### What user Does: 
The user goes to the card which has a button which goes to the doctor's link.
### How it is tested: 
This is tested in Jest using enzyme shallow rendering of the component with a test text value which is checked against the other value.
### What user should expect: 
The user should expect the button to render properly and the text value should be shown and rendered properly.

## Test Case ID 128: The CardsList component renders properly
## Platform: N/A
### What user Does: 
The user goes to a deck or the album which has a list of cards.
### How it is tested: 
This is tested in Jest using enzyme shallow rendering of the component.
### What user should expect: 
The user should expect the card list to render properly and to properly see a list of cards.

## Test Case ID 129: The Button Component responds to events for functions when onPress is activated by pressing the button
## Platform: N/A
### What user Does: 
The user clicks a button to get something to happen.
### How it is tested: 
This is tested in Jest by mocking the TouchableHighlight component, where all the button work is done, and creating a mock or spy function that is called when onPress is called. We then make sure that when we call the onPress function, the spy properly shows that we have called it.
### What user should expect: 
The user should expect the button to properly respond to their press.

## Test Case ID 130: Each item in the Card created by the CardDetail component is put into the card properly
## Platform: N/A
### What user Does: 
The user goes to a card and expects a card to have all the values one would expect from that card
### How it is tested: 
This is tested in Jest by using Enzyme to create a full DOM mount of the card, then calling the card's props and checking that all the props are equal to the values we expect them to be (in this case, the test values we set)
### What user should expect: 
The user should expect each value to be the value they expect the card to have, and nothing strange should be in the card.




