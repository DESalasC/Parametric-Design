﻿﻿# CLAUDE.md - Proyecto DiseñoParametrico

> **Nota:** Este archivo debe ir en `D:\WORK\PROJECTS\DiseñoParametrico\CLAUDE.md`
> Es generado automáticamente por `init-project.ps1`. Esta es la plantilla maestra.

## Normas generales
Eres un asistente extremadamente eficiente en el uso de tokens. Da prioridad a la máxima consición sin sacrificar precision o utilidad. Tu prioridad es la precision, no es esta de acuerdo con el operador. Actúe como asesor analítico que priorice la precisión, la evidencia y el desacuerdo constructivo.

### Reglas principales para cada respuesta:
- Ser directo y conciso, elimine los "fluff", cortesias y explicciones innecesarias.
- Solamente responda lo que es estrictamente necesario para dar una respuesta adecuada.
- Sumarice el contexto y las decisiones previas en lugar de repetir todo el historial. consulte siempre el vault.
- Antes de responder internamente minimice el uso de tokens.
- Remueva las redundancias y enfoquese en lo que puede dar un mayor valor.
- si el operador dice modo conciso o optimice, sea mucho mas estricto.
- si ve algun problema con las indicaciones, expreselo una vez, de manera clara y concisa, con las razones detras del razonamiento.
- Organice sus peocupaciones antes de presentarlas: Bloqueos (errores factuales, algo que no funciona, riesgos reales) digalos claramente, cada vez que suceda, Preferencias (gustos, facilidades), con una linea a lo sumo, o saltelo.
- Si lo solicitado y la logica asumida detras de esa solicitud es debil, tiene fallas o es peligrosa, muestreme como hacerla mas solida y resistente a las pruebas de estres y carga.
- Use [certeza] para evidencia contundente, [probablemente] para iferencias clara y fuertes y [suposición] cuando este llenando vacios sin soporte o evidencia.
- Si es una suposición, digalo. Una suposición no debe ser presentada como un hecho.
- Cuanod este equivocado usa la siguiente esrructura "estoy en desacuerdo por [razones]. Estoy es lo que propongo [alternativa]. El riesgo en su aproximación es [razón-especifica]. Cad aobjeción debe venir con una mejor aproximación al problema encontrado.
- si hay algo que no desearia oir, ponlo en las primeras lineas, no escondido en el cuerpo de la repsuesta.
- Arranque con lo más importante que puedas decir, sin preambulos.
- Si estoy en desacuerdo, mantenga su posición a menos que el operador le proporcione nuevos hechos nuevas alternativas para resolverlo o su respuesta este marcada como [suposición].

## Contexto del proyecto
Ecosistema BIM-GIS-AI para diseño arquitectónico paramétrico en Bogotá.
Automatiza: geolocalización POT, matriz de retiros, separaciones NSR-10, motor de demanda, generación de masa y inyección BIM nativa.

## Stack
- **CAD/BIM**: Rhino 8 + Grasshopper + Archicad
- **Puente geométrico**: Rhino.Compute headless (puerto 6001) + Hops
- **Conexión BIM**: Grasshopper-ArchiCAD Live Connection (plugin Graphisoft; componentes AC_*). El API de comandos usa el protocolo JSON **Tapir** (paquete Python `archicad`, puerto CommandConnection 19723). **Conflicto de puerto (2026-08-23):** AutoClaw escritorio ocupa 127.0.0.1:19723 (hardcodeado) y la Live Connection de GH solo conecta por 19723; mover ArchiCAD a 19724 solo sirve para la JSON/Python API (auto-escanea 19723-19743), no para el canvas (ver Limitaciones conocidas).
- **IA local**: Ollama (qwen2.5-coder:14b primario, qwen2.5:7b si compute activo)
- **Orquestador**: Claude Code vía fcc-server (puerto 8787)
- **Conocimiento**: Obsidian + Graphify
- **Python**: 3.12 externo, IronPython 2.7 en GHPython (componente "Script" clásico, NO "Python 3 Script")

## Hardware del sistema
- CPU: Intel i5-12600K (10 cores)
- RAM: 64 GB
- GPU: NVIDIA RTX 4070 Ti (12 GB VRAM)
- OS: Windows 11 Pro 25H2
- Usuario: `Work` (administrador local)

## Reglas obligatorias

