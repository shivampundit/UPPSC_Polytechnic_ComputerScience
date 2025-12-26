# Chapter 06: Session Tracking and Cookies - MCQs

## Session Management Basics

1. **Session management:**
   - a) Random concept
   - b) Maintaining user state across requests
   - c) No management
   - d) Only request
   - **Answer: b) Maintaining user state across requests**

2. **HTTP is:**
   - a) Stateful
   - b) Stateless protocol
   - c) Random protocol
   - d) Session-aware
   - **Answer: b) Stateless protocol**

3. **Session tracking needed because:**
   - a) HTTP is stateful
   - b) HTTP doesn't maintain state
   - c) Random reason
   - d) No reason
   - **Answer: b) HTTP doesn't maintain state**

4. **Session tracking techniques:**
   - a) Single technique
   - b) Cookies, URL rewriting, hidden fields, HttpSession
   - c) Random techniques
   - d) No techniques
   - **Answer: b) Cookies, URL rewriting, hidden fields, HttpSession**

5. **Session object stores:**
   - a) Random data
   - b) User-specific data across requests
   - c) No data
   - d) Only cookies
   - **Answer: b) User-specific data across requests**

## Cookies

6. **Cookie is:**
   - a) Random object
   - b) Small data file stored on client
   - c) No file
   - d) Server-side only
   - **Answer: b) Small data file stored on client**

7. **Cookie class package:**
   - a) Random package
   - b) javax.servlet.http
   - c) No package
   - d) Only java.io
   - **Answer: b) javax.servlet.http**

8. **Creating cookie:**
   - a) Random creation
   - b) new Cookie(name, value)
   - c) No creation
   - d) Only get
   - **Answer: b) new Cookie(name, value)**

9. **addCookie() method:**
   - a) Random method
   - b) Adds cookie to response
   - c) No addition
   - d) Only get
   - **Answer: b) Adds cookie to response**

10. **getCookies() method:**
    - a) Single cookie
    - b) Returns array of cookies
    - c) Random method
    - d) No cookies
    - **Answer: b) Returns array of cookies**

11. **getName() method:**
    - a) Random method
    - b) Returns cookie name
    - c) No return
    - d) Only value
    - **Answer: b) Returns cookie name**

12. **getValue() method:**
    - a) Random method
    - b) Returns cookie value
    - c) No return
    - d) Only name
    - **Answer: b) Returns cookie value**

13. **setValue() method:**
    - a) Gets value
    - b) Sets cookie value
    - c) Random method
    - d) No setting
    - **Answer: b) Sets cookie value**

14. **setMaxAge() method:**
    - a) Random method
    - b) Sets cookie expiration time (seconds)
    - c) No setting
    - d) Only name
    - **Answer: b) Sets cookie expiration time (seconds)**

15. **getMaxAge() method:**
    - a) Random method
    - b) Returns cookie expiration time
    - c) No return
    - d) Only set
    - **Answer: b) Returns cookie expiration time**

16. **Cookie max age -1:**
    - a) Expired
    - b) Session cookie (deleted when browser closes)
    - c) Random age
    - d) Permanent
    - **Answer: b) Session cookie (deleted when browser closes)**

17. **Cookie max age 0:**
    - a) Session cookie
    - b) Deletes cookie immediately
    - c) Random age
    - d) Permanent
    - **Answer: b) Deletes cookie immediately**

18. **setDomain() method:**
    - a) Random method
    - b) Sets cookie domain
    - c) No setting
    - d) Only path
    - **Answer: b) Sets cookie domain**

19. **setPath() method:**
    - a) Random method
    - b) Sets cookie path
    - c) No setting
    - d) Only domain
    - **Answer: b) Sets cookie path**

20. **setSecure() method:**
    - a) Random method
    - b) Sets cookie to HTTPS only
    - c) No setting
    - d) Only HTTP
    - **Answer: b) Sets cookie to HTTPS only**

21. **Cookie limitations:**
    - a) Unlimited
    - b) Size limit (~4KB), can be disabled
    - c) Random limitations
    - d) No limitations
    - **Answer: b) Size limit (~4KB), can be disabled**

22. **Persistent cookie:**
    - a) Random cookie
    - b) Stored on disk (has expiration)
    - c) No storage
    - d) Session only
    - **Answer: b) Stored on disk (has expiration)**

