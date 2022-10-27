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

6. También es necesario identificar el `form` donde se activa nuestro `submit`, y añadirle el atributo `onSubmit` y remover `action`, `method` ya que actualmente no los estamos usando:
```html
<form className="mt-8 space-y-6" onSubmit={submitHandler}>
   ...
</from>
```