# 01 · Caracterización de los procesos de la organización

| Campo | Valor |
|---|---|
| Actividad SENA | Análisis 01 — Caracterizar los procesos de la organización de acuerdo con el software a construir |
| Fecha | 2026-12-28 |
| Autor | Jefferson Arley Zambrano |
| Versión | 1.0 |
| Documento base | `00_planteamiento_problema.md` y anexos PDF |
| Estado | Elaborado (siguiente actividad: 02 Recolección de información) |

## 1. Objetivo de la actividad

Identificar cómo se gestiona actualmente el inventario de líneas corporativas en People & Trade S.A.S., quiénes intervienen, qué pasos se ejecutan, dónde se presentan fallas y cómo debe quedar el proceso con el software a construir. Esta caracterización sirve de base para recolectar información y establecer los requisitos (actividades 1.2 y 1.3).

## 2. Identificación de la organización y el área

| Aspecto | Descripción |
|---|---|
| Organización | People & Trade S.A.S. |
| Área solicitante | Gestión Humana (Recursos Humanos) |
| Proceso a caracterizar | Control, inventario, asignación, liberación y cancelación de líneas móviles corporativas |
| Unidad de trabajo | Frentes/canales comerciales (Retail, Claro-CAV, Mayoristas, Operadores, Administración, Gerencia, entre otros; 19 agrupaciones en el Excel, incluida SIN CANAL) |
| Operadores telefónicos | Claro (443 líneas) y Tigo (310 líneas), según diagnóstico del Excel |
| Forma de ejecución actual | Archivo maestro Excel `REPORTES DE LINEAS NOV 2026 ANALISTAS.xlsx` con varias hojas y actualización manual |
| Estrategia de implementación | Piloto controlado con el bloque de canales gestionado por María Alejandra y posterior escalamiento al resto de canales |

## 3. Actores del proceso

| Actor | Rol en el proceso actual | Relación con el software a construir |
|---|---|---|
| Analista de RRHH — Bloque piloto (María Alejandra) | Gestiona un bloque de canales; consulta, cruza hojas y actualiza responsables de líneas | Usuaria principal del piloto; gestiona sus canales y registra movimientos |
| Analista de RRHH — Segundo bloque | Gestiona el otro bloque de canales en archivos/hojas propias | Usuaria a incorporar en la fase de escalamiento |
| Líder / dueño del proceso (RRHH) | Valida reglas, datos y resultados; consolida visión global | Consulta indicadores, historial y reportes; aprueba resultados |
| Colaborador (empleado activo o retirado) | Recibe, conserva o devuelve la línea; ingresa, cambia de cargo/canal o se retira | Sujeto de las asignaciones y del control de retiros |
| Responsable de datos | Mantiene y actualiza el Excel fuente | Valida la carga inicial y la calidad de los datos |
| Apoyo tecnológico | Soporte de herramientas y desarrollo | Implementa y mantiene el sistema |
| Operadores Claro / Tigo (actor externo) | Reciben solicitudes de cancelación y gestionan el servicio | Destino de los listados de cancelación (sin integración automática en el piloto) |

## 4. Proceso actual (AS-IS)

Descripción del flujo observado a partir del planteamiento y del diagnóstico del Excel:

1. **Registro de información:** los datos de empleados, líneas, canales y solicitudes de cancelación se registran en hojas separadas del archivo Excel.
2. **Ingreso o cambio de colaborador:** cuando una persona ingresa, cambia de cargo/canal o se retira, el analista debe buscar la línea en las hojas y **editar manualmente** el nombre del responsable.
3. **Cruce manual:** para saber quién tiene cada línea o detectar casos críticos, se cruzan la hoja de líneas con la base de empleados activos y las listas de cancelación por operador.
4. **Asignación / liberación:** el cambio de titular se hace sobrescribiendo el registro; no queda constancia de la fecha ni de quién autorizó el cambio.
5. **Detección de novedades:** las líneas asignadas a personal retirado y las líneas por cancelar solo se detectan cuando alguien revisa el archivo.
6. **Reporte al operador:** se prepara manualmente el listado de líneas a cancelar para Claro o Tigo.

