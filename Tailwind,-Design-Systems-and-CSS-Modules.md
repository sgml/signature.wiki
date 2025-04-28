## TailWind
* https://chromewebstore.google.com/detail/windy/fjidjgneljagnakdcijilikbmgoajeln/related
* https://lifedev-solutions.blogspot.com/2024/08/tailwind-and-flowbite-in-liferay.html
* https://strapi.io/blog/replace-complex-media-queries-with-tailwind-container-queries
* https://www.shortcutfoo.com/app/dojos/tailwind-grid/cheatsheet
* https://daisyui.com/components/toast/
* https://www.techstackk.com/programming/tailwindcss/uninstall-tailwind-css?pid=15
* https://www.youtube.com/watch?v=ghTye3xozOE

## Design Systems
* http://styleguides.io/examples
* https://assertible.com/blog/creating-email-templates-with-react-components
* http://engineering.liefery.com/2018/06/27/overriding-styles-with-CSS-modules.html
* https://docs.electrode.io/introduction/electrode-application/whats-inside
* https://news.ycombinator.com/item?id=11856761
* https://www.frontendhandbook.com/tools/css.html
* https://assertible.com/blog/creating-email-templates-with-react-components
* https://survivejs.com/webpack/appendices/css-modules/

## CSS Modules
### Loading from a CDN
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tailwind CSS Example</title>
    <!-- Load Tailwind CSS from CDN -->
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <!-- Load Tailwind CSS Themer from CDN -->
    <script src="https://cdn.jsdelivr.net/npm/tailwindcss-themer@1.0.4/dist/tailwindcss-themer.min.js"></script>
</head>
<body>
    <div class="p-6 bg-blue-500 text-white">
        <h1 class="text-2xl">Hello, Tailwind CSS!</h1>
        <p>Welcome to your themed webpage.</p>
    </div>
    <script>
        // Initialize Tailwind CSS Themer
        const themes = {
            default: {
                colors: {
                    primary: '#1da1f2',
                    secondary: '#14171a',
                },
            },
            dark: {
                colors: {
                    primary: '#ffffff',
                    secondary: '#000000',
                },
            },
        };

        tailwindCSSThemer(themes);
    </script>
</body>
</html>
```

## Plugin
### Code
```
// tailwindcss-bulma-plugin.js

const plugin = require('tailwindcss/plugin');

module.exports = plugin(function({ addUtilities }) {
  addUtilities({
    '.is-primary': {
      '@apply bg-blue-500 text-white': {}
    },
    '.is-link': {
      '@apply bg-blue-300 text-white': {}
    },
    '.is-info': {
      '@apply bg-teal-300 text-white': {}
    },
    '.is-success': {
      '@apply bg-green-500 text-white': {}
    },
    '.is-warning': {
      '@apply bg-yellow-500 text-white': {}
    },
    '.is-danger': {
      '@apply bg-red-500 text-white': {}
    },
    '.is-small': {
      '@apply text-sm': {}
    },
    '.is-medium': {
      '@apply text-base': {}
    },
    '.is-large': {
      '@apply text-lg': {}
    },
    '.button': {
      '@apply py-2 px-4 font-semibold rounded-lg shadow-md': {}
    },
    '.container': {
      '@apply mx-auto max-w-screen-lg': {}
    },
    '.columns': {
      '@apply flex flex-wrap -mx-4': {}
    },
    '.column': {
      '@apply flex-1 px-4': {}
    },
    '.navbar': {
      '@apply flex items-center justify-between p-4 bg-gray-800 text-white': {}
    },
    '.navbar-item': {
      '@apply px-4 py-2 hover:bg-gray-700': {}
    },
    '.navbar-burger': {
      '@apply block lg:hidden p-4': {}
    },
    '.navbar-menu': {
      '@apply hidden lg:flex lg:items-center lg:w-auto': {}
    }
  }, ['responsive']);
});
```

### Config
```
// tailwind.config.js

module.exports = {
  // other config options...
  plugins: [
    require('./tailwindcss-bulma-plugin')
  ]
};
```

## Tailwind to Buefy Mapping
```
/* Button */
.button.is-primary {
  @apply bg-blue-500 text-white rounded px-4 py-2;
}
.button.is-secondary {
  @apply bg-gray-500 text-white rounded px-4 py-2;
}

/* Table */
.table.is-bordered {
  @apply border border-gray-300;
}
.table.is-striped tr:nth-child(even) {
  @apply bg-gray-100;
}

/* Modal */
.modal.is-active {
  @apply fixed inset-0 bg-black bg-opacity-50 flex justify-center items-center;
}
```
