# Laboratorio 4 - Programación Orientada a Objetos y Estructuras de Datos

Aplicación de consola desarrollada en Java con Apache Maven que lee registros de estudiantes desde un archivo Microsoft Excel (`.xlsx`) utilizando la librería Apache POI, los convierte en objetos de tipo `Alumno` dentro de un `ArrayList` y los ordena manualmente mediante el algoritmo **Selection Sort** y criterios `Comparator`.

## Requisitos Previos
* Java JDK 17 o superior
* Apache Maven 3.8+
* Apache NetBeans IDE

## Estructura del Proyecto
* `Alumno.java`: Modelo de datos del estudiante.
* `ExcelReader.java`: Lectura y parseo del archivo `.xlsx` con Apache POI.
* `ComparadoresAlumno.java`: Criterios `Comparator` (carnet ascendente, apellido ascendente, promedio descendente).
* `Ordenamiento.java`: Implementación manual del algoritmo Selection Sort.
* `GestionAlumnos.java`: Administración de la colección `ArrayList<Alumno>`.
* `Main.java`: Menú interactivo en consola.

## Instrucciones de Ejecución
1. Clonar el repositorio o descomprimir el proyecto.
2. Asegurarse de que el archivo `estudiantes.xlsx` se encuentre en la carpeta raíz del proyecto.
3. Abrir el proyecto en Apache NetBeans.
4. Ejecutar **Clean and Build** para descargar las dependencias de Maven (`poi` y `poi-ooxml`).
5. Ejecutar la clase principal `Main.java`.
6.
