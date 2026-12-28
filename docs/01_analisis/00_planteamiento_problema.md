# 00 · Planteamiento del problema

| Campo | Valor |
|---|---|
| Actividad SENA | Punto de partida (planteamiento ya existente) |
| Fecha | 2026-12-28 (transcripción al repositorio paso a paso) |
| Autor | Jefferson Arley Zambrano |
| Versión | 1.0 |
| Fuentes | `anexos/Planteamiento Integral del Proyecto - Sistema de Control de Lineas Corporativas.pdf` y `anexos/Propuesta_Sistema_Control_Lineas_People_and_Trade.pdf` (repo `jeffersonarley/people`) |

> **Nota de trazabilidad:** este documento deja el planteamiento dentro de este repositorio para que el proyecto sea autocontenido. Los requerimientos e historias de usuario del apartado 6 son un **insumo inicial** y serán desarrollados, ampliados y validados formalmente en las actividades **1.3** y **1.4**, no copiados como resultado final.

---

## 1. Contexto y resumen ejecutivo

El departamento de Gestión Humana de People & Trade S.A.S. administra actualmente el inventario de telefonía móvil corporativa mediante archivos de hojas de cálculo (Excel). A medida que la operación comercial crece y se distribuye en distintos frentes de trabajo, el control manual de las líneas telefónicas se ha vuelto complejo y propenso a desactualizaciones.

El proyecto tiene como propósito diseñar y desarrollar una plataforma web centralizada que sustituya el manejo manual en hojas de cálculo, permitiendo registrar, consultar, asignar, desvincular y auditar en tiempo real cada línea corporativa asociada al personal activo de la compañía.

**Estrategia de implementación acordada:** el desarrollo iniciará con un despliegue piloto enfocado en el bloque operativo de canales gestionados por María Alejandra. Una vez validada la estabilidad y precisión del flujo operativo, el sistema se escalará para integrar la totalidad de líneas de los demás canales de la organización.

## 2. Diagnóstico del problema operativo

Del análisis inicial sobre la operación de Recursos Humanos y la revisión del archivo maestro `REPORTES DE LINEAS NOV 2026 ANALISTAS.xlsx`, se identifican cuatro fallas críticas en el modelo actual:

1. **Descontrol ante la rotación de personal:** cuando un colaborador ingresa, cambia de cargo o se retira de la empresa, la actualización del responsable de la línea depende de ediciones manuales. Esto provoca que existan líneas asignadas a personal retirado o números cuyo paradero actual es incierto.
2. **Información fragmentada en múltiples hojas:** los datos de las líneas activas, el listado de empleados vigentes y las solicitudes de cancelación por operador se encuentran separados en distintas pestañas, obligando a realizar cruces manuales propensos a error humano.
3. **Falta de trazabilidad histórica:** las hojas de cálculo sobrescriben el nombre del usuario cuando una línea cambia de dueño, perdiendo el registro histórico de qué colaboradores tuvieron asignado un número en fechas anteriores.
4. **División operativa por canales:** la gestión administrativa en Recursos Humanos se reparte entre dos analistas encargadas de distintos bloques de canales comerciales, lo que dificulta consolidar una visión global en tiempo real sin duplicar archivos.

**Problema central (propuesta complementaria):** no existe una fuente única de verdad que permita saber, en tiempo real, quién tiene cada línea y qué acciones se han tomado sobre ella. Esto genera riesgo económico (consumos o cobros de líneas que deberían estar liberadas o canceladas), riesgo operativo (cancelaciones que no se ejecutan a tiempo), riesgo de control (cambios sin trazabilidad ni responsables identificables) y riesgo de información (datos duplicados, incompletos o desactualizados).

### Diagnóstico cuantitativo del Excel actual (cifras agregadas, sin datos personales)

