# React Native Ecosystem

> React Native is like React, but it uses native components instead of web components as building blocks. 

So, there are many similarities! We're in luck because we already know React.

However:
>If you already know React, you still need to learn some React-Native-specific stuff, like the native components.

Here is an app that says Hello World
```js
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Hello world!</Text>
      </View>
    );
  }
}
```
Note the following:
- We're now importing things from `react-native`
- We have things called View and Text.


Here are some more things we can import from `react-native`:
```js
import { AppRegistry, Image, StyleSheet, ScrollView, FlatList } from 'react-native';
```

What do we do with `AppRegistry`?
```js
AppRegistry.registerComponent('AwesomeProject', () => Bananas);
```

Register components, of course.

Lets look at one of these:

`FlatList`:
```js
<FlatList
          data={[
            {key: 'Devin'},
            {key: 'Jackson'},
            {key: 'James'},
            {key: 'Joel'},
            {key: 'John'},
            {key: 'Jillian'},
            {key: 'Jimmy'},
            {key: 'Julie'},
          ]}
          renderItem={({item}) => <Text style={styles.item}>{item.key}</Text>}
        />
```
FlatList takes 2 parameters:
- data (an array)
- renderItem (a function)

The items in the data array are then listed out in the elements specified in renderItem. It's essentially a .map


