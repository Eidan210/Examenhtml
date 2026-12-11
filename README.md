<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="CostEstimater" width="100%"/>
</a>

<br/>

![HTML5](https://img.shields.io/badge/HTML5-0369A1?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-responsive_·_animaciones-0369A1?style=for-the-badge&logo=css&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-iconos-0369A1?style=for-the-badge&logo=fontawesome&logoColor=white)
![Validación](https://img.shields.io/badge/validación-HTML_nativa-0369A1?style=for-the-badge)

**Estimador de costos de software hecho solo con HTML y CSS.**<br/>
Cuatro pantallas y un formulario con validación nativa.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Sitio web de 4 pantallas, hecho solo con **HTML5** y **CSS3**, que presenta un estimador de costos para proyectos de software. Recorre la bienvenida, un cuestionario de plataforma, el desglose de costos por fase y un formulario de contacto. Es un ejercicio de maquetación: los costos son de ejemplo y no hay lógica de cálculo.

Este repositorio es la **versión entregada como examen**. Parte del proyecto desarrollado en [`ProyectoHTMLCSS`](https://github.com/Eidan210/ProyectoHTMLCSS), donde está el historial con ramas y pull requests, y rehace el formulario de contacto con **validación nativa de HTML** (`required`) y estilos `:valid`/`:invalid`.

![Pantalla de bienvenida de CostEstimater](docs/inicio.webp)

<img src="docs/assets/flow.svg" alt="Bienvenida, cuestionario, costos y contacto" width="100%"/>

## El problema

Quien quiere encargar un software no sabe cuánto puede costar ni en qué se va el presupuesto. El reto era maquetar, solo con HTML y CSS, un flujo claro que guíe al usuario paso a paso y muestre un presupuesto desglosado y comprensible, adaptado a móvil y a escritorio.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **HTML5** | 4 páginas enlazadas con un menú común: bienvenida, cuestionario, costos y contacto. |
| **CSS3** | Variables (`:root`), Flexbox y Grid, `@media` para responsive, `@keyframes` (`fadeUp`), `:hover` y selección de tarjetas con `:checked`. |
| **Font Awesome** | Iconografía del menú y las tarjetas. |
| **Validación HTML5** | Campos `required` agrupados en `fieldset` y bordes verde/rojo con `:valid` y `:invalid`. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Bienvenida, cuestionario, costos y contacto" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Bienvenida** con propuesta de valor, llamada a la acción y tarjetas de beneficios.
- **Cuestionario de plataforma** (Web, Android, iOS) con tarjetas seleccionables marcadas solo con CSS, sin JavaScript.
- **Desglose de costos:** total estimado, barras de porcentaje por fase (diseño, frontend, backend y pruebas) y tabla de horas y precios.
- **Contacto con validación nativa:** campos obligatorios agrupados en `fieldset`, que el navegador valida y que se pintan en verde o rojo según sean válidos. Incluye resumen y recursos.
- **Responsive y animado:** se adapta a móvil y escritorio, con animaciones de entrada y efectos *hover*.

</details>

## Evidencias

| Cuestionario | Desglose de costos | Contacto |
| :---: | :---: | :---: |
| ![Cuestionario de plataforma](docs/cuestionario.webp) | ![Desglose de costos por fase](docs/costos.webp) | ![Formulario de contacto](docs/resumen.webp) |

## Instalación y uso

Sin dependencias:

```bash
git clone https://github.com/Eidan210/Examenhtml.git
cd Examenhtml
```

Abre `login.html` en el navegador (o con **Live Server**) y avanza con **Comenzar**. Los iconos se cargan desde el kit de Font Awesome, así que necesitan conexión a internet.

```text
Examenhtml/
├── login.html · login.css                 # Bienvenida
├── cuestionario.html · cuestionario.css   # Paso 1: plataforma
├── Costos.html · Costos.css               # Pasos 2-3: desglose de costos
├── Resumen.html · Resumen.css             # Paso 4: contacto y recursos
└── *.png                                  # Ilustraciones e iconos
```

## Aprendizajes

- **Maquetar un flujo de varias páginas** con estructura semántica y una navegación coherente.
- **Resolver interacción solo con CSS:** tarjetas seleccionables con `:checked` y efectos con `:hover`, sin una línea de JavaScript.
- **Diseño responsive** con Flexbox, Grid y `@media`, y animaciones de entrada con `@keyframes`.
- **Validar formularios sin JavaScript:** atributos `required` y pseudoclases `:valid`/`:invalid` para dar retroalimentación inmediata.
- **Partir de una base y adaptarla** a nuevos requisitos sin perder el diseño original.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
