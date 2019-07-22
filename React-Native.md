## [React Native Getting Started](https://facebook.github.io/react-native/docs/getting-started)

Assuming that you have Node 10+ installed, you can use npm to install the Expo CLI command line utility:

```npm install -g expo-cli```

Then run the following commands to create a new React Native project called "AwesomeProject":

```
expo init AwesomeProject
cd AwesomeProject
```
npm start # you can also use: expo start
This will start a development server for you.

### Running your React Native application
Install the Expo client app on your iOS or Android phone and connect to the same wireless network as your computer. On Android, use the Expo app to scan the QR code from your terminal to open your project. On iOS, follow on-screen instructions to get a link.

### Modifying your app
Now that you have successfully run the app, let's modify it. Open App.js in your text editor of choice and edit some lines. The application should reload automatically once you save your changes.

## [React Tutorial](https://facebook.github.io/react-native/docs/tutorial)
Hello World in React Native
```Js
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Hello, world!</Text>
      </View>
    );
  }
}
```