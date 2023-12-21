ℹ️ Summary

Se utilizó vue como framework para una tienda en linea.

---

📄 Background

El proyecto utiliza el framework de JS Vue para generar los elementos de la página, así como para mostrar los productos que se encuentran dentro de la base de datos. Igualmente, se utilizó la librería de vuetify para modificar los diseños.
Helpful Links: 
[Documentación de Vue](https://vuejs.org/guide/introduction.html)
[Documentación de Vuetify](https://vuetifyjs.com/en/getting-started/installation/#installation)

---

🎯 Problem Los productos manejados por la tienda en linea pertenecen a una gran variedad de categorías cada una con una serie de características particular a cada una, el uso de dynamoDB, una base de datos no relacional, nos permite almacenar fácilmente esta variedad de productos sin la necesidad de definir una tabla para cada categoría con características distintas.

El uso de Vue permitió trabajar primero con los componentes de la página y luego unificarlos para poder darles forma.

---

🏗️ Design
Se buscó manejar el mismo diseño que el que se nos otorgó en los wireframes. Ya que Vue se basa en la filosofía del diseño por componentes, en un inicio se generaron las tarjetas, luego se buscó diseñar la cabecera y por último el pie de página, tras esto, esos diseños se unificaron en una sola vista para obtener de esta forma el diseño final.
Diseño de una tarjeta:

---

✅ Done Definition

    Creación exitosa del contenedor de localstack.
    Inserción y consulta exitosa de productos a la base da datos.

Test plan: Positive Tests: La pagina web tiene acceso a la base de datos. La consulta de productos regresa los datos esperados a la pagina web.

Negative Tests: La pagina web no tiene acceso a la base de datos,causado por errores en la configuración de seguridad de CORS. La pagina web no recibe los datos de producto esperados.