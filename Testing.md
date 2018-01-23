## Jest Setup
### Starter Article
* [Medium React Native Jest](https://medium.com/react-native-training/learning-to-test-react-native-with-jest-part-1-f782c4e30101)
* Dont include *Enzyme* section
* Jest tests any file *\*.test.js*
```
import 'react-native';
import React from 'react';
import AllGames from '../components/all-games';

import renderer from 'react-test-renderer';

it('renders correctly', () => {
  const tree = renderer.create(
    <AllGames />
    ).toJSON();
  expect(tree).toMatchSnapshot();
});
```
### Workarounds on issues
* [Native Base import issue](https://github.com/GeekyAnts/NativeBase/issues/977)
* [BLOB URI issue in jest node_module folder](https://github.com/facebook/react-native/issues/15810#issuecomment-329838948)