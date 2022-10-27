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

## Presentación de la API

1. Vamos a trabajar con la [Fake API de Platzi](https://fakeapi.platzi.com/) para esto, en nuestra carpeta `src` creamos un folder `services` con otro dentro llamado `api` y dentro un archivo `index.js` con lo siguiente:
```js
const API = process.env.NEXT_PUBLIC_API_URL;
const VERSION = process.env.NEXT_PUBLIC_API_VERSION;

const endPoints = {
    auth: {
        login: `${API}/api/${VERSION}/auth/login/`,
        profile: `${API}/api/${VERSION}/auth/profile/`
    },
    products: {
        getProduct: (id) => `${API}/api/${VERSION}/products/${id}/`,
        getAnyProducts: (inicio, fin) => `${API}/api/${VERSION}/products?offset=${inicio}&limit=${fin}/`,
        getProducts: `${API}/api/${VERSION}/products/`,
        addProducts: `${API}/api/${VERSION}/products/`,
        updateProducts: (id) => `${API}/api/${VERSION}/products/${id}/`,
        deleteProducts: (id) => `${API}/api/${VERSION}/products/${id}/`,
    },
    categories: {
        getCategory: (id) => `${API}/api/${VERSION}/categories/${id}/`,
        getCategoryItems: (id) => `${API}/api/${VERSION}/categories/${id}/products/`,
        getCategoriesList: `${API}/api/${VERSION}/categories/`,
        addCategory: `${API}/api/${VERSION}/categories/`,
        updateCategory: (id) => `${API}/api/${VERSION}/categories/${id}/`,
    },
    users: {
        getUser: (id) => `${API}/api/${VERSION}/users/${id}`,
        getUsers: `${API}/api/${VERSION}/users`,
        checkEmail: `${API}/api/${VERSION}/users/is-available`,
    },
    files: {
        addImage: `${API}/api/${VERSION}/files/upload/`,
    },
};

export default endPoints;
```

2. En nuestro archivo `.env.local` vamos a agregar lo que serían nuestras variables de entorno.
```
NEXT_PUBLIC_API_URL=URL-DE-LA-API
NEXT_PUBLIC_API_VERSION=VERSION-DE-LA-API
```

3. También debemos crear el archivo `.env-example` para que las personas que entren a conocer el proyecto sepan que existen estas variables, el archivo quedaría:
```
TAILWIND_MODE=
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_API_VERSION=
```

## Creación del custom hook useAuth

1. Necesitamos instalar dos dependencias para nuestro `custom hook` para esto corremos:
```npm
npm install js-cookie
npm install axios
```

2. Creamos un folder en `src` llamado `hooks` y dentro un archivo `useAuth.js` con lo siguiente dentro:
```js
import React, { useState, useContext, createContext } from 'react';
import Cokie from 'js-cookie';
import axios from 'axios';

const AuthContext = createContext();

export const ProviderAuth = ({ children }) => {
    const auth = useProvideAuth();
    return <AuthContext.Provider value={auth}>{children}</AuthContext.Provider>;
};

export const useAuth = () => {
    return useContext(AuthContext);
};

function useProvideAuth() {
    const [user, setUser] = useState(null);
    const signIn = async (email, password) => {
        // Temporal
        setUser('login');
    };

    return {
        user,
        signIn,
    };
};
```
> Pendiente por terminar

3. En nuestro archivo `_app.js` importamos nuestro `ProviderAuth` y encapsulamos en el todo lo que esta en el `return` así:
```js
import { ProviderAuth } from '@hooks/useAuth';
import MainLayout from '@layout/MainLayout';
import '@styles/tailwind.css';

function MyApp({ Component, pageProps }) {
  return (
    <>
      <ProviderAuth>
        <MainLayout>
          <Component {...pageProps} />
        </MainLayout>
      </ProviderAuth>
    </>
  );
}

export default MyApp;
```

4. No nos olvidemos de agregar los alias para las carpetas `hooks` y `services` en el archivo `jsconfig.json`.
```json
"paths": {
  ...
  "@hooks/*": ["hooks/*"],
  "@services/*": ["services/*"],
},
```

## Autenticándonos en la API usando Axios

1. Vamos a completar la función `signIn` en el `custom hook` `useAuth.js` nos quedaría así:
```js
...
function useProvideAuth() {
    ...
    const signIn = async (email, password) => {
        const options = {
            Headers: {
                accept: '*/*',
                'Content-Type': 'application/json',
            },
        };

        const { data: access_token } = await axios.post(endPonits.auth.login, { email, password }, options);
        console.log(access_token);
    };
    ...
};
```

2. Ahora es necesario usar nuestro `hook` en `LoginPage.js` así que importamos el `custom hook` la función del contexto:
```js
import { useAuth } from '@hooks/useAuth';
```

3. Creamos una constate usando `useAuth` y dentro de `submitHandler` replazamos el `console.log` por lo siguiente:
```js
export default function LoginPage() {
  ...
  const auth = useAuth();

  const submitHandler = (event) => {
    ...

    auth.signIn(email, password).then( () => {
      console.log('Login success');
    });
  };

  return (
  );
}
```

4. Ya con esto probamos en nuestro entorno local con `npm run dev` inspeccionamos en el login en la parte de `Red` para ver como se realiza la petición.

> Normalmente en una API no deberíamos poder ver la información de los usuarios de forma publica, pero esto es un ejemplo, así que no hay problema

5. Intentamos iniciar seción con un usario existente.