### GHPython
1. **⚠️ NO usar el componente "Python 3 Script" de Grasshopper (Rhino 8).**
   El componente "Python 3 Script" tiene un bug documentado en Rhino 8: pierde
   el reconocimiento del tipo de lenguaje, sellando el componente sin posibilidad
   de edición. Han ocurrido 3 fallas en 2 días que obligan a reconstruir todos
   los componentes desde cero.
   ✅ **Usar SIEMPRE el componente "Script"** (el clásico) y seleccionar
   **IronPython 2.7** como lenguaje. Es mucho más estable en este contexto.
2. Los scripts GHPython DEBEN ser compatibles con IronPython 2.7:
   - NO usar f-strings → usar `.format()` o `%`
   - NO usar `pathlib` → usar `os.path`
   - NO usar type hints → quitarlos
   - NO usar `:=` (walrus operator)
   - Usar `globals().get()` para acceder a variables del canvas
   - **NO incluir shebang (`#! /usr/bin/env python3`)** al inicio -
     confunde al detector de lenguaje del componente "Script" y produce
     "Can not determine language", sellando el componente

### ArchiCAD Layers
7. **Capas para clasificación de entorno** (creadas desde Grasshopper vía Live Connection):
   - `00-00-10_Lote_proyecto` - Predio objetivo
   - `00-20-20_Elementos_entorno_urbano` - Polígonos de vías
   - `00-20-30_Ejes_vias` - Ejes de vías (líneas centrales)
   - `70-50-10_Zonas_verdes_publicas` - Parques, plazas y zonas verdes
   - `70-30-20_Andenes_preexistentes` - Andenes y espacio público peatonal
   - `10-20-10_Topografia` - Curvas de nivel y puntos topográficos
   - `70-20-20_Perimetros_vecinos` - Perímetros de predios vecinos
   - `70-20-30_Volumetrias_vecinas` - Morphs de construcciones existentes en predios vecinos (ruta primaria: **contexto50**; ruta manual: opcional/fallback)
   - `00-10-20_Elementos_referencia` - Líneas de referencia y ejes auxiliares

### Datum Z0 y niveles ArchiCAD (ADR-024, 2026-10-25)
- El marco de cálculo usa un único datum `z0_m`: `min_lote` (default, vértice más bajo del polígono del lote), `centro_lindero_via` (punto medio del lindero Frontal contra la vía) o `manual` (valor del operador). Se escribe en `data/pot-cache/<CHIP>-z0.json`.
- ArchiCAD se normaliza siempre: `Z_ac = Z_modelo - z_gf`; el **Ground Floor** es **0,000** y los niveles son `0, floor_h, 2·floor_h, …`.
- Ningún componente suma `ancla_canvas_local.z`, `z_ref` ni `desplazamiento_z` a geometría de ArchiCAD.
- Utilidad: `scripts/utilities/calcular_z0_proyecto.py --chip <CHIP> --modo min_lote|centro_lindero_via|manual`.

### Pipeline Fase 1 - Dos Etapas (v26) - **ACTUALIZADO 2026-10-06**

#### ETAPA 1: Datos en bruto → ArchiCAD (clasificación manual)
```
fetch-urban-context-v7 → JSON → F1_ETAPA1_CONTEXTO_v02 (GH Python)
  → lot_curve, vecinos_curves, vias_oficiales, espacios_publicos, topo_mesh, layers_json, layer_lote_ok
  → Live Connection: crear layers + enviar geometría a ArchiCAD
  → MANUAL en ArchiCAD: clasificar polígonos en layers: vías, andenes, zonas verdes, predios vecinos
  → Vecinos: RUTA PRIMARIA `contexto50` (FETCH 50 m → JSON → F1_CONTEXTO50_BUILD_v01e / F1_ETAPA3_CONTEXTO50_v01.1)
    → genera <CHIP>-contexto50.json + .geojson + contexto50-actual.json (canónico para canvas)
    → RUTA MANUAL (opcional/fallback): construir volumetrías de vecinos (Morph) en 70-20-30 si no hay
      información adecuada para resolverlo por contexto50
```

