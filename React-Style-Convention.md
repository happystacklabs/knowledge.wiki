# React Style Convention

## Table of Contents

### Class VS Stateless
With internal state or refs:
``` javascript
class Foo extends React.Component {
  // ...
  render() {
    return <div>{this.state.bar}</div>;
  }
}
```

Without internal state, refs or methods:
``` javascript
function Foo({ bar }) {
  return <div>{bar}</div>;
}
```

### Define propTypes and defaultProps
Always define the propTypes and defaultProps only if applicable this way.
``` javascript
import React from 'react';
import PropTypes from 'prop-types';

const propTypes = {
  text: PropTypes.string,
};

const defaultProps = {
  text: 'Foo Bar',
};

class Foo extends React.Component {
  //..
  render() {
    return {this.props.text};
  }
}

Foo.propTypes = propTypes;
Foo.defaultProps = defaultProps;

export default Foo;
```