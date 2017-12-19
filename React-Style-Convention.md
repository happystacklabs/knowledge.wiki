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
function Foo(bar) {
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

### Naming
* **Filename:** PascalCase should be used to name files. `Ex: FooBar.jsx`

* **Reference:** Use PascalCase for components and camelCase for their instances. 
``` javascript
const fooBar = <FooBar/>;
```

### Indentation
You should follow theses rules for JSX alignment:
``` javascript
<Article
  foo="foo"
  bar="bar"
/>

// you can keep in one line if it fit
<Article text="bar" />

// normal indentation for children
<Article
  foo="foo"
  bar="bar"
>
  <Heading />
</Article>
```

### Quotes
Use single quotes `''` for regular javascript and double quotes `""` for JSX attributes.
``` javascript
<Article title="Foo" />

// or
<Article style={{ top: '10px' }} />
```

### Spacing
Allow one space for self closing tags
``` javascript
<Article />
```

Dont add spacing inside curly braces
``` javascript
// bad
<Article title={ this.foo } />


// good
<Article title={this.foo} />
```