23. **Session cookie:**
    - a) Persistent
    - b) Temporary (deleted when browser closes)
    - c) Random cookie
    - d) Permanent
    - **Answer: b) Temporary (deleted when browser closes)**

## HttpSession

24. **HttpSession interface:**
    - a) Random interface
    - b) Manages user session data
    - c) No management
    - d) Only cookies
    - **Answer: b) Manages user session data**

25. **getSession() method:**
    - a) Random method
    - b) Returns HttpSession object
    - c) No return
    - d) Only create
    - **Answer: b) Returns HttpSession object**

26. **getSession(true):**
    - a) No creation
    - b) Creates new session if none exists
    - c) Random behavior
    - d) Only get
    - **Answer: b) Creates new session if none exists**

27. **getSession(false):**
    - a) Creates session
    - b) Returns null if no session exists
    - c) Random behavior
    - d) Always creates
    - **Answer: b) Returns null if no session exists**

28. **setAttribute() in session:**
    - a) Random method
    - b) Stores attribute in session
    - c) No storage
    - d) Only get
    - **Answer: b) Stores attribute in session**

29. **getAttribute() in session:**
    - a) Random method
    - b) Retrieves session attribute
    - c) No retrieval
    - d) Only set
    - **Answer: b) Retrieves session attribute**

30. **removeAttribute() in session:**
    - a) Random method
    - b) Removes session attribute
    - c) No removal
    - d) Only get
    - **Answer: b) Removes session attribute**

31. **getAttributeNames():**
    - a) Random method
    - b) Returns enumeration of attribute names
    - c) No names
    - d) Only values
    - **Answer: b) Returns enumeration of attribute names**

32. **invalidate() method:**
    - a) Creates session
    - b) Invalidates/destroys session
    - c) Random method
    - d) No effect
    - **Answer: b) Invalidates/destroys session**

33. **isNew() method:**
    - a) Random method
    - b) Checks if session is new
    - c) No check
    - d) Only old
    - **Answer: b) Checks if session is new**

34. **getId() method:**
    - a) Random method
    - b) Returns session ID
    - c) No return
    - d) Only name
    - **Answer: b) Returns session ID**

35. **getCreationTime():**
    - a) Random method
    - b) Returns session creation time
    - c) No return
    - d) Only access
    - **Answer: b) Returns session creation time**

36. **getLastAccessedTime():**
    - a) Random method
    - b) Returns last client request time
    - c) No return
    - d) Only creation
    - **Answer: b) Returns last client request time**

37. **setMaxInactiveInterval():**
    - a) Random method
    - b) Sets session timeout (seconds)
    - c) No setting
    - d) Only get
    - **Answer: b) Sets session timeout (seconds)**

38. **getMaxInactiveInterval():**
    - a) Random method
    - b) Returns session timeout
    - c) No return
    - d) Only set
    - **Answer: b) Returns session timeout**

39. **Session stored on:**
    - a) Client side
    - b) Server side
    - c) Random location
    - d) No storage
    - **Answer: b) Server side**

40. **Session ID passed via:**
    - a) Random method
    - b) Cookie or URL rewriting
    - c) No passing
    - d) Only cookie
    - **Answer: b) Cookie or URL rewriting**

## URL Rewriting

41. **URL rewriting:**
    - a) Random technique
    - b) Appends session ID to URL
    - c) No appending
    - d) Only cookies
    - **Answer: b) Appends session ID to URL**

42. **URL rewriting used when:**
    - a) Cookies enabled
    - b) Cookies disabled
    - c) Random time
    - d) Never
    - **Answer: b) Cookies disabled**

43. **encodeURL() method:**
    - a) Random method
    - b) Encodes URL with session ID
    - c) No encoding
    - d) Only decode
    - **Answer: b) Encodes URL with session ID**

44. **encodeRedirectURL():**
    - a) Random method
    - b) Encodes redirect URL with session ID
    - c) No encoding
    - d) Only normal URL
    - **Answer: b) Encodes redirect URL with session ID**

45. **URL rewriting format:**
    - a) Random format
    - b) url;jsessionid=sessionID
    - c) No format
    - d) Only cookie
    - **Answer: b) url;jsessionid=sessionID**

