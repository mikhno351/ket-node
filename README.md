# ket-node

![NPM Version](https://img.shields.io/npm/v/%40mikhno351%2Fket-node)
![NPM Downloads](https://img.shields.io/npm/d18m/%40mikhno351%2Fket-node)
![jsDelivr hits (npm)](https://img.shields.io/jsdelivr/npm/hm/%40mikhno351%2Fket-node)
![NPM License](https://img.shields.io/npm/l/%40mikhno351%2Fket-node) 


![Code simple](https://i.ibb.co/4ZkLyDXw/ket-node-simple-ts.png)

A lightweight TypeScript utility for creating and configuring DOM elements with a declarative API. ket-node simplifies DOM manipulation by allowing you to define classes, attributes, events, styles, datasets, ARIA attributes, and children in a single configuration object. Supports HTML, SVG, and custom namespaces, with strong TypeScript typings and zero dependencies.

## Features
- Create HTML and SVG elements with a single function
- Configure existing DOM elements
- Strong TypeScript typings
- Add classes using strings or arrays
- Set DOM properties and HTML attributes
- Manage data-* and aria-* attributes
- Attach strongly typed event listeners
- Apply inline styles using CSS strings or objects
- Append text, numbers, DOM nodes, and nested arrays
- Create text nodes and document fragments
- Support for custom XML namespaces
- Optional synchronous and asynchronous initialization callbacks
- Zero dependencies
- Configure multiple existing elements at once
- Query and configure elements using CSS selectors
- Support for iterable element collections

## Installation

Use npm:
```bash
npm i @mikhno351/ket-node
```
Use cdn:
```html
<script src="https://cdn.jsdelivr.net/npm/@mikhno351/ket-node/dist/index.js"></script>
```

## API

### `elementByTagName(tagName, options?, onElement?)`
Creates an HTML element using `document.createElement()` and applies the provided configuration.
```ts
document.body.append(elementByTagName("button", {
    classList: "primary",
    children: "Click me"
}));
```

### `elementByTagNameNS(namespace, qualifiedName, options?, onElement?)`
Creates an element using `document.createElementNS()`. Supports predefined namespaces through `NAMESPACES` or a custom namespace URI.
```ts
document.body.append(elementByTagNameNS("svg", "svg", {
    attribute: {
        viewBox: "0 0 24 24",
        width: 24,
        height: 24
    },
    children: elementByTagNameNS("svg", "circle", {
        attribute: {
            cx: 12,
            cy: 12,
            r: 10,
            fill: "currentColor"
        }
    })
}));
```
Custom namespace:
```ts
const element = elementByTagNameNS("http://www.w3.org/1998/Math/MathML", "math");
```

### `elementBySelector(selector, options?, onElement?)`

Finds the first element matching the CSS selector using `document.querySelector()` and configures it.

Returns the configured element, or null if no matching element is found.
```ts
elementBySelector<HTMLButtonElement>("#submit", {
    classList: ["active", "primary"],
    attribute: {
        type: "button",
        disabled: false
    },
    event: {
        click: () => console.log("Clicked!")
    },
    children: "Submit"
})
```

### `elementBySelectorAll(selector, options?, onElement?)`

Finds all elements matching the CSS selector using `document.querySelectorAll()` and configures each of them.

Returns an array of configured elements. Returns an empty array if no matching elements are found.
```ts
elementBySelectorAll<HTMLButtonElement>(".button", {
    classList: "active",
    attribute: {
        type: "button"
    },
    event: {
        click: event => console.log(event.currentTarget)
    }
}, button => {
    console.log("Initialized:", button);
});
```

### `elementByElement(element, options?, onElement?)`
Configures an existing DOM element without creating a new one.
```ts
elementByElement(document.querySelector("input")!, {
    classList: "form-input",
    attribute: {
        placeholder: "Enter your name..."
    }
});
```

### `elementByElements(elements, options?, onElement?)`

Configures multiple existing elements using the same options. Accepts any iterable collection of elements, such as an array, `NodeList`, or Set.

Returns an array of configured elements.
```ts
elementByElements(document.querySelectorAll<HTMLButtonElement>(".button"), {
    classList: ["active", "primary"],
    attribute: {
        type: "button"
    },
    event: {
        click: () => console.log("Clicked!")
    }
});
```
You can also pass an array of elements directly:
```ts
elementByElements(Array.from([
    document.querySelector("#first"),
    document.querySelector("#second"),
    elementBySelector("#other")
]).filter((element): element is HTMLElement => element !== null), {
    classList: "initialized"
});
```

## Options

### classList

### `nodeByFragment(children?)`
Creates a `DocumentFragment` and optionally populates it with children.
```ts
document.body.append(nodeByFragment([
    nodeByText("Hello "),
    elementByTagName("strong", {
        children: "World"
    })
]));
```
Document fragments can also be created empty:
```ts
const fragment = nodeByFragment();

fragment.append(
    elementByTagName("div", {
        children: "First"
    }),
    elementByTagName("div", {
        children: "Second"
    })
);
```

## Options
All element creation and configuration functions accept an optional `ElementOptions` object.

### `classList`
Adds one or multiple CSS classes using `classList.add()`. Accepts a string or an array of strings. Multiple classes inside a string are automatically separated by whitespace.
```ts
classList: "card"
// <element class="card">

classList: ["card", "shadow"]
// <element class="card shadow">

classList: "card shadow rounded"
// <element class="card shadow rounded">

classList: ["card", "shadow rounded"]
// <element class="card shadow rounded">
```
Empty strings and whitespace-only entries are ignored.

### `attribute`
Sets DOM properties or HTML attributes. When a key exists on the target element and does not reference a function, its DOM property is assigned directly. Otherwise, an HTML attribute is used.
Boolean values are handled differently depending on the target:
- Existing DOM properties receive the boolean value directly.
- Unknown attributes use toggleAttribute().
- Other values are converted to strings when assigned as attributes.
```ts
attribute: {
    id: "login",
    type: "text",
    placeholder: "Enter your login...",
    disabled: false
}
```
For example:
```ts
elementByTagName("input", {
    attribute: {
        type: "email",
        required: true,
        disabled: false,
        placeholder: "Email address"
    }
});
```

### `aria`
Sets `aria-*` attributes. The provided keys are automatically prefixed with aria-, and values are converted to strings.
```ts
aria: {
    label: "Close dialog",
    hidden: true,
    expanded: false
}
```
Result:
```html
<element aria-label="Close dialog" aria-hidden="true" aria-expanded="false">
```

### `dataset`
Sets `data-*` attributes through the element's `dataset` property. String and numeric values are converted to strings.
Boolean values have special behavior:
- `true` creates an empty data attribute.
- `false` removes the corresponding data attribute.
```ts
dataset: {
    id: 15,
    active: true,
    disabled: false
}
```
Result:
```html
<element data-id="15" data-active>
```
Dataset configuration is applied to `HTMLElement` instances.

### `event`
Attaches event listeners using `addEventListener()`. Event names and event objects are strongly typed through `HTMLElementEventMap`. The `currentTarget` property is typed according to the element being configured.
```ts
event: {
    click: event => {
        console.log(event.currentTarget);
    }
}
```

### `style`
Supports CSS text or an object containing CSS properties.
#### CSS string:
```ts
style: "color: red; font-size: 18px;"
```
#### CSS object:
```ts
style: {
    color: "red",
    fontSize: "18px",
    marginTop: 10
}
```
Object styles are applied using `Object.assign()`. Both standard CSS property names and their JavaScript equivalents can be used where supported by `CSSStyleDeclaration`.

### `children`
Defines the content appended to an element.
Supported values:
- string
- number
- boolean
- Node
- null
- undefined
- Arrays of the above
Nested arrays are flattened recursively at runtime. Strings and numbers are converted into text nodes. Existing DOM nodes are appended directly. Boolean, `null`, and `undefined` values are ignored.
```ts
children: [
    "Hello ",
    elementByTagName("strong", {
        children: "World"
    })
]
```
Result:
```html
<element>Hello <strong>World</strong></element>
```
Numbers are also supported:
```ts
children: [
    "Items: ",
    42
]
```
Boolean values can be used in conditional expressions without creating unwanted text:
```ts
children: [
    "Welcome",
    isLoggedIn && elementByTagName("span", {
        children: " (logged in)"
    })
]
```

## Initialization Callback
All three element configuration and creation functions support an optional initialization callback. The callback executes after the element has been fully configured, including its classes, attributes, events, styles, and children.
```ts
elementByTagName("button", {
    children: "Save"
}, button => {
    console.log(button);
});
```
### Asynchronous callbacks
Async callbacks are also supported.
```ts
elementByTagName("div", {}, async element => {
    const data = await loadData();
    element.textContent = data;
});
```
The element is returned immediately. The asynchronous callback continues executing independently. Errors thrown inside asynchronous callbacks are automatically caught and logged to the console.
```ts
elementByTagName("div", {}, async element => {
    throw new Error("Initialization failed");
});
```
Error output:
```plain
Error in async onElement callback: Error: Initialization failed
```
Note: The callback's return value is not returned by the element creation function.

## Namespaces
ket-node provides a predefined collection of commonly used XML namespaces through `NAMESPACES`.
| Key    | Namespace                            |
| ------ | ------------------------------------ |
| svg    | http://www.w3.org/2000/svg           |
| xhtml  | http://www.w3.org/1999/xhtml         |
| mathml | http://www.w3.org/1998/Math/MathML   |
| xlink  | http://www.w3.org/1999/xlink         |
| xml    | http://www.w3.org/XML/1998/namespace |

You can use either a predefined key or a custom namespace URI.
```ts
elementByTagNameNS("svg", "path", {
    attribute: {
        d: "M10 10 L20 20"
    }
});
```

## TypeScript
ket-node provides TypeScript definitions for its public API.
### Exported types
| Type                | Description                                        |
| ------------------- | ---------------------------------------------------|
| ElementChildren     | Supported element children values                  |
| ElementAttribute<T> | Type-safe element attributes and DOM properties    |
| ElementNamespace    | Predefined namespace keys or custom namespace URIs |
| ElementOptions<T>   | Configuration options for DOM elements             |
### Additional exports
| Export                | Description                        |
| -------------------- | ------------------------------------|
| NAMESPACES           | Predefined XML namespace URIs       |
| nodeByText()         | Creates a text node                 |
| nodeByFragment()     | Creates a document fragment         |
| elementByTagName()   | Creates an HTML element             |
| elementByTagNameNS() | Creates an element with a namespace |
| elementByElement()   | Configures an existing element      |

The default export is `ElementOptions`.
```ts
import ElementOptions, {
    ElementOptions as Options,
    ElementChildren,
    ElementAttribute,
    ElementNamespace,
    NAMESPACES,
    elementByTagName,
    elementByTagNameNS,
    elementByElement,
    nodeByText,
    nodeByFragment
} from "@mikhno351/ket-node";
```

## Complete Example
```ts
import {
    elementByTagName,
    elementByTagNameNS
} from "@mikhno351/ket-node";

const card = elementByTagName("div", {
    classList: ["card", "shadow"],

    attribute: {
        id: "profile"
    },

    dataset: {
        userId: 42
    },

    aria: {
        label: "User profile"
    },

    style: {
        padding: "20px",
        border: "1px solid #ddd",
        borderRadius: "8px"
    },

    children: [
        elementByTagName("h2", {
            children: "John Doe"
        }),

        elementByTagName("button", {
            attribute: {
                type: "button"
            },

            event: {
                click() {
                    alert("Hello!");
                }
            },

            children: "Say hello"
        }),

        elementByTagNameNS("svg", "svg", {
            attribute: {
                viewBox: "0 0 24 24",
                width: 24,
                height: 24
            },

            children: [
                elementByTagNameNS("svg", "circle", {
                    attribute: {
                        cx: 12,
                        cy: 12,
                        r: 10,
                        fill: "currentColor"
                    }
                })
            ]
        })
    ]
});

document.body.append(card);
```
