# Chapter 04: XML and DHTML

## Objectives
- Parse and validate XML via DOM/SAX/StAX; transform via XSLT.
- Contrast XML vs JSON; choose based on structure, tooling, and payload size.
- Explain DHTML and modern dynamic DOM updates and styling.

## Theory

### XML Basics
- Hierarchical markup; well-formedness (single root, matching tags, proper nesting, quoted attributes).
- Namespaces (`xmlns`) avoid collisions; prefixes map to URIs.

### Parsing Models

#### DOM (Document Object Model)
- **Tree structure**: Document → Elements → Attributes/Text; navigate via `getChildNodes()`, `getParentNode()`, `getElementsByTagName()`.
- **Memory**: Entire doc in RAM; problematic for >100MB files.
- **Use cases**: Config files, small documents needing mutation, XPath queries.

#### SAX (Simple API for XML)
- **Events**: `startDocument`, `startElement(name, attrs)`, `characters(ch[])`, `endElement(name)`, `endDocument`.
- **Handler**: Implement `ContentHandler`; maintain state manually (stack for nesting).
- **Example flow** for `<book id="1"><title>XML Guide</title></book>`:
  1. startDocument
  2. startElement("book", {"id":"1"})
  3. startElement("title", {})
  4. characters("XML Guide")
  5. endElement("title")
  6. endElement("book")
  7. endDocument
- **Use cases**: Large log files, streaming feeds, one-pass processing.

#### StAX (Streaming API for XML)
- **Pull model**: Iterator-based; call `next()` to advance; check `event.getEventType()`.
- **Cursor vs Iterator**: Cursor API (low-level, fast), Iterator API (object-based, easier).
- **Use cases**: Moderate-sized docs where control flow matters; selective parsing.

### Validation

#### DTD (Document Type Definition)
- **Syntax**: `<!ELEMENT book (title, author+)>`, `<!ATTLIST book id ID #REQUIRED>`.
- **Limitations**: No namespaces, weak types (PCDATA, CDATA), limited constraints.

#### XSD (XML Schema Definition)
- **Example**:
```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="book">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="title" type="xs:string"/>
        <xs:element name="price" type="xs:decimal"/>
      </xs:sequence>
      <xs:attribute name="id" type="xs:positiveInteger" use="required"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```
- **Features**: Built-in types (string, int, date), facets (`minLength`, `maxLength`, `pattern`), complex types, namespaces.
- **Validation**: Parser checks structure and types; errors reported with line numbers.

#### RELAX NG
- **Compact syntax**: `element book { attribute id { xsd:positiveInteger }, element title { text } }`.
- **Alternative to XSD**: Simpler, more expressive patterns; less common in enterprise.

### XML vs JSON
- XML: Mixed content, attributes + elements, schemas/validation, XSLT/XPath tooling; heavier.
- JSON: Lightweight, native to JS; easy in REST; schema via JSON Schema; streaming via NDJSON.

### DHTML (Dynamic HTML)
- HTML + CSS + JS to update pages without reloads.
- Techniques: DOM manipulation, CSS transitions/animations, class toggling, fetch + innerHTML/template, virtual DOM in frameworks.

### XSLT and XPath

#### XPath Axes and Expressions
- **Axes**: child, parent, ancestor, descendant, following-sibling, preceding-sibling, attribute, self.
- **Examples**:
  - `/catalog/book` — all book children of catalog root.
  - `//book[@id='1']` — any book with id=1.
  - `/catalog/book[price > 20]` — books with price > 20.
  - `/catalog/book[1]` — first book.
  - `//title/text()` — text content of all title elements.
- **Functions**: `count()`, `sum()`, `concat()`, `contains()`, `normalize-space()`.

#### XSLT Transformation
- **Template-based**: Match patterns, apply templates.
- **Example** (convert XML to HTML list):
```xml
<xsl:template match="/catalog">
  <ul>
    <xsl:apply-templates select="book"/>
  </ul>
</xsl:template>
<xsl:template match="book">
  <li><xsl:value-of select="title"/> - $<xsl:value-of select="price"/></li>
</xsl:template>
```
- **Use cases**: Generate reports, data interchange formats, legacy system integration.

### DHTML: Advanced Patterns
- **CSS Transitions**: Smooth property changes; `transition: opacity 0.3s ease-in-out;`.
- **Animations**: `@keyframes` for complex sequences; GPU-accelerated properties (transform, opacity).
- **Virtual DOM (concept)**: Frameworks (React/Vue) diff and batch updates; reduces reflows.
- **Template element**: `<template>` holds inert markup; clone and insert with JS.
- **Performance**: Minimize DOM access; cache queries; use `documentFragment` for batch inserts.

## Key Terms
- DOM, SAX, StAX, DTD, XSD, RELAX NG, Namespace, XPath, XSLT, DHTML.

## Quick Revision
- DOM = tree; SAX = push stream; StAX = pull stream.
- XSD strong typing; JSON lighter for web APIs.

## Exam Tips
- Compare DOM vs SAX vs StAX with a scenario (large log ingest vs config editing).
- Sketch a small XSD (type + element) and explain validation.

## Practice Questions
1. Given XML `<catalog><book id="1"><title>XML</title><price>29.99</price></book></catalog>`, list all SAX events with parameters; implement a SAX handler to extract all prices.
2. Write an XSD schema to validate: book element with id attribute (positive integer), title (string, max 100 chars), price (decimal, min 0), and optional discount (0-100 integer).
3. Write XPath expressions: (a) all books with price > 20, (b) titles of books by author "Smith", (c) count of books in catalog.
4. Implement DHTML: fetch `/api/comments` (returns JSON array), render as `<div>` cards with user/text, add "Load More" button; use `documentFragment` for batch insert; add CSS fade-in transition.
5. Compare DOM vs StAX for processing a 500MB XML log file to extract error entries; estimate memory usage and performance.
6. Design an XSLT template to convert book catalog XML to an HTML table with columns: ID, Title, Price; sort by price descending.
