# EVIDENCE — gabinete-digital

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `angular.json` — Archivo relevante de implementación/configuración.
- `aux-scrap-webs/package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `tsconfig.json` — Archivo relevante de implementación/configuración.
- `README.md` — Archivo relevante de implementación/configuración.
- `src/app/model/documento.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/entidad.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/estado-documento.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/movimiento-dinero.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/rol.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/usuario.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/version-documento.ts` — Archivo relevante de implementación/configuración.
- `src/app/app.config.ts` — Archivo relevante de implementación/configuración.
- `src/app/app.component.html` — Archivo relevante de implementación/configuración.
- `src/app/app.component.ts` — Componente UI Angular.
- `src/app/app.routes.ts` — Definición de rutas/navegación.
- `src/app/forms/_form-card.scss` — Archivo relevante de implementación/configuración.
- `src/app/forms/formularios/formularios.component.html` — Archivo relevante de implementación/configuración.
- `src/app/forms/formularios/formularios.component.scss` — Archivo relevante de implementación/configuración.
- `src/app/forms/formularios/formularios.component.ts` — Componente UI Angular.
- `src/app/pages/admin/admin-alumno/admin-alumno.component.html` — Archivo relevante de implementación/configuración.
- `src/app/pages/admin/admin-alumno/admin-alumno.component.scss` — Archivo relevante de implementación/configuración.
- `src/app/pages/admin/admin-alumno/admin-alumno.component.ts` — Componente UI Angular.

## Rutas frontend detectadas (muestra)
- `` (src/app/app.routes.ts)
- `arca` (src/app/app.routes.ts)
- `arca/login` (src/app/app.routes.ts)
- `arca/servicios` (src/app/app.routes.ts)
- `arca/servicios/comprobantes` (src/app/app.routes.ts)
- `arca/servicios/comprobantes/factura-c` (src/app/app.routes.ts)
- `arca/inscripcion-empresa` (src/app/app.routes.ts)
- `ecogas` (src/app/app.routes.ts)
- `ecogas/menu` (src/app/app.routes.ts)
- `mis-cuentas` (src/app/app.routes.ts)
- `mis-datos` (src/app/app.routes.ts)
- `alta-servicio` (src/app/app.routes.ts)
- `ecogas/alta-servicio-gas` (src/app/app.routes.ts)
- `banco` (src/app/app.routes.ts)
- `banco/menu` (src/app/app.routes.ts)
- `inscripcion` (src/app/app.routes.ts)
- `banco/homebanking` (src/app/app.routes.ts)
- `muni` (src/app/app.routes.ts)
- `muni/menu` (src/app/app.routes.ts)
- `alta-comercio-industria` (src/app/app.routes.ts)
- `alta-tasa-inmuebles` (src/app/app.routes.ts)
- `alta-patente-municipal` (src/app/app.routes.ts)
- `muni/alta-tasa-inmuebles` (src/app/app.routes.ts)
- `muni/alta-patente-municipal` (src/app/app.routes.ts)
- `muni/alta-comercio-industria` (src/app/app.routes.ts)
- `cooperativa` (src/app/app.routes.ts)
- `cooperativa/menu` (src/app/app.routes.ts)
- `alta-servicios` (src/app/app.routes.ts)
- `cooperativa/alta-servicios` (src/app/app.routes.ts)
- `seguro` (src/app/app.routes.ts)
- `seguro/menu` (src/app/app.routes.ts)
- `alta` (src/app/app.routes.ts)
- `seguro/alta-seguro-vehiculos` (src/app/app.routes.ts)
- `inmobiliaria` (src/app/app.routes.ts)
- `inmobiliaria/menu` (src/app/app.routes.ts)
- `contrato-alquiler` (src/app/app.routes.ts)
- `inmobiliaria/contrato-alquiler` (src/app/app.routes.ts)
- `proveedor` (src/app/app.routes.ts)
- `proveedor/menu` (src/app/app.routes.ts)
- `alta-cliente` (src/app/app.routes.ts)

## Señales técnicas (búsqueda en código)
- **Testing:**
  - `src/app/forms/formularios/formularios.component.ts:25` — `ngOnInit(): void {`
  - `src/app/pages/arca/comprobantes/factura-c-2/factura-c-2.component.ts:25` — `this.volverTipoComprobante.emit();`
  - `src/app/pages/arca/comprobantes/factura-c/factura-c.component.ts:17` — `this.volverTipoComprobante.emit();`
  - `src/app/pages/arca/comprobantes/tipo-comprobante/tipo-comprobante.component.ts:21` — `this.seleccionTipoComprobante.emit(this.selectedTipoComprobante);`
  - `src/app/pages/arca/inscripcion-empresa/inscripcion-empresa.component.html:4` — `<form [formGroup]="form" (ngSubmit)="onSubmit()">`
- **CI/CD:**
  - `src/app/model/usuario.ts:5` — `username: string;`
  - `src/app/pages/admin/admin-alumno/mis-datos/mis-datos.component.ts:15` — `username: 'jcperez',`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
