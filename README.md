# Catálogo de instrumentos de evaluación

Aplicación de escritorio para registrar y consultar instrumentos de evaluación psicológica por nombre, autores, utilidad, condición, tipo, cita y confiabilidad. Mantiene los registros en memoria durante la sesión y los guarda en un archivo local de texto.

## Problema y objetivo

El programa ofrece una herramienta pequeña para organizar instrumentos de evaluación y localizar registros según criterios comunes sin depender de una base de datos.

## Funcionalidades

- Alta de un instrumento con clave generada por la aplicación.
- Eliminación a partir de una clave.
- Consulta por condición, tipo, utilidad, autor o clave.
- Listado de todos los instrumentos y ordenamiento por clave.
- Recuperación y actualización de registros en `instrumentos.txt`.

La opción visible “Ordenados por primer autor” actualmente devuelve la lista sin ordenar; no se presenta como funcionalidad terminada.

## Tecnologías y arquitectura

Java estándar y Swing; no usa framework, base de datos ni administrador de dependencias. `Sistema` arma la interfaz y recoge acciones; `Control` administra la colección y el archivo; `Instrumento` representa los datos.

```text
Sistema.java       # Ventanas, formularios y consultas
Control.java       # Operaciones CRUD, búsquedas y persistencia
Instrumento.java   # Modelo del registro
instrumentos.txt   # Datos locales, creado/actualizado al guardar
```

Consulta la [interfaz](Sistema.java), el [controlador de datos](Control.java) y el [modelo](Instrumento.java).

## Requisitos e instalación

Se requiere un JDK. No hay dependencias externas que instalar. Abre los archivos en IntelliJ IDEA o compílalos desde la raíz:

```bash
javac *.java
```

## Ejecución

```bash
java Sistema
```

La aplicación lee y escribe `instrumentos.txt` en el directorio de trabajo. Haz una copia si quieres conservar registros previos.

## Limitaciones y estado

Prototipo académico. El formato usa delimitadores simples (coma y punto y coma) sin escape CSV, por lo que esos caracteres dentro de un campo pueden alterar la lectura. No se encontraron pruebas automatizadas ni archivo de licencia.

## Autoría

Repositorio personal de `Dierik28`.

