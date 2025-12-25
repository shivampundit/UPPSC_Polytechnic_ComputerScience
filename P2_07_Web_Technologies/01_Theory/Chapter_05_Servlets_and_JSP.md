# Chapter 05: Servlets and JSP

## Objectives
- Explain Java Servlet lifecycle and request handling.
- Use JSP for view rendering with JSTL and EL.
- Contrast MVC with servlets/controllers and JSP views.

## Theory

### Servlets
- Lifecycle: init() → service() (doGet/doPost) → destroy().
- Request/Response: HttpServletRequest (params, headers, cookies), HttpServletResponse (status, headers, body).
- Dispatcher: forward vs redirect; context/session access; filters for cross-cutting concerns.

### JSP (JavaServer Pages)
- Mix of HTML with JSP tags/EL to render dynamic content.
- JSTL: Standard tag library for iteration, conditionals, formatting, SQL.
- Expression Language (EL): Access scoped variables `${user.name}`.

### MVC Pattern
- Controller (Servlet/Spring Controller) handles routing and business logic.
- View (JSP/Thymeleaf) formats responses.
- Model objects carry data between layers.

### Best Practices
- Avoid scriptlets; use tags/EL.
- Separate concerns: controllers for logic, JSP for presentation.

## Key Terms
- Servlet lifecycle, HttpServletRequest, Dispatcher, JSP, JSTL, EL, MVC.

## Quick Revision
- doGet is idempotent; doPost for state-changing actions.
- JSP views should avoid Java code; prefer tags.

## Exam Tips
- Draw servlet lifecycle and annotate key methods.
- Example of forward vs redirect scenarios.

## Practice Questions
1. Implement a servlet handling login and forwarding to JSP.
2. Show JSTL usage to loop over a list of products in JSP.
3. Explain how filters apply authentication across multiple routes.
