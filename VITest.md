## Command Line
Use the following command to run vitest: `npx vitest --config $VITEST_CONFIG ./tests/env-check.test.js`

## Boilerplate Sanity Test
Use the following tests to check parsers:
### Vue
```
import { expect, test } from 'vitest'
import { mount } from '@vue/test-utils'
import MyComponent from './MyComponent.vue'

test('Vue2 parser works', async () => {
  const wrapper = mount(MyComponent)
  const h1 = wrapper.find('h1')
  expect(h1.text()).toBe('Hello, Vue2!')
})
```