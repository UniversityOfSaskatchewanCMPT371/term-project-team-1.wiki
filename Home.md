# Welcome to the Healthdeck wiki!

Currently, patients have to rely on themselves to keep track of whom they see. Due to the large volume of health personnel that they encounter during their hospital stay, there is a need to simplify this process. Our application provides an engaging way for patients to keep track of their health care providers. 

## Usage
- Clone the repo to a local directory:  
`git clone https://github.com/UniversityOfSaskatchewanCMPT371/term-project-team-1.git healthdeck`
- Go to your project's root folder and run `npm install`.
- Create a `.env` file to store all your configuration constants. Remember to not commit this file, since it can store sensible information of your product.
- Run `react-native run-ios` or `react-native run-android` to start your application!

## Testing
```
 type 

 yarn test after editing  
 "dependencies": {},

 "scripts": {

   "test": "jest"

 } 

this  my package.json from yarn
The current tests in the system are more proof of concept jest tests then anything else
after all they're written to test javascript and the code is currently in java so even if you wanted to run them it's not gonna do too much good
```

## Prerequisites
- Node > 7 and npm (Recommended: Use [nvm](https://github.com/creationix/nvm))
- Watchman `brew install watchman`
- React Native CLI `npm install -g react-native-cli`
- XCode > 9
- [JDK > 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Android Studio and Android SDK](https://developer.android.com/studio/index.html)

## Base dependencies
  - [axios](https://github.com/axios/axios) for networking.
  - [PropTypes](https://github.com/facebook/prop-types) to type-check our components exposed propperties.
  - [React-Native-Config](https://github.com/luggit/react-native-config) to manage envionments.
  - [React-Native-Navigation](https://wix.github.io/react-native-navigation/#/) native navigation library.
  - [React-Native-Localization](https://github.com/stefalda/ReactNativeLocalization) for string localization.
  - [React-Native-Router-Flux](https://github.com/aksonov/react-native-router-flux) for navigation of the application.
  - [lodash](https://www.npmjs.com/package/lodash) allows react-native to render/read objects.
  - [react-native-firebase](https://github.com/invertase/react-native-firebase) to connect to the firebase.
  - [Redux](https://redux.js.org/) for state management.
  - [Recompose](https://github.com/acdlite/recompose) for utilities.
  - [Redux-Persist](https://github.com/rt2zz/redux-persist) as persistance layer.
  - [Redux-Thunk](https://github.com/gaearon/redux-thunk) to dispatch asynchronous actions.
  - [Reselect](https://github.com/reactjs/reselect) the selector library for redux.
  - [Jest](https://facebook.github.io/jest/) and [Enzyme](https://github.com/airbnb/enzyme) for testing.

## Build Results
Healthdeck uses Travis CI to implement continuous integration. The results of the build from the branches of the codebase [can be found here](https://travis-ci.com/UniversityOfSaskatchewanCMPT371/term-project-team-1)

## Folder structure
This template follows a very simple project structure:
- `src`: This folder is the main container of all the code inside the application.
  - `actions`: This folder contains all actions that can be dispatched to redux.
  - `components`: Folder that contains all application components.
    - `Common`: Folder to store any common component that is used through the app (such as a generic button, textfields, etc).
  - `reducers`: This folder should have all the reducers, and exposes the combined result using its `index.js`
  - `App.js`: Main component that starts the whole app.
- `index.js`: Entry point of the application as per React-Native standards.

## Styleguide
For coding styling we decided to go with ESLint and [Airbnb's styleguide](https://github.com/airbnb/javascript) with a few exceptions that you can find on the [.eslintrc.json](./.eslintrc.json)

## Useful resources & Further reading
This are some posts/guides that explain some things that we use inside the project:

- [React-Native-Navigation and Redux](https://medium.com/react-native-training/explanation-of-react-native-navigation-wix-with-redux-deabcee8edfc).