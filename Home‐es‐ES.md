[Homepage App](https://eyeseetea.github.io/home-page-app)  es una aplicación web DHIS2 que forma parte de [EyeSeeTea's DHIS2 Suite](https://eyeseetea.com/dhis2-apps/). Es una solución innovadora y fácil de usar para crear landings personalizadas dentro de su instancia basada en DHIS2. Agiliza el proceso de desarrollo proporcionando un editor de estilo wiki que permite organizar y editar fácilmente el contenido. Esta potente herramienta se inspiró en [Training App](https://eyeseetea.github.io/training-app-blessed/), app ganadora en la Conferencia Anual de DHIS2 de 2021.

Esta aplicación permite proporcionar enlaces directos a las aplicaciones DHIS2 y las páginas de destino totalmente personalizables pueden funcionar por usuario/grupo.

<p align="center">
  <img src="https://github.com/EyeSeeTea/home-page-app/assets/108925044/6d4e7484-607a-498f-8285-d7eddac1e60b">
</p>

# Instalación 

Homepage App puede instalarse en cualquier instancia existente de DHIS2. Se instala utilizando el App Manager incorporado. Puede descargarla desde [DHIS2 App Hub](https://apps.dhis2.org/user/app/88283141-b2b4-45d0-bfe8-61dfdc946781). Una vez que tenga el archivo zip en su ordenador, visite la aplicación «App Management» en su instancia de DHIS2 y cargue el archivo que acaba de descargar.

Una vez finalizada la carga, podrá acceder a la aplicación HomePage desde el menú de aplicaciones, que se encuentra en la barra de búsqueda.

# Presentación y Demo

<div align="center">
  <a href="https://www.youtube.com/watch?v=2XYclHVLKrI&t=1931s"><img width="600" src="https://github.com/EyeSeeTea/home-page-app/assets/108925044/daf68b75-3eba-4aa9-b3eb-88e96ab390b3" alt="youtube presentation screenshot"></a>
</div>

Presentación de HomePage App durante el Concurso de Apps DHIS2 2023. Puedes ver una breve presentación de la aplicación y una pequeña demo a cargo de Nacho Foche, Director de EyeSeeTea. 


# Funcionalidades

## Settings

Para empezar a utilizar Homepage App, haga clic en el icono de configuración de la parte superior izquierda. Debería ir a http://your_instance.com/api/apps/Homepage-App/index.html#/settings

![settings](https://github.com/EyeSeeTea/home-page-app/assets/108925044/5529de38-1b9b-47d1-a25c-fae788300e84)

## Google Analytics 4 

Puedes rastrear tus visitas usando GA4. Sólo tienes que ir a la configuración y añadir el código

![analytics](https://github.com/EyeSeeTea/home-page-app/assets/108925044/2e1aa553-78f6-40b6-8930-cc9106dd29ff)


## Cómo crear una landing

Haz clic en el icono "más" de la parte inferior derecha y elige «landing». A continuación, puedes seleccionar diferentes opciones y añadir el contenido a través de una interfaz muy intuitiva. 

![landing_gif](https://github.com/EyeSeeTea/home-page-app/assets/108925044/461fcbc4-08a3-4af4-a5f9-74f3e8e1915f)

## Cómo ver las landing

Si estás en la página de configuración, haz clic en la flecha superior izquierda. Debería ir a http://your_instance.com/api/apps/Homepage-App/index.html#/ donde verá una pantalla con todas las páginas de destino disponibles. Al hacer clic en cualquiera de ellas, accederá al sitio correspondiente. 

![landing_pages_homepage](https://github.com/EyeSeeTea/home-page-app/assets/108925044/2a6549f8-8928-4c4c-8b17-0363e24374fe)

Cada landing puede tener diferentes sharing settings para diferentes usuarios. Sólo los usuarios autorizados verán las páginas de destino correspondientes. cuando sólo haya una página disponible para un usuario, éste será redirigido a esta página de destino.


## Cómo exportar/importar una landing

Una vez creada una página, puede exportarla fácilmente a otra instancia de DHIS2. 

Para exportarla, seleccione la landing y haga clic en el menú de tres puntos de la derecha. Verá la opción «exportar landing». Al hacer clic, se descargará un archivo zip en su ordenador.

Para importarla a una nueva instancia, sólo tienes que hacer clic en el icono de configuración de la derecha y elegir «importar landing». A continuación, tienes que seleccionar el zip que se creó durante una exportación anterior. En unos segundos tendrás disponible tu página

![import](https://github.com/EyeSeeTea/home-page-app/assets/108925044/86a4ae2b-a726-411b-a4ac-fc346967e185)

![landing_imported](https://github.com/EyeSeeTea/home-page-app/assets/108925044/f434d22d-bccf-4b2a-a81d-7157d9cfa31e)

## Cómo importar traducciones

Puede añadir fácilmente traducciones para su página de destino utilizando archivos json. Por ejemplo, para añadir una traducción al español a una página web en inglés, primero debe descargar el archivo de traducciones. Seleccione la página de destino y haga clic en el menú de tres puntos a la derecha. Verás la opción «exportar traducción». Al hacer clic, se descargará un zip en tu ordenador. Al descomprimirlo, tendrás los archivos json.

El archivo JSON en inglés tendrá este aspecto:

`{`
    `"CGe1P6i8hb6-name": "Landing Page Test 1",`
    `"CGe1P6i8hb6-title": "Landing Page Test 1",`
    `"CGe1P6i8hb6-content": "Hello World!\n\nThis is my first website!\n\n![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExeDMzcnBvN3ZqOW8yemV2bTZmZ2w4azZsc2RiY3prbTVqeXN0NDlmbSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/heIX5HfWgEYlW/giphy.gif)"`
`}`

A continuación, deberá crear la versión traducida: 

`{`
    `"CGe1P6i8hb6-name": "Página Test 1",`
    `"CGe1P6i8hb6-title": "Página Test 1",`
    `"CGe1P6i8hb6-content": "Hola mundo!\n\nThis is my first website!\n\n![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExeDMzcnBvN3ZqOW8yemV2bTZmZ2w4azZsc2RiY3prbTVqeXN0NDlmbSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/heIX5HfWgEYlW/giphy.gif)"`
`}`

A continuación, seleccione la página de destino y haga clic en el menú de tres puntos situado a la derecha. Verás la opción «importar traducción». Al hacer clic, cargue el archivo que acaba de crear y, a continuación, seleccione en el menú el idioma asociado.

![spanish](https://github.com/EyeSeeTea/home-page-app/assets/108925044/b58ba183-f957-48be-bbba-1272953ee12a)

## Desarrollada por

[EyeSeeTea](https://eyeseetea.com/) (EST) es una empresa española de consultoría tecnológica.La misión principal de EST es hacer que la tecnología sea útil para el desarrollo humano a través de la ciencia y las organizaciones sin ánimo de lucro.La plantilla de EST está compuesta por ingenieros e informáticos con amplia experiencia en ciencias biológicas, telecomunicaciones y cooperación al desarrollo.

## Patrocinada por

Homepage App es sostenible gracias a los socios para los que construimos soluciones DHIS2 personalizadas. Ha sido financiada por Samaritan's Purse y la OMS para ayudar a los países a reforzar la recopilación y el uso de datos sanitarios a través de DHIS2. Además, la Plataforma Integrada de Datos de la OMS (WIDP, por sus siglas en inglés), en la que varios departamentos y unidades de la OMS comparten un alojamiento dedicado y el mantenimiento proporcionado por EyeSeeTea, respalda algunas nuevas características específicas.
 
El acuerdo a largo plazo que EyeSeeTea mantiene con la OMS para este mantenimiento incluye el mantenimiento de esta aplicación, asegurando que siempre funcionará al menos con la última versión de WIDP. Nos apasiona tanto DHIS2 como el código abierto, por lo que devolver a la comunidad a través de un desarrollo dedicado al código abierto es y será siempre parte del compromiso de EyeSeeTea.

También puedes [apoyar nuestro trabajo a través de una contribución única o convirtiéndote en patrocinador regular de github](https://github.com/sponsors/EyeSeeTea).

## Versiones DHIS2

Esta aplicación se ha desarrollado específicamente para las versiones 2.35-2.40 de DHIS2.