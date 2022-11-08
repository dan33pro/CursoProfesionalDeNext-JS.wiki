## Obteniendo la lista de productos desde la API

1. Vamos a crear un `custom hook` que recibe un `endPoint` para realizar una petición a nuestra api, y que podremos usar a medida que necesitemos, lo llamamos `useFetch.js`.

```js
import { useState, useEffect } from 'react';
import axios from 'axios';

const useFetch = (endPonit) => {
    const [ data, setData ] = useState([]);

    const fetchData = async () => {
        const response = await axios.get(endPonit);
        setData(response.data);
    };

    useEffect( () => {
        try {
            fetchData();
        } catch (error) {
            console.log(error);
        }
    }, []);

    return data;
};

export default useFetch;
```

2. Un lugar donde lo vamos a necesitar es en nuestro `Dashboard` así que importamos y agregamos estas constantes para la petición:

```js
import useFetch from "@hooks/useFetch";
import endPoints from "@services/api";

const PRODUCT_LIMIT = 10;
const PRODUCT_OFFSET = 10;
```

3. Por último dentro de la función `Dashboard`

```js
  const products = useFetch(endPoints.products.getAnyProducts(PRODUCT_LIMIT, PRODUCT_OFFSET));

```

> En el archivo `index,js` dentro de `services/api/` hay un `/` de más por lo que falla la petición

## Creando el componente Chart

1. Vamos a instalar dos dependencias para poder crear este componente, que nos ayudara a visualizar de forma gráfica la información que necesitemos:
```npm
npm install chart.js react-chartjs-2 
```

2. Ahora en nuestra carpeta `common` vamos a crear un `Chart.js` con:

- Importamos los siguientes elementos y los agregamos
```js
import {
    Chart as ChartJS, CategoryScale, LinearScale,
    BarElement, Title, Tooltip, Legend
} from 'chart.js';
import { Bar } from 'react-chartjs-2';

ChartJS.register(CategoryScale, LinearScale, BarElement, Title, Tooltip, Legend);

```

- Y para nuestro componente lo creamos así:
```js
export const Chart = ({ chartData }) => {
    return (
        <>
            <Bar
                data={chartData}
                options={{
                    title: {
                        display: true,
                        text: 'Category',
                        fontSize: 20,
                    },
                    legend: {
                        display: true,
                        position: 'right',
                    },
                }}
            />
        </>
    );
};
```

## Implementación de nuestro componente Chart en el dashboard

1. En nuestro `dashboard` nos interesa visualizar cuantos productos son de cada categoría de forma visual, así que vamos a importar:
```js
import { Chart } from '@common/Chart';
```

2. Agregamos la constante `data` dentro de nuestra función `Dashboard`:
```js
const data = {
  datasets: [
    {
      labe: 'Categories',
      data: ['other', 'foods'],
      borderWidth: 2,
      backgroundColor: ['#ffbb11', '#c0c0c0', '#50AF95', '#f3ba2f', '#2a71d0'],
    },
  ],
};
```

3. En nuestro `return` agregamos el componente que importamos de `common`:
```jsx
<Chart className="mb-8 mt-2" chartData={data} />
```

Con esto ya tenemos el contenedor de nuestras estadísticas listo, ahora tenemos que enviar la información adecuada, para esto:

1. Creamos dos constantes, la lista de los nombres de cada categoría y una función para reducir y contar la concurrencia de cada categoría:
```js
const categoryNames = products?.map( (product) => product.category.name );
const countOccurrences = (array) => array.reduce( (listCount, word) => ((listCount[word] = ++listCount[word] || 1), listCount), {});
```

2. En la constante `data` la modificamos pasando la información adecuada:
```js
const data = {
  datasets: [
    {
      label: 'Categories',
      data: countOccurrences(categoryNames),
      borderWidth: 2,
      backgroundColor: ['#ffbb11', '#c0c0c0', '#50AF95', '#f3ba2f', '#2a71d0'],
    },
  ],
};
```

## Conexión del modal para crear productos

1. Vamos a crear un `products.js` con una copia de la estructura `html` que usamos en el `index.js` del `dashboard` donde visualizamos nuestros productos.

