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
const catogoryNames = products?.map( (product) => product.category.name );
const countOccurrences = (array) => array.reduce( (listCount, word) => ((listCount[word] = ++listCount[word] || 1), listCount), {});
```

2. En la constante `data` la modificamos pasando la información adecuada:
```js
const data = {
  datasets: [
    {
      label: 'Categories',
      data: countOccurrences(catogoryNames),
      borderWidth: 2,
      backgroundColor: ['#ffbb11', '#c0c0c0', '#50AF95', '#f3ba2f', '#2a71d0'],
    },
  ],
};
```