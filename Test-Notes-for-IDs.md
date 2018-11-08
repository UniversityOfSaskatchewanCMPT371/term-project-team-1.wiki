### Some Notes on tests from the Test Leader (Jesse)
_-- For your sanity and mine --_

# Test notes for ID1:
**Tests were simple jest tests that tested basic functionality. They were more example stubs then anything else. They did not explicitly test the code as the code was in java and Jest tests are javascript based. They also weren't written with React Native in mind.**

# Test Notes for ID2:
**Explicit tests in react native were written to test the rendering of all components made thus far. Due to certain limitations with how both jest and enzyme handle TouchableOpacity button types, and how they get transferred into simple views in React Native (and are often not explicitly able to be called by themselves without specific mocks or the like, often in the specific component depending on whether it's the button itself or just something that uses it). Hence, there was no automated testing done on the buttons; However, there were simple manual tests done on the buttons to see if they successfully did their placeholder functionality (click and the user is sent to a link) and from manual tests they seem to work correctly. I am looking to test these buttons in an automated fashion (and figure out how to handle TouchableXXX tests) for ID3 as soon as possible.**

**Similarly, as the App 'Object' in index.js is not a custom made component, and Enzyme seems to not have compatibility with testing it in the usual shallow-copy method you would use to do render testing of objects, so I have not been able to test it automatically. It does render properly, as you will see by opening the app on your phone or on an emulator of some fashion. I will look to do further research on how to handle these default pages/objects (as the react-native-render function didn't seem to work either, maybe I just wrote it poorly) and automate this test, as I am certain it's possible.**

# Test Notes for ID3:
**There **

# To Run Tests:
**Note: You will need to use a command line/terminal of some sort to run the tests. If you don't have them installed, npm or yarn installers will be required to run test functionality.**

**In the folder where you have exported the git, you can simply cd into that folder and should be able to run 'npm test' or 'yarn test'. 'yarn test' is preferred as is it the one the test writer uses and so it is certain to work. If it does not work, the only workaround I've found thus far is to copy all the files into an already running react-native project and run 'npm test' or 'yarn test' on that. Sometimes it fixes itself and allows yarn to run again randomly. I don't know what causes it. I'll have to investigate if it continues, and will update if I find a fix.**