```mermaid
flowchart TD
    A[Excel maestro con hojas separadas<br/>empleados / líneas / cancelaciones] --> B[Ingreso, traslado o retiro de colaborador]
    B --> C[Analista busca la línea y edita manualmente<br/>el nombre del responsable]
    C --> D[Cruce manual de hojas para conciliar<br/>activos, retirados y cancelaciones]
    D --> E{¿Hay novedades<br/>críticas?}
    E -->|Sí, al revisar| F[Se detectan líneas de retirados<br/>o pendientes por cancelar]
    E -->|No se detectan| G[Información desactualizada<br/>en el inventario]
    F --> H[Preparación manual del listado<br/>para Claro / Tigo]
    C --> I[Se pierde el historial:<br/>el nombre anterior se sobrescribe]
```

### Tabla de pasos del proceso actual

| # | Actividad | Responsable | Entrada | Salida | Problema detectado |
|---|---|---|---|---|---|
| 1 | Registrar y actualizar hojas del Excel | Analistas de RRHH | Datos de empleados y líneas | Archivo maestro desactualizado | Información fragmentada; dependencia de una persona |
| 2 | Asignar o liberar línea por rotación | Analista de RRHH | Novedad de personal | Celda sobrescrita | Sin fecha de entrega/devolución ni responsable del cambio |
| 3 | Conciliar hojas manualmente | Analista de RRHH | Hojas de líneas, activos y cancelaciones | Cruce manual | Propenso a error; 162 líneas sin canal por validar |
| 4 | Detectar líneas de retirados | Analista / revisión | Cruce de retirados vs. líneas | 7 casos críticos detectados | Detección reactiva, solo al revisar |
| 5 | Radicar cancelaciones | Analista de RRHH | Líneas marcadas para cancelar | Listado para Claro/Tigo | 165 líneas por cancelar sin trazabilidad central |

## 5. Proceso propuesto (TO-BE)

Flujo objetivo con el software a construir, derivado de los objetivos y de la propuesta de solución:

1. **Carga inicial controlada:** importar y validar los datos del Excel (empleados, líneas, canales, operadores y estados) hacia una única fuente de información.
2. **Consulta y filtrado:** el analista consulta el inventario filtrando por su bloque de canales, operador, estado o búsqueda por número/cédula.
3. **Asignación controlada:** seleccionar una línea Disponible y vincularla a un empleado activo; el sistema cambia el estado a Asignada y registra la fecha y el responsable del movimiento.
4. **Liberación / reasignación ante rotación:** al retirar o trasladar a un colaborador, el sistema advierte de las líneas vinculadas, cierra la asignación con fecha de fin y devuelve la línea a Disponible (o permite reasignarla).
5. **Alertas preventivas:** el tablero muestra en tiempo real las líneas asignadas a personal retirado y las líneas pendientes por cancelar.
6. **Historial y reportes:** cada movimiento queda registrado en una bitácora consultable por número de línea o cédula, y se generan listados filtrados para radicar cancelaciones.

```mermaid
flowchart TD
    A[Excel actual] --> B[Importación y validación de datos]
    B --> C[(Fuente única de información<br/>empleados · líneas · canales · historial)]
    C --> D[Consulta y filtros por canal / operador / estado]
    C --> E[Alertas: retirados con línea<br/>y líneas por cancelar]
    D --> F[Asignación de línea Disponible<br/>a empleado activo]
    E --> G[Acción de Recursos Humanos<br/>liberar · reasignar · cancelar]
    F --> H[Registro automático de historial<br/>fecha · titular · responsable · observación]
    G --> H
    H --> C
    H --> I[Reportes y listados para operadores]
```

### Cambios frente al proceso actual

| Aspecto | AS-IS | TO-BE |
|---|---|---|
| Fuente de datos | Varias hojas Excel, duplicadas por analista | Base de datos única y validada |
| Responsable de la línea | Se sobrescribe en la celda | Vinculación a cédula con fecha de inicio y fin |
| Histórico | Se pierde al editar | Bitácora inmutable por línea y empleado |
| Control de retirados | Se descubre al revisar manualmente | Alerta en el dashboard y advertencia al retirar |
| Segmentación por analista | Archivos separados | Filtros y vistas por bloque de canales |
| Cancelaciones | Listado armado a mano | Marcado en el sistema y reporte filtrado |

## 6. Puntos de dolor y brechas identificadas

