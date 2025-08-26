# Normalización de Bases de datos

Instrucciones:

    Descarga el pdf donde encontrarás una tabla de datos sin normalizar
    Normaliza la tabla (se recomienda el uso de Google Sheets)
    Realiza un diagrama ER de Chen
    Realiza un diagrama de tipo patas de gallo
    Crea un repositorio con el Readme
    Inserta en el Readme la descripción del ejercicio así como los diagramas creados (puedes utilizar Mermaid)

Requisito:

    Normalizar la tabla proporcionada (ver pdf)
    Con diagrams.net realizar un diagrama de entidad-relación (de Chen)
    Con diagrams.net realizar un diagrama uml (Database Schema - Patas de gallo) de la base de datos con sus tablas, campos y relaciones

Entregables:

    Enlace del repositorio con el Readme

    Recursos:

    Como crear un diagrama de base de datos
    Mermaid - Entity Relationship Diagrams

Criterios de evaluación:

    Readme (20p)
    Diagrama ER de Chen (40p)
    Diagrama de Patas de gallo (40p)

## 3FN DATABASE

### students

| id_student |  name_student  | classroom_number |
| ---------- | :------------: | ---------------: |
| 1          |  Ana Martínez  |             A101 |
| 2          | Luis Fernández |             A102 |
| 3          |  Carla Gómez   |             A101 |
| 4          |  Diego López   |             A103 |
| 5          | Marta Sánchez  |             A102 |
| 6          | Javier Torres  |             A101 |
| 7          |   Laura Ruiz   |             A103 |
| 8          | Pablo Ramírez  |             A102 |
| 9          | Sofía Navarro  |             A101 |
| 10         |  Tomás Ortega  |             A103 |

### classrooms

| classroom_number | classroom_description |
| ---------------- | --------------------: |
| A101             |          Ana Martínez |
| A102             |        Luis Fernández |
| A103             |           Carla Gómez |

### courses

| id_courses | course_description | classroom_number |
| ---------- | :----------------: | ---------------: |
| 1          |        CSS         |             A101 |
| 2          |        HTML        |             A101 |
| 3          |     Javascript     |             A101 |
| 4          |        Java        |             A102 |
| 5          |  Spring Framework  |             A102 |
| 6          |        SQL         |             A102 |
| 7          |       Kotlin       |             A103 |
| 8          |       Swift        |             A103 |
| 9          |        Dart        |             A103 |

## Diagrama ER de Chen

<img alt="Diagrama ER de Chen" src="Chen-diagram.png" />

## Diagrama de patas de gallo

```mermaid
erDiagram
students }|--|| classrooms : study
    students {
        int id_student PK
        string name_student
        string classroom_number FK
    }
classrooms ||--|{ courses : teach
    classrooms {
        string classroom_number PK
        string classroom_description
    }
courses {
    int id_courses PK
    string course_description
    string classroom_number FK
}

```
