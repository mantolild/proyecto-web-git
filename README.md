# Proyecto Web con Git y GitHub

Página web estática desarrollada en **HTML5 puro** como práctica del módulo optativo de informática para aplicar el control de versiones distribuido con **Git** y el flujo de trabajo colaborativo mediante ramas y *Pull Requests* en **GitHub**.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)
   
## Instalación

Para obtener una copia local de este proyecto y visualizar la página web en tu equipo, sigue estos pasos:

1. **Clonar el repositorio** desde GitHub ejecutando en tu terminal:
   ```bash
   git clone https://github.com/mantolild/proyecto-web-git.git
   ```
2. **Acceder a la carpeta del proyecto:**
   ```bash
   cd proyecto-web-git
   ```
3. **Visualizar la página web:** abre tu explorador de archivos, entra en la carpeta `proyecto-web-git` y haz doble clic sobre `index.html` para abrirlo directamente en cualquier navegador web.   
   
## Estructura

El repositorio mantiene únicamente los archivos esenciales del proyecto gracias a la exclusión de carpetas temporales del editor:

```text
proyecto-web-git/
├── .gitignore    # Configurado para ignorar la carpeta local .vscode/
├── index.html    # Documento principal con la estructura y mejoras de la web
└── README.md     # Documentación completa del proyecto en formato Markdown
```

## Mejoras

Partiendo de una plantilla HTML básica, se han implementado tres mejoras funcionales mediante ramas independientes:

1. **Menú de navegación (`feature/menu`):** Barra de navegación superior (`<nav>`) con enlaces internos (`#sobre-proyecto`, `#comandos-git`, `#contacto`) que permiten saltar directamente a cada sección del documento.
2. **Tabla de información (`feature/tabla`):** Tabla estructurada (`<table>`) con cabecera y cuatro filas que resume los comandos básicos de Git (`git init`, `git add`, `git commit`, `git push`), su área de actuación y su propósito.
3. **Pie de página (`feature/footer`):** Sección final (`<footer>`) con información de autoría, un enlace interno para volver arriba y dos enlaces externos hacia el repositorio en GitHub y la documentación oficial de Git.


## Control de versiones

* **Utilidad de Git:** Git es un sistema de control de versiones distribuido que permite registrar el historial completo de cambios de un proyecto a lo largo del tiempo. Facilita volver a versiones anteriores si ocurre algún error, auditar qué se modificó en cada momento y mantener el código organizado sin necesidad de duplicar carpetas manuales.
* **Diferencia entre Git y GitHub:** Mientras que **Git** es la herramienta que se instala y ejecuta de forma local en nuestro ordenador para gestionar las instantáneas (*commits*) y ramas del repositorio, **GitHub** es una plataforma en la nube que aloja esos repositorios de forma remota, permitiendo respaldar el código, colaborar en equipo y revisar cambios mediante herramientas web como las *Pull Requests*.
* **Ventajas de trabajar mediante ramas:** Crear una rama independiente para cada nueva funcionalidad (`feature/menu`, `feature/tabla`, `feature/footer`) aísla el desarrollo en curso respecto a la rama principal (`main`). De este modo, si una mejora queda a medias o contiene fallos, la versión estable del proyecto nunca se ve afectada, y solo se integra en `main` una vez probada y revisada.