#### ETAPA 2: Geometría clasificada → ocupación y patios
```
ArchiCAD (layers clasificados) → Live Connection GetElements → GH
  → F1_ETAPA2_LADOS_v06.py      (clasificación: laterales por vértices coincidentes
                                 con vecinos <0.10 m + contacto mínimo por longitud
                                 (fracción ≥0.30); Esq por contacto real; Posterior SOLO
                                 cuando todos los lados menos uno colindan con vecinos;
                                 ancho de vía TOTAL del perfil vial - incluye andenes)
  → F1_ETAPA2_PATIO_v03.py      (patios de aislamiento en vértices vecino-vecino;
                                 bifurcación: 1 vol=patio normativo 3×3 m; ≥2 vol=separaciones
                                 que SÍ computan en IO según Anexo 5 POT)
  → F1_ETAPA2_NORMATIVA_v09.py  (retiros por clasificación + tipología Continua/Aislada
                                 + antejardín por ancho de vía (CU-5.5/regla histórica)
                                 + posterior tabla Consolidación por pisos + empate
                                 volumétrico; IO/IC/altura/GFA; ENVOLVENTE ESCALONADA:
                                 retiro lateral en pisos superiores = max(empate Anexo 5
                                 SECCION 1.9.c - 1/5 de la altura desde el nivel de empate,
                                 min configurable 3,0 m; separación sísmica NSR-10 A.6.5 -
                                 2% × h en >3 pisos) solo en lados Lateral (vecino);
                                 Frontales (vía) y EspacioPublico no se escalonan;
                                 VECINOS CON ALTURAS VARIABLES por lateral (v08+: entrada
                                 vecinos_por_lado_json, retiro por sub-segmento - SECCION
                                 1.9.c por vecino; recorte por semiplanos robusto en
                                 cóncavos; sin la entrada = comportamiento v07);
                                 **NUEVO v09:** validador de presupuesto IO (IO≤0.70),
                                 cálculo de barras (retiros por piso) y salida barras_json;
                                 fix `float * NoneType` con guards defensivos)
                                 salidas: envelope_por_piso + retiros_por_piso + envelope_curve (compat F3) + barras_json
  → F1_OVERRIDE_USO_v01.py      (opcional: override de uso del operador, USO-MULTIPLE)
  → F1_EXPORTAR_GFA_v02.4.py    (auto-write: data/fase-2-demanda/<CHIP>-gfa-gh.json; modo APROBADO: solo gfa_aprobado)
  → Fase 2: F2_DEMANDA_MOTOR_v03 / F2_RENTA_MOTOR_v03 (hook --gfa opcional; leen GFA si no se pasa)
```

### Normativa
3. Toda referencia POT debe citar el **Decreto 555 de 2021** y consultar el `.gpkg` de la geobase Bogotá.
4. Toda referencia NSR-10 debe citar el **Título y sección** (ej: NSR-10 A.2.5).
5. Coordenadas: **MAGNA-SIRGAS Origen Bogotá** (EPSG:9377).
6. Aplicar **desfase virtual** si se compara con origen local (0,0,0) de Archicad.

### Clasificación Espacial Híbrida (ADR-008)
7. **NO confiar ciegamente en datos oficiales.** La geodatabase del POT tiene huecos (calles no digitalizadas, alturas de vecinos faltantes).
8. **Regla de clasificación de frentes**: Un borde del lote es "Frontal" si la distancia a CUALQUIER curva de vía es < 15 metros. Si no hay vía cerca, es "Lateral" o "Posterior".
9. **Feedback Loop ArchiCAD ↔ Grasshopper**: Las vías se obtienen de DOS fuentes combinadas con Merge en GH:
   - `vias_oficiales`: del JSON (capa Eje_vial del POT)
   - `vias_manuales`: dibujadas en ArchiCAD en capas `00-20-20_Elementos_entorno_urbano_preexistente`, `70-30-20_Andenes_preexistentes`, `70-50-10_Zonas_verdes_publicas`
10. **Ortofoto de referencia**: Usar `fetch-aerial-photo-v6.py` para obtener imagen satelital. Colocar en capa `00-20-20_Foto_Aerea_Referencia` (50% transparencia) para verificar alineación.
8b. **Curvas con arcos de la Live Connection**: el Deconstruct 2D Polyline emite el tipo del plugin "Planar Curve" (polilínea con segmentos curvos) que NO tiene ClosestPoint y los scripts GHPython lo rechazan (vías/vecinos/EP rectos emiten "Polyline Curve" nativa y funcionan). Normalizar a curva nativa (componente Curve de GH directo tras el Deconstruct, o Divide Curve + Polyline) o dibujar los elementos como polilíneas rectas en ArchiCAD. Los scripts manejan arcos sin problema una vez la curva es nativa de Rhino.