2. Agregamos una parte de la plantilla de `tailwind` siguiente [Page Headings](https://tailwindui.com/components/application-ui/headings/page-headings) con nuestro título y el botón azul para agregar producto.
```jsx
<div className="lg:flex lg:items-center lg:justify-between mb-8">
    <div className="min-w-0 flex-1">
        <h2 className="text-2xl font-bold leading-7 text-gray-900 sm:truncate sm:text-3xl sm:tracking-tight">
            List of products
        </h2>
    </div>
    <div className="mt-5 flex lg:mt-0 lg:ml-4">
        <span className="sm:ml-3">
            <button
                type="button"
                className="inline-flex items-center rounded-md border border-transparent bg-indigo-600 px-4 py-2 text-sm font-medium text-white shadow-sm hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2"
                onClick={() => setOpen(true)}
            >
                <PlusCircleIcon className="-ml-1 mr-2 h-5 w-5" aria-hidden="true" />
                Add Product
            </button>
        </span>
    </div>
</div>
```

3. Como vemos el botón tiene un `onClick` para esto a agregar un estado
```js
const [products, setProducts] = useState([]);
const [open, setOpen] = useState(false);
```
4. Para el icono, el Modal y los estados es necesario importar
```js
import { useState } from "react";
import {
    PlusCircleIcon,
} from '@heroicons/react/solid/';
import Modal from '@common/Modal';
```

5. Al final de nuestro `return` agregamos el componente `Modal`
```jsx
<Modal open={open} setOpen={setOpen} >
    <h1>Hola gente</h1>
</Modal>
```

## Construcción del modal para crear productos

1. Vamos a usar como base para nuestro nuevo componente esta plantilla de tailwind [Form Layouts](https://tailwindui.com/components/application-ui/forms/form-layouts) la adaptaremos para que reciba:

- Title
- Price
- Category
- Description
- Cover photo

```jsx
export default function FormProduct() {

  return (
    <form>
      <div className="overflow-hidden">
        <div className="px-4 py-5 bg-white sm:p-6">
          <div className="grid grid-cols-6 gap-6">
            <div className="col-span-6 sm:col-span-3">
              <label htmlFor="title" className="block text-sm font-medium text-gray-700">
                Title
              </label>
              <input type="text" name="title" id="title" className="mt-1 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" />
            </div>
            <div className="col-span-6 sm:col-span-3">
              <label htmlFor="price" className="block text-sm font-medium text-gray-700">
                Price
              </label>
              <input type="number" name="price" id="price" className="mt-1 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" />
            </div>
            <div className="col-span-6">
              <label htmlFor="category" className="block text-sm font-medium text-gray-700">
                Category
              </label>
              <select
                id="category"
                name="category"
                autoComplete="category-name"
                className="mt-1 block w-full py-2 px-3 border border-gray-300 bg-white rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
              >
                <option value="1">Clothes</option>
                <option value="2">Electronics</option>
                <option value="3">Furniture</option>
                <option value="4">Toys</option>
                <option value="5">Others</option>
              </select>
            </div>

            <div className="col-span-6">
              <label htmlFor="description" className="block text-sm font-medium text-gray-700">
                Description
              </label>
              <textarea
                name="description"
                id="description"
                autoComplete="description"
                rows="3"
                className="form-textarea mt-1 block w-full mt-1 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md"
              />
            </div>
            <div className="col-span-6">
              <div>
                <label className="block text-sm font-medium text-gray-700">Cover photo</label>
                <div className="mt-1 flex justify-center px-6 pt-5 pb-6 border-2 border-gray-300 border-dashed rounded-md">
                  <div className="space-y-1 text-center">
                    <svg className="mx-auto h-12 w-12 text-gray-400" stroke="currentColor" fill="none" viewBox="0 0 48 48" aria-hidden="true">
                      <path
                        d="M28 8H12a4 4 0 00-4 4v20m32-12v8m0 0v8a4 4 0 01-4 4H12a4 4 0 01-4-4v-4m32-4l-3.172-3.172a4 4 0 00-5.656 0L28 28M8 32l9.172-9.172a4 4 0 015.656 0L28 28m0 0l4 4m4-24h8m-4-4v8m-12 4h.02"
                        strokeWidth={2}
                        strokeLinecap="round"
                        strokeLinejoin="round"
                      />
                    </svg>
                    <div className="flex text-sm text-gray-600">
                      <label
                        htmlFor="images"
                        className="relative cursor-pointer bg-white rounded-md font-medium text-indigo-600 hover:text-indigo-500 focus-within:outline-none focus-within:ring-2 focus-within:ring-offset-2 focus-within:ring-indigo-500"
                      >
                        <span>Upload a file</span>
                        <input id="images" name="images" type="file" className="sr-only" />
                      </label>
                      <p className="pl-1">or drag and drop</p>
                    </div>
                    <p className="text-xs text-gray-500">PNG, JPG, GIF up to 10MB</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div className="px-4 py-3 bg-gray-50 text-right sm:px-6">
          <button
            type="submit"
            className="inline-flex justify-center py-2 px-4 border border-transparent shadow-sm text-sm font-medium rounded-md text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
          >
            Save
          </button>
        </div>
      </div>
    </form>
  );
}
```
2. Para su correcta visualización es necesario instalar la dependencia:
```npm
npm install@tailwindcss/forms
```

3. Y en nuestro archivo `tailwind.config.js` vamos  a agregar a nuestro `module.exports` la propiedad siguiente:
```js
plugins: [require('@tailwindcss/forms')],
```

4. Ahora para recuperar la información del `form` al hacer submit, necesitamos importar:
```js
import { useRef } from 'react';
```

5. Dentro de `FormProduct() {...}` la constante para nuestra referencia:
```js
const formRef = useRef(null);
``` 

6. Y en nuestro elemento `html` vamos a agregar la propiedad `ref`:
```jsx
<form ref={formRef}>
   ...
</form>
```

7. Ahora nuestra función controladora para el `submit`:
```js
const handleSubmit = (event) => {
  event.preventDefault();
  const formData = new FormData(formRef.current);
  const data = {
    "title": formData.get('title'),
    "price": parseInt(formData.get('price')),
    "description": formData.get('description'),
    "categoryId": formData.get('category'),
    "images": [formData.get('images').name],
  };
  console.log(data);
};
```

8. Agregamos la propiedad `onSubmit` en el elemento `form`:
```jsx
<form ref={formRef} onSubmit={handleSubmit}>
   ...
</form>
```

9. Y en nuestro archivo `products.js` remplazamos dentro del componente `Modal` el `h1` por nuestro componente:
```jsx
<Modal open={open} setOpen={setOpen} >
    <FormProduct />
</Modal>
```

## Inserción de los datos del producto en la API

1. Vamos a crear un nuevo archivo `products.js` en el folder `src/services/api` donde vamos a ir agregando los métodos para ir trabajando con nuestros productos, en este caso añadir un producto:
```js
import axios from "axios";
import endPoints from "@services/api";

const addProduct = async (body) => {
    const config = {
        headers: {
            accept: '*/*',
            'Content-Type': 'application/json',
        },
    };
    const response = await axios.post(endPoints.products.addProducts, body, config);
    return response.data;
};

export { addProduct };
```

2. Ya con nuestro método que realiza la petición `post` vamos a usarlo en nuestro componente `FormProduct.js`, reemplazando el `console.log` de `data` en la función controladora del `submit` por:
```js
addProduct(data).then((response) => console.log(response));
```

## Creación del componente Alert

1. Queremos un `common` que será un aviso de que se agregó el producto correctamente, para esto creamos un archivo `Alert.js` en el folder `common` con la siguiente estructura que también obtuvimos de `tailwind`:
```jsx
import { XCircleIcon } from '@heroicons/react/solid';

const Alert = () => {
  return (
    <>
        <div x-data className="bg-indigo-100 p-5 w-full rounded mb-8">
          <div className="flex space-x-3">
            <div className="flex-1 leading-tight text-sm text-black font-medium">{alert.message}</div>
            <button type="button">
              <XCircleIcon className="w-6 h-6 text-gray-600" onClick={handleClose} />
            </button>
          </div>
        </div>
    </>
  );
};

export default Alert;
```

2. Este componente debe recibir dos parámetros que representan su estado y la función controladora, quedaría de la siguiente forma:
```jsx
const Alert = ({ alert, handleClose }) => {
...
};
```

3. Entonces cuando recibamos su estado vamos a crear una condición que cambio el estado del Alert para cerrar a los 9 segundos, quedaría así:
```js
const Alert = ({ alert, handleClose }) => {
  if (alert && alert?.autoClose) {
    setTimeout(() => {
      handleClose();
    }, 9000);
  }
  return (
    ...
  );
};
```

4. Ahora para que podamos enviar los parámetros `alert` y `handleClose` vamos a crear un `custom hook` que es de donde los obtendremos, entonces en el folder `hooks` creamos un archivo `useAlert.js`.

5. Creamos en el la estructura base de nuestro `hook`, que recibirá unas opciones por parámetro:
```js
import { useState } from "react";

const useAlert = (options) => {
    return {
        
    };
};

export default useAlert;
```

6. Creamos un objeto con las propiedades de su estado por default:
```js
const useAlert = (options) => {
    const defaultOptions = {
        active: false,
        message: '',
        type: '',
        autoClose: true, 
    };
  ...
};
```

7. Ahora la base de nuestro estado con `useState`:
```js
const [ alert, setAlert ] = useState({
    ...defaultOptions,
    ...options,
});
```

8. La función controladora:
```js
const toggleAlert = () => {
    setAlert(!alert.active);
};
```

9. Por último dentro de nuestro `return` devolvemos los atributos recién agregados:
```js
return {
    alert, 
    setAlert,
    toggleAlert,
};
```

Ahora vamos a terminar la parte de `products.js` en el folder `dashboard` ya que aún no hemos traído los productos con una petición get.

1. Importamos `useEffect` de `react`
2. También importamos `axios` y `endPoint`
```js
import { useState, useEffect } from "react";
import FormProduct from "@components/FormProduct";
import axios from "axios";
...
```

3. Desestructuramos dentro de `Products()` el `return` de nuestro `useAlert()` así:
```js
export default function Products() {
  ...
  const { alert, setAlert, toggleAlert } = useAlert();
  ...
```

4. Usamos el `hook` `useEffect` para obtener los productos cada vez que `alert` de nuestro estado reciba cambios, esto también dentro de `Products()`:
```js
useEffect(() => {
async function getProducts() {
    const response = await axios.get(endPoints.products.getProducts);
    setProducts(response.data);
}
try {
    getProducts();
} catch (error) {
    console.log(error);
}
}, [alert]);
```

Ya con esto cada vez que se refresque la página o cambie el estado de `alert` se traerá la lista de productos

5.  En el `return` agregamos nuestro componente `Alert` y le pasamos los parámetros que recibimos del estado de nuestro `custom hook`:
```jsx
return (
  <>
    <Alert alert={alert} handleClose={toggleAlert} />
    ...
  </>
);
```

6. En nuestro componente `Modal` agregamos un hijo dentro `FormProduct` a este le vamos a pasar los siguientes parámetros, para que al crear el producto cierre también el `Modal`:
```jsx
<Modal open={open} setOpen={setOpen}>
    <FormProduct setOpen={setOpen} setAlert={setAlert} />
</Modal>
```

> Luego agregaremos la lógica en el componente `FormProduct` para cerrar el `Modal`.

## Implementación de nuestro componente Alert

1. Para terminar nuestro componente `FormProducts` vamos ha agregar los argumentos que le enviamos como parámetros:
```js
export default function FormProduct({ setOpen, setAlert }) {
  ...
};
``` 

2. En la función `handleSubmit` vamos a cambiar el llamado a `addProduct` quedaría así:
```js
addProduct(data)
  .then((response) => {
    setAlert({
      active: true,
      message: 'Product added successfully',
      type: 'success',
      autoClose: false,
    });
    setOpen(false);
  })
  .catch((error) => {
    setAlert({
      active: true,
      message: error.message,
      type: 'error',
      autoClose: false,
    });
  });
```

## Eliminado de productos en la API

1. Vamos a agregar una función a nuestro `products.js` de `src/services/api`:
```js
...
const deleteProduct = async (id) => {
    const response = await axios.delete(endPoints.products.deleteProduct(id));
    return response.data;
};

export { addProduct, deleteProduct };
```

2. En nuestro `products.js` de `src/pages/dashboard` importamos:
```js
import { PlusCircleIcon, XCircleIcon } from '@heroicons/react/solid/';
import { deleteProduct } from '@services/api/products';
```

3. Agregamos dentro del componente `Products` la función controladora del delete:
```js
const handleDelete = (id) => {
  deleteProduct(id).then(() => {
    setAlert({
      active: true,
      message: 'Delete product successfully',
      type: 'success',
      autoClose: true,
    });
  });
};
```

4. Dentro de nuestro `return` ubicamos donde esta nuestro elemento `<a>Delete</a>` y lo vamos a reemplazar por:
```jsx
<XCircleIcon className="flex-shrink-0 h-6 w-6 text-gray-400 cursor-pointer" aria-hidden="true" onClick={() => handleDelete(product.id)} />
```

## Creación y cargado de datos para actualizar un producto

La implementación de esta parte se hizo con rutas dinamicas, que aunque no es la forma más optima de hacerlo en este caso, si que nos perimte adquirir nuevos conocimientos, así que vamos ha:

1. En `src/pages/dashboard/` creamos una nueva ruta, agregamos un folder `edit` con un archivo `[id].js` dentro de el agregamos:
```js
import FormProduct from '@components/FormProduct';
import React, { useEffect, useState } from 'react';
import { useRouter } from 'next/router';
import axios from 'axios';
import endPoints from '@services/api';

export default function Edit() {
    const [product, setProduct] = useState({});
    const router = useRouter();

    useEffect(() =>{
        const { id } = router.query;
        if (!router.isReady) return;
        async function getProduct() {
            const response = await axios.get(endPoints.products.getProduct(id));
            setProduct(response.data);
        }
        getProduct();
    }, [router?.isReady]);

    return <FormProduct product={product} />;
};
```

Con este componente obtenemos el id que este en la `url` con el `useEffect` obtenemos el `product` asociado a este `id` con una petición `GET` y a traves de `useState` compartimos un estado de nuestro `product`, que pasamos como parametro a `FormProduct`

2. Ahora es necesario agregar este argumento a `FormProduct`:
```js
export default function FormProduct({ setOpen, setAlert, product }) {
  ...
}
```

3. Vamos a agregar un `useEffect` para actualizar nuestro `select` del `form`:
```js
useEffect(() => {
  const categorySelect = document.querySelector('#category');
  categorySelect.value = product?.category?.id;
}, [product]);
```

4. En cada `input` vamos a agregar una propiedad `defaultValue` con un valor correspondiente al atributo de nuestro `product`, ejemplo:
```jsx
<input defaultValue={product?.title} type="text" name="title" id="title" className="mt-1 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" />
```

## Actualizado del producto en la API

1. En nuestro `FormProduct` vamos a hacer una validación dentro de nuestra función `handleSubmit` para saber si estamos actualizando o agregando:
```js
const handleSubmit = (event) => {
  event.preventDefault();
  const formData = new FormData(formRef.current);
  const data = {
    title: formData.get('title'),
    price: parseInt(formData.get('price')),
    description: formData.get('description'),
    categoryId: formData.get('category'),
    images: ["https://placeimg.com/640/480/any"],
  };
  
  if (product) {
    updateProduct(product.id, data).then((response) => {
      router.push('/dashboard/products/');
    });
  } else {
    addProduct(data)
    .then((response) => {
      setAlert({
        active: true,
        message: 'Product added successfully',
        type: 'success',
        autoClose: true,
      });
      setOpen(false);
    })
    .catch((error) => {
      setAlert({
        active: true,
        message: error.message,
        type: 'error',
        autoClose: false,
      });
    });
  }
};
```

2. En nuestro `products.js` dentro de `src/services/api/` vamos a agregar una nueva función:
```js
const updateProduct = async (id, body) => {
    const config = {
        headers: {
            accept: '*/*',
            'Content-Type': 'application/json',
        },
    };
    const response = await axios.put(endPoints.products.updateProduct(id), body, config);
    return response.data;
};
```

## Implementación del logout

1. Vamos a agregar una función más en nuestro `hook` `useAuth` y la exportamos: 
```js
const logout = () => {
    Cookie.remove('token');
    setUser(null);
    delete axios.defaults.headers.authorization;
    window.location.href = '/login';
};

return {
    ...
    logout,
};
```

2. En nuestro `Header.js` remplazamos los `<a>Log Out</a>` por:
```jsx
<button onClick={() => auth.logout()} className={'block px-4 py-2 text-sm text-gray-700'}>Log Out</button>
```