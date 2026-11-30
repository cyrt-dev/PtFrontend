# Pantallas, rutas y servicios de Angular

La interfaz organiza el seguimiento de las órdenes de entrega de equipaje (BDO) en tres pantallas principales. Reportes concentra el trabajo diario con las órdenes, Usuarios permite gestionar las cuentas y el panel de indicadores presenta los datos de las entregas. [Arquitectura del sistema](arquitectura.md) · [Flujo de una BDO](flujo-bdo.md)

## Pantallas y navegación

Las rutas se declaran en `app.routes.ts`. `HomeComponent` contiene la navegación y el espacio donde se muestra la pantalla activa. `AuthGuard` comprueba que haya un token de sesión antes de abrir esa sección y redirige a `/login` cuando falta. [Rutas de Angular](../src/app/app.routes.ts) · [Navegación](../src/app/screens/home/home.component.html) · [Guard de sesión](../src/app/auth/auth.guard.ts)

| Ruta | Pantalla y función | Acceso en Angular |
| --- | --- | --- |
| `/login` | [Inicio de sesión](../src/app/screens/login/login.component.ts). Envía las credenciales a la API, guarda el token y el rol de la respuesta y abre la pantalla de reportes. | Pública |
| `/` | [Reportes](../src/app/screens/reports/reports.component.ts). Carga las órdenes en la tabla y contiene el formulario de alta. La [tabla compartida](../src/app/shared/table/table.component.ts) gestiona el diálogo para cambiar el estado de una orden. | Sesión iniciada |
| `/users` | [Usuarios](../src/app/screens/users/users.component.ts). Carga el listado y permite dar de alta cuentas. | Administrador y supervisor mediante [SupervisorGuard](../src/app/auth/supervisor.guard.ts) |
| `/dashboard` | [Indicadores](../src/app/screens/dashboard/dashboard.component.ts). Consulta recuentos con filtros, porcentajes por estado y tiempos promedio de finalización. | Administrador mediante [AdminGuard](../src/app/auth/admin.guard.ts) |

Los guards deciden qué pantallas se pueden abrir en Angular. FastAPI verifica los permisos y el alcance de los datos para cada operación. [Flujo de BDO y permisos por rol](flujo-bdo.md)

## Servicios y URL de la API

Las pantallas llaman a `ApiService`, que delega las solicitudes HTTP en `ReportService` para las BDO, `UserService` para el inicio de sesión y las cuentas, y `DashService` para los indicadores. `app.config.ts` registra `HttpClient` con el interceptor que adjunta el token cuando está disponible en el navegador. [ApiService](../src/app/service/api.service.ts) · [ReportService](../src/app/service/report.service.ts) · [UserService](../src/app/service/user.service.ts) · [DashService](../src/app/service/dash.service.ts) · [Configuración de Angular](../src/app/app.config.ts) · [Interceptor de autenticación](../src/app/service/interceptors/auth_interceptor.ts)

Los servicios leen `environment.apiUrl`. El comando `pnpm start` ejecuta `ng serve` con la configuración de desarrollo, que usa `environment.ts`. Para trabajar con la API en la misma máquina, configura ese archivo con `http://localhost:8000` si el backend escucha en el puerto predeterminado. La compilación usa producción por defecto y Angular sustituye `environment.ts` por `environment.prod.ts`. En el código versionado, ambos archivos apuntan al mismo host configurado para la API. [Comandos del proyecto](../package.json) · [Configuraciones de Angular CLI](../angular.json) · [Entorno de desarrollo](../src/environments/environment.ts) · [Entorno de producción](../src/environments/environment.prod.ts)

## Del formulario a la API al registrar una BDO

1. En **Reportes**, el personal selecciona **Nuevo BDO** y llena la referencia, el número de orden, la aerolínea, el destino y la zona. Al pulsar **Guardar**, la plantilla invoca `ReportsComponent.onSubmit()`. [Formulario de reportes](../src/app/screens/reports/reports.component.html)
2. `ReportsComponent` comprueba que los campos estén completos. A continuación se suscribe a `ApiService.createReport(this.new_report)`, que delega la operación en `ReportService.createReport()`. [Componente de reportes](../src/app/screens/reports/reports.component.ts) · [ApiService](../src/app/service/api.service.ts)
3. `ReportService` envía el formulario como JSON mediante `HttpClient.post()` a `${environment.apiUrl}/reports/` con el token de sesión. La API recibe `POST /reports/`, guarda la orden con estado inicial **Pendiente** y devuelve el registro creado con HTTP 201. [Servicio de reportes](../src/app/service/report.service.ts) · [Router de reportes de FastAPI](https://github.com/cyrt-dev/PtBackend/blob/main/routers/reports.py)
4. El componente incorpora la orden devuelta a los datos de la tabla y cierra el formulario al completarse la solicitud. [Componente de reportes](../src/app/screens/reports/reports.component.ts)
