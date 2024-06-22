## Using Dynamic Lists to create Static Lists
* Create a Workflow
* Use a Dynamic List
* Filter by the First Letter of the First Name
* Repeat for A-Z to create 26 Static Lists which are updated via each Workflow
 
## List Filters
* `Message Sent Status` is only set for members who have received an SMS via [Sakari](https://www.youtube.com/watch?v=GSfzlyZ9BWM)
* `Marketing Contact Status Source Name` is one of
  * User Set
  * Initial State
  * Contact Import

* `Marketing Contact Status Source Type` is either:
  * A user who set up the contact manually
  * An import file used to create the contact programmatically

## Marketing Contact Status
`Marketing Contact Status` is either:

  * Marketing contact (can be contacted in bulk messages)
  * Non-marketing contact (can only be contacted via individual messages)

## has never been any of
* `has never been any of` is a generic filter which can be used to filter members who have never had:
  * a marketing status of `Marketing contact`
  * a marketing contact status source name of `User Set`
  * a message sent status of a-z

To set the marketing contact status in bulk, create a workflow and do the following:
* create a filter
* generate a list
* add an action
* add an action
* select the Set marketing contact status action
* click the Value dropdown menu
* select the value, either marketing or non-marketing
* click save


## References
* [Workflows FAQ](https://knowledge.hubspot.com/workflows/workflows-faq)
* [List Criteria](https://knowledge.hubspot.com/lists/determine-your-list-criteria)
* [Sakari Status Codes](https://support.sakari.io/hc/en-us/articles/360038858932-Message-Status-Types-and-Error-Codes)
* [API Catalog](https://api.hubspot.com/api-catalog-public/v1/apis)
* [Hubspot OpenAPI Specifications](https://community.hubspot.com/t5/APIs-Integrations/OPEN-API-Specification-URL-is-fix-with-pattern-or-not/m-p/589537#M51416)
* [How to Analyze your Marketing in Hubspot](https://cdn2.hubspot.net/hub/137828/file-2214349499-pdf/how_to_analyze_your_marketing_in_hubspot.pdf?t=1420479859718)