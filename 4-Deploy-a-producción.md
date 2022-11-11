## Haciendo el deploy de nuestra aplicación en Vercel

1. Corremos `npm run build` para verificar que cosas debemos ajustar.

2. También podemos correr el comando `npm run lint:fix` para reparar algunos de estos errores.

Una cosa que se puede hacer para desplegar es en nuestro `next.config.js` agregar:
```js
module.exports = {
  reactStrictMode: true,
  eslint: {
    ignoreDuringBuilds: true,
  } 
}
```
> No es una práctica recomendada ya que puede romper nuestra app en producción.

3. Ya con los errores corregidos subimos cambios a nuestro repositorio remoto.

4. Ya podemos continuar con nuestro deploy en Vercel 
5. No olvidar agregar las variables de entorno en Vercel

