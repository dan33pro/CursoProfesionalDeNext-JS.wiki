## Creando la lógica del componente login

1. Para crear la ruta, podemos dentro de `pages` crear una carpeta `login` con un `index.js` dentro ó crear directamente dentro de `pages` un archivo `login.js` con:
```js
import LoginPage from "@components/LoginPage";

const index = () => {
  return <LoginPage />;
};

export default index;
```

2. Para poder recuperar la información de nuestro formulario vamos a usar `useRef` en nuestro `LoginPage.js` así que lo iportamos
```js
import { useRef } from 'react;
```

3. Agregamos en este mismo archivo las constantes para los dos inputs
```js
export default function LoginPage() {
  const emailRef = useRef(null);
  const passwordRef = useRef(null);
  
  return (
      ...
  );
}
```

4. Ahora en la estructura `html` del componente, buscamos los inputs y les agregamos el atributo `ref={}` con el objeto ref correspondiente.

5. Ahora tenemos que añadir la función para el evento submit, para esto creamos la siguiente constante
```js
const submitHandler = (event) => {
  event.preventDefault();
  const email = emailRef.current.value;
  const password = passwordRef.current.value;

  console.log(email, password);
};
```

6. También es necesario identificar el boton que activa nuestro submit, y añadirle el atributo `onClick` y `onKeyDown` así:
```html
<button
  type="submit"
  className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
  onClick={submitHandler}
  onKeyDown={submitHandler}
>
  <span className="absolute left-0 inset-y-0 flex items-center pl-3">
    <LockClosedIcon className="h-5 w-5 text-indigo-500 group-hover:text-indigo-400" aria-hidden="true" />
  </span>
  Sign in
</button>
```