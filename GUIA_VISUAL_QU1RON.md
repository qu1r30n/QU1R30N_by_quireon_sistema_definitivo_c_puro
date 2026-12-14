# Guía visual para entender QU1R30N

Una explicación del programa en lenguaje sencillo, con diagramas Mermaid. Se
puede leer de principio a fin o usar como mapa para consultar el código.

> **Alcance:** la aplicación está concentrada principalmente en
> [`QU1R30N_by_quireon_sistema_definitivo_c_puro.c`](./QU1R30N_by_quireon_sistema_definitivo_c_puro.c).
> Los diagramas describen el diseño visible en ese archivo. Algunos nombres
> son históricos o tienen errores ortográficos; se conservan para coincidir
> con el código.

## 1. La idea en una frase

QU1R30N es una aplicación de consola que procesa comandos y datos de negocio
guardados como texto. Sus funciones comparten operaciones de cadenas, archivos,
memoria y consola, y luego las combinan para manejar inventario, ventas,
compras, afiliados, proveedores, mensajes y tareas.

## 2. Mapa general

Este diagrama muestra los grupos principales y cómo se conectan. No representa
cada llamada individual: es un mapa para ubicar las piezas.

```mermaid
flowchart TD
    U[Persona usuaria] --> M[main: inicia y despacha]
    M --> P[prueba: muestra menú y recoge opción]
    P -->|comando serializado| M
    M --> T[Operaciones de texto y archivos]
    M --> MSG[Mensajería y transferencia]
    M --> ESP[Espacios y permisos]
    M --> NEG[Módulos del negocio]
    M --> TEST[Pruebas]

    T --> STR[Cadenas y separadores]
    T --> IO[Capa de archivos y consola]
    MSG --> IO
    ESP --> IO
    NEG --> STR
    NEG --> IO
    TEST --> NEG

    IO --> MEM[Capa de memoria]
    IO --> PLAT[Adaptador de plataforma]
    PLAT --> FS[Archivos del sistema]
    PLAT --> CON[Consola del sistema]

    NEG --> INV[Inventario]
    NEG --> VEN[Ventas y compras]
    NEG --> AF[Afiliados]
    NEG --> PROV[Proveedores]
    NEG --> ANA[Análisis y predicción]
    NEG --> TAR[Recordatorios y tareas]
```

### Cómo leer el mapa

1. La persona elige una opción en el menú.
2. `prueba` empaqueta la opción en un comando de texto.
3. `main` interpreta el comando y llama al módulo correspondiente.
4. El módulo usa funciones compartidas para validar, dividir y guardar datos.
5. El resultado vuelve al despachador, que decide si continúa o informa un error.

## 3. Arranque y despacho de una opción

`main` prepara la consola y verifica que exista `datos.txt`. Después entra en
un ciclo: pide una opción, obtiene un comando del menú, lo separa y lo deriva.
Salir termina ese ciclo.

```mermaid
flowchart TD
    A([Inicio]) --> B[configurarConsolaUTF8]
    B --> C[inicio: asegurar datos.txt]
    C --> D{¿Inicio correcto?}
    D -->|No| E([Termina con error])
    D -->|Sí| F[prueba: muestra menú y lee opción]
    F --> G[main separa el comando y sus argumentos]
    G --> H{¿La opción es salir?}
    H -->|Sí| I([Termina con código 0])
    H -->|No| J{Seleccionar módulo}
    J --> T[Texto / archivos]
    J --> MS[Mensajes]
    J --> N[Negocio]
    J --> PT[Pruebas]
    T --> R[Leer código de resultado]
    MS --> R
    N --> R
    PT --> R
    R --> K{¿Resultado válido y positivo?}
    K -->|Sí| F
    K -->|No| E
```

### Menú que sirve de punto de entrada

El menú llamado `prueba` ofrece estas áreas:

| Opción | Área |
|---:|---|
| 1 | Comandos de texto y archivos |
| 2 | Envío y consulta de mensajes |
| 3 | Operaciones de texto |
| 4 | Funciones auxiliares e infraestructura |
| 5 | Catálogo del negocio |
| 6 | Espacios, permisos y estructuras |
| 7 | Proceso provisional de afiliados |
| 8 | Ventas |
| 9 | Compras |
| 10 | Productos e inventario |
| 11 | Proveedores |
| 12 | Análisis de ranking y predicción de compras |
| 13 | Medidas, recordatorios y tareas |
| 14 | Volver / salir del ciclo actual |