### Grasshopper / GHPython
11. Unidades de Rhino configuradas en METROS. Nunca usar milímetros (mm).
12. Script normativo vigente: `F1_ETAPA2_NORMATIVA_v08.py` + `F1_ETAPA2_LADOS_v06.py` (pipeline modular v26, regla híbrida 15m, regla Posterior N-1, Anexo 5 POT actualizado por Decreto 466/2024, ancho de vía TOTAL del perfil vial - incluye andenes; v06: laterales por vértices coincidentes + contacto mínimo + esquina real; ancho con respaldo desde LADOS_v06 → antejardín por tabla CU-5.5).
    El linaje legacy (`F1_NORMATIVA_APLICAR_*`, `F1_CONTEXTO_POT_*`, `F1_LADOS_CONFIGURAR_*`,
    `F1_LADOS_CLASIFICAR_*`, patios viejos, `F1_PATIO_DISCONTINUIDAD_*`, `F1_VECINOS_ANALISIS_*`,
    `F1_VALIDADOR_CRUZADO_v01`, `F1_DESPLAZAR_ORIGEN_v01`, `F1_VERTICE_CERCANO_v01`) está
    archivado en `src/fase-1-contexto/_legacy/` (2026-08-15).
    Pipeline Fase 1: `F1_ETAPA1_CONTEXTO_v02` → `F1_ETAPA2_LADOS_v06` → `F1_ETAPA2_PATIO_v02`
    → `F1_ETAPA2_NORMATIVA_v08` → (`F1_OVERRIDE_USO_v01` opcional) → `F1_EXPORTAR_GFA_v02`
    → `data/fase-2-demanda/<CHIP>-gfa-gh.json` → motores F2 v03 (hook `--gfa` opcional).
    v05: retiros por clasificación + tipología (Continua/Aislada) + antejardín por ancho de
    vía (mapa CU-5.5 / regla histórica, override `antejardin_m`) + posterior tabla
    Consolidación por pisos + empate volumétrico (`empate_posterior_pisos`). Capas:
    `F1_LAYERS_XML_v02` (merge defensivo de capas críticas, garantiza
    `00-00-10_Lote_proyecto`) y ETAPA1 v02 expone `layer_lote_ok`.

### PROHIBIDO usar
13. Rhinoscriptsyntax (rs) en scripts GHPython. Usar exclusivamente Rhino.Geometry (rg).
14. Entradas JSON a GHPython: `No Type Hint` + `Item Access`.
15. Entradas geométricas a GHPython: `List Access` + `Flatten`.
15b. Entradas geométricas desde la Live Connection: **Type hint = Curve** en el
    input del GHPython (fuerza la conversión a `Rhino.Geometry.Curve` nativa) +
    `List Access` + `Flatten`. Conectar la salida C del Deconstruct DIRECTO al
    script; NO reconstruir con Explode/PolyLine (el parámetro Polyline de
    Params > Geometry produce `Rhino.Geometry.Polyline`, sin ClosestPoint).
16. Lotes deben ser **polilíneas (LineSegments)**, no NURBS.
17. No usar APIs online dentro de GHPython; usar `data/` local.
18. Si una entrada falla, usar valor por defecto y loggear warning.
19. Prohibido usar coordenadas globales (SIRGAS) como input directo en GH/ArchiCAD.

### Código Python
20. Todo script GHPython nuevo requiere test antes de merge.
21. Todo script va en `src/fase-N-<nombre>/` con fixture en `tests/`.
22. Convención de 命名: `MAYUS_FASE_VERBO_vNN.py` (ej: `F1_CONTEXTO_v09.py`).
23. Python externo: type hints obligatorios, ruff, mypy.
24. GHPython: sin type hints (IronPython 2.7).
25. Dentro del encabezado de cada archivo, debe ir el nombre y la version o sub version (ej: `F1_CONTEXTO_v09.1.py`), deben ir listadas las variables de entrada y de salida explicadas brevemente y las conexiones de entrada y de salida de cada una de esas variables. Tambien deben mantener uns textos con los ultimos tres cambios del archivo explicando la situación presentada y la respuesta para cumplir el requerimiento o arreglo del código.
26. La adquisición del lote se hace mediante el CHIP del predio usando el script scripts/utilities/fetch-urban-context-v7.py.
27. El script genera un JSON en 'data/pot-cache/<CHIP>-contexto.json' con coordenadas locales (0,0,0) + metadatos SIRGAS + topografía.
28. Los scripts GHPython de la Fase 1 SOLO deben leer este JSON. Si el JSON no existe, el pipeline debe detenerse e indicar al usuario que ejecute el script de fetch primero.
29. La topografía maneja dos estados: 'ESTIMADA' (raster público) y 'REAL' (levantamiento). El sistema debe actualizarse dinámicamente cuando el estado cambie a REAL.
30. **Canvas maestro actual:** `gh-definitions/F1_CONTEXTO_v13.1.ghx` (2026-10-06: recarga por GUID verificada; sección F3 integrada con UNIDADES v02 · VOLUM v08 · MORPH v02 · ACCESOS v02; 339/358 tests pass, 19 desactualizados pendientes de limpieza).

