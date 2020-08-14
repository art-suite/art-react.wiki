# Art.React

ArtReact is inspired by Facebook's React. In fact, it is much the same. However, ArtReact is designed from the ground up to run with the ArtEngine, not HTML/DOM. 

### Why Art.React

- Uses a real, full-featured class system (CoffeeScript + Art.Foundation.BaseObject)
- Supports custom property values types with custom comparators.
- Improvements on the Facebook React Component Lifecycle API
- Full Web-Worker support

# Example

ReactJS 2020, with hooks, has closed the gap somewhat for the simplest component, but that gap widens again once you start adding complexity.

Comparison of simplest component-modules:

```coffeescript
# ArtSuite + CaffeineScript: 16 tokens
import &ArtReact

class Hello extends Component
  render: ({name}) -> TextElement text: name
```

```jsx
// ReactJS 2020 + JSX: 25 tokens
import React from 'react';

const Hello = ({name}) => <div>{name}</div>;

export default Hello;
```