El nombre `prueba` puede dar la impresión de que todo es solo una prueba. En el
código, sin embargo, este menú también conecta opciones con operaciones de
negocio.

## 4. Cómo viaja un comando

El menú no ejecuta directamente cada operación. Construye un mensaje de texto
con separadores; `main` lo divide y decide qué función llamar. Los separadores
son importantes: si un dato contiene una de esas marcas, podría confundirse
con el límite entre campos.

```mermaid
sequenceDiagram
    actor Persona
    participant Menu as prueba
    participant Despachador as main
    participant Util as split / conversiones
    participant Modulo as Módulo elegido
    participant Retorno as crearResultado

    Persona->>Menu: Elige opción y proporciona datos
    Menu->>Despachador: Devuelve comando como texto delimitado
    Despachador->>Util: Divide comando, opción y argumentos
    Util-->>Despachador: Campos separados
    Despachador->>Modulo: Ejecuta operación correspondiente
    Modulo->>Retorno: Construye resultado o error
    Retorno-->>Despachador: Devuelve texto de resultado
    Despachador->>Util: Lee el código del resultado
    Util-->>Despachador: Código válido
    Despachador-->>Persona: Continúa el menú o termina
```

### Separadores que aparecen en el código

| Uso | Variable | Marca configurada |
|---|---|---|
| Campos generales y resultados | `GG_caracter_separacion` | El primer elemento es `|`. |
| Argumentos de operaciones específicas | `GG_caracter_separacion_funciones_espesificas` | El primer elemento es `~`. |
| Confirmación o error | `GG_caracter_para_confirmacion_o_error` | El primer elemento es `╣`. |
| Transferencia entre archivos | `GG_caracter_para_transferencia_entre_archivos` | `┴` y `■`. |
| Filas transferidas | `GG_caracter_separacion_funciones_espesificas` | Se usan marcas adicionales, como `¶` y `╬`. |

No todos los resultados usan exactamente el mismo separador: depende de la
función y del protocolo. Por ejemplo, `construir_retorno_estandar` genera un
mensaje compacto con código, mensaje y datos; `crearResultado` mantiene el
formato de retorno general documentado en el código.

## 5. Qué ocurre al cambiar una línea de un archivo

Las operaciones que reemplazan, eliminan, vacían o modifican una línea
reescriben el contenido en un archivo temporal y luego sustituyen el original.
Así se evita editar el archivo original mientras se está leyendo.

```mermaid
flowchart TD
    A[Recibir ruta, línea y operación] --> B{¿Argumentos válidos?}
    B -->|No| X[Devolver error]
    B -->|Sí| C[Abrir original para lectura]
    C --> D[Crear archivo temporal]
    D --> E[Leer línea por línea]
    E --> F{¿Es la línea objetivo?}
    F -->|No| G[Copiar línea sin cambios]
    F -->|Sí: reemplazar| H[Escribir nuevo contenido]
    F -->|Sí: vaciar| I[Escribir línea vacía]
    F -->|Sí: modificar columna| J[Editar campo y escribir línea]
    F -->|Sí: eliminar| K[No copiar esa línea]
    G --> L{¿Quedan líneas?}
    H --> L
    I --> L
    J --> L
    K --> L
    L -->|Sí| E
    L -->|No| M{¿Hubo error o faltó la línea?}
    M -->|Sí| N[Eliminar temporal y devolver error]
    M -->|No| O[Respaldar original y renombrar temporal]
    O --> P{¿Sustitución correcta?}
    P -->|No| Q[Intentar restaurar el original]
    P -->|Sí| R[Eliminar respaldo]
    R --> S([Éxito])
```

Este flujo corresponde a `aplicarOperacionLinea` y
`reemplazarArchivoTemporal`. Los estados de `aplicarOperacionLinea` incluyen
`0` para éxito, `-1` para error y `-2` si no existe la línea solicitada.

## 6. Cómo se prepara una venta

La función `ventas` valida códigos y cantidades, busca cada producto, verifica
tipo, existencia y precio, actualiza el inventario y registra el movimiento.
El proceso puede omitir artículos inválidos y llevar conteo de errores.