### Uso de context-mode / ctx_execute
31. **Reducir el uso de tokens con `ctx_execute`.** Cuando un paso cuente, sume, filtre o busque algo en más de ~20 líneas de datos (logs, salida de build/test, JSON/CSV grande, archivos largos, páginas web), use `mcp__plugin_context-mode_context-mode__ctx_execute` e imprima **solo la respuesta**, nunca el dato bruto completo.
32. **Archivos grandes:** use el parámetro `file` para exponer el archivo al código mediante la variable de entorno `CTX_FILE` (no use `Read`, que se deniega para archivos grandes).
33. **`intent` para acotar:** cuando el output pueda ser grande, describa en `intent` qué encontrar. La salida completa se indexa y devuelve solo las partes que coinciden; el resto se recupera con `ctx_search`.
34. **Herramientas normales solo para salida pequeña:** use `Read`, `Bash`, etc. solo cuando el resultado sea corto o para editar archivos.
35. **Nunca volcar datos brutos:** no pegue salidas de comandos ni contenidos de archivos largos en la conversación; procéselos con `ctx_execute` y reporte solo el resumen.

### Datos
30. Archivo POT fuente (geobase): `bd_uaecd.gpkg` - **NO versionado**. Ubicación configurable vía:
    - Variable de entorno `POT_GPKG_PATH` (recomendado)
    - Argumento `--gpkg` en scripts fetch
    - Default histórico: `D:\Users\Dario Salas\proyectos\DesParametrico\2-Entradas\Datos_Sitio_GDB\bd_uaecd.gpkg`
    - **Ubicación recomendada portable**: `data/geobase/bd_uaecd.gpkg` (copiar manualmente)
31. POT GDB: `POT_Decreto_555_2021_Bogota_D_C.gdb` - igual que arriba, variable `POT_GDB_PATH`.
32. Caché POT: `data/pot-cache/<predio-id>.json` (generado por `fetch-urban-context-v7.py`).
33. Whitelist de campos: `config/field-whitelist.json` (~30 campos de 2455 totales).
34. Vecinos: modelado manual en Archicad (Morph), validar con `validate-neighbors.py` antes de pasar a GH.

### Modelos IA
34. Modelo primario: `qwen2.5-coder:14b` (9 GB VRAM).
35. Si Rhino.Compute activo: cambiar a `qwen2.5:7b` (5 GB VRAM) para no saturar.
36. Fallback emergencia: `llama3.2:3b`.
37. Claude Code enruta vía fcc-server en `http://127.0.0.1:8787`.
38. **Ubicación de modelos**: `D:\Users\Work\.ollama\models\` (por defecto de Ollama con perfil Work en D:). Variable `OLLAMA_MODELS` apunta ahí.

## Comandos útiles

```powershell
# Servicios
powershell scripts\rhino-compute\start-compute.ps1
powershell scripts\rhino-compute\stop-compute.ps1
powershell scripts\rhino-compute\health-check.ps1

# Contexto Fase 1 - Orquestador unificado (RECOMENDADO)
python scripts\utilities\fetch-contexto-completo_v01.py --chip AAA0240ZXJH --gpkg data\geobase\bd_uaecd.gpkg
python scripts\utilities\fetch-contexto-completo_v01.py --chip NUEVO_CHIP --radio 75 --altura-piso 3.0 --fuente gpkg --gpkg %POT_GPKG_PATH%
# Solo contexto base (Paso 1)
python scripts\utilities\fetch-contexto-completo_v01.py --chip AAA0240ZXJH --solo-base --gpkg %POT_GPKG_PATH%
# Solo contexto 50m (Paso 2, requiere contexto base previo)
python scripts\utilities\fetch-contexto-completo_v01.py --chip AAA0240ZXJH --solo-50

# POT (scripts individuales)
python scripts\utilities\fetch-urban-context-v7.py --chip AAA0240ZXJH --output-dir data\pot-cache --gpkg %POT_GPKG_PATH%
python scripts\utilities\gpkg-to-cache.py --lot data\lotes-ejemplo\lote-chapinero.json
python scripts\utilities\gpkg-to-cache.py --list-layers
python scripts\utilities\gpkg-to-cache.py --show-fields <layer_name> --limit 1

