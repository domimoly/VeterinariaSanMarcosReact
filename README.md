<div align="center">

# 🐾 Veterinaria San Marcos

### Aplicación web (SPA) para la gestión digital de una clínica veterinaria

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Finalizado-2ea44f?style=for-the-badge)

</div>

---

## 📋 Sobre el proyecto

**Veterinaria San Marcos** es un proyecto académico de la asignatura **Desarrollo FullStack II (DSY1104)**. Simula la plataforma web de una clínica veterinaria de Rancagua que hoy gestiona sus citas y fichas clínicas en papel.

Este repositorio es la **migración a React** del sitio estático original (HTML, CSS y JavaScript). El sitio se reorganizó en componentes reutilizables, y el diseño responsivo pasó a apoyarse en Bootstrap, conservando la paleta de colores original.

> 🎓 Este repositorio corresponde al frontend. Se conecta con 7 microservicios Spring Boot que están en [VeterinariaSanMarcosBackend](https://github.com/domimoly/VeterinariaSanMarcosBackend). La primera versión del sitio está en [VeterinariaSanMarcos](https://github.com/domimoly/VeterinariaSanMarcos).

---

## 📑 Tabla de contenidos

- [Capturas](#-capturas)
- [Funcionalidades](#-funcionalidades)
- [Administración](#️-administración)
- [Agendamiento de citas](#-agendamiento-de-citas)
- [Rutas](#️-rutas)
- [Tecnologías](#️-tecnologías)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Instalación y uso](#-instalación-y-uso)
- [Datos y persistencia](#-datos-y-persistencia)
- [Pruebas](#-pruebas)
- [Producción con Docker](#-producción-con-docker)
- [Autoría](#-autoría)

---

## 📸 Capturas

| Inicio | Tienda |
|---|---|
| ![Portada con el logo de la clínica](capturas/inicio.webp) | ![Catálogo de productos con precio y stock](capturas/tienda.webp) |

| Agendar cita (tutor) | Mi perfil (tutor) |
|---|---|
| ![Paso 2 del agendamiento: semana, día y hora](capturas/agendar-cita.webp) | ![Mascotas y próximas citas del tutor](capturas/mi-perfil.webp) |

| Agenda de citas (recepción) | Reportes (administrador) |
|---|---|
| ![Citas para confirmar o reagendar](capturas/recepcion.webp) | ![Citas, pacientes y servicios más solicitados](capturas/reportes.webp) |

Las personas, mascotas y citas de las capturas son datos de ejemplo.

---

## ✨ Funcionalidades

| | Sección | Qué incluye |
|---|---|---|
| 🏠 | **Inicio** | Portada, servicios destacados, reseñas de clientes, agenda online y video informativo. |
| 🏥 | **Servicios** | Catálogo de 28 servicios en 6 categorías, con detalle por categoría y botón para agendar cada servicio. |
| 📅 | **Agendar cita** | Solicitud de hora en 4 pasos con validaciones según el caso (ver más abajo). |
| ✉️ | **Contacto** | Formulario con validaciones, último mensaje guardado, mapa y botón "Cómo llegar". |
| 📰 | **Blog** | Listado de artículos y detalle de cada uno. |
| 👤 | **Mi perfil** | Datos personales (se guardan en `ms-auth`: RUN con dígito verificador, teléfono, región, comuna y dirección), mascotas, **mis citas** y ficha clínica con vacunas y avisos de vencimiento. |
| 🧑‍⚕️ | **Recepción** | Agenda de todas las citas con filtros, para confirmarlas o reagendarlas, registro y edición de las fichas clínicas de los pacientes y **pedidos de la tienda** (marcar entregado o cancelar). |
| 🛍️ | **Tienda y carrito** | Catálogo desde `ms-productos`, aviso al añadir, contador en el menú (también en el celular), carrito editable con stock real y pago. El catálogo es público; para ver el carrito y pagar hay que iniciar sesión. El tutor revisa sus compras en **Mis pedidos**. |
| 🧭 | **Página 404** | Mensaje claro para direcciones que no existen. |

---

## 🛡️ Administración

El rol **Administrador** tiene acceso total: gestiona las cuentas, ve los reportes del sistema y también entra a la agenda y a las fichas de recepción.

- **Usuarios** (`/admin/usuarios`): consume `ms-auth` (`/api/usuarios`). Crea cuentas con el rol elegido, edita nombre y rol, cambia la contraseña y **desactiva o reactiva** cuentas (una cuenta desactivada no puede iniciar sesión, pero conserva sus datos). El correo no se edita porque identifica a la persona en los demás servicios. El administrador no puede desactivarse ni cambiarse el rol a sí mismo.
- **Productos** (`/admin/productos`): consume `ms-productos` (`/api/productos`). Crea productos, edita precio, stock y descripción, **oculta o muestra** un producto en la tienda y lo elimina (los pedidos anteriores conservan su registro). El código no se puede cambiar.
- **Reportes** (`/admin/reportes`): junta las listas completas de `ms-auth`, `ms-citas` y `ms-mascotas` (el administrador recibe todo, no solo lo propio) y muestra totales, citas por estado, atenciones y pacientes nuevos por mes, servicios más solicitados, usuarios por rol y mascotas por especie. Se puede filtrar por **período** (desde/hasta o atajos) y descargar las atenciones del período en **CSV**.

---

## 📅 Agendamiento de citas

El dueño de la mascota solicita una hora siguiendo cuatro pasos, con un resumen que se va completando a un costado:

| Paso | Qué se elige | Validaciones principales |
|---|---|---|
| **1. Mascota** | Una de sus mascotas y un servicio. | Solo se ofrecen los servicios que corresponden a la mascota. |
| **2. Fecha** | Semana, día y hora. | Horario de atención, duración del servicio, fechas válidas. |
| **3. Tutor** | Teléfono, correo y medio de recordatorio. | Teléfono y correo obligatorios y con formato válido. |
| **4. Confirmar** | Revisión final. | Confirmación explícita y revalidación de la hora. |

Al enviar, la solicitud queda en estado **Pendiente**. La clínica debe **confirmarla o proponer otro horario**, y el dueño puede revisar el estado y cancelarla desde *Mi perfil → Mis citas*.

### Reglas del caso que se aplican

| Regla | Detalle |
|---|---|
| **Servicio según la mascota** | Se filtra por especie, sexo y peso. Por ejemplo, la vacuna Triple Felina solo aparece para gatos y la desparasitación se ofrece según el peso del perro. |
| **Esterilización** | No se ofrece a una mascota que ya está esterilizada. |
| **Urgencias** | Las urgencias, la cesárea de urgencia y la hospitalización no se agendan en línea: se indica llamar a la clínica. |
| **Horario de atención** | Lunes a viernes 09:00–13:00 y 14:00–18:00, sábado 10:00–13:00, domingo cerrado. |
| **Duración del servicio** | Las horas se ofrecen cada 30 minutos. Un servicio largo reserva varios bloques seguidos y debe terminar antes del cierre de su tramo. |
| **Cupos** | 3 por bloque (uno por médico veterinario). |
| **Anticipación** | Mínimo 2 horas y máximo 4 semanas. |
| **Una cita por mascota al día** | Evita solicitudes duplicadas. Una cita cancelada libera el cupo. |

### Estados de una cita

| Estado | Quién lo define |
|---|---|
| **Pendiente** | Se asigna al enviar la solicitud. |
| **Confirmada** / **Reagendada** | La clínica, desde *Recepción → Agenda de citas*. |
| **Cancelada** | El dueño, mientras la cita no haya llegado. |

### Cómo se guarda una cita

Las citas viven en la base de datos de **`ms-citas`** (puerto 8085, `veterinaria_citas`) y el frontend las consume con `src/services/citaService.js`, que traduce la respuesta de la API a esta forma (el **contrato** que usan los componentes). El tutor recibe solo sus citas y la recepción recibe la agenda completa:

| Campo | Ejemplo | Quién lo define |
|---|---|---|
| `id` | `1760000000000` | Se genera al enviar la solicitud. |
| `codigo` | `"SM-000000"` | Se genera al enviar la solicitud. |
| `mascotaId`, `mascotaNombre`, `especie` | `1`, `"Max"`, `"Perro"` | Mascota elegida por el dueño. |
| `servicioId`, `servicioNombre` | `"consulta-general"`, `"Consulta General"` | Servicio elegido (ver `src/data/servicios.js`). |
| `duracion`, `duracionMin`, `precio` | `"30 min"`, `30`, `"$15.000"` | Copiados del servicio al momento de agendar. |
| `fecha` | `"2026-10-14"` | Formato `AAAA-MM-DD`. |
| `hora` | `"10:30"` | Formato `HH:MM`, dentro del horario de atención. |
| `observaciones` | `"Alergia al pollo"` | Antecedentes escritos por el dueño. |
| `tutor` | `{ run, nombre, apellidos, telefono, correo, medioRecordatorio }` | Datos de contacto del dueño. |
| `estado` | `"Pendiente"` | Nace como `Pendiente`; la clínica lo cambia. |
| `nota` | `"La clínica propuso este nuevo horario..."` | **Opcional.** Solo la agrega la clínica, y se muestra al dueño. |
| `creadaEn` | `"2026-10-11T15:00:00.000Z"` | Fecha y hora de creación (ISO). |

**Qué hace el módulo de recepción** (`/recepcion`):
- **Confirmar:** `PUT /api/citas/{id}/confirmar` (la cita pasa a `"Confirmada"`).
- **Proponer otro horario:** `PUT /api/citas/{id}/reagendar` con `fecha`, `hora` y el motivo en `nota` (la cita pasa a `"Reagendada"`).
- **Cancelar** (tutor o recepción): `PUT /api/citas/{id}/cancelar`.
- El cupo de un horario se calcula en `ms-citas` a partir de las citas cuyo `estado` **no** es `"Cancelada"`, así que cancelar o reagendar libera el cupo automáticamente. Las horas libres se consultan con `GET /api/citas/disponibilidad?fecha=AAAA-MM-DD&servicio=<id>`.

> ⚠️ **Dos fuentes de reglas.** Las reglas de la agenda (horario, bloques de 30 min, 3 cupos por bloque, anticipación de 2 horas a 4 semanas) las **aplica `ms-citas`**; el frontend solo dibuja los días y las horas con esos mismos valores (`src/data/clinica.js`). Si se cambian, deben cambiarse en ambos lados. El `id` de cada servicio del frontend es el `codigo` del servicio en `ms-servicios`.

---

## 🗺️ Rutas

| Ruta | Vista |
|---|---|
| `/` | Inicio |
| `/servicios` | Catálogo de servicios |
| `/servicios/:categoria` | Detalle de una categoría (ej. `/servicios/cirugias`) |
| `/agendar-cita` | Solicitud de cita |
| `/agendar-cita?servicio=<id>` | Solicitud con el servicio ya elegido (ej. `?servicio=consulta-general`) |
| `/contacto` | Formulario de contacto y mapa |
| `/blog` | Listado de artículos |
| `/blog/:slug` | Detalle de un artículo (ej. `/blog/01`) |
| `/nosotros` | Quiénes somos, reseñas y datos de la clínica |
| `/login` | Iniciar sesión |
| `/registro` | Crear cuenta de tutor (también desde *Registrarse* en el menú) |
| `/mi-perfil` | Perfil, mascotas, citas y ficha clínica |
| `/mi-perfil#mis-citas` | Perfil, directo a la sección de citas |
| `/recepcion` | Recepción: agenda de citas (confirmar y reagendar). También la ve el administrador |
| `/admin/usuarios` | Administración: crear, editar, asignar rol y desactivar cuentas (solo administrador) |
| `/admin/reportes` | Administración: reportes de cuentas, citas y mascotas (solo administrador) |
| `/recepcion/fichas` | Recepción: fichas clínicas de los pacientes |
| `/recepcion/pedidos` | Recepción y administrador: pedidos de la tienda (ver detalle, marcar entregado, cancelar) |
| `/admin/productos` | Administración: catálogo de la tienda (solo administrador) |
| `/tienda` | Catálogo de productos (público) |
| `/carrito` | Carrito y pago (requiere sesión; el carrito se conserva en el navegador y, al ingresar, se vuelve a él) |
| `/mis-pedidos` | Historial de compras del tutor |
| `*` | Página no encontrada |

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|---|---|
| **React 19** | Interfaz basada en componentes y estado |
| **Vite** | Servidor de desarrollo y compilación |
| **React Router** | Navegación entre vistas sin recargar la página |
| **React Bootstrap / Bootstrap 5** | Diseño responsivo (grilla, navbar, formularios, tablas) |
| **Font Awesome** | Íconos vectoriales (cargado por CDN) |
| **ESLint** | Revisión de calidad del código |

---

## 📁 Estructura del proyecto

```
VeterinariaSanMarcosReact/
│
├── capturas/                 → Imágenes de este README
│
├── public/
│   └── img/                  → Imágenes del sitio
│
├── src/
│   ├── components/           → Piezas compartidas (Navegacion, TarjetaServicio, FormularioContacto...)
│   │   ├── Admin/            → Piezas de administración (MenuAdmin, FormularioUsuario, FormularioProducto)
│   │   ├── Errores/          → Páginas y límites de error
│   │   ├── Recepcionista/    → Piezas de la vista de recepción (TablaCitas, ReagendarCita, FormularioRegistroClinico...)
│   │   ├── Tienda/           → Piezas de los pedidos (EstadoPedido, LineasPedido)
│   │   └── Tutor/            → Piezas de las vistas del tutor (PasoMascota, TarjetaCita, HistorialMascota...)
│   ├── pages/                → Vistas públicas (Inicio, Servicios, Contacto, Blog...)
│   │   ├── Admin/            → Vistas de administración (Usuarios, Productos, Reportes)
│   │   ├── Errores/          → Sin sesión, sin permiso y error del servidor
│   │   ├── Recepcionista/    → Vistas de recepción (AgendaCitas, FichasPacientes) y su hoja Recepcionista.css
│   │   └── Tutor/            → Vistas del tutor (MiPerfil, AgendarCita) y su hoja de estilos Tutor.css
│   ├── data/                 → Datos y configuración compartidos (servicios, blog, citas, clinica...)
│   │   └── Tutor/            → Datos propios del tutor (usuario, mascotas, regiones)
│   ├── hooks/                → Hooks propios (renovación de sesión, contador del carrito)
│   ├── services/             → Llamadas a los microservicios
│   ├── utils/                → Lógica auxiliar (fechas, horarios y reglas de citas)
│   ├── test/                 → Configuración de las pruebas
│   ├── App.jsx               → Rutas de la aplicación
│   ├── App.css               → Estilos compartidos sobre Bootstrap
│   ├── index.css             → Variables de color y estilos base
│   └── main.jsx              → Punto de entrada
│
├── index.html
└── package.json
```

**Organización por roles:** lo que ven todos los usuarios o usan varios roles va en la raíz de cada carpeta; lo exclusivo de un rol va dentro de la carpeta de ese rol (`Tutor`, `Recepcionista` y `Admin`). Por ejemplo, `PasoFecha` y las insignias de estado las usan ambos roles, así que viven en la raíz y en `App.css`. Las pruebas viven junto al archivo que prueban (`*.spec.jsx`).

**Criterio de organización:** una *página* decide qué mostrar y de dónde saca los datos; un *componente* es una pieza visual que recibe esos datos por props. Los estilos viven en las hojas CSS y los componentes solo usan `className`. La lógica de negocio (disponibilidad de horas, qué servicio corresponde a qué mascota) está en `utils/`, separada de las pantallas.

---

## 🚀 Instalación y uso

**Requisitos:** [Node.js](https://nodejs.org) 20 o superior y Git.

```bash
# 1. Clonar el repositorio
git clone https://github.com/domimoly/VeterinariaSanMarcosReact.git

# 2. Entrar a la carpeta
cd VeterinariaSanMarcosReact

# 3. Instalar dependencias
npm install

# 4. Iniciar el servidor de desarrollo
npm run dev
```

Abre la dirección que muestra la terminal (normalmente `http://localhost:5173`).

| Comando | Qué hace |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve la versión compilada para revisarla |
| `npm run lint` | Revisa el código con ESLint |
| `npm run test` | Ejecuta las pruebas en modo observador |
| `npm run test:run` | Ejecuta las pruebas una sola vez |
| `npm run coverage` | Ejecuta las pruebas y genera el informe de cobertura en `coverage/` |

---

## 💾 Datos y persistencia

Las **mascotas** (`ms-mascotas`), las **citas** (`ms-citas`), las **fichas clínicas** (`ms-fichas`, puerto 8086), los **productos** (`ms-productos`, 8087) y los **pedidos** (`ms-pedidos`, 8088) ya se guardan en sus microservicios, y los **datos personales del tutor** en `ms-auth` (`GET/PUT /api/auth/perfil`). Lo que todavía no tiene backend usa datos de demostración y se guarda en `localStorage`:

| Clave | Contenido |
|---|---|
| `ultimoContactoVeterinariaSanMarcos` | Último mensaje enviado desde Contacto |
| `carritoVeterinariaSanMarcos` | Carrito: solo código y cantidad de cada producto (precio y stock se leen siempre de la API) |

> ⚠️ Son datos de prueba. No se guardan contraseñas ni datos reales.

La ficha clínica (vacunas, desparasitaciones y consultas) la registra el personal de la clínica desde *Recepción* con `POST/PUT/DELETE /api/fichas`; el dueño solo la consulta desde *Mi perfil* (`GET /api/fichas?mascotaId=`). En `ms-fichas` cada registro se guarda con un `tipo` (`VACUNA`, `DESPARASITACION` o `CONSULTA`) y `src/services/fichaService.js` los agrupa en las tres listas que usa la pantalla. Para volver a los datos de demostración, borra estas claves desde las herramientas del navegador (*Application → Local Storage*).

Las fechas de la ficha clínica de demostración se calculan **relativas a la fecha de hoy**, para que siempre se vean todos los estados (próxima, vencida, al día).

---

## 📍 Mapa de la clínica

`components/MapaClinica.jsx` muestra un mapa interactivo (Leaflet + OpenStreetMap) en Contacto, con la dirección, el botón **Usar mi ubicación** (geolocalización del navegador) y **Cómo llegar** (indicaciones desde la ubicación del usuario). La dirección y las coordenadas se editan en `utils/clinica.js`.

## 🔑 Renovación de sesión

`hooks/useRenovacionSesion.js` renueva el token con `POST /api/auth/renovar` cuando faltan menos de 5 minutos para que venza; si la renovación falla o el token ya venció, cierra la sesión.

## 🛒 Tienda y carrito

- El **catálogo** (`/tienda` y `GET /api/productos`) es público, como en toda tienda online; es la única lectura de la API que se puede hacer sin token. **Ver el carrito y pagar** exige sesión (cualquier rol): sin ella `RutaProtegida` lleva al login y, al ingresar, vuelve al carrito. El carrito vive en el navegador y se ajusta solo al catálogo: si un producto se retira o queda con menos stock, se quita o se baja la cantidad.
- El formulario de pago parte con los datos del perfil (nombre, apellidos, correo y dirección).
- El pago es una **simulación** en el frontend (`pagoAprobado`, se aprueba el 70 %): un pago rechazado no crea pedido; uno aprobado hace `POST /api/pedidos` con los datos de entrega y solo `código + cantidad` de cada producto. El precio lo pone el servidor y el stock se descuenta en la misma operación; si otro cliente se llevó el último, se muestra el motivo y se actualiza el stock.
- Variables: `VITE_PRODUCTOS_API_URL` y `VITE_PEDIDOS_API_URL` (en producción, `/api/productos-service` y `/api/pedidos-service`).

---

## 🧪 Pruebas

El proyecto tiene 467 pruebas en 82 archivos, hechas con Vitest y Testing Library. Cada una vive junto al archivo que prueba.

```bash
npm run test:run
```

---

## 🐳 Producción con Docker

- `.env.production` apunta a rutas relativas (`/api/auth-service`, `/api/servicios-service`, `/api/mascotas-service`, `/api/citas-service`, `/api/fichas-service`, `/api/productos-service`, `/api/pedidos-service`).
- `Dockerfile`: compila con Vite y sirve con Nginx; `nginx/default.conf` reenvía cada ruta `/api/<servicio>-service/` al microservicio y devuelve `index.html` para las rutas de React Router.
- Se levanta junto al backend con el `docker-compose.yml` del repositorio backend (ver [Despliegue en AWS](https://github.com/domimoly/VeterinariaSanMarcosBackend#despliegue-en-aws)).

---

## 👩‍💻 Autoría

| Integrante | Aporte en este repositorio |
|---|---|
| **Dominga Ruiz** ([domimoly](https://github.com/domimoly)) | Inicio, servicios, vistas de tutor, recepción y administración, y conexión con el backend |
| **Maximiliano Astudillo** | Tienda, carrito y página Nosotros |
| **José Barrientos** | Primera versión de la vista de administración |

- **Asignatura:** Desarrollo FullStack II (DSY1104), Duoc UC, 2026
- **Recursos visuales:** imágenes utilizadas estrictamente con fines académicos.