```mermaid
flowchart TD
    A[Recibir ruta, códigos y cantidades] --> B{¿Listas válidas y mismo tamaño?}
    B -->|No| X[Retornar error de parámetros]
    B -->|Sí| C[Obtener fecha y hora]
    C --> D[Recorrer cada código y cantidad]
    D --> E{¿Cantidad válida y positiva?}
    E -->|No| O[Contar como omitido]
    E -->|Sí| F[Buscar producto por código]
    F --> G{¿Existe producto vendible?}
    G -->|No| O
    G -->|Sí| H{¿Stock suficiente y precio válido?}
    H -->|No| O
    H -->|Sí| I[Calcular venta, costo e impuestos]
    I --> J[Descontar existencias]
    J --> K[Agregar producto al detalle]
    O --> L{¿Quedan artículos?}
    K --> L
    L -->|Sí| D
    L -->|No| M[Registrar operación y resúmenes]
    M --> N[Devolver resultado con totales y estados]
```

Las rutinas `gg_registros_registrar_operacion`,
`gg_registros_acumular_resumen` y `gg_registros_actualizar_producto` participan
en el registro de ventas y sus acumulados.

## 7. Cómo funciona el conteo de inventario

El conteo admite dos modos descritos en el código:

- `MODIFICAR_INVENTARIO`: acumula las cantidades contadas en el stock.
- `MOSTRAR_FALTANTES`: compara el conteo con el inventario y genera reportes.

```mermaid
flowchart TD
    A[Recibir inventario, registro, datos y fecha] --> B{¿Fecha y formato válidos?}
    B -->|No| X[Responder con error]
    B -->|Sí| C[Leer conteo y movimientos guardados]
    C --> D[Convertir filas a InventarioConteoItem]
    D --> E{¿Modo de trabajo?}
    E -->|Modificar inventario| F[Sumar cantidades por código]
    F --> G[Actualizar existencias]
    E -->|Mostrar faltantes| H[Comparar conteo con productos]
    H --> I[Preparar reportes de sobrantes, faltantes y no encontrados]
    G --> J[Contar procesados y fallidos]
    I --> J
    J --> K[Liberar memoria de los elementos]
    K --> L([Responder con estado])
```

`InventarioConteoItem` agrupa código, nombre, fecha y cantidad para que el
proceso maneje juntos los datos de cada producto. `inventario_agregar_item`
combina entradas que tienen el mismo código.

## 8. Cómo se calcula una predicción de compra

El análisis combina el historial y promedio de consumo con el stock. Después
ordena los productos por necesidad y ranking, y calcula cuánto se necesitaría
comprar.

```mermaid
flowchart LR
    A[Filas del ranking] --> B[Separar campos]
    B --> C[Completar datos del historial]
    C --> D[Consultar inventario]
    D --> E[Calcular necesidad y ranking]
    E --> F[Ordenar prioridades]
    F --> G[Calcular compra necesaria]
    G --> H[Construir respuesta serializada]
```

Funciones clave: `prediccion_archivo_compra`,
`prediccion_arreglo_compra`, `calculo_pred_compra`,
`analisis_enriquecer_fila`, `analisis_agregar_datos_inventario` y
`posicion_rango_nesecidad`.

## 9. Dónde se guardan las cosas

El catálogo `GG_secciones_negocio` conecta áreas del programa con archivos.
Las rutas relativas pueden depender del directorio desde el que se ejecute el
programa.

```mermaid
flowchart LR
    APP[Aplicación] --> CONF[Configuración]
    APP --> INV[Inventario y tipos de medida]
    APP --> DAT[Proveedores y sucursales]
    APP --> AF[Afiliados]
    APP --> REG[Registros de ventas]
    APP --> IMP[Impuestos y deducibles]
    APP --> TAREAS[Trabajos y recordatorios]

    CONF --> CONFf[CONFIG/CONF/CONFIGURACION.TXT]
    INV --> INVf[CONFIG/INF/INVENTARIO/]
    DAT --> DATf[CONFIG/INF/DAT/]
    AF --> AFf[CONFIG/AFILIADOS/AFILIADOS_UNIFICADO.TXT]
    REG --> REGf[CONFIG/INF/REGISTROS/]
    IMP --> IMPf[CONFIG/INF/IMPUESTOS/]
    TAREAS --> TARf[Archivos de tareas y recordatorios]
```

### Archivos importantes

