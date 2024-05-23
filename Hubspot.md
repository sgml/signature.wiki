## Imports
* https://developers.hubspot.com/docs/api/crm/imports#endpoint?spec=POST-/crm/v3/imports/
* https://community.hubspot.com/t5/APIs-Integrations/Bulk-Import-Date-Format-Problem/td-p/419793
* https://community.hubspot.com/t5/APIs-Integrations/Bulk-Import-CRM-Data-help/m-p/355354
* https://knowledge.hubspot.com/crm-setup/troubleshoot-import-errors

##  Blogs
* https://developers.hubspot.com/blog/coding-for-marketers-your-guide-to-coding-on-hubspots-cms-hub

## Idioms
### Legacy Contacts API
* set both the formSubmissionMode=none and the showListMemberships=false URL params to minimize the signal/noise ratio in the API response
* set the propertyMode=value_only URL param to only return the current property value; unset it to return the history of the property over time
### V3 Search API
* The token search filters only accept alphanumeric values, which is different from the Hubspot GUI, which accepts all characters