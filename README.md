# PEOPLE_AND_TRADE-_NUMEROS_CORPORATIVOS-

**Sistema Web de Control, Inventario y Asignación de Líneas Corporativas**  
Organización: **People & Trade S.A.S.**  
Área solicitante: **Gestión Humana (Recursos Humanos)**  
Proyecto de prácticas SENA — ADSO

## Propósito de este repositorio

Este repositorio es la **fuente oficial del proyecto paso a paso**. A diferencia del adelanto previo (`https://github.com/jeffersonarley/people`), aquí cada actividad del proceso SENA se documenta y entrega por separado, para poder presentar **evidencia diaria** de las prácticas.

No se construye código hasta completar y verificar las fases de análisis y diseño.

## Fuentes base

- `docs/01_analisis/anexos/Planteamiento Integral del Proyecto - Sistema de Control de Lineas Corporativas.pdf` — planteamiento del problema y alcance (documento de partida ya existente).
- `docs/01_analisis/anexos/Propuesta_Sistema_Control_Lineas_People_and_Trade.pdf` — diagnóstico cuantitativo del Excel y propuesta de piloto.
- `docs/01_analisis/00_planteamiento_problema.md` — versión en Markdown del planteamiento, para consulta y trazabilidad.

## Estado actual del proyecto

| Fase | Actividad SENA | Estado | Entregable |
|---|---|---|---|
| Arranque | Base del proyecto y evidencias | ✅ Completada | `docs/bitacora.md`, estructura `docs/` |
| Análisis | 01 Caracterizar los procesos de la organización | ✅ Completada | `docs/01_analisis/01_caracterizacion_procesos.md` |
| Análisis | 02 Recolectar información del software | ⏳ Siguiente | `docs/01_analisis/02_recoleccion_informacion.md` |
| Análisis | 03 Establecer los requisitos del software | ⏸ Pendiente | `docs/01_analisis/03_requisitos_software.md` |
| Análisis | 04 Validar el informe de requisitos | ⏸ Pendiente | `docs/01_analisis/04_validacion_requisitos.md` |
| Diseño | 01 Artefactos de diseño (metodología) | ⏸ Pendiente | `docs/02_diseno/01_artefactos_diseno.md` |
| Diseño | 02 Modelo de datos | ⏸ Pendiente | `docs/02_diseno/02_modelo_datos.md` |
| Diseño | 03 Características técnicas de la interfaz | ⏸ Pendiente | `docs/02_diseno/03_diseno_interfaz.md` |
| Diseño | 04 Verificación de entregables de diseño | ⏸ Pendiente | `docs/02_diseno/04_verificacion_diseno.md` |
| Construcción | 01 Planear actividades de construcción | ⏸ Pendiente | `docs/03_construccion/01_plan_construccion.md` |
| Construcción | 02 Construir la base de datos | ⏸ Pendiente | `docs/03_construccion/02_base_datos.md` |
| Construcción | 03 Crear componentes front-end | ⏸ Pendiente | `docs/03_construccion/03_frontend.md` |
| Construcción | 04 Codificar el software | ⏸ Pendiente | `docs/03_construccion/04_backend.md` |
| TIC | 01 Alistar herramientas TIC | ⏸ Pendiente | `docs/04_tic/01_alistamiento_herramientas.md` |
| TIC | 02 Aplicar funcionalidades TIC | ⏸ Pendiente | `docs/04_tic/02_aplicacion_funcionalidades.md` |
| TIC | 03 Evaluar los resultados | ⏸ Pendiente | `docs/04_tic/03_evaluacion_resultados.md` |
| TIC | 04 Optimizar los resultados | ⏸ Pendiente | `docs/04_tic/04_optimizacion_resultados.md` |

## Estructura del repositorio

```text
docs/
├── bitacora.md                 # Registro diario de avances (evidencia principal)
├── 01_analisis/                # Actividades 01 a 04 del análisis
│   ├── anexos/                 # Documentos fuente, actas, capturas
│   └── 00_planteamiento_problema.md
├── 02_diseno/                  # Actividades 01 a 04 del diseño
├── 03_construccion/            # Actividades 01 a 04 de la construcción
├── 04_tic/                     # Actividades 01 a 04 de TIC
└── evidencias/
    └── YYYY-MM-DD/             # Capturas y soportes de cada día
backend/                        # (fase de construcción)
frontend/                       # (fase de construcción)
```

## Reglas de trabajo y evidencia diaria

1. **Un día = un avance documentado + un commit.** Nunca se avanza de actividad sin dejar el entregable de la anterior.
2. Todo documento lleva: **actividad SENA, fecha, autor, versión, desarrollo y conclusión**.
3. Cada actividad referencia a la anterior (trazabilidad: problema → información → requisitos → diseño → construcción → pruebas).
4. Los soportes (capturas, diagramas, actas) se guardan en `docs/evidencias/YYYY-MM-DD/` y se enlazan desde la bitácora.
5. Convención de commits: `docs: ...` para documentos, `feat: ...` para funcionalidades, `test: ...` para pruebas, `fix: ...` para correcciones.
6. Datos personales del Excel fuente: usar de forma agregada o anonimizada en las evidencias públicas.

Ver `docs/bitacora.md` para el registro diario de avances.
