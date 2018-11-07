# Currently Implemented Tests (ID3)

## UI Tests:

### Button - renders correctly
File: Button.test.js
* A snapshot test to see if a button renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### CardDetail - renders correctly
File: CardDetail.test.js
* A snapshot test to see if an individual card renders as expected.
* First it constructs a card with some specified details.
* Then it attempts to render it.
* If the card is defined and what is rendered is exactly what the snapshot specifies it was a success.

### CardSectionStyle - renders correctly
File: CardSectionStyle.test.js
* A snapshot test to see if a particular section of a card renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### CardsList - renders correctly
File: CardsList.test.js
* A snapshot test to see if a list of cards renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### CardStyle - renders correctly
File: CardStyle.test.js
* A snapshot test to see if the form a card takes renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

### Header - renders correctly
File: Header.test.js
* A snapshot test to see if the Header renders as expected.
* If what is rendered is exactly what the snapshot specifies it was a success.

## Functional Tests:

### Button - Button Press works
File: Button.test.js
* A test that first mocks TouchableOpacity into a mock Button.
* Then we use a mock of the function to put in the onPress of the Mocked Button.
* Then we render the mocked Button.
* Finally we directly call the onPress function in the prop and see if it's been called.
* If it was called once it was a success.

### CardDetail - it puts each item in the card properly
File: CardDetail.test.js
* A test that first creates a constant with some defined values for a card.
* We then apply the values to a card and mount it.
* We then get the props of whatever is mounted.
* Then we make a constant of those props.
* Finally we check if the each of the props of our constant props is what we expected.
* If everything matches to what we expected then it was a success.



## Manual Tests:

## Other Tests: