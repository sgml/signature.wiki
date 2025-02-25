## Install

```
npm install --save-dev vitest @vitest/ui @vitejs/plugin-vue
```

## Debug Mode and Breakpoint Troubleshooting
Use `vite --debug`

Use `npx vitest --reporter=verbose` for verbose reporting

Use `npx vitest --inspect-brk` for breakpoint debugging

## Command Line
Use the following command to run vitest: `npx vitest --config $VITEST_CONFIG ./tests/env-check.test.js`

## Config File
Use the following as a baseline config file for Vue:
```
import { defineConfig } from 'vitest/config';
import vue from '@vitejs/plugin-vue2'

export default defineConfig({
  plugins: [vue()],
  test: {
    globals: true,
    environment: 'node', // or 'node' based on your needs
    setupFiles: '/home/think/setupTests.ts', // adjust this if you have a setup file
    include: ['**/*.test.ts', '**/*.spec.js'],
  },
});
```

OR for Vue3:

```
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { configDefaults } from 'vitest/config'

export default defineConfig({
  plugins: [vue()],
  test: {
    // vitest options
    globals: true,
    environment: 'jsdom',
    ...configDefaults,
  },
})
```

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