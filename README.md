# Sistema de gestión de entregas de equipaje · Frontend

Cuando una aerolínea recupera equipaje extraviado, emite una Orden de Entrega de Equipaje (BDO, por *Baggage Delivery Order*). La empresa encargada de la entrega utiliza esa orden para organizar la recolección en el aeropuerto y el traslado al destino del pasajero.

En **Crew and Bag**, la empresa para la que se desarrolló el sistema, el personal registraba y daba seguimiento a las órdenes con formularios impresos y hojas de Excel. A medida que aumentaba el número de reportes, encontrar una orden, conocer su estado o reunir información sobre varias entregas requería revisar distintos registros. La aplicación se desarrolló como Proyecto Terminal de Ingeniería en Datos e Inteligencia Organizacional para reunir esas tareas en una aplicación web.

Este repositorio contiene la interfaz en Angular. La aplicación consulta y actualiza la información a través de la API de [PtBackend](https://github.com/cyrt-dev/PtBackend).

El [informe técnico de la entrega académica de 2024](docs/informe-tecnico.md) describe el proceso original, el alcance de la aplicación y la evidencia de las pruebas.

La [guía de arquitectura](docs/arquitectura.md) explica cómo se conectan Angular, FastAPI y MongoDB y describe el recorrido de una consulta de BDO.

La [guía del flujo de BDO](docs/flujo-bdo.md) describe el registro de una orden, sus cambios de estado y las acciones disponibles por rol.

El [registro de decisiones técnicas](docs/decisiones-tecnicas.md) explica las elecciones del equipo y cómo evolucionó el prototipo.

La [guía de la interfaz Angular](docs/frontend.md) ubica las pantallas, las rutas y los servicios, y sigue el registro de una BDO desde el formulario hasta la API.

## Entrega académica de 2024

Las ramas `academica/v0` conservan el código de la entrega del Proyecto Terminal de noviembre de 2024. Para consultar ambos componentes de esa versión, abre las ramas históricas de [PtFrontend](https://github.com/cyrt-dev/PtFrontend/tree/academica/v0) y [PtBackend](https://github.com/cyrt-dev/PtBackend/tree/academica/v0).

## Operación de la aplicación

La pantalla de reportes reúne las órdenes de entrega. Al registrar una BDO, el personal captura datos como la aerolínea, el número de orden, la referencia y el destino. A partir de ese registro puede consultar el estado de la orden y actualizarlo conforme avanza la entrega, según los permisos de su cuenta.

Los administradores y supervisores tienen acceso a la pantalla de usuarios. El panel de indicadores está disponible para administradores y permite consultar el volumen de reportes, su distribución por estado y los tiempos promedio de finalización.

## Desarrollo local

Para el entorno local, usa Node.js 22 y la versión de pnpm fijada en `package.json`. Si usas Corepack, habilita pnpm con `corepack enable pnpm`. Para iniciar sesión necesitas una instancia de la API y una cuenta registrada. Si vas a ejecutar ambos componentes en tu equipo, sigue primero la [guía de PtBackend](https://github.com/cyrt-dev/PtBackend#desarrollo-local).

1. Configura `apiUrl` en `src/environments/environment.ts`. Si la API se ejecuta en tu equipo con el puerto predeterminado, usa `http://localhost:8000`.
2. Desde la raíz del repositorio, instala las dependencias e inicia el servidor de desarrollo.

   ```bash
   pnpm install --frozen-lockfile
   pnpm start
   ```

3. Abre `http://localhost:4200`.

La compilación de producción utiliza la dirección de la API definida en `src/environments/environment.prod.ts`.

| Comando | Descripción |
| --- | --- |
| `pnpm build` | Compila la aplicación en `dist/pt-frontend/`. |
| `pnpm test` | Inicia las pruebas unitarias con Karma. |

## Scripts de instalación de dependencias

`pnpm-workspace.yaml` registra qué dependencias pueden ejecutar scripts durante la instalación. La instalación y la compilación verificadas usan los binarios que ya distribuyen las dependencias, así que no requieren ejecutar los scripts de `esbuild`, `@parcel/watcher`, `fsevents`, `lmdb` ni `msgpackr-extract`. Un script nuevo requiere una decisión explícita en esa configuración.
