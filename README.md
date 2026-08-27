# Curso Completo de TypeScript

### De Cero a Nivel Profesional

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

> Curso completo y gratuito de TypeScript. Aprende desde cero hasta nivel profesional con ejemplos practicos, proyectos reales y las mejores practicas del tipado moderno.

---

## Indice

1. [Caracteristicas del Curso](#caracteristicas-del-curso)
2. [Previsualizacion](#previsualizacion)
3. [Estructura del Proyecto](#estructura-del-proyecto)
4. [Contenido del Curso](#contenido-del-curso)
5. [Proyectos Practicos](#proyectos-practicos)
6. [Tecnologias y Conceptos Cubiertos](#tecnologias-y-conceptos-cubiertos)
7. [Como Usar Este Curso](#como-usar-este-curso)
8. [Prerrequisitos](#prerrequisitos)
9. [Recursos Adicionales](#recursos-adicionales)
10. [Licencia](#licencia)
11. [Contacto](#contacto)

---

## Caracteristicas del Curso

- **10 Modulos completos** — Cubre todo lo que necesitas saber de TypeScript
- **82 Lecciones detalladas** — Teoria y practica en cada una
- **5 Proyectos practicos** — Aplica todo lo aprendido
- **Codigo fuente de cada ejemplo** — Copia, pega y experimenta
- **Responsive Design (mobile-first)** — Disena para todos los dispositivos
- **Tema claro y oscuro** — Interfaz adaptable a preferencias
- **HTML semantico y accesible** — Sigue los estandares web
- **TypeScript de punta a punta** — Tipos, interfaces, genericos, POO y DOM
- **Sin dependencias externas** — HTML, CSS y JS puro
- **Contenido lineal y legible** — Cada leccion se muestra completa sin acordiones
- **Navegacion funcional** — Enlaces de nav que llevan a cada seccion
- **Jerarquia de encabezados correcta** — H1 > H2 > H3 > H4 para SEO y accesibilidad

---

## Previsualizacion

Este curso es una **aplicacion web interactiva** que funciona directamente en tu navegador. No necesitas instalar nada para leerlo.

| Caracteristica | Descripcion |
|:---:|:---|
| **Tema Claro / Oscuro** | Alterna entre ambos temas con un solo clic. Los estilos se guardan automaticamente en localStorage. |
| **Totalmente Responsive** | Se adapta a pantallas de escritorio, tablets y moviles con un diseno mobile-first. |
| **Navegacion por Modulos** | Explora los 10 modulos del curso con sus lecciones visibles sin acordiones. |
| **Barra de Progreso** | Visualiza tu avance a medida que completas las lecciones. |
| **Copiar Codigo** | Un clic para copiar cualquier snippet de codigo a tu portapapeles. |
| **Contenido Completo** | Cada leccion muestra todo su contenido: explicacion, ejemplos, codigo y ejercicios. |

---

## Estructura del Proyecto

```
curso-ts/
  index.html              Pagina principal del curso
  css/
    styles.css            Estilos completos con temas claro/oscuro
  js/
    main.js               Interactividad con JavaScript vanilla
  favicon.svg             Icono de la web (SVG)
  favicon.ico             Icono de la web (fallback)
  apple-touch-icon.png    Icono para dispositivos Apple
  og-image.png            Imagen para compartir en redes sociales (Open Graph)
  robots.txt              Instrucciones para motores de busqueda
  sitemap.xml             Mapa del sitio para SEO
  README.md               Este archivo
```

| Archivo | Descripcion |
|:---|:---|
| `index.html` | Estructura HTML completa con todos los modulos, lecciones y ejemplos |
| `css/styles.css` | Diseno responsive, temas, animaciones, Grid, Flexbox y mas |
| `js/main.js` | Navegacion, temas, validacion, IntersectionObserver, copiar codigo |
| `favicon.svg` / `favicon.ico` | Iconos de la pestaña del navegador |
| `og-image.png` | Imagen de previsualizacion para redes sociales (1200x630) |
| `robots.txt` | Directivas para motores de busqueda |
| `sitemap.xml` | Ayuda a Google a indexar el contenido |

---

## SEO y Buenas Practicas

Este proyecto incorpora optimizacion para motores de busqueda (SEO) y buenas practicas de desarrollo web:

- **Meta tags completos** — description, keywords, author, robots, canonical.
- **Open Graph y Twitter Cards** — para una buena previsualizacion al compartir en redes.
- **Datos estructurados JSON-LD** — marcado `Course` para que Google muestre el curso enriquecido.
- **Fuentes web (Google Fonts)** — Inter y JetBrains Mono para tipografia consistente.
- **HTML semantico y accesible** — encabezados jerarquicos (H1-H4), roles ARIA, labels en formularios.
- **Responsive design** — mobile-first, se adapta a movil, tablet y escritorio.
- **Tema claro/oscuro** — con deteccion de preferencia del sistema y persistencia en localStorage.
- **Velocidad** — preconnect para fuentes, sin librerias externas pesadas.

---

## Contenido del Curso

### Modulo 1: Fundamentos y Configuracion

| Leccion | Temas Clave |
|:---|:---|
| 1.1 Que es TypeScript y por que usarlo | Tipado estatico, TS vs JS, ventajas, historia |
| 1.2 Instalacion y primer programa | npm, tsc --init, compilar tu primer archivo |
| 1.3 El compilador tsc y el flujo de compilacion | Transpilacion, borrado de tipos, flags basicas |
| 1.4 tsconfig.json: la configuracion del proyecto | target, strict, outDir, include/exclude |
| 1.5 TypeScript en el navegador con HTML y CSS | Scripts con module, build para el browser |
| 1.6 Type checking: errores en tiempo de diseno | Errores tempranos, IntelliSense, diagnostico |
| 1.7 Inferencia de tipos y anotaciones basicas | Inferencia, anotaciones explicitas, buenas practicas |
| 1.8 Ejercicio: configura tu primer proyecto | Proyecto real desde cero con tsconfig estricto |

### Modulo 2: Tipos Primitivos y Anotaciones

| Leccion | Temas Clave |
|:---|:---|
| 2.1 string, number y boolean | Primitivos tipados, operaciones seguras |
| 2.2 Arrays y Tuplas | T[], readonly, tuplas con extremos fijos |
| 2.3 any, unknown y never | Cuando usarlos, diferencias, seguridad |
| 2.4 void: funciones sin retorno | Funciones que no devuelven nada |
| 2.5 null y undefined (strictNullChecks) | Control estricto de nulabilidad |
| 2.6 bigint y symbol | Numeros grandes y claves unicas |
| 2.7 Aserciones de tipo: as y as const | Casting controlado, literales readonly |
| 2.8 Ejercicio: catalogo de un videojuego | Modelar un catalogo con tipos primitivos |

### Modulo 3: Tipado Avanzado

| Leccion | Temas Clave |
|:---|:---|
| 3.1 Union types y narrowing | Uniones, reduccion de tipos con condicionales |
| 3.2 Literal types | Literales exactos, combinacion con unions |
| 3.3 Enums | Enums numericos y de string, const enum, alternativas |
| 3.4 Type aliases | alias para tipos, composicion reutilizable |
| 3.5 Type guards y predicados de tipo | typeof, instanceof, funciones isTipo |
| 3.6 Intersection types | Combinar tipos con & , tipos compuestos |
| 3.7 Optional chaining y nullish coalescing tipados | ?. y ?? con seguridad de tipos |
| 3.8 Ejercicio: validador de formularios tipado | Validar formularios con unions y guards |

### Modulo 4: Interfaces y Objetos

| Leccion | Temas Clave |
|:---|:---|
| 4.1 Objetos tipados | Anotaciones de objetos, shape |
| 4.2 Interfaces: sintaxis y uso | Declaracion de interfaces, contratos |
| 4.3 Propiedades opcionales y readonly | Campos opcionales, inmutabilidad |
| 4.4 Extension de interfaces (extends) | Herencia de contratos entre interfaces |
| 4.5 Index signatures (diccionarios) | Acceso dinamico con claves tipadas |
| 4.6 Structural typing (duck typing) | Compatibilidad por forma, no por nombre |
| 4.7 interface vs type: cuando usar cada uno | Diferencias, criterios de eleccion |
| 4.8 Ejercicio: sistema de usuarios con interfaces | Modelar usuarios, roles y perfiles |

### Modulo 5: Funciones con Tipos

| Leccion | Temas Clave |
|:---|:---|
| 5.1 Parametros y retorno tipados | Firmas, chequeo de argumentos |
| 5.2 Parametros opcionales, por defecto y rest | ? , valores por defecto, rest tipado |
| 5.3 Funciones como valores y callbacks | Tipos de funcion, invocables, retourno |
| 5.4 Params objetos: como tipar el objeto de config | Tipar parametros por objeto nombrado |
| 5.5 Return types y never | Retornos explicitos, funciones que nunca retornan |
| 5.6 Overloads de funciones | Multiples firmas para una funcion |
| 5.7 this en funciones tipadas | Tipar el contexto this de metodos y callbacks |
| 5.8 Ejercicio: pipeline de transformacion de datos | Componer funciones tipadas en cadena |

### Modulo 6: Clases y POO

| Leccion | Temas Clave |
|:---|:---|
| 6.1 Clases con TypeScript | Campos, constructor, property initialization |
| 6.2 Modificadores de acceso | public, private, protected, readonly |
| 6.3 Herencia, super y sobrecarga de metodos | extends, super, override |
| 6.4 Clases abstractas | Clases base, metodos abstractos |
| 6.5 Static, miembros de clase | Miembros estaticos, contadores, factory |
| 6.6 Getters y setters | Propiedades computadas, encapsulamiento |
| 6.7 Implements: clases que cumplen interfaces | Contratos implementados por clases |
| 6.8 Mixins y composicion | Reutilizar comportamiento sin herencia |
| 6.9 Ejercicio: gestor de tareas con POO | Tareas, estados y prioridades con clases |

### Modulo 7: Genericos

| Leccion | Temas Clave |
|:---|:---|
| 7.1 Por que genericos: el problema de any | Reutilizacion segura, perdida de tipos |
| 7.2 Tipos genericos en funciones | T, U, inferencia, arrays genericos |
| 7.3 Clases genericas y constrains | T extends, limites de tipos |
| 7.4 Genericos con default types | Valores por defecto en tipos |
| 7.5 Genericos en interfaces y alias | Contratos parametrizados |
| 7.6 Utilidades de tipos (built-ins) | Partial, Pick, Omit, Record, ReturnType, etc. |
| 7.7 Template literal types | Cadenas tipadas con ${...} |
| 7.8 Ejercicio: repositorio generico reutilizable | CRUD generico para cualquier modelo |

### Modulo 8: Modulos y DOM

| Leccion | Temas Clave |
|:---|:---|
| 8.1 Concepto de modulos (export/import) | Archivos, exportaciones, imports nombrdos |
| 8.2 Seleccion de elementos del DOM | querySelector tipado, HTMLElement |
| 8.3 Tipos de eventos | Event, KeyboardEvent, MouseEvent |
| 8.4 Crear y manipular elementos | createElement, textContent, atributos |
| 8.5 Fetch tipado y manejo de respuestas | fetch<T>, respuestas tipadas, estados |
| 8.6 Tipos para storage local (localStorage) | Serializar, parsear y tipar datos |
| 8.7 Web APIs: timers, geolocation, canvas | setTimeout, geolocation y canvas tipados |
| 8.8 Ejercicio: lista de tareas con DOM tipado | CRUD por DOM con datos tipados |

### Modulo 9: Ecosistema y Herramientas

| Leccion | Temas Clave |
|:---|:---|
| 9.1 tsconfig en profundidad | Mapa de opciones, proyectos compuestos |
| 9.2 Modo observador y compilacion | tsc --watch, incremental, watch files |
| 9.3 Strict mode completo y flags de control | strict, noImplicitAny, strictNullChecks |
| 9.4 Tipos de terceros y DefinitelyTyped | @types, tipos de librerias populares |
| 9.5 TypeScript con Node: ts-node y tsx | Ejecutar TS en servidor y scripts |
| 9.6 Linters y formatters: ESLint + Prettier | Reglas, integracion con TS |
| 9.7 Testing con TypeScript (Vitest) | describe/test/expect con tipos |
| 9.8 Promesas y async/await tipado | Promise<T>, respuestas desconocidas, narrow |
| 9.9 Ecosistema real: frameworks y librerias | React, Vue, Next y el rol de los tipos |

### Modulo 10: Proyecto Final Integrador

| Leccion | Temas Clave |
|:---|:---|
| 10.1 Objetivo y plan del proyecto | App de presupuesto, alcance y arquitectura |
| 10.2 Configuracion del proyecto | Vite, estructura de carpetas, tsconfig |
| 10.3 Modelo de datos con interfaces | Ingreso, Gasto, Categoria y Tipos |
| 10.4 Almacen y repositorio genericos | Almacen local, Repositorio<T> reutilizable |
| 10.5 Logica del negocio con clases | Servicios, resumenes, calculos |
| 10.6 Render de la tabla en el DOM | Renderizar movimientos tipados |
| 10.7 Integracion: formulario, eventos y main | Conectar UI, eventos y datos |
| 10.8 Build, certificacion y cierre del curso | Build de produccion, checklist final |

---

## Proyectos Practicos

| Proyecto | Tecnologias Principales | Dificultad |
|:---|:---|:---:|
| Mi Presupuesto | Interfaces, Genericos, POO, localStorage | Avanzado |
| Gestor de Tareas con POO | Clases, CRUD, Repositorio Generico | Intermedio |
| Validador de Formularios | Unions, Narrowing, Type Guards | Basico |
| Tienda con Repositorio Generico | Genericos, CRUD, Tipos | Intermedio |
| Dashboard del Clima | Fetch Tipado, Async/Await, DOM | Intermedio |

---

## Tecnologias y Conceptos Cubiertos

### Fundamentos de TypeScript

- Que es TypeScript y el flujo de compilacion con tsc
- tsconfig.json, strict mode y flags de control
- Inferencia de tipos y anotaciones
- Type checking y errores en tiempo de diseno

### Tipos, Interfaces y Objetos

- Primitivos: string, number, boolean, null, undefined, bigint, symbol
- Arrays y tuplas, any, unknown, never y void
- Union types, literal types, enums y type aliases
- Interfaces, extension, propiedades opcionales y readonly
- Structural typing, index signatures, intersection types
- interface vs type y criterios de eleccion

### Funciones y Tipado Avanzado

- Parametros tipados, opcionales, por defecto y rest
- Callbacks, funcion como valor y retorno tipado
- Overloads, this tipado y funciones que nunca retornan
- Type guards, predicados de tipo y narrowing
- Optional chaining y nullish coalescing tipados
- Genericos: funciones, clases, constrains y defaults
- Utilidades de tipos y template literal types

### POO y Clases

- Clases, constructor y property initialization
- Modificadores de acceso y readonly
- Herencia, super, override y clases abstractas
- Static, getters/setters, implements, mixins

### Modulos, DOM y APIs

- export/import y organizacion por archivos
- Seleccion, creacion y manipulacion de elementos typada
- Tipos de eventos y delegacion
- Fetch tipado, Promise<T> y async/await
- localStorage tipado, timers, geolocation y canvas

### Herramientas y Ecosistema

- ts-node, tsx y Vite
- ESLint y Prettier con TypeScript
- Testing con Vitest y tipos de terceros (DefinitelyTyped)
- Frameworks: React, Vue, Next y el tipado real

### Accesibilidad

- ARIA labels, roles, live regions
- Navegacion por teclado completa
- Focus management y focus visible
- Contraste de colores (WCAG 2.1 AA)
- Semantic HTML structure
- Formularios accesibles con labels asociados

---

## Como Usar Este Curso

### 1. Clonar o descargar

```bash
git clone https://github.com/Dvskked/curso-ts.git
```

### 2. Abrir en tu navegador

Simplemente abre el archivo `index.html` en tu navegador. No necesitas un servidor local.

### 3. Explorar los modulos

Navega por la barra de menu para ir a cualquier seccion del curso. Cada modulo contiene sus lecciones con contenido completo visible: explicaciones, ejemplos de codigo, comparaciones y ejercicios practicos.

### 4. Practicar con los ejemplos

Cada leccion incluye codigo que puedes copiar y experimentar. Modifica los valores, cambia los tipos, rompe las cosas. El tipado te mostrara tus errores al instante.

### 5. Construir los proyectos

Lee la planificacion de cada proyecto, intenta construirlo por tu cuenta primero, compara tu solucion con la del curso, refactoriza y mejora tu codigo.

---

## Prerrequisitos

| Requisito | Detalle |
|:---|:---|
| Navegador web moderno | Chrome 90+, Firefox 90+, Edge 90+, Safari 15+ |
| Editor de codigo | VS Code (recomendado), Sublime Text |
| Node.js (opcional) | Para compilar tipos en la practica no es obligatorio |
| Computadora basica | Con sistema operativo funcional y conexion a internet |
| Ganas de aprender | Curiosidad, paciencia y practica constante |

No se requieren conocimientos previos de TypeScript. Este curso parte desde cero: que es, como instalar el compilador y como funciona la inferencia. Experiencia basica con JavaScript y HTML es un plus pero no obligatoria.

---

## Recursos Adicionales

### Documentacion Oficial

| Recurso | URL |
|:---|:---|
| TypeScript Handbook | [typescriptlang.org/docs](https://www.typescriptlang.org/docs/) |
| TypeScript Playground | [typescriptlang.org/play](https://www.typescriptlang.org/play/) |
| TypeScript Deep Dive | [basarat.gitbook.io/typescript](https://basarat.gitbook.io/typescript/) |
| Total TypeScript | [totaltypescript.com](https://www.totaltypescript.com/) |
| MDN Web Docs | [developer.mozilla.org](https://developer.mozilla.org/) |

### Herramientas de Desarrollo

| Herramienta | URL |
|:---|:---|
| VS Code | [code.visualstudio.com](https://code.visualstudio.com/) |
| Vite | [vitejs.dev](https://vitejs.dev/) |
| ts-node | [typestrong.org/ts-node](https://typestrong.org/ts-node/) |
| typescript-eslint | [typescript-eslint.io](https://typescript-eslint.io/) |
| Vitest | [vitest.dev](https://vitest.dev/) |

### Practica y Comunidad

| Recurso | Plataforma |
|:---|:---|
| TypeHero | Retos diarios de tipos |
| Exercism TypeScript | Ejercicios gratuitos mentoreados |
| Dev.to | Comunidad de desarrolladores |
| Stack Overflow | Resolucion de dudas |

---

## Licencia

```
MIT License

Copyright (c) 2026 Andres Felipe Forero Sanchez

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Contacto

| Plataforma | Enlace |
|:---|:---|
| GitHub | [github.com/Dvskked](https://github.com/Dvskked) |
| Email | [siriusplanet76@gmail.com](mailto:siriusplanet76@gmail.com) |
| Portfolio | [dvskked.github.io/andres.github.io](https://dvskked.github.io/andres.github.io/) |

> Tienes preguntas, sugerencias o encontraste un error? No dudes en contactarme o abrir un [issue](https://github.com/Dvskked/curso-ts/issues) en el repositorio.

---

Hecho con TypeScript y pasion por Andres Felipe Forero Sanchez.