| Archivo o carpeta | Papel |
|---|---|
| `datos.txt` | Archivo inicial usado por las operaciones básicas del menú. |
| `temp.txt` y `temp_qu1ron.bak` | Archivos temporales y respaldo durante ciertos reemplazos. |
| `CONFIG/INF/INVENTARIO/INVENTARIO.TXT` | Ruta predeterminada del catálogo de inventario. |
| `CONFIG/INF/DAT/PROVEDORES.TXT` | Registro de proveedores. |
| `CONFIG/INF/DAT/SUCUR.TXT` | Registro de sucursales. |
| `CONFIG/AFILIADOS/AFILIADOS_UNIFICADO.TXT` | Registro unificado de afiliados. |
| `CONFIG/INF/REGISTROS/` | Registros por fecha y acumulados. |
| Archivos de transferencia | Intercambio de comandos y respuestas entre procesos. |

Las rutas se declaran con macros al principio del archivo. En Windows y Linux
algunas rutas de transferencia cambian; el catálogo de negocio también tiene
rutas relativas.

## 10. Cómo encajan las estructuras

Una estructura es una ficha que guarda varios datos relacionados en un solo
objeto. En este código, unas describen archivos y otras representan registros
temporales de inventario o análisis.

```mermaid
classDiagram
    class GG_SeccionNegocio {
      +nombre
      +ruta
      +columnas
    }
    class GG_CadenaDinamica {
      +datos
      +longitud
      +capacidad
    }
    class SistemaArchivo {
      +flujo
      +caracterPendiente
      +tieneCaracterPendiente
    }
    class proceso_mul {
      +separador_columnas
      +separador_relacion
      +columnas_afiliados
    }
    class InventarioConteoItem {
      +codigo
      +nombre
      +fecha
      +cantidad
    }
    class AnalisisFilaCompra {
      +fila
      +ranking
      +nivel_necesidad
    }

    GG_SeccionNegocio --> "varias" GG_SeccionNegocio : catálogos
    InventarioConteoItem --> InventarioConteoItem : se agrupa por código
    AnalisisFilaCompra --> AnalisisFilaCompra : se ordena por necesidad
```

> En `SistemaArchivo`, los campos internos varían según la plataforma. En
> Windows/Linux se usa un `FILE *`; el código común se queda con el manejador
> opaco para no depender directamente de esa implementación.

## 11. Variables globales: estado compartido

Las variables globales permiten compartir configuración o estado entre
funciones. El prefijo `GG_` aparece en varias de ellas.

| Variable | Explicación sencilla |
|---|---|
| `GG_indice_donde_comensar` | Índice inicial de algunas operaciones. |
| `GG_resultados_de_funciones` | Puntero global reservado para resultados. |
| `GG_ruta_sesion_inventario_activa` | Ruta de la sesión de conteo activa. |
| `GG_caracter_separacion` | Marcas que separan campos generales. |
| `GG_caracter_separacion_funciones_espesificas` | Marcas de protocolos particulares. |
| `GG_caracter_para_confirmacion_o_error` | Marcadores para estados de respuesta. |
| `GG_caracter_para_transferencia_entre_archivos` | Marcas usadas en transferencias. |
| `GG_caracter_usadas_por_usuario` | Símbolos relevantes en texto escrito por usuarios. |
| `GG_caracter_para_usar_como_enter_y_nuevo_mensaje` | Símbolos de entrada y mensaje. |
| `GG_id_programa` | Identificador del programa en la comunicación. |
| `GG_direccion_control_errores_try` | Ruta del archivo de control de errores. |
| `GG_secciones_negocio` | Catálogo de secciones, rutas y columnas del negocio. |
| `GG_archivos` | Catálogo de archivos generales y de transferencia. |
| `GG_ultimo_retorno_estandar` | Último retorno estándar disponible. |
| `GG_acumulador_retorno_procesos` | Acumulador de respuestas de procesos. |
| `G_dir_arch_transferencia` | Rutas de archivos para banderas, preguntas y respuestas. |

## 12. Qué significa un resultado

Hay más de un formato porque el programa tiene respuestas de operación y
respuestas de despacho. Lee el resultado con la función apropiada en vez de
asumir que todas las cadenas usan el mismo separador.

```mermaid
flowchart LR
    A[Operación] --> B{Tipo de respuesta}
    B -->|crearResultado| C[Traza con estado y contexto]
    B -->|construir_retorno_estandar| D[código + mensaje + datos]
    B -->|inventario_respuesta| E[código + marcador + mensaje]
    C --> F[leerCodigoResultado / resultadoTieneError]
    D --> G[El llamador interpreta los campos]
    E --> G
```

