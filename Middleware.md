## Documentation 
* https://nuxt.com/docs/guide/directory-structure/middleware
* https://medium.com/better-programming/redux-middleware-in-depth-write-custom-redux-middleware-4f02e2497cd6
* https://designingforscale.com/understanding-redux-middleware-and-writing-custom-ones/x
* https://medium.com/@ethan.reid.roberts/stuck-in-the-middleware-with-you-c667acb01fc
* https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integration_patterns_and_practices/integ_pat_middleware_definitions.htm
* https://symfony.com/doc/current/DoctrineBundle/middlewares.html
* https://docs.djangoproject.com/en/5.1/topics/http/middleware/
* https://flask.palletsprojects.com/en/stable/lifecycle/#middleware

## Documentation Automation

```
rule_based_ai_enhancements:
  - rule_type: "Conditional Status Changes"
    jira_api_method: "POST /rest/api/3/issue/{issueIdOrKey}/transitions"
    asana_api_method: "PUT /tasks/{task_gid}"
    google_calendar_api_method: "PATCH /calendars/{calendarId}/events/{eventId}"
    slack_api_method: "POST /chat.update"

  - rule_type: "Priority-Based Routing"
    jira_api_method: "PUT /rest/api/3/issue/{issueIdOrKey}"
    asana_api_method: "PUT /tasks/{task_gid}"
    google_calendar_api_method: "PATCH /calendars/{calendarId}/events/{eventId}"
    slack_api_method: "POST /reactions.add"

  - rule_type: "Time-Based Updates"
    jira_api_method: "GET /rest/api/3/search?jql=updated < timeFrame"
    asana_api_method: "GET /tasks?completed_since=<timestamp>"
    google_calendar_api_method: "GET /calendars/{calendarId}/events?timeMax=<timestamp>"
    slack_api_method: "POST /reminders.add"

  - rule_type: "Dependency Checks"
    jira_api_method: "GET /rest/api/3/issue/{issueIdOrKey}/links"
    asana_api_method: "GET /tasks/{task_gid}/dependents"
    google_calendar_api_method: "N/A (Requires event metadata tracking)"
    slack_api_method: "POST /files.upload"

  - rule_type: "Custom Field Evaluations"
    jira_api_method: "GET /rest/api/3/issue/{issueIdOrKey}"
    asana_api_method: "GET /tasks/{task_gid}"
    google_calendar_api_method: "GET /calendars/{calendarId}/events"
    slack_api_method: "POST /views.open"

  - rule_type: "Rule-Based Escalations"
    jira_api_method: "POST /rest/api/3/issue/{issueIdOrKey}/comment"
    asana_api_method: "POST /tasks/{task_gid}/stories"
    google_calendar_api_method: "POST /calendars/{calendarId}/events"
    slack_api_method: "POST /chat.postMessage"
```

## Documentation Tooling
```
WSO2 API Manager:
  Description: 
    - An open-source API management solution with enterprise support
    - Provides API publishing, governance, and analytics
  Features:
    - Supports REST API visualization and documentation
    - Includes API security, throttling, and monetization
    - Offers integration with identity management solutions
  Accessibility:
    - Available as an open-source edition and a commercial enterprise version
    - Web-based interface with extensive customization options
  URLs:
    Documentation: [WSO2 API Manager Docs](https://wso2.com/library/blogs/wso2-api-manager-march-2025-release/)
    API Reference: [WSO2 API Manager API](https://apim.docs.wso2.com/en/latest/get-started/about-this-release/)
    YouTube: [WSO2 API Manager Overview](https://www.youtube.com/watch?v=JejVjoaAc38)
  License:
    Open Source: Apache 2.0
    Commercial: WSO2 Enterprise API Manager
  Release Dates:
    Initial Release: 2012
    Most Recent Release: March 2025

Python Alternatives:
  1. Swagger UI:
    Description: 
      - Interactive API documentation and visualization tool
      - Generates UI from OpenAPI specifications
    Features:
      - Live API testing within the UI
      - Supports RESTful API visualization
      - Customizable themes and layouts
    Accessibility:
      - Open-source and widely adopted
      - Works with Flask, FastAPI, and Django REST Framework
    URLs:
      Documentation: [Swagger UI Docs](https://swagger.io/docs/)
      API Reference: [Swagger API](https://swagger.io/specification/)
      YouTube: [Swagger UI Tutorial](https://www.youtube.com/watch?v=NLJERucsLRc)
    License:
      Open Source: Apache 2.0
      Commercial: Available via SwaggerHub
    Release Dates:
      Initial Release: 2010
      Most Recent Release: May 2025

  2. Redoc:
    Description: 
      - A modern API documentation tool with a clean UI
      - Parses OpenAPI specs for structured visualization
    Features:
      - Fully responsive UI with search capabilities
      - Supports deep linking for easy navigation
      - Customizable branding and themes
    Accessibility:
      - Open-source and optimized for API documentation
      - Works with Python-based REST APIs
    URLs:
      Documentation: [Redoc Docs](https://redocly.com/docs/)
      API Reference: [Redoc API](https://redocly.com/docs/api/)
      YouTube: [Redoc API Docs](https://www.youtube.com/watch?v=sesl903WOA4)
    License:
      Open Source: MIT
      Commercial: Redocly Enterprise
    Release Dates:
      Initial Release: 2017
      Most Recent Release: April 2025

  3. HTTPie:
    Description: 
      - A user-friendly command-line tool for API testing
      - Provides structured and colorized output for better readability
    Features:
      - Supports REST API requests with intuitive syntax
      - Built-in JSON formatting and syntax highlighting
      - Works with HTTP and HTTPS protocols
    Accessibility:
      - Open-source and widely adopted
      - CLI-based with optional GUI integrations
    URLs:
      Documentation: [HTTPie Docs](https://httpie.io/docs/)
      API Reference: [HTTPie API](https://httpie.io/)
      YouTube: [HTTPie API Client Demo](https://www.youtube.com/watch?v=Fbzmi1Q5hQU)
    License:
      Open Source: Apache 2.0
      Commercial: Available via HTTPie for Teams
    Release Dates:
      Initial Release: 2012
      Most Recent Release: November 2024
```

## Context Providers
* https://stackoverflow.com/questions/30487553/spring-boot-inject-a-custom-context-path
* https://drupal.stackexchange.com/questions/283983/how-to-create-a-custom-context-by-using-drupals-context-api
* https://medium.com/palo-alto-networks-cortex-dev/angulars-dependency-injection-system-and-how-to-use-it-470c3e3e9be1