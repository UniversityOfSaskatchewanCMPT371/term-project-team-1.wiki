# Currently Implemented Tests (ID3)

## UI Tests:

### Button - renders correctly
File: Button.test.js
* A snapshot test to see if a button renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

## Functional Tests:

### Button Press works
File: Button.test.js
* A test that first mocks TouchableOpacity into a mock Button.
* Then we use a mock of the function to put in the onPress of the Mocked Button.
* Then we render the mocked Button.
* Finally we directly call the onPress function in the prop and see if it's been called.
* If it was called once it was a success.


## Manual Tests:

## Other Tests: