# Happystack React Style Conventions
The approach used at Happystack based on AirBnb best practises.

## Table of Contents
1. [Class VS Stateless](#class-vs-stateless)
2. [Define propTypes and defaultProps](#define-proptypes-and-defaultprops)
3. [Naming](#naming)
4. [Indentation](#indentation)
5. [Quotes](#quotes)
6. [Spacing](#spacing)
7. [Props](#props)
8. [Refs](#refs)
9. [Parentheses](#parentheses)
10. [Tags](#tags)
11. [ESLint Rules](#eslint-rules)

## Class VS Stateless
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

## Define propTypes and defaultProps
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

## Naming
* **Filename:** PascalCase should be used to name files. `Ex: FooBar.jsx`

* **Props:** Use camelCase for props name. `Ex: <Article textAlign="center" />`

* **Reference:** Use PascalCase for components and camelCase for their instances. 
``` javascript
const fooBar = <FooBar/>;
```

## Indentation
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

## Quotes
Use single quotes `''` for regular javascript and double quotes `""` for JSX attributes.
``` javascript
<Article title="Foo" />

// or
<Article style={{ top: '10px' }} />
```

## Spacing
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

## Props
* Omit the value of the prop with true bool.
``` javascript
// bad
<Article active={true} />

// good
<Article active />
```
* Always include an `alt` prop to an `img` tag.

## Refs
Use a ref callback.
``` javascript
// bad
<Article
  ref="myRef"
/>

// good
<Article
  ref={(ref) => { this.myRef = ref; }}
/>
```

## Parentheses
JSX tags must be wrap in parentheses when their length is more than one line.
``` javascript
render() {
  return (
    <Article>
      <Text />
    </Article>
  );
}
```

## Tags
Self-close a tag if it doesn't have any children.
``` javascript
// bad
<Article></Article>

// good
<Article />
```

## ESLint Rules
* [react/no-multi-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless)
* [react/jsx-pascal-case](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md)
* [react/jsx-closing-bracket-location](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)
* [react/jsx-closing-tag-location](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-tag-location.md)
* [jsx-quotes](https://eslint.org/docs/rules/jsx-quotes)
* [react/prefer-es6-class](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-es6-class.md)
* [react/prefer-stateless-function](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-stateless-function.md)
* [no-multi-spaces](https://eslint.org/docs/rules/no-multi-spaces)
* [react/jsx-tag-spacing](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-tag-spacing.md)
* [react/jsx-curly-spacing](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-curly-spacing.md)
* [react/jsx-boolean-value](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-boolean-value.md)
* [react/no-string-refs](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-string-refs.md)
* [react/jsx-wrap-multilines](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-wrap-multilines.md)
* [react/self-closing-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/self-closing-comp.md)