# Testing and Deployment

## Shallow rendering (`shallow`)
Shallow rendering in React is the process of testing a single component.

In Enzyme, 

> Enzyme is a JavaScript Testing utility for React that makes it easier to assert, manipulate, and traverse your React Components' output.

There is a shallow rendering API that **helps ensure that the tested React components aren't being affected by child  React components**. This is like a unit test for a component.

An example test with the `shallow` API:
Note that they're importing `shallow` from Enzyme.
```js
import { shallow } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });

});
```
Soruce: https://airbnb.io/enzyme/docs/api/shallow.html


## Static rendering (`render`)
In Enzyme, there is a static rendering API that helps determine the HTML output from react components.

An example test with the `render` API:
Note that they're importing `render` from Enzyme.
```js
import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });
});
```
Source: https://airbnb.io/enzyme/docs/api/render.html

## Full DOM rendering (`mount`)

You guessed it, in Enzyme, there is a full DOM rendering API that helps test behavior by mounting components to the DOM. 

An example test with the `mount` API:
Note that they're importing `mount` from Enzyme.
```js
import { mount } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });
});
```

## Snapshot testing ( using Jest )

There is something in Jest called snapshot testing, where 2 versions of a UI are compared side by side, and tested on whether they are different.

An example test using snapshot testing in Jest:
```js
import React from 'react';
import Link from '../Link.react';
import renderer from 'react-test-renderer';

it('renders correctly', () => {
  const tree = renderer
    .create(<Link page="http://www.facebook.com">Facebook</Link>)
    .toJSON();
  expect(tree).toMatchSnapshot();
});
```

Jest actually creates a snapshot, which should be reviewed and saved so that it can be compared against in future testing.

An example snapshot generated from the code above:

```js
exports[`renders correctly 1`] = `
<a
  className="normal"
  href="http://www.facebook.com"
  onMouseEnter={[Function]}
  onMouseLeave={[Function]}
>
  Facebook
</a>
`;
```


