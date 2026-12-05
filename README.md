# 🌿 EcoPalmeras — Sistema de Gestión Administrativa Ambiental

## 📋 Tabla de Contenidos (ToC)
1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Requerimientos del Sistema](#2-requerimientos-del-sistema)
3. [Instalación y Despliegue](#3-instalación-y-despliegue)
4. [Configuración](#4-configuración)
5. [Manual de Uso](#5-manual-de-uso)
6. [Guía de Contribución](#6-guía-de-contribución)
7. [Roadmap (Mejoras Futuras)](#7-roadmap-mejoras-futuras)

---

## 1. Resumen Ejecutivo

### Descripción y Problema Identificado
La **Dirección del Cuidado del Medio Ambiente** del comité vecinal de **Residencial Palmeras** (a cargo de la Sra. Mairim Cruz Oliveros) gestionaba sus operaciones semanales de forma informal mediante mensajes dispersos en WhatsApp y notas en libreta. Esto provocaba pérdida de seguimiento en reportes vecinales, falta de un calendario centralizado de jornadas, descontrol de entradas y salidas de insumos y demoras al rendir cuentas mensuales a la mesa directiva.

### Solución y Arquitectura
**EcoPalmeras** es una aplicación administrativa ligera multiplataforma construida sobre **Google AppSheet** y **Google Sheets**, apoyada por scripts de automatización en **Google Apps Script** (`ecopalmeras.js`). Su arquitectura en la nube de costo cero opera en seis capas:
1. **Capa de Presentación:** Aplicación web progresiva (PWA) y móvil responsiva para Android/iOS.
2. **Seguridad y Acceso:** Autenticación OAuth 2.0 con cuentas de Google y control de permisos por rol (Admin / Consulta).
3. **Servidor de Aplicación:** Motor en la nube de AppSheet y backend en Google Apps Script para generación de folios y cortes.
4. **Almacenamiento en la Nube:** Base de datos relacional en Google Sheets (`Usuarios`, `Reportes`, `Jornadas`, `Inventario`) y Google Drive para evidencias fotográficas.
5. **Servicios Externos:** Integración con Gmail API para alertas y exportación de informes en PDF/XLSX.
6. **Entorno DevOps y CI:** Control de versiones en GitHub, gestión Kanban en Zube e integración continua mediante **GitHub Actions** (con respaldo de configuración en `.travis.yml` y `.drone.yml`).

---

## 2. Requerimientos del Sistema

### Servidores y Plataforma en la Nube
* **Servidor de Aplicación:** Google AppSheet Cloud (Plan Free/Prototype).
* **Base de Datos:** Google Sheets (API de Google Workspace).
* **Almacenamiento de Archivos:** Google Drive.
* **Integración Continua (CI):** GitHub Actions (`ubuntu-latest`).

### Paquetes, Lenguajes y Dependencias
* **Lenguaje de Scripts:** Google Apps Script / JavaScript (ES6+) alojado en `ecopalmeras.js`.
* **Entorno de Pruebas Unitarias:** Node.js v20+ ejecutando la suite `ecopalmeras.test.js` (equivalente funcional a JUnit en entorno JS para validar folios consecutivos y cálculo de stock).
* **Cliente Web / Móvil:** Navegador web actualizado (Chrome, Edge, Safari) o app oficial de AppSheet en Android 9+ / iOS 14+.

---

## 3. Instalación y Despliegue

### Ambiente de Desarrollo Local (Scripts y Pruebas)
1. Clona el repositorio en tu equipo:
   ```bash
   git clone https://github.com
   cd ecopalmeras-gestion-ambiental
   ```
2. Verifica que tengas instalado **Node.js (v18 o superior)** en tu computadora.

### Ejecución Manual de Pruebas Unitarias
Para comprobar localmente que la lógica de generación de folios (`ECO-2026-XXX`) y el cálculo de stock sin valores negativos funcionan correctamente, ejecuta en la terminal dentro de la carpeta del proyecto:
```bash
node ecopalmeras.test.js
```
*(Nota: Cada vez que se sube código o se abre un Pull Request, **GitHub Actions** ejecuta automáticamente esta prueba mediante el flujo `.github/workflows/ci-pruebas.yml`).*

### Implementación en Producción (Nube)
1. **Base de Datos:** Crea una hoja de cálculo en Google Drive con las pestañas `Usuarios`, `Reportes`, `Jornadas` e `Inventario`.
2. **Backend (Apps Script):** Abre *Extensiones > Apps Script* desde Google Sheets, copia el contenido de `ecopalmeras.js` y guarda el proyecto.
3. **Frontend (AppSheet):** Ingresa a [AppSheet](https://appsheet.com), conecta la hoja de cálculo, configura las vistas y roles, y activa el despliegue (**Deploy**) para obtener el enlace de acceso en producción.

---

## 4. Configuración

### Archivos de Configuración del Proyecto
* **`.github/workflows/ci-pruebas.yml`:** Pipeline principal de integración continua en GitHub Actions.
* **`.travis.yml` y `.drone.yml`:** Archivos de definición de pipeline compatibles con entornos Travis-CI y Drone CI.
* **`ecopalmeras.js`:** Contiene las constantes y reglas de negocio (formato de folio consecutivo `ECO-2026-`, validación de existencias mínimas y cálculo de indicadores).

### Configuración de Requerimientos en la Aplicación
* **Control de Acceso (`RF-01` / `RF-02`):** En la hoja `Usuarios`, registrar el correo electrónico de cada participante y asignar el rol `Admin` (Sra. Mairim Cruz Oliveros) o `Consulta` (vecinos).
* **Permisos de Tablas:** En AppSheet, configurar los *Security Filters* para que únicamente el rol `Admin` pueda editar estatus de reportes, programar jornadas y registrar movimientos de inventario.

---

## 5. Manual de Uso

### Guía para Usuario Final (Vecinos / Rol Consulta)
1. **Inicio de Sesión:** Abre el enlace de la aplicación desde el navegador o app móvil e inicia sesión con tu cuenta de Google autorizada.
2. **Registrar un Reporte Ambiental (`RF-03`):** Presiona **"+ Nuevo Reporte"**, elige la categoría (*Residuos, Áreas Verdes o Agua*), indica la ubicación dentro de Residencial Palmeras, adjunta una fotografía opcional y guarda. El sistema asignará un folio único automáticamente.
3. **Consultar Calendario Comunitario (`RF-06`):** Ingresa a la pestaña **Jornadas** para consultar fechas, horarios y puntos de reunión de las próximas campañas.

### Guía para Usuario Administrador (Directora Ambiental / Rol Admin)
1. **Seguimiento y Cierre de Reportes (`RF-04`):** En la vista **Reportes**, selecciona una incidencia, actualiza su estatus (*Pendiente → En proceso → Resuelto*) y guarda la fecha y evidencia de cierre.
2. **Planeación de Jornadas (`RF-05`):** En **Jornadas**, presiona agregar para programar una campaña de limpieza, poda o reciclaje con fecha, hora, lugar y responsable.
3. **Control de Insumos (`RF-07` / `RF-08`):** En el módulo **Inventario**, captura las *Entradas* (compras/donaciones) y *Salidas* (entregas en jornada); la existencia actual disponible se actualizará de forma automática.
4. **Tablero Ejecutivo y Reporte Mensual (`RF-09` / `RF-10`):** Entra a **Tablero** para visualizar el total de reportes, porcentaje de atención y existencias actuales, y utiliza la opción de exportación para descargar el resumen mensual en PDF u hoja de cálculo.

---

## 6. Guía de Contribución

El desarrollo sigue el flujo **Gitflow** (`master`, `develop` y ramas `feature/`). Para contribuir al proyecto:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com
   cd ecopalmeras-gestion-ambiental
   ```
2. **Crear una rama nueva desde `develop`:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/nombre-del-requerimiento
   ```
3. **Aplicar cambios y validar pruebas:** Realiza tus modificaciones, ejecuta `node ecopalmeras.test.js` para confirmar que no haya errores y sube tus cambios:
   ```bash
   git add .
   git commit -m "feat: descripción clara del cambio realizado"
   git push origin feature/nombre-del-requerimiento
   ```
4. **Enviar Pull Request (PR):** En GitHub, abre un **Pull Request** desde tu rama `feature/...` hacia la rama `develop` vinculando el *Issue* correspondiente.
5. **Revisión y Merge:** Verifica que **GitHub Actions** marque todas las pruebas en verde y solicita la aprobación para realizar el **Merge** hacia `develop` (y posteriormente a `master` en cada liberación).

---

## 7. Roadmap (Mejoras Futuras)

Para iteraciones posteriores a la versión `v1.0` (fuera del alcance inicial de presupuesto cero), se proyectan los siguientes requerimientos:
* **`v1.1` — Notificaciones Push Automáticas:** Alertas móviles en tiempo real cuando un reporte vecinal cambie a estatus *Resuelto*.
* **`v2.0` — Bot de WhatsApp Business API:** Recepción automatizada de reportes vecinales directamente desde WhatsApp.
* **`v2.1` — Control de Aportaciones Vecinales:** Registro transparente de cuotas voluntarias y compras comunitarias.
* **`v2.2` — Clasificación de Residuos con IA:** Identificación automática del tipo de residuo mediante visión por computadora al adjuntar fotografías.
