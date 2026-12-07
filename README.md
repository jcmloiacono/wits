# WITS — World ITS Website

[English](#english) | [Italiano](#italiano) | [Español](#español)

## English

A historical version of the World ITS website, presenting an IT services business focused on computing, telecommunications and security systems. I developed the website in its entirety. The Spanish-language site includes company information, services, a portfolio, team information and contact forms.

### Technology and structure

The repository contains HTML, CSS and JavaScript generated with Adobe Muse, together with image assets and PHP form-processing scripts.

- `index.html` — main page and site sections.
- `css/`, `assets/` and `images/` — styles and visual assets.
- `scripts/` — JavaScript dependencies and generated PHP form handlers.
- `sitemap.xml` — sitemap from this version of the site.

### Local preview

To preview the static content, start a server from the repository root:

~~~sh
python3 -m http.server 8000
~~~

Open `http://localhost:8000/`. This static preview does not execute PHP; the forms require a compatible PHP and mail configuration.

### Notes

This is a historical snapshot. External dependencies, form handling, contact information and content should be reviewed before reuse or deployment. Some scripts are referenced using HTTP and may be blocked when served over HTTPS. Site metrics in the page are historical content, not verified current results. The website and its forms were not run during this documentation review.

## Italiano

Versione storica del sito di World ITS, dedicato a servizi informatici, telecomunicazioni e sistemi di sicurezza. Ho sviluppato l'intero sito web. Il sito in spagnolo presenta l'azienda, i servizi, il portfolio, il team e moduli di contatto.

Il repository contiene HTML, CSS e JavaScript generati con Adobe Muse, immagini e script PHP per i moduli. `index.html` contiene la pagina principale; `css/`, `assets/`, `images/` e `scripts/` raccolgono stili, risorse e codice.

Per visualizzare i contenuti statici, esegui dalla cartella principale:

~~~sh
python3 -m http.server 8000
~~~

Apri `http://localhost:8000/`. L'anteprima statica non esegue PHP; i moduli richiedono un ambiente PHP e una configurazione di posta compatibili.

Questa versione storica richiede una verifica di dipendenze esterne, moduli, contatti e contenuti prima del riutilizzo o della pubblicazione. Alcuni script usano HTTP e potrebbero essere bloccati su HTTPS. I dati numerici presenti nella pagina sono contenuti storici e non risultati attuali verificati. Il sito e i moduli non sono stati eseguiti durante questa revisione della documentazione.

## Español

Versión histórica del sitio de World ITS, dedicado a servicios informáticos, telecomunicaciones y sistemas de seguridad. Desarrollé el sitio web completo. El sitio presenta la empresa, sus servicios, el portafolio, el equipo y formularios de contacto.

El repositorio contiene HTML, CSS y JavaScript generados con Adobe Muse, imágenes y scripts PHP para los formularios. `index.html` contiene la página principal; `css/`, `assets/`, `images/` y `scripts/` reúnen los estilos, recursos y código.

Para visualizar el contenido estático, ejecuta desde la carpeta principal:

~~~sh
python3 -m http.server 8000
~~~

Abre `http://localhost:8000/`. La vista estática no ejecuta PHP; los formularios requieren un entorno PHP y una configuración de correo compatibles.

Antes de reutilizar o desplegar esta versión histórica, conviene revisar las dependencias externas, los formularios, los contactos y los contenidos. Algunos scripts usan HTTP y podrían bloquearse en HTTPS. Las cifras de la página son contenido histórico y no resultados actuales verificados. El sitio y sus formularios no se ejecutaron durante esta revisión de la documentación.