46. **URL rewriting disadvantage:**
    - a) Secure
    - b) Session ID exposed in URL
    - c) Random disadvantage
    - d) No disadvantage
    - **Answer: b) Session ID exposed in URL**

47. **URL rewriting advantage:**
    - a) Random advantage
    - b) Works when cookies disabled
    - c) No advantage
    - d) Only cookies
    - **Answer: b) Works when cookies disabled**

## Hidden Form Fields

48. **Hidden form field:**
    - a) Random field
    - b) &lt;input type="hidden"&gt;
    - c) No field
    - d) Visible field
    - **Answer: b) &lt;input type="hidden"&gt;**

49. **Hidden field used for:**
    - a) Random purpose
    - b) Passing data between requests
    - c) No purpose
    - d) Only display
    - **Answer: b) Passing data between requests**

50. **Hidden field visible:**
    - a) On page
    - b) In HTML source only
    - c) Random visibility
    - d) Nowhere
    - **Answer: b) In HTML source only**

51. **Hidden field limitation:**
    - a) Server-side only
    - b) Only works with forms
    - c) Random limitation
    - d) No limitation
    - **Answer: b) Only works with forms**

52. **Hidden field advantage:**
    - a) Random advantage
    - b) Simple, no cookies needed
    - c) No advantage
    - d) Only cookies
    - **Answer: b) Simple, no cookies needed**

53. **Hidden field disadvantage:**
    - a) Secure
    - b) Data visible in source, not secure
    - c) Random disadvantage
    - d) No disadvantage
    - **Answer: b) Data visible in source, not secure**

## Session Tracking Comparison

54. **Cookies stored on:**
    - a) Server
    - b) Client browser
    - c) Random location
    - d) No storage
    - **Answer: b) Client browser**

55. **HttpSession data stored on:**
    - a) Client
    - b) Server
    - c) Random location
    - d) No storage
    - **Answer: b) Server**

56. **Most secure session tracking:**
    - a) Cookies
    - b) HttpSession (server-side)
    - c) Random method
    - d) Hidden fields
    - **Answer: b) HttpSession (server-side)**

57. **Session tracking without cookies:**
    - a) Impossible
    - b) URL rewriting or hidden fields
    - c) Random method
    - d) No alternative
    - **Answer: b) URL rewriting or hidden fields**

58. **Cookie size limit:**
    - a) Unlimited
    - b) ~4KB per cookie
    - c) Random limit
    - d) No limit
    - **Answer: b) ~4KB per cookie**

59. **HttpSession size limit:**
    - a) 4KB
    - b) Depends on server memory
    - c) Random limit
    - d) No storage
    - **Answer: b) Depends on server memory**

60. **Cookies work with:**
    - a) Single request
    - b) Multiple requests/sessions
    - c) Random requests
    - d) No requests
    - **Answer: b) Multiple requests/sessions**

## Session Listeners

61. **HttpSessionListener:**
    - a) Random listener
    - b) Notified when session created/destroyed
    - c) No notification
    - d) Only cookie
    - **Answer: b) Notified when session created/destroyed**

62. **sessionCreated() method:**
    - a) Random method
    - b) Called when session created
    - c) No call
    - d) Only destroy
    - **Answer: b) Called when session created**

63. **sessionDestroyed() method:**
    - a) Random method
    - b) Called when session destroyed
    - c) No call
    - d) Only create
    - **Answer: b) Called when session destroyed**

64. **HttpSessionAttributeListener:**
    - a) Random listener
    - b) Notified when attributes added/removed/replaced
    - c) No notification
    - d) Only session
    - **Answer: b) Notified when attributes added/removed/replaced**

65. **attributeAdded() method:**
    - a) Random method
    - b) Called when attribute added
    - c) No call
    - d) Only remove
    - **Answer: b) Called when attribute added**

66. **attributeRemoved() method:**
    - a) Random method
    - b) Called when attribute removed
    - c) No call
    - d) Only add
    - **Answer: b) Called when attribute removed**

67. **attributeReplaced() method:**
    - a) Random method
    - b) Called when attribute replaced
    - c) No call
    - d) Only add
    - **Answer: b) Called when attribute replaced**

68. **HttpSessionBindingListener:**
    - a) Random listener
    - b) Notifies object when bound/unbound from session
    - c) No notification
    - d) Only session
    - **Answer: b) Notifies object when bound/unbound from session**

