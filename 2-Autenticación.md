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

4. Ya con esto probamos en nuestro entorno local con `npm run dev` inspeccionamos en el login en la parte de `Red` para ver cómo se realiza la petición.

> Normalmente en una API no deberíamos poder ver la información de los usuarios de forma pública, pero esto es un ejemplo, así que no hay problema

5. Intentamos iniciar seción con un usario existente.

## Obteniendo el token de la API

1. En las secciones anteriores habíamos ya recibido nuestro `token` como respuesta de la petición post, ahora para asignarla agregamos en `useAuth.js` en el método `useProvideAuth` en la función `signIn` la siguiente validación:

```js
if (access_token) {
    Cookie.set('token', access_token.access_token, { expires: 5 });
}
```

2. Con esto ya podemos borrar el `console.log`, y validar en nuestro entorno de desarrollo si estamos asignando la cookie, con las devTools en la sección de Aplicación.

3. Vamos a agregar en nuestro contexto en `useAuth.js` una nueva variable de estado;

```js
const [failLogin, setFailLogin] = useState(false);
const failLoginController = (estado) => {
    setFailLogin(estado);
};

...

return {
    user,
    signIn,
    failLogin,
    failLoginController,
};

};
```

4. En `LoginPage.js` agregamos en el `return` debajo del `button`:
```jsx
{
  auth.failLogin &&
  <div className="group relative w-full flex justify-center my-4 py-4 px-4 border border-transparent text-sm font-medium rounded-md text-balck bg-green-400 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500">
    Fallo el inicio de seción: Usuario o contraseña no encontrados
  </div>
}
```

5. En el mismo archivo donde usamos `auth.signIn` lo reemplazamos por:
```js
auth.signIn(email, password).then(() => {
  auth.failLoginController(false);
  console.log('Login success');
}, (error) => {
  auth.failLoginController(true);
});
```

## Guardado del token en una cookie para mantener la sesión

Ahora vamos a usar nuestro token para realizar una petición `Get` a `endPoints.auth.profile` y si vemos nuestra `API` notaras que es necesario pasarle un `token` si no la petición no se podrá hacer, para esto en nuestro `useAuth.js` en el método `signIn` debajo de donde asignamos nuestra `Cookie`:

```js
axios.defaults.headers.Authorization = `Bearer ${token}`;
const { data: user } = await axios.get(endPonits.auth.profile);
console.log(user);
setUser(user);
```

> La primera línea es para que al momento de hacer la petición se tenga el `tooken` que valide que si es el usuario quien la está haciendo.

## Usando nuestro useAuth para cargar la información del usuario

1. Para redirigirnos, importamos `useRouter` en `LoginPage.js` y agregamos lo siguiente al componente:
```js
const router = useRouter();
...
const submitHandler = (event) => {
  ...
  auth.signIn(email, password).then(() => {
    auth.failLoginController(false);
    router.push('/dashboard');
  }, (error) => {
    auth.failLoginController(true);
  });
};
```

2. En nuestro componente `Header.js` vamos a:

```js
import { useAuth } from '@hooks/useAuth';
```

Y agregamos las constantes dentro del `Header()`:
```js
const auth = useAuth();
  const userData = {
    name: auth?.user?.name,
    email: auth?.user?.email,
    imageUrl: auth?.user?.avatar,
  };
```