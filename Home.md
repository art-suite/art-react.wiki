# Art.React

ArtReact is inspired by Facebook's React. In fact, it is much the same. However, ArtReact is designed from the ground up to run with the ArtEngine, not HTML/DOM. 

Benefits:

- Uses a real, full-featured class system (CoffeeScript + Art.Foundation.BaseObject) rather than an ad-hoc one incompatible with everything else.
- Supports custom property values types with custom comparators.
- Minor, but significant improvements on the Facebook React Component Lifecycle API
- Full Web-Worker support
- Not designed for HTML first
  - I don't like XML/HTML syntax, so you'll forgive me if I think JSX is an ugly hack.

# Example

The simplest possible component in a CommonJS module:

```coffeescript
{createComponentFactory, RectangleElement} = require 'art-react'

module.exports = createComponentFactory
  render: ->
    RectangleElement()
```

### Comparison with Facebook React

```coffeescript
# 21 tokens total
HelloMessage = createComponentFactory
  render: -> 
    TextElement text: "Hello " + @props.name

createAndInstantiateTopComponent
  render: ->
    CanvasElement
      canvasId: "myCanvas"
      HelloMessage name: "John"
```

```javascript
// 51 tokens total
var HelloMessage = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

ReactDOM.render(
  <HelloMessage name="John" />,
  document.getElementById('container')
);
```