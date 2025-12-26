# Chapter 05: Servlets and JSP - MCQs

## Servlet Basics

1. **Servlet is:**
   - a) Random program
   - b) Java class handling web requests
   - c) No program
   - d) Only applet
   - **Answer: b) Java class handling web requests**

2. **Servlet runs on:**
   - a) Client side
   - b) Server side
   - c) Random side
   - d) No side
   - **Answer: b) Server side**

3. **Servlet package:**
   - a) Random package
   - b) javax.servlet
   - c) No package
   - d) Only java.io
   - **Answer: b) javax.servlet**

4. **HTTP servlet package:**
   - a) Random package
   - b) javax.servlet.http
   - c) No package
   - d) Only javax.servlet
   - **Answer: b) javax.servlet.http**

5. **Servlet interface:**
   - a) Random interface
   - b) javax.servlet.Servlet
   - c) No interface
   - d) Only class
   - **Answer: b) javax.servlet.Servlet**

6. **GenericServlet class:**
   - a) HTTP specific
   - b) Protocol-independent servlet
   - c) Random class
   - d) No class
   - **Answer: b) Protocol-independent servlet**

7. **HttpServlet class:**
   - a) Protocol independent
   - b) HTTP protocol specific
   - c) Random class
   - d) No class
   - **Answer: b) HTTP protocol specific**

8. **HttpServlet extends:**
   - a) Random class
   - b) GenericServlet
   - c) No class
   - d) Only Object
   - **Answer: b) GenericServlet**

## Servlet Lifecycle

9. **Servlet lifecycle methods:**
   - a) Single method
   - b) init(), service(), destroy()
   - c) Random methods
   - d) No methods
   - **Answer: b) init(), service(), destroy()**

10. **init() method:**
    - a) Random method
    - b) Initializes servlet (called once)
    - c) No purpose
    - d) Multiple calls
    - **Answer: b) Initializes servlet (called once)**

11. **service() method:**
    - a) Random method
    - b) Handles each request
    - c) No purpose
    - d) Only initialization
    - **Answer: b) Handles each request**

12. **destroy() method:**
    - a) Creates servlet
    - b) Cleanup before servlet removed
    - c) Random method
    - d) No cleanup
    - **Answer: b) Cleanup before servlet removed**

13. **Servlet instantiation:**
    - a) Multiple instances
    - b) Single instance typically
    - c) Random instances
    - d) No instantiation
    - **Answer: b) Single instance typically**

14. **init() called:**
    - a) Every request
    - b) Once when servlet first loaded
    - c) Random times
    - d) Never
    - **Answer: b) Once when servlet first loaded**

15. **service() called:**
    - a) Once
    - b) For each client request
    - c) Random times
    - d) Never
    - **Answer: b) For each client request**

16. **destroy() called:**
    - a) Every request
    - b) Before servlet unloaded
    - c) Random times
    - d) Never
    - **Answer: b) Before servlet unloaded**

## HttpServlet Methods

17. **doGet() method:**
    - a) Random method
    - b) Handles HTTP GET requests
    - c) No purpose
    - d) Only POST
    - **Answer: b) Handles HTTP GET requests**

18. **doPost() method:**
    - a) Random method
    - b) Handles HTTP POST requests
    - c) No purpose
    - d) Only GET
    - **Answer: b) Handles HTTP POST requests**

19. **doPut() method:**
    - a) Random method
    - b) Handles HTTP PUT requests
    - c) No purpose
    - d) Only GET
    - **Answer: b) Handles HTTP PUT requests**

20. **doDelete() method:**
    - a) Random method
    - b) Handles HTTP DELETE requests
    - c) No purpose
    - d) Only GET
    - **Answer: b) Handles HTTP DELETE requests**

21. **doHead() method:**
    - a) Random method
    - b) Handles HTTP HEAD requests
    - c) No purpose
    - d) Only GET
    - **Answer: b) Handles HTTP HEAD requests**

22. **service() in HttpServlet:**
    - a) Random method
    - b) Routes to appropriate doXXX() method
    - c) No routing
    - d) Only doGet
    - **Answer: b) Routes to appropriate doXXX() method**

## Request and Response