| Indicador | Valor observado | Lectura |
|---|---:|---|
| Empleados | 783 | Base ACTIVO y hojas de líneas |
| Líneas | 753 | Total registrado (443 Claro, 310 Tigo) |
| Canales o agrupaciones | 19 | Incluye la categoría SIN CANAL |
| Empleados retirados | 32 | Con fecha de retiro registrada |
| Líneas de retirados | 7 | Casos críticos de control |
| Líneas por cancelar | 165 | Marcadas para cancelación |
| Líneas sin canal | 162 | Requieren validación |
| Líneas disponibles | 0 | Las no asignadas están por cancelar |

## 3. Estructura real de datos y conceptos del negocio

El sistema distingue claramente entre el **Operador de Telefonía** (proveedor de la tarjeta SIM) y el **Canal Operativo** (unidad comercial o proyecto donde labora el empleado):

| Componente / Entidad | Descripción operativa | Volumen / Datos observados |
|---|---|---|
| Líneas corporativas | Números móviles contratados por la empresa para comunicación operativa y comercial | 753 líneas en inventario general (443 Claro, 310 Tigo) |
| Operador telefónico | Empresa prestadora del servicio móvil asociada a la línea y al plan corporativo | CLARO y TIGO (incluye control de líneas vigentes y listados de cancelación por operador) |
| Colaboradores (empleados) | Personal activo vinculado a la empresa, identificado por documento de identidad, cargo y fecha de ingreso | Base maestra de personal activo con identificación, nombres completos, ubicación y centro de trabajo |
| Canales comerciales | Frentes de operación donde se desempeña el empleado (Retail, Claro-CAV, Mayoristas, Operadores, Administración, Gerencia) | Agrupados en dos grandes bloques gestionados por las analistas de Gestión Humana |
| Estado de la línea | Condición operativa actual de cada número dentro del inventario | Disponible, Asignada, En proceso de cancelación / Suspendida |

## 4. Objetivos del proyecto

### 4.1 Objetivo general

Desarrollar un sistema de información web para Gestión Humana de People & Trade S.A.S. que centralice el inventario, la asignación, la reasignación y el historial de trazabilidad de las líneas corporativas por canales operativos.

### 4.2 Objetivos específicos

- Centralizar las entidades clave: unificar en una base de datos el catálogo de líneas corporativas, el maestro de empleados activos y la estructura de canales.
- Automatizar el ciclo de rotación: implementar flujos controlados de entrega y devolución de líneas para que, al desvincular a un colaborador retirado, la línea pase automáticamente a estado Disponible.
- Segmentar la gestión por responsable: proveer filtros y vistas diferenciadas según los bloques de canales administrados por cada analista de Recursos Humanos.
- Garantizar auditoría completa: conservar una bitácora inmutable de cada movimiento (fecha de entrega, fecha de devolución, usuario responsable y observaciones).

## 5. Alcance funcional y módulos del sistema

| Módulo | Funcionalidades principales | Beneficio operativo directo |
|---|---|---|
| 1. Seguridad y roles | Inicio de sesión con credenciales institucionales; perfiles de Administrador (Líder RRHH) y Analista de Canal | Control de acceso y registro exacto de qué analista ejecutó cada movimiento |
| 2. Gestión de colaboradores y canales | Registro, actualización y carga masiva de empleados activos; asociación a su canal operativo y analista responsable | Evita digitar datos repetidos y permite marcar fácilmente retiros de personal |
| 3. Inventario de líneas | Catálogo maestro de números móviles con operador (Claro/Tigo), estado actual, plan y notas técnicas | Visibilidad inmediata de cuántas líneas están libres y cuántas están en uso |
| 4. Asignación y reasignación | Vinculación rápida de una línea disponible a un empleado activo, y liberación inmediata ante retiros o traslados | Elimina el extravío de números durante cambios de personal en puntos de venta |
| 5. Historial y reportes | Consulta cronológica por número de línea o por cédula de empleado; exportación de reportes filtrados por canal u operador | Facilita auditorías internas, facturación y trámites de cancelación ante operadores |

La propuesta complementaria organiza el piloto en tres módulos/web: **Dashboard** (indicadores, alertas de retirados con línea y líneas por cancelar), **Gestión de líneas** (búsqueda, filtros, asignación, reasignación, liberación, cancelación e historial) y **Directorio de empleados** (estado laboral, canal, punto de venta, líneas vinculadas y advertencia al retirar), más **importación controlada desde Excel**.