69. **valueBound() method:**
    - a) Random method
    - b) Called when object bound to session
    - c) No call
    - d) Only unbound
    - **Answer: b) Called when object bound to session**

70. **valueUnbound() method:**
    - a) Random method
    - b) Called when object unbound from session
    - c) No call
    - d) Only bound
    - **Answer: b) Called when object unbound from session**

## Session Security

71. **Session hijacking:**
    - a) Random attack
    - b) Stealing session ID to impersonate user
    - c) No attack
    - d) Only cookie
    - **Answer: b) Stealing session ID to impersonate user**

72. **Session fixation:**
    - a) Random attack
    - b) Forcing user to use known session ID
    - c) No attack
    - d) Only hijack
    - **Answer: b) Forcing user to use known session ID**

73. **Prevent session hijacking:**
    - a) Random method
    - b) Use HTTPS, regenerate session ID
    - c) No prevention
    - d) Only HTTP
    - **Answer: b) Use HTTPS, regenerate session ID**

74. **HttpOnly cookie flag:**
    - a) Random flag
    - b) Prevents JavaScript access to cookie
    - c) No prevention
    - d) Only HTTP access
    - **Answer: b) Prevents JavaScript access to cookie**

75. **Secure cookie flag:**
    - a) Random flag
    - b) Sends cookie only over HTTPS
    - c) No security
    - d) Only HTTP
    - **Answer: b) Sends cookie only over HTTPS**

76. **Session timeout purpose:**
    - a) Random purpose
    - b) Automatic logout after inactivity
    - c) No purpose
    - d) Only login
    - **Answer: b) Automatic logout after inactivity**

77. **Session regeneration:**
    - a) Random concept
    - b) Creating new session ID after login
    - c) No regeneration
    - d) Same ID
    - **Answer: b) Creating new session ID after login**

78. **Session storage best practice:**
    - a) Client-side
    - b) Server-side with secure transmission
    - c) Random storage
    - d) No storage
    - **Answer: b) Server-side with secure transmission**

## Authentication and Authorization

79. **Authentication:**
    - a) Random concept
    - b) Verifying user identity
    - c) No verification
    - d) Only authorization
    - **Answer: b) Verifying user identity**

80. **Authorization:**
    - a) Random concept
    - b) Checking user permissions
    - c) No checking
    - d) Only authentication
    - **Answer: b) Checking user permissions**

81. **Login session typically stores:**
    - a) Random data
    - b) User ID, username, roles
    - c) No data
    - d) Only cookies
    - **Answer: b) User ID, username, roles**

82. **Logout should:**
    - a) Keep session
    - b) Invalidate session
    - c) Random action
    - d) No action
    - **Answer: b) Invalidate session**

83. **Remember me feature uses:**
    - a) Session only
    - b) Persistent cookie
    - c) Random method
    - d) No feature
    - **Answer: b) Persistent cookie**

## Session Management Best Practices

84. **Session data should be:**
    - a) Unlimited
    - b) Minimal and necessary only
    - c) Random data
    - d) Everything
    - **Answer: b) Minimal and necessary only**

85. **Sensitive data in session:**
    - a) Always store
    - b) Avoid storing passwords, card numbers
    - c) Random data
    - d) No restriction
    - **Answer: b) Avoid storing passwords, card numbers**

86. **Session cleanup:**
    - a) Manual only
    - b) Automatic timeout and explicit invalidation
    - c) Random cleanup
    - d) No cleanup
    - **Answer: b) Automatic timeout and explicit invalidation**

87. **Session ID should be:**
    - a) Predictable
    - b) Random and unpredictable
    - c) Sequential
    - d) Fixed
    - **Answer: b) Random and unpredictable**

88. **Session in load-balanced environment:**
    - a) Random handling
    - b) Session replication or sticky sessions
    - c) No handling
    - d) Single server only
    - **Answer: b) Session replication or sticky sessions**

89. **Session persistence:**
    - a) Memory only
    - b) Can be stored in database/cache
    - c) Random storage
    - d) No persistence
    - **Answer: b) Can be stored in database/cache**

90. **Session monitoring:**
    - a) Not needed
    - b) Track active sessions, detect anomalies
    - c) Random monitoring
    - d) No tracking
    - **Answer: b) Track active sessions, detect anomalies**