23. **HttpServletRequest:**
    - a) Random object
    - b) Represents client HTTP request
    - c) No representation
    - d) Only response
    - **Answer: b) Represents client HTTP request**

24. **HttpServletResponse:**
    - a) Random object
    - b) Represents servlet HTTP response
    - c) No representation
    - d) Only request
    - **Answer: b) Represents servlet HTTP response**

25. **getParameter() method:**
    - a) Random method
    - b) Retrieves request parameter value
    - c) No retrieval
    - d) Only set
    - **Answer: b) Retrieves request parameter value**

26. **getParameterValues():**
    - a) Single value
    - b) Returns array of parameter values
    - c) Random method
    - d) No values
    - **Answer: b) Returns array of parameter values**

27. **getParameterNames():**
    - a) Random method
    - b) Returns enumeration of parameter names
    - c) No names
    - d) Only values
    - **Answer: b) Returns enumeration of parameter names**

28. **getHeader() method:**
    - a) Random method
    - b) Retrieves request header value
    - c) No retrieval
    - d) Only parameter
    - **Answer: b) Retrieves request header value**

29. **getMethod() returns:**
    - a) Random value
    - b) HTTP method (GET, POST, etc.)
    - c) No value
    - d) Only parameter
    - **Answer: b) HTTP method (GET, POST, etc.)**

30. **getRequestURI():**
    - a) Random URI
    - b) Returns request URI
    - c) No URI
    - d) Only parameter
    - **Answer: b) Returns request URI**

31. **setContentType():**
    - a) Random method
    - b) Sets response content type
    - c) No setting
    - d) Only get
    - **Answer: b) Sets response content type**

32. **getWriter():**
    - a) Random method
    - b) Returns PrintWriter for text output
    - c) No writer
    - d) Only stream
    - **Answer: b) Returns PrintWriter for text output**

33. **getOutputStream():**
    - a) Random method
    - b) Returns ServletOutputStream for binary output
    - c) No stream
    - d) Only writer
    - **Answer: b) Returns ServletOutputStream for binary output**

34. **sendRedirect():**
    - a) Random method
    - b) Redirects to different URL
    - c) No redirect
    - d) Only forward
    - **Answer: b) Redirects to different URL**

35. **setStatus():**
    - a) Random method
    - b) Sets HTTP status code
    - c) No status
    - d) Only content
    - **Answer: b) Sets HTTP status code**

## ServletConfig and ServletContext

36. **ServletConfig:**
    - a) Random object
    - b) Servlet initialization parameters
    - c) No parameters
    - d) Only context
    - **Answer: b) Servlet initialization parameters**

37. **getServletConfig():**
    - a) Random method
    - b) Returns ServletConfig object
    - c) No return
    - d) Only context
    - **Answer: b) Returns ServletConfig object**

38. **ServletContext:**
    - a) Random object
    - b) Web application context (shared)
    - c) No context
    - d) Only config
    - **Answer: b) Web application context (shared)**

39. **getServletContext():**
    - a) Random method
    - b) Returns ServletContext object
    - c) No return
    - d) Only config
    - **Answer: b) Returns ServletContext object**

40. **getInitParameter():**
    - a) Random method
    - b) Gets initialization parameter
    - c) No parameter
    - d) Only set
    - **Answer: b) Gets initialization parameter**

41. **setAttribute():**
    - a) Random method
    - b) Stores attribute in scope
    - c) No storage
    - d) Only get
    - **Answer: b) Stores attribute in scope**

42. **getAttribute():**
    - a) Random method
    - b) Retrieves stored attribute
    - c) No retrieval
    - d) Only set
    - **Answer: b) Retrieves stored attribute**

## Request Dispatcher

43. **RequestDispatcher:**
    - a) Random object
    - b) Forwards/includes resources
    - c) No purpose
    - d) Only redirect
    - **Answer: b) Forwards/includes resources**

44. **forward() method:**
    - a) Random method
    - b) Forwards request to another resource
    - c) No forwarding
    - d) Only include
    - **Answer: b) Forwards request to another resource**

45. **include() method:**
    - a) Random method
    - b) Includes another resource's response
    - c) No inclusion
    - d) Only forward
    - **Answer: b) Includes another resource's response**

