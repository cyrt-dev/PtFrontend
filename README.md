# Sistema de gestión de entregas de equipaje · Frontend

Cuando una aerolínea recupera equipaje extraviado, emite una Orden de Entrega de Equipaje (BDO, por *Baggage Delivery Order*). La empresa encargada de la entrega utiliza esa orden para organizar la recolección en el aeropuerto y el traslado al destino del pasajero.

En **Crew and Bag**, la empresa para la que se desarrolló el sistema, el personal registraba y daba seguimiento a las órdenes con formularios impresos y hojas de Excel. A medida que aumentaba el número de reportes, encontrar una orden, conocer su estado o reunir información sobre varias entregas requería revisar distintos registros. La aplicación se desarrolló como Proyecto Terminal de Ingeniería en Datos e Inteligencia Organizacional para reunir esas tareas en una aplicación web.

Este repositorio contiene la interfaz en Angular. La aplicación consulta y actualiza la información a través de la API de [PtBackend](https://github.com/cyrt-dev/PtBackend).

El [informe técnico de la entrega académica de 2024](https://github.com/cyrt-dev/PtBackend/blob/585e089c591a3ebab1c5900fb3a1eb97ed293e39/docs/informe-tecnico.md) describe el proceso original, el alcance de la aplicación y la evidencia de las pruebas.

## Operación de la aplicación

La pantalla de reportes reúne las órdenes de entrega. Al registrar una BDO, el personal captura datos como la aerolínea, el número de orden, la referencia y el destino. A partir de ese registro puede consultar el estado de la orden y actualizarlo conforme avanza la entrega, según los permisos de su cuenta.

Los administradores y supervisores tienen acceso a la pantalla de usuarios. El panel de indicadores está disponible para administradores y permite consultar el volumen de reportes, su distribución por estado y los tiempos promedio de finalización.

## Desarrollo local

El arranque local está pendiente de resolver una incompatibilidad de dependencias. El proyecto declara Angular 18 y `@angular/ssr` 19. En una instalación limpia, `npm ci` devuelve `ERESOLVE`. Con `npm ci --legacy-peer-deps` se instalaron las dependencias, pero la compilación de desarrollo falló al resolver `TextFieldModule`.

Una vez resuelta la instalación, se requiere Node.js, npm y acceso a una instancia de la API. Para ejecutar ambos componentes en el mismo equipo, sigue primero la [guía de PtBackend](https://github.com/cyrt-dev/PtBackend#desarrollo-local).

1. Configura `apiUrl` en `src/environments/environment.ts`. Si la API se ejecuta en tu equipo con el puerto predeterminado, usa `http://localhost:8000`.
2. Desde la raíz del repositorio, ejecuta `npm start` para iniciar el servidor de desarrollo.
3. Abre `http://localhost:4200` e inicia sesión con una cuenta registrada en la API configurada.

La compilación de producción utiliza la dirección de la API definida en `src/environments/environment.prod.ts`.

| Comando | Descripción |
| --- | --- |
| `npm run build` | Compila la aplicación en `dist/pt-frontend/`. |
| `npm test` | Inicia las pruebas unitarias con Karma. |
