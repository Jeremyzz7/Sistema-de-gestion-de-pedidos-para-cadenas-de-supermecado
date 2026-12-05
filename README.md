[README.md](https://github.com/user-attachments/files/35901139/README.md)
# Sistema de Gestión de Pedidos · Súper Mercado Express

Interfaces de usuario (frontend) para el sistema de gestión de pedidos de una cadena de supermercados, programadas en **HTML5, CSS3 y JavaScript**. El proyecto implementa los diez Requerimientos de Interfaz de Usuario (RIU 1 al 10, incluidos 6.1, 6.2 y 6.3) con dos perfiles diferenciados: **admin** y **user**.

> Proyecto académico de la **Evaluación 3** de la asignatura *Interfaces de Usuario*, Universidad de Talca.

---

## Contenido

1. [Contexto académico](#1-contexto-académico)
2. [Equipo](#2-equipo)
3. [Cómo ejecutar el sistema](#3-cómo-ejecutar-el-sistema)
4. [Credenciales de prueba](#4-credenciales-de-prueba)
5. [Funcionalidades por perfil](#5-funcionalidades-por-perfil)
6. [Reglas de negocio y validaciones](#6-reglas-de-negocio-y-validaciones)
7. [Cobertura de los RIU](#7-cobertura-de-los-riu)
8. [Estructura del repositorio y decisiones técnicas](#8-estructura-del-repositorio-y-decisiones-técnicas)
9. [Uso de IA y prompts](#9-uso-de-ia-y-prompts)
10. [Plan de pruebas](#10-plan-de-pruebas)
11. [Hitos y control de versiones](#11-hitos-y-control-de-versiones)
12. [Documentación relacionada](#12-documentación-relacionada)

---

## 1. Contexto académico

| Dato | Detalle |
| --- | --- |
| Universidad | Universidad de Talca |
| Facultad | Facultad de Economía y Negocios |
| Escuela | Escuela de Ingeniería Informática Empresarial |
| Asignatura | Interfaces de Usuario |
| Unidad | Unidad III: Construcción de interfaces de usuario |
| Evaluación | Evaluación 3: Construcción e Implementación (programación) de Interfaz de Usuario para el Sistema de Gestión de Pedidos de una Cadena de Supermercados |
| Académico | M. Sc. Sergio Antonio Baltierra Valenzuela |
| Fecha de entrega | 6 de diciembre de 2026, 23:59 hrs. |

## 2. Equipo

| Integrante | Rol en el equipo | Aportes principales |
| --- | --- | --- |
| **Jeremy Gaete** | **Jefe de Grupo** · administrador del repositorio | Toma de decisiones, coordinación interna y entrega formal de los productos. `COMPLETAR: aportes técnicos` |
| Benjamín Aravena | `COMPLETAR` | `COMPLETAR` |
| Oscar Gómez | `COMPLETAR` | `COMPLETAR` |
| Samuel Rivera Araya | `COMPLETAR` | `COMPLETAR` |

> Sugerencia para completar los aportes: agrupar por módulo (base y control de acceso, módulo `user`, módulo `admin`, refactorización y plan de pruebas, informe).

## 3. Cómo ejecutar el sistema

**Requisitos:** un navegador moderno (Google Chrome, Microsoft Edge o Firefox). No se necesita instalar dependencias ni contar con un servidor, ya que el sistema funciona solo del lado del cliente.

1. Clonar o descargar el repositorio:

   ```bash
   git clone https://github.com/Jeremyzz7/Sistema-de-gestion-de-pedidos-para-cadenas-de-supermecado.git
   ```

   También se puede usar el botón **Code → Download ZIP** de GitHub y descomprimir la carpeta.

2. Abrir el archivo `index.html` con doble clic, o arrastrarlo a una ventana del navegador.

3. Iniciar sesión con alguno de los perfiles de la sección siguiente.

**Alternativa con servidor local.** Si el navegador bloquea la carga de las vistas al abrir el archivo directamente (`file://`), levantar un servidor local desde la carpeta del proyecto y abrir `http://localhost:8000`:

```bash
python -m http.server 8000
```

También sirve la extensión **Live Server** de Visual Studio Code.

## 4. Credenciales de prueba

| Perfil | Usuario | Contraseña |
| --- | --- | --- |
| `admin` | `COMPLETAR` | `COMPLETAR` |
| `user` | `COMPLETAR` | `COMPLETAR` |

- Son credenciales **de prueba** para la evaluación; no corresponden a cuentas reales.
- Tras **3 intentos fallidos** de inicio de sesión aparece el modal «¡Cuenta bloqueada!». El botón «Entendido» reinicia el contador.
- Los perfiles existentes son solo `admin` y `user`.
- Al ser un proyecto frontend sin servidor, el control de acceso es una simulación académica y no reemplaza la seguridad de un sistema real.

## 5. Funcionalidades por perfil

La plantilla es la misma en todas las vistas: **HEAD** fijo, **BODY** dinámico y **FOOT** corporativo. El menú y la «Navegación rápida» cambian según el perfil.

### Perfil `user`

| Vista | Qué permite hacer | RIU |
| --- | --- | --- |
| Home | Dashboard con accesos a Pedidos y Pedidos ingresados. | 2, 3, 9 |
| Pedidos | Registrar un pedido: datos del cliente (RUN, teléfono, correo), detalle de productos con buscador, cantidades, valores y total en CLP. | 4 |
| Pedidos ingresados | Consultar los pedidos registrados; seleccionar uno para editarlo o eliminarlo con confirmación. | 5 |

### Perfil `admin`

| Vista | Qué permite hacer | RIU |
| --- | --- | --- |
| Home | Dashboard con accesos a Productos y Procesamiento. | 2, 3, 8 |
| Productos | Listar, ingresar, editar y eliminar productos, con reglas de stock y de uso. | 6, 6.1, 6.2, 6.3 |
| Procesamiento de pedido | Flujo en dos pasos: seleccionar un pedido y luego revisarlo, dar V.B. y enviarlo a Producción o Bodega. | 7 |

## 6. Reglas de negocio y validaciones

**Acceso y perfiles**
- Bloqueo del login tras 3 intentos fallidos.
- Cada perfil solo ve y accede a sus propias vistas; el sistema bloquea el acceso cruzado entre `admin` y `user`, incluso al escribir la ruta o URL manualmente.
- Botón «Cerrar sesión» disponible en todas las vistas internas.

**Pedidos (`user`)**
- Validación de formato de RUN, teléfono y correo electrónico; máximo de 255 caracteres por campo.
- Modal de error que marca los campos inválidos.
- Tabla con 5 filas iniciales y scroll interno al superar 10 ítems; se pueden agregar y eliminar filas, pero no se elimina una fila con producto cargado ni se deja la tabla sin filas.
- Buscador de productos desde **3 letras**; no muestra productos con stock 0 ni deshabilitados.
- Cantidad máxima de **100 unidades**; valores y total calculados en **CLP**.
- Se exige al menos un producto válido y se pide confirmación al borrar.
- En Pedidos ingresados, la selección es única (un checkbox a la vez) para editar o eliminar; sin selección aparece el modal «Selección Requerida».

**Productos (`admin`)**
- Un producto con **stock 0** pasa automáticamente a estado *Deshabilitado*.
- Si un producto **está en uso**, se bloquean la edición del valor, el deshabilitado manual y la eliminación.
- Modales de confirmación para eliminar y para volver sin guardar.

**Procesamiento de pedido (`admin`)**
- Paso 1: la selección única de un pedido habilita el botón «Procesar Pedidos».
- Paso 2: vista de solo lectura con V.B. (Sí / No / Pendiente); el destino (Producción / Bodega) se habilita al elegir el V.B. y «Aceptar Procesamiento» se activa al completar ambos.

## 7. Cobertura de los RIU

| RIU | Descripción resumida | Vista(s) | Archivo(s) principal(es) |
| --- | --- | --- | --- |
| 1 | Plantilla HEAD / BODY / FOOT | Todas | `index.html`, `css/styles.css` |
| 2 | Login, bloqueo y Dashboard | Login, Home | `js/auth.js`, `js/router.js` |
| 3 | Navegación dinámica por perfil | Home y menús | `js/router.js` |
| 4 | Pedidos | Pedidos (`user`) | `js/pedidos.js` |
| 5 | Pedidos ingresados | Pedidos ingresados (`user`) | `js/pedidos.js` |
| 6 | Gestión de productos | Productos (`admin`) | `js/admin.js` |
| 6.1 | Ingreso de producto | Formulario de producto | `js/admin.js` |
| 6.2 | Edición de producto | Formulario de producto | `js/admin.js` |
| 6.3 | Reglas de stock y uso | Productos (listado y formulario) | `js/admin.js` |
| 7 | Procesamiento de pedido en 2 pasos | Procesamiento (`admin`) | `js/admin.js` |
| 8 | Perfil `admin` | Vistas de administración | `js/router.js` |
| 9 | Perfil `user` | Vistas de operador | `js/router.js` |
| 10 | Control de acceso y restricciones | Todas | `js/auth.js`, `js/router.js` |

La matriz de trazabilidad **Interfaces × RIU**, con cobertura total o parcial y su justificación técnica, está en el informe de la Evaluación 3.

## 8. Estructura del repositorio y decisiones técnicas

```text
Sistema-de-gestion-de-pedidos-para-cadenas-de-supermecado/
├── index.html          # Plantilla única: HEAD, BODY dinámico y FOOT
├── README.md           # Este archivo
├── css/
│   └── styles.css      # Estilos externos: variables, componentes y diseño responsivo
└── js/
    ├── auth.js         # Login, intentos, bloqueo, sesión y logout
    ├── router.js       # Navegación por perfil y verificación de sesión y rol
    ├── pedidos.js      # Perfil user: Pedidos y Pedidos ingresados
    └── admin.js        # Perfil admin: Productos y Procesamiento de pedido
```

**Decisiones técnicas**

- **HTML5, CSS3 y JavaScript nativo (sin frameworks de JavaScript):** los RIU piden comportamiento de interfaz (validaciones, cálculos, modales, control de acceso) que no requiere servidor, y el sistema se ejecuta directamente en el navegador.
- **Separación de responsabilidades:** no hay estilos ni scripts embebidos en el HTML; el CSS es externo y el JavaScript se divide por función y por perfil.
- **Control de acceso en el router:** `router.js` verifica sesión y rol antes de mostrar cada vista, por lo que la restricción no depende solo de ocultar menús.
- **Diseño responsivo:** una sola base de código sirve a oficinas con monitores de escritorio y a bodegas o pisos de venta con dispositivos portátiles.
- **Paleta 60-30-10:** `#F7F9F8` (60 %, fondo), `#114031` (30 %, bloques y contenedores) y `#F28C28` (10 %, acciones primarias), definida como variables CSS.
- **Moneda:** todos los valores se muestran en pesos chilenos (CLP).

## 9. Uso de IA y prompts

El código se generó con apoyo de **Gemini Pro** (Google) y luego se revisó, ejecutó y corrigió manualmente contra los RIU. Los prompts se redactaron con el método **RECETA** (Rol, Entorno, Consigna, Estructura, Tono y Alerta).

| Prompt | Alcance | Archivos |
| --- | --- | --- |
| 1 | Base, layout y control de roles (RIU 1–3 y 8–10) | `index.html`, `css/styles.css`, `js/auth.js`, `js/router.js` |
| 2 | Módulo operador: Pedidos e historial (RIU 4 y 5) | `js/pedidos.js` |
| 3 | Módulo administrador: Productos y procesamiento en 2 pasos (RIU 6 y 7) | `js/admin.js` |
| 4 | Refactorización y plan de pruebas (RIU 1–10) | Todo el proyecto |

Los prompts completos, junto con los hallazgos y los ajustes manuales realizados sobre el código generado, están en el informe de la Evaluación 3.

## 10. Plan de pruebas

El plan sigue la Clase 8 y distingue:

- **Verificación:** pruebas visuales, funcionales (casos positivos, negativos y límite) y de regresión.
- **Validación:** usabilidad, accesibilidad y exploratoria.

Casos límite destacados: 2 vs. 3 intentos fallidos de login, 2 vs. 3 letras en el buscador, cantidad 100 vs. 101, producto con stock 0 y acceso a vistas del otro perfil escribiendo la URL.

Cada caso se traza a un RIU. La tabla completa, con sus resultados y evidencias visuales, está en el informe.

## 11. Hitos y control de versiones

Los avances se suben de forma incremental a este repositorio, según la planificación de tres semanas:

| Semana | Hito | Contenido | RIU |
| --- | --- | --- | --- |
| 1 | 1 | Conformación del equipo, Jefe de Grupo, repositorio público y corrección de la Evaluación 2 | — |
| 1 | 2 | Diseño de prompts (RECETA), maquetación base, Login y control de acceso por perfiles | 1, 2, 3, 8, 9, 10 |
| 2 | 3 | Perfil `user`: Pedidos y Pedidos ingresados | 4, 5 |
| 2 | 4 | Perfil `admin`: Productos y Procesamiento de pedido | 6, 7 |
| 3 | 5 | Refactorización, diseño responsivo y ejecución del plan de pruebas | 1–10 |
| 3 | 6 | Matriz de trazabilidad, informe final y cierre de commits | — |

El historial completo está en la pestaña **Commits** del repositorio.

## 12. Documentación relacionada

- **Informe de la Evaluación 3** (DOCX y PDF): entregado en Educandus por el Jefe de Grupo.
- Informe de la Evaluación 1 e informe de la Evaluación 2 (con las correcciones aplicadas): documentación de diseño que sirve de base a esta implementación.
- *Requerimientos Interfaz de Usuario (RIU).xlsx*: documento de requerimientos entregado por el académico.

---

Proyecto con fines académicos · Universidad de Talca · 2026
