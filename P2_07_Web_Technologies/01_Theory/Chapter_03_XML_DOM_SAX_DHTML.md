# Chapter 3: XML, DOM, SAX, and Dynamic HTML

## XML (Extensible Markup Language)

XML is a markup language for storing and transporting structured data. Unlike HTML, tags are user-defined.

### XML Characteristics

| Feature | Description |
|---|---|
| Self-descriptive | Tags describe content meaning |
| Extensible | Custom tags defined by user |
| Hierarchical | Tree-structured data |
| Platform-independent | Text-based, any system can read |
| Validation | Optional (DTD, XSD schema) |

### XML Syntax Rules

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bookstore>
    <book category="fiction">
        <title lang="en">The Great Gatsby</title>
        <author>F. Scott Fitzgerald</author>
        <year>1925</year>
        <price>10.99</price>
    </book>
    <book category="science">
        <title lang="en">A Brief History of Time</title>
        <author>Stephen Hawking</author>
        <year>1988</year>
        <price>15.50</price>
    </book>
</bookstore>
```

Rules: Must have root element; tags are case-sensitive; all tags must close; proper nesting required; attribute values in quotes.

### XML vs. HTML

| Feature | XML | HTML |
|---|---|---|
| Purpose | Store/transport data | Display data |
| Tags | User-defined | Predefined |
| Case | Case-sensitive | Case-insensitive |
| Closing tags | Required | Some optional |
| Validation | Strict well-formedness | Browsers tolerant |

---

## XML Validation

### DTD (Document Type Definition)

```
<!DOCTYPE bookstore [
    <!ELEMENT bookstore (book+)>
    <!ELEMENT book (title, author, year, price)>
    <!ATTLIST book category CDATA #REQUIRED>
    <!ELEMENT title (#PCDATA)>
    <!ATTLIST title lang CDATA #IMPLIED>
    <!ELEMENT author (#PCDATA)>
    <!ELEMENT year (#PCDATA)>
    <!ELEMENT price (#PCDATA)>
]>
```

### XML Schema (XSD)

More powerful than DTD: supports data types, namespaces, richer constraints.

```xml
<xs:element name="price" type="xs:decimal"/>
<xs:element name="year" type="xs:integer"/>
<xs:element name="title" type="xs:string"/>
```

| Feature | DTD | XSD |
|---|---|---|
| Syntax | Non-XML | XML-based |
| Data types | Limited | Rich (string, integer, date, etc.) |
| Namespaces | No support | Full support |
| Extensibility | Limited | Inheritance, reuse |

---

## XML Parsing

### DOM (Document Object Model)

Loads entire XML document into memory as a tree structure.

```
                Document
                   │
              bookstore
              /        \
          book[0]      book[1]
         / | \ \       / | \ \
     title author year price  ...
       │     │     │     │
    "The..." "F.." "1925" "10.99"
```

| Aspect | Detail |
|---|---|
| Access | Random access to any node |
| Memory | High (entire tree in memory) |
| Read/Write | Both (modify tree and write back) |
| Best for | Small-to-medium XML, need random access |

**DOM Navigation:**

| Method | Description |
|---|---|
| `getElementById(id)` | Single element by ID |
| `getElementsByTagName(name)` | All elements with given tag |
| `firstChild`, `lastChild` | First/last child node |
| `parentNode` | Parent element |
| `nextSibling`, `previousSibling` | Adjacent siblings |
| `appendChild(node)` | Add child |
| `removeChild(node)` | Remove child |

### SAX (Simple API for XML)

Event-driven parser — reads XML sequentially and triggers events (callbacks).

```
SAX Events for parsing the bookstore XML:
  startDocument
  startElement: bookstore
  startElement: book (attrib: category="fiction")
  startElement: title (attrib: lang="en")
  characters: "The Great Gatsby"
  endElement: title
  startElement: author
  characters: "F. Scott Fitzgerald"
  endElement: author
  ...
  endElement: book
  endElement: bookstore
  endDocument
```

| Aspect | Detail |
|---|---|
| Access | Sequential only (forward) |
| Memory | Low (no tree stored) |
| Read/Write | Read-only |
| Best for | Large XML files, streaming |

### DOM vs. SAX

| Feature | DOM | SAX |
|---|---|---|
| Parsing approach | Tree-based | Event-driven |
| Memory usage | High | Low |
| Access pattern | Random | Sequential |
| Modification | Yes | No |
| Speed (large files) | Slower | Faster |
| Complexity | Simpler API | Need event handlers |

---

## XSLT (XML Transformation)

Transforms XML into other formats (HTML, text, another XML) using template rules.

```
XML Document + XSLT Stylesheet → Transformed Output (HTML, etc.)
```

---

## Dynamic HTML (DHTML)

DHTML is not a language but a combination of technologies used to create interactive web pages.

### Components

| Technology | Role |
|---|---|
| **HTML** | Structure and content |
| **CSS** | Styling and layout |
| **JavaScript** | Behavior and interactivity |
| **DOM** | Programmatic access to HTML/CSS from JavaScript |

### DHTML Capabilities

| Capability | Example |
|---|---|
| Content modification | Change text, add/remove elements dynamically |
| Style changes | Toggle CSS classes, modify colors/sizes on events |
| Animations | Move, fade, resize elements |
| Form validation | Check input before submission |
| Show/hide elements | Accordion menus, tabs, dropdowns |
| Event handling | Respond to clicks, hovers, key presses |

### DOM Manipulation with JavaScript

```javascript
// Access element
let element = document.getElementById("myDiv");

// Modify content
element.innerHTML = "New content";
element.style.color = "red";

// Create element
let newPara = document.createElement("p");
newPara.textContent = "Dynamic paragraph";
document.body.appendChild(newPara);

// Event handling
element.addEventListener("click", function() {
    this.style.backgroundColor = "yellow";
});
```

### CSS Transitions and Animations

```css
/* Transition on hover */
.box {
    transition: transform 0.3s ease;
}
.box:hover {
    transform: scale(1.1);
}
```