46. **forward() vs sendRedirect():**
    - a) Same behavior
    - b) forward() server-side, sendRedirect() client-side
    - c) Random difference
    - d) No difference
    - **Answer: b) forward() server-side, sendRedirect() client-side**

47. **getRequestDispatcher():**
    - a) Random method
    - b) Returns RequestDispatcher for resource
    - c) No return
    - d) Only forward
    - **Answer: b) Returns RequestDispatcher for resource**

## JSP Basics

48. **JSP stands for:**
    - a) Java Server Program
    - b) Java Server Pages
    - c) Java System Pages
    - d) Random term
    - **Answer: b) Java Server Pages**

49. **JSP is:**
    - a) Random technology
    - b) Server-side technology for dynamic pages
    - c) No technology
    - d) Client-side only
    - **Answer: b) Server-side technology for dynamic pages**

50. **JSP converted to:**
    - a) Random code
    - b) Servlet by container
    - c) No conversion
    - d) Only HTML
    - **Answer: b) Servlet by container**

51. **JSP lifecycle phases:**
    - a) Single phase
    - b) Translation, compilation, execution
    - c) Random phases
    - d) No phases
    - **Answer: b) Translation, compilation, execution**

52. **JSP file extension:**
    - a) .java
    - b) .jsp
    - c) Random extension
    - d) .html
    - **Answer: b) .jsp**

## JSP Scripting Elements

53. **JSP scripting elements:**
    - a) Single type
    - b) Scriptlet, expression, declaration
    - c) Random elements
    - d) No elements
    - **Answer: b) Scriptlet, expression, declaration**

54. **JSP scriptlet:**
    - a) Random syntax
    - b) &lt;% code %&gt;
    - c) No syntax
    - d) Only expression
    - **Answer: b) &lt;% code %&gt;**

55. **JSP expression:**
    - a) Random syntax
    - b) &lt;%= expression %&gt;
    - c) No syntax
    - d) Only scriptlet
    - **Answer: b) &lt;%= expression %&gt;**

56. **JSP declaration:**
    - a) Random syntax
    - b) &lt;%! declaration %&gt;
    - c) No syntax
    - d) Only scriptlet
    - **Answer: b) &lt;%! declaration %&gt;**

57. **Scriptlet contains:**
    - a) Random code
    - b) Java statements
    - c) No code
    - d) Only HTML
    - **Answer: b) Java statements**

58. **Expression evaluates to:**
    - a) Random value
    - b) String (printed to output)
    - c) No value
    - d) Only code
    - **Answer: b) String (printed to output)**

59. **Declaration defines:**
    - a) Random definition
    - b) Variables or methods
    - c) No definition
    - d) Only output
    - **Answer: b) Variables or methods**

## JSP Directives

60. **JSP directives:**
    - a) Single directive
    - b) page, include, taglib
    - c) Random directives
    - d) No directives
    - **Answer: b) page, include, taglib**

61. **JSP directive syntax:**
    - a) Random syntax
    - b) &lt;%@ directive attribute="value" %&gt;
    - c) No syntax
    - d) Only scriptlet
    - **Answer: b) &lt;%@ directive attribute="value" %&gt;**

62. **page directive:**
    - a) Random directive
    - b) Defines page-dependent attributes
    - c) No purpose
    - d) Only include
    - **Answer: b) Defines page-dependent attributes**

63. **include directive:**
    - a) Random directive
    - b) Includes file at translation time
    - c) No inclusion
    - d) Only page
    - **Answer: b) Includes file at translation time**

64. **taglib directive:**
    - a) Random directive
    - b) Declares tag library
    - c) No declaration
    - d) Only page
    - **Answer: b) Declares tag library**

65. **import attribute:**
    - a) Random attribute
    - b) Imports Java packages
    - c) No import
    - d) Only page
    - **Answer: b) Imports Java packages**

66. **contentType attribute:**
    - a) Random attribute
    - b) Sets response content type
    - c) No setting
    - d) Only import
    - **Answer: b) Sets response content type**

67. **errorPage attribute:**
    - a) Random attribute
    - b) Specifies error handling page
    - c) No handling
    - d) Only content
    - **Answer: b) Specifies error handling page**

68. **isErrorPage attribute:**
    - a) Random attribute
    - b) Marks page as error handler
    - c) No marking
    - d) Only error
    - **Answer: b) Marks page as error handler**

