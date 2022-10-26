## Inicializando nuestro proyecto con Next.js

1. Corremos el comando `npx create-next-app react-shop-admin` para crear la estructura y la configuración inicial del proyecto.
2. Ahora entramos a la carpeta `react-shop-admin` y corremos `npm run dev`

## Configuración de ESLint y Prettier

1. Primero vamos a mover las carpetas `pages` y `styles` a una llamada `src`, esto para organizar un poco más el proyecto.

2. Ahora vamos a instalar las siguientes dependencias
```npm
npm install eslint-config-prettier eslint-plugin-jsx-a11y eslint-plugin-prettier prettier -D
```

3. También creamos en la raíz el archivo para nuestra configuración personalizada de `eslint` llamado `.eslintrc.js` y agregamos dentro
```js
module.exports = {
    env: {
        browser: true,
        amd: true,
        node: true,
        es6: true,
    },
    extends: [
        "eslint:recommended",
        "plugin:jsx-a11y/recommended",
        "plugin:prettier/recommended",
        "next",
        "next/core-web-vitals",
    ],
    rules: {
        "semi": ["error", "always"],
    },
};
```

4. Ahora para la configuración de `prettier` creamos en la raíz `prettier.config.js` con lo siguiente dentro:
```js
module.exports = {
    semi: true,
    singleQuote: true,
    printWidth: 200,
    tabWidth: 2,
    trailingComma: 'es5',
    bracketSpacing: true,
};
```

5. Y agregamos el comando `"lint:fix": "eslint src/ --fix"` en `package.json` para poder corregir algunos errores de forma automática y lo corremos.

## Integrando PostCSS y TailwindCSS a nuestro proyecto

1. Vamos a instalar las dependencias 
```npm
npm install tailwindcss postcss autoprefixer
```

2. Ahora para añadir la configuración de `tailwindcss` corremos, que nos va a crear dos archivos importantes para la configuración.
```npm
npx tailwindcss init -p
```

3. En `tailwind.config.js` vamos a hacer los siguinetes cambios:
```js
/** @type {import('tailwindcss').Config} */

const colors = require('tailwindcss/colors');

module.exports = {
  content: ['./src/**/*{html,js}'],
  theme: {
    colors: {
      ...colors,
    },
  },
};
```

4. Para nuestras variables de entorno vamos a crear en la raíz del proyecto `.env.local` con:
`TAILWIND_MODE=watch` dentro de él.

5. También en `styles` creamos `tailwind.css` con lo siguiente:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

6. Borramos los otros dos archivos `.css` que no vamos a usar, también es necesario borrar los `import` en `_app.js` y `index.js` de los archivos de estilos que acabamos de borrar; en `_app.js` vamos a importar el archivo de `tailwind.css`

7. En `index.js` vamos a remplazar nuestro `return` por uno con el `html` de [tailwindPlay](https://play.tailwindcss.com/)
```js
export default function Home() {
  return (
    <div class="relative flex min-h-screen flex-col justify-center overflow-hidden bg-gray-50 py-6 sm:py-12">
      <div class="absolute inset-0 bg-[url(/img/grid.svg)] bg-center [mask-image:linear-gradient(180deg,white,rgba(255,255,255,0))]"></div>
      <div class="relative bg-white px-6 pt-10 pb-8 shadow-xl ring-1 ring-gray-900/5 sm:mx-auto sm:max-w-lg sm:rounded-lg sm:px-10">
        <div class="mx-auto max-w-md">
          <div class="divide-y divide-gray-300/50">
            <div class="space-y-6 py-8 text-base leading-7 text-gray-600">
              <p>An advanced online playground for Tailwind CSS, including support for things like:</p>
              <ul class="space-y-4">
                <li class="flex items-center">
                  <svg class="h-6 w-6 flex-none fill-sky-100 stroke-sky-500 stroke-2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="11" />
                    <path d="m8 13 2.165 2.165a1 1 0 0 0 1.521-.126L16 9" fill="none" />
                  </svg>
                  <p class="ml-4">
                    Customizing your
                    <code class="text-sm font-bold text-gray-900">tailwind.config.js</code> file
                  </p>
                </li>
                <li class="flex items-center">
                  <svg class="h-6 w-6 flex-none fill-sky-100 stroke-sky-500 stroke-2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="11" />
                    <path d="m8 13 2.165 2.165a1 1 0 0 0 1.521-.126L16 9" fill="none" />
                  </svg>
                  <p class="ml-4">
                    Extracting classes with
                    <code class="text-sm font-bold text-gray-900">@apply</code>
                  </p>
                </li>
                <li class="flex items-center">
                  <svg class="h-6 w-6 flex-none fill-sky-100 stroke-sky-500 stroke-2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="11" />
                    <path d="m8 13 2.165 2.165a1 1 0 0 0 1.521-.126L16 9" fill="none" />
                  </svg>
                  <p class="ml-4">Code completion with instant preview</p>
                </li>
              </ul>
              <p>Perfect for learning how the framework works, prototyping a new idea, or creating a demo to share online.</p>
            </div>
            <div class="pt-8 text-base font-semibold leading-7">
              <p class="text-gray-900">Want to dig deeper into Tailwind?</p>
              <p>
                <a href="https://tailwindcss.com/docs" class="text-sky-500 hover:text-sky-600">Read the docs &rarr;</a>
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};
```

8. Ahora corremos `npm run dev`