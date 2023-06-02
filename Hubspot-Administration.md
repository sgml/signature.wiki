## Usings Dynamic Lists to create Static Lists
* Create a Workflow
* Use a Dynamic List
* Filter by the First Letter of the First Name
* Repeat for A-Z to create 26 Static Lists which are updated via each Workflow
 
## List Filters
* Marketing contact status source name is one of
  * User Set
  * Initial State
  * Contact Import

* Marketing contact status source type is either:
  * A user who set up the contact manually
  * An import file used to create the contact programmatically

* Marketing contact status is either:
  * Marketing contact (can be contacted in bulk messages)
  * Non-marketing contact (can only be contacted via individual messages)

User created contacts have less precedence than imported contacts, since imports are sure to have more data