# Modelo de Datos: Módulo de Reporte de Operaciones

Este documento describe las tablas propuestas para implementar la funcionalidad de listado y detalle con pestañas del Reporte de Operaciones.

## A. Tablas Principales (Operacionales)

### 1. Reporte_Operacion
Contiene la información principal y los metadatos de cada reporte.

| Campo | Descripción |
|-------|-------------|
| ReporteID (PK) | Identificador único del reporte |
| VueloID (FK) | ID del vuelo asociado |
| NumeroReporte | Ejemplo: REP-12258 |
| TipoServicio | Tipo de servicio prestado |
| Origen | Origen del vuelo |
| Destino | Destino del vuelo |
| FechaVuelo | Fecha de operación |
| Matricula | Matrícula de la aeronave |
| TipoAeronave | Tipo de aeronave |
| EstadoReporte | Borrador/Cerrado |
| CreadoPor (FK) | ID del usuario creador |
| FechaCreacion | Fecha de creación del reporte |
| NotasReporte | Notas adicionales |
| KgInTotales | Total de kilogramos ingresados |
| KgOutTotales | Total de kilogramos salidos |
| TotalGuias | Número total de guías |

| Relaciones |
|------------|
| 1:N con Vuelo, 1:N con Usuario |

### 2. Reporte_Horario
Almacena los puntos de control de tiempo específicos para el reporte (Descargue/Cargue).

| Campo | Descripción |
|-------|-------------|
| HorarioID (PK) | Identificador único del horario |
| ReporteID (FK) | ID del reporte asociado |
| TipoEvento | Aterrizaje, Bloqueo, Desbloqueo, Carretteo, Decolaje |
| Hora | Timestamp del evento |
| EsCargue | Booleano para diferenciar tipo |

| Relaciones |
|------------|
| N:1 con Reporte_Operacion |

### 3. Reporte_Distribucion
Detalla la cantidad de pallets/bultos cargados/descargados por zona de la aeronave.

| Campo | Descripción |
|-------|-------------|
| DistribucionID (PK) | Identificador único de la distribución |
| ReporteID (FK) | ID del reporte asociado |
| ZonaAeronave | Main Deck, Front Belly, Bulk, etc. |
| TipoMovimiento | Pallet_In, Pallet_Out, Bulto_In, Bulto_Out |
| Cantidad | Cantidad de items |
| HoraInicio | Hora de inicio |
| HoraFin | Hora de finalización |

| Relaciones |
|------------|
| N:1 con Reporte_Operacion |

### 4. Reporte_Personal
Asocia el personal (supervisor, cargue) que participó en el reporte.

| Campo | Descripción |
|-------|-------------|
| PersonalID (PK) | Identificador único del personal |
| ReporteID (FK) | ID del reporte asociado |
| UsuarioID (FK) | ID del usuario asignado |
| Rol | Cargue, Supervisor, GSE |
| FechaAsignacion | Fecha de asignación |

| Relaciones |
|------------|
| N:1 con Reporte_Operacion, N:1 con Usuario |

### 5. Reporte_Firma
Guarda las firmas (digitalizadas) del cliente y supervisor.

| Campo | Descripción |
|-------|-------------|
| FirmaID (PK) | Identificador único de la firma |
| ReporteID (FK) | ID del reporte asociado |
| TipoFirma | Cliente, Supervisor |
| ImagenFirma | Base64/URL a archivo |
| NombreCliente | Nombre del cliente (si aplica) |
| FechaFirma | Fecha de la firma |

| Relaciones |
|------------|
| N:1 con Reporte_Operacion |

## B. Tablas de Soporte (Maestras)

### 6. Vuelo
| Campo | Descripción |
|-------|-------------|
| VueloID (PK) | Identificador único del vuelo |
| NumeroVuelo | Número de vuelo |
| Aerolinea | Nombre de la aerolínea |
| FechaProgramada | Fecha programada |
| ETA | Hora estimada de llegada |
| ETD | Hora estimada de salida |
**Relaciones**: N:1 con Reporte_Operacion

### 7. Aeronave
| Campo | Descripción |
|-------|-------------|
| TipoAeronaveID (PK) | Identificador único del tipo de aeronave |
| Nombre | Ejemplo: B767/3, A320 |
| CapacidadKG | Capacidad en kilogramos |
**Relaciones**: N:1 con Reporte_Operacion

### 8. GSE_Equipo
| Campo | Descripción |
|-------|-------------|
| EquipoID (PK) | Identificador único del equipo |
| Nombre | Ejemplo: LANTIS/Loader |
| NumeroEquipo | Ejemplo: L-08 |
| Estado | Operativo, Fuera de Servicio |
**Relaciones**: Opcional: N:N con Reporte_Operacion a través de tabla intermedia

### 9. Usuario
| Campo | Descripción |
|-------|-------------|
| UsuarioID (PK) | Identificador único del usuario |
| Nombre | Nombre del usuario |
| CodigoEmpleado | Código de empleado |
| Rol | Rol del usuario |
**Relaciones**: 1:N con Reporte_Operacion, 1:N con Reporte_Personal