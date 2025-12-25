# Chapter 04: XML and DHTML

## Objectives
- Parse and validate XML using DOM and SAX.
- Contrast XML vs JSON for web data interchange.
- Explain DHTML concepts (HTML+CSS+JS) for dynamic pages.

## Theory

### XML Basics
- Markup language with hierarchical structure; requires well-formedness; optional validation with DTD/XSD.
- Namespaces avoid element name collisions.

### Parsing Models
- DOM: Builds in-memory tree; easy navigation/manipulation; higher memory usage.
- SAX: Event-driven; streams large documents efficiently; read-only handlers.

### Validation
- DTD: Defines grammar; limited typing.
- XSD (XML Schema): Rich types, namespaces, constraints.

### XML vs JSON
- XML: Verbose, attributes/elements, schemas; better for complex docs.
- JSON: Lightweight, native to JavaScript; preferred for web APIs.

### DHTML (Dynamic HTML)
- Combination of HTML (structure), CSS (presentation), and JS (behavior) to update pages without reloads.
- Techniques: DOM manipulation, CSS transitions/animations, event listeners.

## Key Terms
- DOM, SAX, DTD, XSD, Namespace, DHTML.

## Quick Revision
- DOM = tree; SAX = stream.
- XSD offers strong validation; DTD is simpler.

## Exam Tips
- Provide pros/cons of DOM vs SAX with a use case.
- Show a small DTD/XSD snippet and explain validation.

## Practice Questions
1. Parse an XML via SAX and list events generated for a sample.
2. Convert an XML structure to JSON and discuss trade-offs.
3. Explain how DHTML updates a table row without reloading the page.