## JSP Implicit Objects

69. **JSP implicit objects:**
    - a) Random objects
    - b) Predefined objects available in JSP
    - c) No objects
    - d) Only custom
    - **Answer: b) Predefined objects available in JSP**

70. **request object:**
    - a) Random object
    - b) HttpServletRequest instance
    - c) No object
    - d) Only response
    - **Answer: b) HttpServletRequest instance**

71. **response object:**
    - a) Random object
    - b) HttpServletResponse instance
    - c) No object
    - d) Only request
    - **Answer: b) HttpServletResponse instance**

72. **out object:**
    - a) Random object
    - b) JspWriter for output
    - c) No object
    - d) Only request
    - **Answer: b) JspWriter for output**

73. **session object:**
    - a) Random object
    - b) HttpSession instance
    - c) No object
    - d) Only request
    - **Answer: b) HttpSession instance**

74. **application object:**
    - a) Random object
    - b) ServletContext instance
    - c) No object
    - d) Only session
    - **Answer: b) ServletContext instance**

75. **config object:**
    - a) Random object
    - b) ServletConfig instance
    - c) No object
    - d) Only context
    - **Answer: b) ServletConfig instance**

76. **pageContext object:**
    - a) Random object
    - b) PageContext instance (access all objects)
    - c) No object
    - d) Only page
    - **Answer: b) PageContext instance (access all objects)**

77. **page object:**
    - a) Random object
    - b) Current JSP instance (this)
    - c) No object
    - d) Only context
    - **Answer: b) Current JSP instance (this)**

78. **exception object:**
    - a) Random object
    - b) Exception in error pages
    - c) No object
    - d) Only page
    - **Answer: b) Exception in error pages**

## JSP Action Tags

79. **JSP action tags:**
    - a) Random tags
    - b) Predefined XML-style tags
    - c) No tags
    - d) Only scriptlet
    - **Answer: b) Predefined XML-style tags**

80. **&lt;jsp:include&gt;:**
    - a) Random tag
    - b) Includes resource at request time
    - c) No inclusion
    - d) Only translation
    - **Answer: b) Includes resource at request time**

81. **&lt;jsp:forward&gt;:**
    - a) Random tag
    - b) Forwards request to resource
    - c) No forwarding
    - d) Only include
    - **Answer: b) Forwards request to resource**

82. **&lt;jsp:useBean&gt;:**
    - a) Random tag
    - b) Instantiates/locates JavaBean
    - c) No bean
    - d) Only forward
    - **Answer: b) Instantiates/locates JavaBean**

83. **&lt;jsp:setProperty&gt;:**
    - a) Gets property
    - b) Sets bean property
    - c) Random tag
    - d) No setting
    - **Answer: b) Sets bean property**

84. **&lt;jsp:getProperty&gt;:**
    - a) Sets property
    - b) Gets bean property
    - c) Random tag
    - d) No getting
    - **Answer: b) Gets bean property**

85. **&lt;jsp:param&gt;:**
    - a) Random tag
    - b) Passes parameter to action
    - c) No parameter
    - d) Only bean
    - **Answer: b) Passes parameter to action**

## JSP vs Servlet

86. **JSP vs Servlet:**
    - a) Same technology
    - b) JSP for view, Servlet for logic
    - c) Random difference
    - d) No difference
    - **Answer: b) JSP for view, Servlet for logic**

87. **JSP syntax:**
    - a) Java code
    - b) HTML-like with embedded Java
    - c) Random syntax
    - d) Only Java
    - **Answer: b) HTML-like with embedded Java**

88. **Servlet syntax:**
    - a) HTML-like
    - b) Pure Java code
    - c) Random syntax
    - d) Only HTML
    - **Answer: b) Pure Java code**

89. **JSP compilation:**
    - a) Manual
    - b) Automatic by container
    - c) Random compilation
    - d) No compilation
    - **Answer: b) Automatic by container**

90. **MVC pattern:**
    - a) Random pattern
    - b) Model (beans), View (JSP), Controller (servlet)
    - c) No pattern
    - d) Only one component
    - **Answer: b) Model (beans), View (JSP), Controller (servlet)**
