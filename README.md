# Contenido Audiovisual — Unidad 4: Programación Limpia

Proyecto de **Programación Orientada a Objetos** (Universidad Politécnica Salesiana).
Sistema de consola para administrar un catálogo de **películas, series de TV y documentales**, con sus
**actores, temporadas e investigadores**, que guarda y carga los datos desde archivos **CSV**.

Esta versión aplica código limpio, principios **SOLID**, el patrón **MVC** y pruebas unitarias con **JUnit**.

---

## Cambios realizados

| Etapa | Qué se hizo |
|---|---|
| **1. Manejo de archivos** | Lectura y escritura de un CSV por entidad (`contenidos.csv`, `actores.csv`, `temporadas.csv`, `investigadores.csv`) en UTF-8. Soporte de comas y comillas dentro de los valores (RFC 4180). Escritura segura: se escribe en un archivo temporal y luego se reemplaza el original. Errores con archivo y número de línea (`FormatoCsvException`). |
| **2. Código limpio** | Nombres descriptivos en español, métodos cortos, validaciones centralizadas en `Validaciones`, plantillas base (`ConvertidorContenidoBase`, `ManejadorDetalleBase`, `DatosBasicos`) para eliminar código repetido, y comentarios solo donde explican el *porqué*. Se quitaron los `System.out` del modelo. |
| **3. SOLID** | **SRP**: cada clase tiene una sola tarea (modelo, catálogo, archivo CSV, conversión, vista, controlador). **OCP**: un tipo de contenido nuevo se agrega creando un convertidor, un manejador y un formulario, sin modificar el repositorio ni el controlador. **LSP**: toda subclase de `ContenidoAudiovisual` funciona donde se espera la base. **ISP**: interfaces pequeñas (`TieneReparto`, `TieneTemporadas`, `TieneInvestigadores`, `LectorContenidos`, `EscritorContenidos`). **DIP**: el controlador depende de `RepositorioContenidos` y `VistaContenidos`; las implementaciones se inyectan desde `Aplicacion`. |
| **4. MVC** | **Modelo** (`modelo`), **Vista** de consola (`vista`) y **Controlador** (`controlador`), más una capa de **persistencia**. |
| **5. Pruebas** | 98 pruebas JUnit en la carpeta `test/`, con casos normales, límite y de error. |

---

## Estructura del proyecto

```
ContenidoAudiovisual/
├── src/poo/audiovisual/
│   ├── Aplicacion.java                 # main: crea los objetos e inyecta dependencias
│   ├── modelo/                         # MODELO: clases de negocio
│   │   ├── ContenidoAudiovisual.java   # clase abstracta base
│   │   ├── Pelicula.java  SerieDeTV.java  Documental.java
│   │   ├── Actor.java  Temporada.java  Investigador.java
│   │   ├── TieneReparto.java  TieneTemporadas.java  TieneInvestigadores.java
│   │   ├── CatalogoContenidos.java     # colección en memoria (agregar, buscar, eliminar)
│   │   └── Validaciones.java
│   ├── persistencia/                   # abstracciones de almacenamiento
│   │   ├── LectorContenidos.java  EscritorContenidos.java  RepositorioContenidos.java
│   │   ├── PersistenciaException.java
│   │   └── csv/                        # implementación con archivos CSV
│   │       ├── RepositorioContenidosCsv.java  FabricaRepositorioCsv.java
│   │       ├── ArchivoCsv.java  CsvFormato.java  FilaCsv.java  FormatoCsvException.java
│   │       ├── ConvertidorContenidoCsv.java  ConvertidorContenidoBase.java
│   │       ├── ConvertidorPeliculaCsv.java  ConvertidorSerieCsv.java  ConvertidorDocumentalCsv.java
│   │       └── ManejadorDetalleCsv.java  ManejadorDetalleBase.java
│   │           ManejadorActoresCsv.java  ManejadorTemporadasCsv.java  ManejadorInvestigadoresCsv.java
│   ├── controlador/                    # CONTROLADOR
│   │   ├── ControladorContenidos.java  AccionMenu.java
│   │   └── formularios/                # captura de datos por tipo de contenido
│   └── vista/                          # VISTA
│       ├── VistaContenidos.java  VistaConsola.java  EntradaFinalizadaException.java
├── test/poo/audiovisual/...            # pruebas JUnit (mismo árbol de paquetes)
├── datos/                              # archivos CSV de ejemplo
├── docs/diagrama_clases.png            # diagrama de clases actualizado (.dot y .svg también)
├── lib/                                # JUnit 4.13.2 y Hamcrest (para ejecutar sin Maven)
├── pom.xml                             # configuración Maven
├── ejecutar.sh / ejecutar.bat          # compilar y ejecutar sin Maven
└── probar.sh / probar.bat              # compilar y ejecutar pruebas sin Maven
```

