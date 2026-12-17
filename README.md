# Mi gym

App web para llevar el registro de lo que hago en el gimnasio: peso por máquina, series, repeticiones y cómo voy mejorando con el tiempo. La hice para usarla desde el celular mientras entreno.

Abrir la app: https://carlitosgod.github.io/mi-gym/

## Qué hace

- Registro de series por máquina, con el historial y una gráfica de progreso de cada una.
- Recomendación del peso para la siguiente sesión. Si hiciste una o dos repeticiones más de las que buscabas, sugiere subir cerca de 5 %; si quedaste corto, bajar alrededor de 10 %. La regla sale de la postura del ACSM sobre progresión (2009) y de la revisión de Schoenfeld y colegas (2021) sobre rangos de repeticiones.
- Rutinas conocidas que se pueden empezar con un toque, cada una con la explicación de qué principios cumple.
- Resumen semanal: récords, series por grupo muscular (con la línea de 10 series por semana), volumen y minutos de cardio.
- Calendario de entrenamientos.
- Perfil con peso corporal, IMC, medidas y relación cintura-estatura.
- Unidades en kg/cm o lb/in.

## Cómo instalarla en el celular

Es una PWA, así que se puede dejar en la pantalla de inicio como si fuera una app normal.

- iPhone: abrir el enlace en Safari, tocar Compartir y luego "Agregar a pantalla de inicio".
- Android: abrir el enlace en Chrome y elegir "Instalar app" en el menú.

Los datos se guardan en el navegador del celular (localStorage). No hay servidor ni cuentas, y nada sale del teléfono. Si se borran los datos del navegador, se pierde el registro.

## Cómo está hecha

HTML, CSS y JavaScript en un solo archivo, sin frameworks. Tiene un service worker para que abra sin conexión. Está publicada con GitHub Pages.

```
index.html             la app completa
sw.js                  service worker (funciona sin internet)
manifest.webmanifest   nombre, colores e íconos para instalarla
icons/                 íconos de la app
```

Para correrla en local basta con servir la carpeta, por ejemplo con `python -m http.server`, y abrir `http://localhost:8000`.

Hecha por Carlos Urbano.