- Un código positivo suele representar que la operación pudo continuar o tuvo
  éxito; cero y los valores negativos dependen del módulo.
- `crearResultado` conserva contexto de la función y de la profundidad de la
  llamada, tal como describe el encabezado del archivo.
- `construir_retorno_estandar` crea una respuesta compacta: código, mensaje y
  datos extra.
- Las respuestas de inventario usan el separador configurado en
  `GG_caracter_para_confirmacion_o_error`.
- Conviene revisar el contrato de la función específica antes de interpretar
  un código.

## 13. Cómo entender la capa de plataforma

La lógica común no debería necesitar conocer todos los detalles del sistema
operativo. Para eso están las funciones `sistema_*`.

```mermaid
flowchart TB
    LOGICA[Lógica común del programa]
    LOGICA --> API[Interfaz sistema_memoria / sistema_archivo / sistema_consola]
    API --> WIN[Backend Windows]
    API --> LNX[Backend Linux]
    API --> MCU[Backend SEMICONDUCTOR]
    WIN --> W[Funciones del sistema y archivos locales]
    LNX --> L[Funciones POSIX y archivos locales]
    MCU --> S[Stubs: dispositivo físico aún por conectar]
```

Windows y Linux implementan operaciones de escritorio. El backend
`SEMICONDUCTOR` contiene stubs explícitos que no simulan éxito; se tendría que
conectar cada operación con el medio elegido, como Flash, EEPROM o SD.

## 14. Guía de lectura del código

Si quieres aprender el programa poco a poco, esta ruta evita empezar por las
partes más grandes:

1. **Configuración y catálogos:** inicio del archivo, macros de plataforma y
   rutas, variables globales y `GG_SeccionNegocio`.
2. **Menú y despacho:** `main`, `prueba` y las funciones `submenu_*`.
3. **Texto:** `split`, `join`, `variable_string`, conversión numérica y
   construcción de resultados.
4. **Archivos:** `leerLineaDesde`, `leerArchivo`, `escribirLinea` y
   `aplicarOperacionLinea`.
5. **Datos distribuidos:** las funciones `*_info_dividida` y los helpers
   `gg_*` de metadata.
6. **Un flujo de negocio:** sigue `ventas` o `inventario_hacer_inventario` y
   anota qué helpers llaman.
7. **Pruebas:** busca las funciones `ejecutar_prueba_*` y
   `pruebas_recopilar_*` del módulo escogido.

### Vocabulario

| Término | Significado aquí |
|---|---|
| Campo | Un valor de una fila, por ejemplo el código de producto. |
| Fila | Varios campos unidos por un separador. |
| Serializar | Convertir varios valores en una cadena para guardarlos o enviarlos. |
| Deserializar | Separar una cadena para recuperar sus campos. |
| CRUD | Crear, leer, actualizar y borrar datos. |
| Metadata | Información que indica cómo localizar o interpretar otros datos. |
| Manejador opaco | Referencia a un recurso cuyo detalle interno la lógica común no ve. |
| Backend | Implementación concreta para una plataforma o sistema. |

## 15. Precauciones al probar

- Las opciones de edición de `datos.txt` pueden modificar ese archivo.
- Las operaciones de negocio pueden escribir en archivos dentro de `CONFIG/`.
- El menú llama “pruebas” a varias opciones, pero algunas opciones ejecutan
  funciones de negocio reales.
- Los datos se almacenan como texto delimitado; no cambies separadores o
  columnas sin revisar las funciones que leen esos mismos registros.
- Las rutas relativas dependen del directorio de trabajo del proceso.
- El código fuente es la referencia final para el comportamiento exacto; este
  documento prioriza explicar la arquitectura y los flujos principales.

## 16. Resumen final

Piensa en el programa como una cadena de responsabilidades:

```text
menú → comando de texto → despachador → módulo de negocio
     → utilidades de cadenas → capa de archivos/memoria
     → resultado → menú o salida
```

Cuando algo no se entiende, pregunta en este orden:

1. ¿Qué opción o comando lo inicia?
2. ¿Qué función recibe ese comando?
3. ¿Qué datos separa o valida?
4. ¿Qué archivos consulta o modifica?
5. ¿Qué formato de resultado devuelve?

Ese recorrido permite seguir incluso funciones largas sin tratar de entender
todo el archivo a la vez.
