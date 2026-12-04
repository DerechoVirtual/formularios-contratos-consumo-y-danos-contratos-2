---
name: indice
description: "Índice de los 26 formularios de Contratos civiles y consumo — Contratos y pactos II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos civiles y consumo — Contratos y pactos II: índice de formularios

> Plugin `formularios-contratos-consumo-y-danos-contratos-2` · 26 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre particulares y con consumidores: compraventa, préstamo, permuta, obra y servicios, renta vitalicia, arras y opción de compra, reclamaciones de consumo y cláusulas abusivas, y resolución e incumplimiento de contratos. Los accidentes, seguros y daños están en `formularios-accidentes-y-responsabilidad-civil`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-consumo-y-danos-contratos-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-consumo-y-danos`: Demandas y solicitudes I
- `formularios-contratos-consumo-y-danos-demandas-2`: Demandas y solicitudes II
- `formularios-contratos-consumo-y-danos-demandas-3`: Demandas y solicitudes III
- `formularios-contratos-consumo-y-danos-escritos-y-documentos`: Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-consumo-y-danos-contratos-1`: Contratos y pactos I
- `formularios-contratos-consumo-y-danos-contratos-3`: Contratos y pactos III

### Contratos, pactos y cláusulas (26)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0685 | Contrato de ejecución de obra entre comitente y contratista | `contrato-ejecucion-obra-entre-comitente-contratista-civ-0685` |
| CIV-0686 | Contrato de compraventa de vivienda en construcción según el Derecho civil catalán | `contrato-compraventa-vivienda-construccion-segun-civ-0686` |
| CIV-0694 | Contrato de compraventa de vivienda, local o plaza de garaje | `contrato-compraventa-vivienda-local-plaza-garaje-civ-0694` |
| CIV-0705 | Contrato de opción de compra con o sin precio | `contrato-opcion-compra-sin-precio-civ-0705` |
| CIV-0706 | Contrato de ejecución de obra con anexos de planos y valoración | `contrato-ejecucion-obra-anexos-planos-valoracion-civ-0706` |
| CIV-0709 | Contrato de ejecución de obra con aportación de materiales por el contratista | `contrato-ejecucion-obra-aportacion-materiales-civ-0709` |
| CIV-0731 | Contrato de obra para la demolición de una edificación | `contrato-obra-demolicion-edificacion-civ-0731` |
| CIV-0744 | Contrato de construcción de un edificio de viviendas con mano de obra y materiales del constructor | `contrato-construccion-edificio-viviendas-mano-obra-civ-0744` |
| CIV-0758 | Contrato de construcción de obra llave en mano | `contrato-construccion-obra-llave-mano-civ-0758` |
| CIV-0797 | Contrato de ejecución de obra | `contrato-ejecucion-obra-civ-0797` |
| CIV-0802 | Contrato de opción de compra | `contrato-opcion-compra-civ-0802` |
| CIV-0827 | Contrato de obra de vivienda unifamiliar a precio alzado con pago aplazado | `contrato-obra-vivienda-unifamiliar-precio-alzado-pago-civ-0827` |
| CIV-0829 | Contrato de permuta de inmuebles futuros que se adquirirán por herencia | `contrato-permuta-inmuebles-futuros-adquiriran-herencia-civ-0829` |
| CIV-0838 | Contrato de obra de vivienda unifamiliar entre propietario y constructor con pago aplazado | `contrato-obra-vivienda-unifamiliar-entre-propietario-civ-0838` |
| CIV-0843 | Contrato de permuta de bienes inmuebles | `contrato-permuta-bienes-inmuebles-civ-0843` |
| CIV-0844 | Contrato de permuta de bienes muebles con cláusula condicional de prueba | `contrato-permuta-bienes-muebles-clausula-condicional-civ-0844` |
| CIV-2550 | Contrato de mutuo o préstamo de cosas fungibles | `contrato-mutuo-prestamo-cosas-fungibles-civ-2550` |
| CIV-2563 | Contrato de permuta de inmuebles con compensación en dinero de la diferencia de valor | `contrato-permuta-inmuebles-compensacion-dinero-civ-2563` |
| CIV-2564 | Contrato de obra para construir un edificio entre la propiedad y el adjudicatario | `contrato-obra-construir-edificio-entre-propiedad-civ-2564` |
| CIV-2565 | Contrato de depósito irregular de una cantidad de dinero | `contrato-deposito-irregular-cantidad-dinero-civ-2565` |
| CIV-2566 | Contrato de estacionamiento de vehículos en un aparcamiento | `contrato-estacionamiento-vehiculos-aparcamiento-civ-2566` |
| CIV-2571 | Contrato de hospedaje entre el hostelero y el huésped | `contrato-hospedaje-entre-hostelero-huesped-civ-2571` |
| CIV-2572 | Contrato de depósito voluntario de cosas muebles | `contrato-deposito-voluntario-cosas-muebles-civ-2572` |
| CIV-2581 | Contrato de opción de compra con entrega de arras | `contrato-opcion-compra-entrega-arras-civ-2581` |
| CIV-2600 | Contrato de compraventa de vivienda protegida con calificación provisional | `contrato-compraventa-vivienda-protegida-calificacion-civ-2600` |
| CIV-2614 | Contrato de ejecución de obra con aportación de materiales, por ajuste o a precio alzado | `contrato-ejecucion-obra-aportacion-materiales-ajuste-civ-2614` |