## 6. Requerimientos iniciales e historias de usuario base (insumo para la actividad 1.3)

| Código | Requerimiento / Historia de usuario | Criterio de aceptación principal |
|---|---|---|
| RF-01 / HU-01 | Consulta segmentada por canal: como analista de RRHH, quiero filtrar las líneas por mi grupo de canales asignados para gestionar únicamente mi operación diaria | El sistema filtra instantáneamente por canal y analista responsable sin alterar los registros de otros canales |
| RF-02 / HU-02 | Asignación de línea disponible: como analista de RRHH, quiero asignar una línea en estado Disponible a un empleado activo para dejar constancia de su entrega | La línea cambia automáticamente a estado Asignada, queda vinculada a la cédula del empleado y registra la fecha de inicio |
| RF-03 / HU-03 | Liberación por retiro de personal: como analista de RRHH, quiero desvincular la línea de un empleado retirado para que quede lista para una nueva asignación | El sistema cierra la asignación vigente con fecha de fin, guarda el registro en el historial y devuelve la línea a estado Disponible |
| RF-04 / HU-04 | Trazabilidad por número o cédula: como líder de Gestión Humana, quiero consultar el historial completo de una línea para saber qué personas la han tenido en el tiempo | Se visualiza una tabla cronológica con todos los titulares anteriores, fechas de tenencia y motivo de devolución |
| RF-05 / HU-05 | Gestión de cancelaciones: como analista, quiero marcar líneas para cancelación ante Claro o Tigo y exportar dicho listado | Las líneas marcadas salen del stock disponible y generan un reporte limpio listo para radicar ante el operador |

## 7. Metodología de trabajo y fases de ejecución previstas

1. **Fase 1 — Levantamiento de información y reglas de negocio:** entrevistas operativas y revisión detallada de campos obligatorios, casos especiales y validación de datos maestros del Excel.
2. **Fase 2 — Especificación de requerimientos y diseño:** documentación formal de historias de usuario, modelo entidad-relación y prototipado de pantallas para aprobación de Gestión Humana.
3. **Fase 3 — Desarrollo del MVP (piloto canal María Alejandra):** construcción de backend, base de datos e interfaz web con los módulos esenciales, cargando los datos reales del canal piloto.
4. **Fase 4 — Pruebas piloto y ajustes:** uso real del sistema por parte del equipo piloto para corregir detalles de usabilidad y validar exactitud de reportes.
5. **Fase 5 — Escalamiento institucional:** migración del segundo bloque de canales y consolidación del inventario total de líneas corporativas.

## 8. Lista de verificación para la reunión de levantamiento (preguntas abiertas)

- ¿Qué campos exactos del archivo Excel actual son indispensables en el día a día y cuáles son datos históricos que ya no se utilizan?
- Cuando un empleado cambia de canal dentro de la empresa (por ejemplo, de Retail a Mayoristas), ¿conserva su mismo número corporativo o debe entregar la línea y recibir otra?
- ¿Las líneas se entregan únicamente como tarjeta SIM o también se debe controlar el inventario de equipos celulares físicos (IMEI, marca, modelo)?
- ¿Qué canales específicos integran exactamente el bloque administrado por María Alejandra frente al bloque de la segunda analista?

## 9. Alcance y límites acordados en la propuesta

**Incluye en el piloto:** carga y validación del Excel real; dashboard, búsqueda y filtros por canal, operador y estado; gestión de líneas y directorio de empleados; alertas de retirados con línea e historial de movimientos; pruebas funcionales con Recursos Humanos.

**No incluye en el piloto:** integración automática con nómina; notificaciones automáticas por correo o mensajería; aplicación móvil; facturación automática; autenticación avanzada por roles.

> **Observación para la actividad 1.3:** existe una diferencia entre el planteamiento (módulo 1 incluye inicio de sesión y roles) y la propuesta de piloto (excluye autenticación avanzada por roles). Este punto debe resolverse durante el levantamiento de información y la validación de requisitos.