## Diagrama de clases

![Diagrama de clases](docs/diagrama_clases.png)

## Formato de los archivos CSV

Todos tienen encabezado en la primera línea. Los valores con comas van entre comillas.

| Archivo | Columnas |
|---|---|
| `contenidos.csv` | `tipo,id,titulo,duracion_min,genero,detalle` — `tipo` es `PELICULA`, `SERIE` o `DOCUMENTAL`; `detalle` es el estudio, la plataforma o el tema |
| `actores.csv` | `id_contenido,nombre,nacionalidad` |
| `temporadas.csv` | `id_contenido,numero,episodios` |
| `investigadores.csv` | `id_contenido,nombre,especialidad` |

---

## Requisitos

- Java JDK 17 o superior
- (Opcional) Maven 3.8 o superior

## Cómo clonar

```bash
git clone https://github.com/USUARIO/ContenidoAudiovisual.git
cd ContenidoAudiovisual
```

## Cómo ejecutar

**Con Maven**

```bash
mvn package
java -jar target/contenido-audiovisual-2.0.0.jar datos
```

**Sin Maven**

```bash
./ejecutar.sh          # Linux / macOS
ejecutar.bat           # Windows
```

El argumento opcional es la carpeta de datos (por defecto `datos`). Si la carpeta está vacía, el sistema
arranca con el catálogo vacío y crea los archivos al guardar.

Menú principal:

```
===== CONTENIDO AUDIOVISUAL =====
1. Listar contenidos
2. Buscar por título
3. Agregar contenido
4. Eliminar contenido
5. Guardar cambios
6. Salir
```

## Cómo ejecutar las pruebas

**Con Maven** (también genera el reporte de cobertura JaCoCo en `target/site/jacoco/index.html`):

```bash
mvn test
```

**Sin Maven**

```bash
./probar.sh            # Linux / macOS
probar.bat             # Windows
```

Resultado esperado: `OK (98 tests)`.

| Clase de prueba | Qué verifica |
|---|---|
| `ContenidoAudiovisualTest` | Validaciones comunes, resumen, igualdad por id, sustitución de subclases |
| `PeliculaTest`, `SerieDeTVTest`, `DocumentalTest` | Detalles de cada tipo, listas protegidas, duplicados, nulos |
| `ElementosAsociadosTest` | Actor, Temporada e Investigador |
| `CatalogoContenidosTest` | Agregar, buscar, eliminar, siguiente id, reemplazo atómico |
| `CsvFormatoTest` | Comas, comillas, valores vacíos, comillas sin cerrar |
| `ArchivoCsvTest` | Archivo inexistente, líneas en blanco, escritura segura, errores de lectura |
| `RepositorioContenidosCsvTest` | Guardar y volver a cargar, tipos desconocidos, ids repetidos, detalles huérfanos |
| `VistaConsolaTest` | Entrada inválida, reintentos, confirmaciones, fin de entrada |
| `ControladorContenidosTest` | Flujo completo del menú con vista y repositorio simulados, fallos de carga y guardado |

## Cómo agregar un nuevo tipo de contenido

Gracias al principio abierto/cerrado, no hace falta modificar el repositorio ni el controlador:

1. Crear la clase en `modelo` que herede de `ContenidoAudiovisual`.
2. Crear su convertidor en `persistencia/csv` que herede de `ConvertidorContenidoBase`.
3. Crear su formulario en `controlador/formularios`.
4. Registrar ambos en `FabricaRepositorioCsv` y `Aplicacion`.

## Autor

Santiago Mendez — Programación Orientada a Objetos, Universidad Politécnica Salesiana.
