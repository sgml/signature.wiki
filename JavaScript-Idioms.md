## Patterns

try { set loading boolean to true, fetch data, set state } 
catch { throw errors } 
finally { reset loading boolean to false }

## Linting

Run linting on each file before you commit it

## Comments

Add logging to every variable

Point out code which has complex conditional logic or regex patterns for in-depth commenting

## Defensive Coding

Use a dictionary to store a primary and secondary value for every constant since the value itself cannot change, but its children can:

<pre>
  function bindingData() {
        const data = {}
        if (this.foo?.data?.length) {
            data.primary = this.foo.data
            } else {
               data.secondary = []
            }
 
            return data?.primary || data?.secondary
        }
</pre>

Use optional chaining to do existence checking when referencing nested data

<pre>
        if (variables?.txa?.searchTerm) {

            const response = await this.$axios.$post('/GRAPHQL_URL/', {

            query,

            variables,

            })
</pre>

## Single Responsibility

Use dedicated functions instead of mixing templates with logic via inline ternary statements

## Simple Logic

Avoid ternary statements ?: as well as inline conditional expressions using `&&` and `||`. 

Use try/catch/finally logic for code consistency, clarity and simplicity.

## Simple Traceability 

Use DOM event handlers instead of components for form controls (no button components please)

## Testability

Add IDs and template refs for all buttons that handle events for testability and use the name of the method which handles the event as the value of the ID for ease of use

## Debugging

Use dev-mode to render reactive data in the UI for debugging purposes: https://github.com/fii-org/shared.web.vue.components/commit/6e0e5a51ca72235b81146ce4c86067e53a054cc9

Use the template output {{ }} to print values that need to be debugged. Wrap them in a div with an ID of hidden to make them easy to find via XPath in the developer tools

## Mockups

Use web based editors to mockup things quickly:

Vue: https://www.tutorialspoint.com/online_vuejs_editor.php

Ember: https://ember-twiddle.com/

Buefy: https://codepen.io/tag/buefy

Bulma: https://codepen.io/tag/bulma

Tailwind: https://codepen.io/topic/tailwind/picks


References
[Vue Template Refs](https://vuejs.org/guide/essentials/template-refs.html#function-refs)