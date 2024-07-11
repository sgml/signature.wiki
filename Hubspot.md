## Imports
* https://developers.hubspot.com/docs/api/crm/imports#endpoint?spec=POST-/crm/v3/imports/
* https://community.hubspot.com/t5/APIs-Integrations/Bulk-Import-Date-Format-Problem/td-p/419793
* https://community.hubspot.com/t5/APIs-Integrations/Bulk-Import-CRM-Data-help/m-p/355354
* https://knowledge.hubspot.com/crm-setup/troubleshoot-import-errors

## Custom Objects
* https://www.hq-digital.com/blog/custom-associations-between-native-hubspot-objects
* https://developers.hubspot.com/beta-docs/guides/api/crm/objects/custom-objects?uuid=e74719b8-a4d7-4485-a9a2-2edd5025a077
* https://developers.hubspot.com/beta-docs/reference/api/crm/associations/association-details/v3

##  Blogs
* https://developers.hubspot.com/blog/coding-for-marketers-your-guide-to-coding-on-hubspots-cms-hub

## Idioms
### Legacy Contacts API
* set both the formSubmissionMode=none and the showListMemberships=false URL params to minimize the signal/noise ratio in the API response
* set the propertyMode=value_only URL param to only return the current property value; unset it to return the history of the property over time
### V3 Search API
* The token search filters only accept alphanumeric values, which is different from the Hubspot GUI, which accepts all characters