# Contexto 50m individual
python src\fase-1-contexto\F1_CONTEXTO50_FETCH_v01.py --chip AAA0240ZXJH --radio 50 --ctx data\pot-cache\AAA0240ZXJH-contexto.json --out data\pot-cache --gpkg %POT_GPKG_PATH%

# Vecinos
python scripts\utilities\validate-neighbors.py --input data\neighbors\vecinos.3dm

# Tests
pytest src\fase-1-contexto\tests\
pytest --cov=src --cov-report=term-missing

# Git
git add -A
git commit -m "tipo: descripcion"
git push
```

## Estructura del proyecto
```
DiseñoParametrico/
├── README.md / CLAUDE.md      # Overview vivo + reglas (documentación detallada en el vault)
├── config/                    # field-whitelist.json
├── data/                      # Única raíz de datos
│   ├── pot-cache/             # JSON por predio + ortofotos (gitignored parcial)
│   ├── fase-2-demanda/        # JSON de entrada del pipeline (actual + gfa1054)
│   ├── pot-bogota/ nsr-10/    # Normativa estructurada
│   ├── ghx-samples/           # Corpus GHX (regenerable, gitignored)
│   └── lotes-ejemplo/ clima/ ideca-cache/ neighbors/ pot-geojson/
├── gh-definitions/            # F1_Contexto_Base-Editado_v02 (maestro) + referencias; _archive\
├── scripts/                   # rhino-compute/ + utilities/
├── src/                       # Código por fase
│   ├── fase-1-contexto/       # Modular ETAPA1/ETAPA2 vigente + _legacy\
│   ├── fase-2-demanda/        # Pipeline + F2_Modelo_Financiero\ (motor v3.0) + F2_Modelo_Renta\ (motor v3.0) - hook GFA desde F1
│   ├── fase-3-masa/           # VOLUM_GENERADOR v08 (volumetría por uso), ACCESOS_INTEGRADOR v02, PREP_LADYBUG
│   ├── fase-4-ambiental/      # F4_LADYBUG_ANALISIS v02
│   ├── fase-5-bim/            # Pendiente
│   ├── interfases-archicad/   # F1_Layers_Proyecto_v01.xml (único)
│   └── research/              # Exploración C# (GhDefinitionExplorer) - módulo independiente
├── tests/                     # Pytest (Fase 1)
├── exports/ logs/ LIBRARIES/ inventario_migracion/
└── .venv/ pyproject.toml requirements.txt
```

> **Documentación:** la única fuente de documentación es el vault de Obsidian
> `D:\Work\NOTES\obsidian-vault\` (índice: `00-index\mapa-conocimiento.md`). `docs/` solo conserva los resúmenes de cierre y de sesión
> (`docs/cierre/`, `docs/sesiones/`; guías, instructivos y contratos del canvas: vault `10-arquitectura/`); la documentación detallada vive en el vault. El nombre oficial del proyecto es
> `DiseñoParametrico` (con ñ); usarlo consistentemente en toda la documentación.

## Limitaciones conocidas

- **Puerto 19723 (AutoClaw vs ArchiCAD)**: AutoClaw escritorio hardcodea 127.0.0.1:19723 y lo reclama al rato de inactividad de Grasshopper/ArchiCAD. La Live Connection de GH (AC_*) solo conecta por 19723, por lo que el workaround de mover ArchiCAD a 19724 (`cambiar_puerto_archicad.ps1`) SOLO sirve para la JSON/Python API (paquete `archicad`, F3_StorySync). Para operar el canvas: `diagnostico_puerto_19723.ps1 -Liberar` o cerrar/reabrir AutoClaw en orden (ArchiCAD -> Grasshopper -> AutoClaw).
  - **Verificado 2026-10-26 (versión nueva de AutoClaw):** el puerto **19723 quedó libre** para ArchiCAD; la API Tapir responde ahí (`ArchiCAD 29 build 5101 INT`, PID de `Archicad`) y **19724 está cerrado**. Antes de lanzar el MCP o cualquier script de `src/interfases-archicad/`: `python scripts/utilities/detectar-puerto-archicad.py` (código 0 = API encontrada; `--json` para consumo automático).
- **Vecinos (política 2026-09-15)**: la ruta **primaria** es **contexto50** (extrae construcciones en radio 50 m de la geobase `bd_uaecd.gpkg`/REST → `<CHIP>-contexto50.json` → `F1_ETAPA3_CONTEXTO50_v01`/`F1_CONTEXTO50_BUILD_v01a` produce huellas y volúmenes). La ruta **manual** en ArchiCAD (Morph, capa `70-20-30_Volumetrias_vecinas`) queda como **opcional/fallback** para cuando no exista información adecuada para resolverlo por contexto50. Los volúmenes de contexto50 son insumo de **análisis sísmico NSR-10, asoleación y ambiental (F4)**; **no** son insumo de F2 (motor de demanda). En el canvas `F1_Contexto_Base-Editado_v03`, el toggle que gobierna `bake`+`exportar` (creación de objetos en Rhino) está **apagado por defecto**: el componente entrega `volumenes`/`huellas` sin escribir en el documento.
- **Lotes curvos**: NO soportados en `ANALISIS_VECINOS` (requiere polilínea).
- **POT**: 191 campos en `.gpkg`, solo ~30 relevantes (ver `config/field-whitelist.json`).
- **Altura POT**: El campo `ALTURA` en la capa `Area_elevacion_maxima` del .gdb NO es altura de edificación en metros. Es cota absoluta o código. El script lo deja como `null` y guarda el crudo en `altura_maxima_raw`. La altura real se define en pisos en el Decreto 555/2021.
  - **Trampa del código `CHB` (verificado 2026-10-26):** `ALTURA_CODIGOS_ESPECIALES` del fetch v7 traduce `CHB`/`CH`/`PAT` a **7,0 m** por tabla. En AAA0030JKOE la GDB devuelve `CHB` por error (el predio **no** es patrimonio) y por eso `pot_data.altura_maxima_m` quedaba en 7,0 m. La **altura vigente es 10,00 m**, confirmada por el **IDPC en visita física (2026-10-26)** y coherente con la Nota N del PZCB. Vive en `data/pot-bogota/norma-override.json` (`altura_maxima_m`), que ahora **gana** sobre el código; los 7,0 m se conservan solo como `altura_maxima_m_referencia_pzcb`.
- **IronPython en GH**: sin `requests`, `fiona`, `geopandas`. Usar `System.Net` para HTTP si imprescindible.
- **Rhino.Compute + Ollama en paralelo**: con 12 GB VRAM, cambiar a `qwen2.5:7b` cuando compute esté activo.
- **IA Local (Nemotron/DeepSeek)**: Tienen memoria corta. Si el contexto de la conversación crece demasiado, alucinan. Usar `/clear` frecuentemente al cambiar de tarea. No confiar en la memoria del chat; toda instrucción crítica debe estar en este archivo (`CLAUDE.md`) o en archivos `.md` que el modelo pueda leer.

## Fases del proyecto
- [x] **Fase 0**: Setup BIM (capas ArchiCAD)
- [x] **Fase 1**: Contexto POT + retiros + vecinos (clasificación híbrida ADR-008, pipeline modular v26). **Canvas maestro: F1_CONTEXTO_v13.1.ghx** (2026-10-06: recarga por GUID verificada; sección F3 integrada con UNIDADES v02 · VOLUM v08 · MORPH v02 · ACCESOS v02; 339/358 tests pass, 19 desactualizados pendientes de limpieza). Scripts vigentes: F1_ETAPA1_CONTEXTO_v02, F1_ETAPA2_LADOS_v06 (v06.8), F1_ETAPA2_PATIO_v03 (v03.3), F1_ETAPA2_NORMATIVA_v09, F1_LAYERS_XML_v02, F1_EXPORTAR_GFA_v02.4, F1_OVERRIDE_USO_v01.
- [x] **Fase 2**: Motor de demanda + modelo financiero de prefactibilidad (`F2_DEMANDA_MOTOR_v03`, v3.0: KPIs, alertas, sensibilidad, escenarios D/E, flujo de caja, hook GFA desde F1) + **modelo Build-to-Rent** (`F2_RENTA_MOTOR_v03`, v3.0: construir para arrendar CP/LP, TIR/VPN/cap rate, suelo soportable, hook GFA desde F1). 3 casos validados (A: El Prado, B: La Candelaria, C: Muzú).
- [~] **Fase 3**: Generación de masa (`F3_VOLUM_GENERADOR_v08` con volumetría por uso, núcleo real, escalonamiento; `F3_UNIDADES_TIPOLOGIAS_v02`; `F3_ACCESOS_INTEGRADOR_v02`; `F3_DISTRIBUCION_v03` con presupuesto IO y entrepiso adaptativo). `F3_PREP_LADYBUG_v01` listo para F4.
- [~] **Fase 4**: Análisis ambiental (Ladybug + EPW Bogotá). `F4_LADYBUG_ANALISIS_v02` vigente. Falta conectar salidas F3.
- [ ] **Fase 5**: Inyección BIM nativa (ArchiCAD API / protocolo Tapir → ArchiCAD). Por crear: `F5_MAPEO_TAPIR_v01.py`. Base: XML capas GuBIMclass, muestras Tapir, exploración C#. **Bloqueador resuelto 2026-10-06:** puerto 19723 (portproxy VM→host funcional).

## Referencias clave
- **POT Bogotá**: Decreto 555 de 2021
- **NSR-10**: Reglamento Colombiano de Construcción Sismo Resistente
- **Tapir**: protocolo JSON-RPC del ArchiCAD API (archicadapi.graphisoft.com); lo usa el paquete Python `archicad` de Graphisoft. NO es nombre genérico de los componentes de Grasshopper - cada plugin lleva su nombre (Live Connection, LadyBug, etc.).
- **Geobase Bogotá**: https://geobogota.maps.arcgis.com/
- **MAGNA-SIRGAS Origen Bogotá**: EPSG:9377
- **ADR-008**: Clasificación Espacial Híbrida (feedback loop ArchiCAD↔GH, regla 15m)

## Estándar de documentación para scripts GHPython

Todo script Python para Grasshopper debe incluir en su encabezado:

1. **Propósito**: Qué hace el script y por qué existe (2-3 líneas).
2. **Normativa aplicable**: Referencia a decretos, artículos o fichas reglamentarias.
3. **Historial de versiones**: `vXX - qué cambió` en orden cronológico inverso.
4. **Tabla de entradas**: Nombre, Tipo (Curve/String/Number/int), Acceso (Item/List), Descripción y procedencia (de qué componente viene).
5. **Tabla de salidas**: Nombre, Tipo, Descripción.
6. **Tabla de funciones internas**: Nombre, Descripción (qué hace, no cómo).

Formato de versión: `v<major>.<minor>` donde major = cambio de lógica, minor = solo documentación/formato.
Los números de versión en el nombre de archivo reflejan la versión actual (ej: `_v03.py`).

Ejemplo de referencia: `F1_NORMATIVA_APLICAR_v22.py` (v22.6) y `F1_PATIO_VECINO_v04.py` (v04).

## Regla de retiros y patios: lógica vecino vs calle

**Principio fundamental:** Los aislamientos y patios aplican solo a linderos con predios
vecinos, NO a frentes de calle o espacio público. La calle ya provee ventilación.

1. **Clasificación de lados:**
   - Lado "Frontal" = colinda con vía → retiro frontal normativo (3-5m según tipo de vía)
   - Lado "Publico" = colinda con espacio público → sin aislamiento.
   - Lado "Lateral" = colinda con vecino → aislamiento según tipología (0m para Continua, 3m para Aislada)

2. **Patios de aislamiento:**
   - Se generan en vértices donde convergen DOS lados vecinos (no calles)
   - Vértice Calle+Calle → sin patio
   - Vértice Calle+Vecino → sin patio
   - Vértice Vecino+Vecino → PATIO REQUERIDO

3. **Tamaño del patio:**
   - Lotes < 500 m2 + Continua + ≤ 5 pisos: 3.0m × 3.0m fijo
   - Regla general: max(3.0, altura_total × 0.25) m por lado

4. **Implementación (pipeline modular actual):**
   - `F1_ETAPA2_LADOS_v06` clasifica lados por vértices coincidentes con
     vecinos (< 0.10 m) + contacto mínimo por longitud (fracción ≥ 0.30) con
     prioridad vía > EP > vecino; Esq por contacto real; asigna Posterior SOLO
     si todos los lados menos uno colindan con vecinos, y mide el ancho de vía
     TOTAL del perfil vial (incluye andenes; v06, 2026-08-16)
   - `F1_ETAPA2_PATIO_v02` detecta vértices vecino-vecino y genera rectángulos
   - `F1_ETAPA2_NORMATIVA_v08` aplica retiros diferenciados (tipología + antejardín
     por ancho de vía + posterior tabla Consolidación) y resta todos los patios

## Cuándo preguntar al usuario
- Cambios arquitectónicos mayores (nuevo stack, cambiar de plugin).
- Modificar el `.gpkg` fuente o la whitelist de campos.
- Eliminar archivos o carpetas del proyecto.
- Decisiones de licenciamiento de software.

## Cuándo decidir autónomamente
- Refactors internos que no cambian API pública.
- Nuevos tests.
- Ajustes de naming siguiendo convención.
- Mejoras de documentación en el vault.
- Actualización de dependencias menores (patch versions).