| # | Punto de dolor | Evidencia en el diagnóstico | Consecuencia |
|---|---|---|---|
| P1 | Rotación de personal sin actualización confiable | 32 empleados retirados; 7 líneas asignadas a retirados | Riesgo económico y de control |
| P2 | Información fragmentada en hojas y criterios distintos | 19 agrupaciones, 162 líneas sin canal | Cruces manuales y datos incompletos |
| P3 | Sin trazabilidad histórica | El Excel sobrescribe el titular | No se puede auditar quién tuvo la línea ni quién autorizó el cambio |
| P4 | Gestión dividida por dos analistas | Dos bloques de canales sin visión global consolidada | Duplicidad de archivos y esfuerzo |
| P5 | Cancelaciones poco visibles | 165 líneas por cancelar, 0 disponibles | Cancelaciones tardías ante Claro/Tigo |
| P6 | Dependencia de una persona y detección reactiva | Las alertas aparecen solo al revisar el archivo | Proceso no preventivo ni documentado |

## 7. Alcance preliminar del software a construir

**Incluido en el piloto (según planteamiento y propuesta):**
- Carga y validación del Excel actual como dato maestro.
- Dashboard con indicadores por canal y alertas (retirados con línea, líneas por cancelar).
- Inventario de líneas: búsqueda y filtros por canal, operador y estado.
- Directorio de empleados: estado laboral, canal, líneas vinculadas y advertencia al marcar retiro.
- Asignación, reasignación, liberación y marcado de cancelación con historial de movimientos.
- Reportes/listados filtrados para operadores.

**No incluido en el piloto:**
- Integración automática con nómina.
- Notificaciones automáticas por correo o mensajería.
- Aplicación móvil y facturación automática.
- Autenticación avanzada por roles.

> **Punto por resolver:** el planteamiento inicial describe un módulo de seguridad y roles (Administrador / Analista), mientras que la propuesta de piloto excluye la autenticación avanzada por roles. Se registrará como decisión pendiente para el levantamiento (1.2) y la validación de requisitos (1.4).

## 8. Reglas de negocio preliminares observadas en el proceso

Estas reglas se derivan del planteamiento y **deben confirmarse con el cliente en la actividad 1.2**:

| Código | Regla preliminar |
|---|---|
| RN-P1 | Una línea asignada debe estar vinculada a un único empleado activo en un momento dado |
| RN-P2 | Solo una línea en estado Disponible puede asignarse a un empleado activo |
| RN-P3 | Toda asignación, liberación, reasignación o cancelación debe registrar fecha y movimiento en el historial |
| RN-P4 | Un empleado en estado RETIRADO no debe conservar líneas asignadas |
| RN-P5 | El operador telefónico (Claro/Tigo) y el canal operativo son conceptos distintos y se registran por separado |
| RN-P6 | Las líneas marcadas para cancelación no deben figurar como stock disponible |

## 9. Preguntas abiertas para el levantamiento de información (actividad 1.2)

1. ¿Qué campos del Excel son indispensables en el día a día y cuáles son históricos?
2. ¿Un empleado que cambia de canal conserva su número corporativo o debe entregarlo y recibir otro?
3. ¿Se controlan solo tarjetas SIM o también equipos físicos (IMEI, marca, modelo)?
4. ¿Qué canales pertenecen exactamente al bloque de María Alejandra y cuáles al segundo bloque?
5. ¿Se requiere inicio de sesión y perfiles de roles desde el piloto o se pospone?
6. ¿Cómo se tratan las 162 líneas sin canal y las 7 líneas asignadas a retirados durante la carga inicial?

## 10. Conclusión y trazabilidad

El proceso actual depende de hojas de cálculo editadas manualmente, sin historial y con detección reactiva de novedades, lo que se refleja en 7 líneas críticas de retirados y 165 líneas pendientes por cancelar. El proceso propuesto centraliza la información, automatiza los cambios de titular y registra cada movimiento, manteniendo un piloto por bloque de canales.

- **Documento anterior:** `00_planteamiento_problema.md` (problema, objetivos y diagnóstico).
- **Siguiente actividad:** `02_recoleccion_informacion.md` — recolectar información del software de acuerdo con las necesidades del cliente, respondiendo las preguntas abiertas y documentando instrumentos y hallazgos.
- **Evidencia del día:** `docs/evidencias/2026-12-28/registro.md`.
