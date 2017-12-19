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

Without internal state or refs:
``` javascript
function Foo({ bar }) {
  return <div>{bar}</div>;
}
```