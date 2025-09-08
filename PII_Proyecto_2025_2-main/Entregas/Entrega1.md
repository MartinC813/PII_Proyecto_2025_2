<img alt="UCU" src="https://www.ucu.edu.uy/plantillas/images/logo_ucu.svg"
width="150"/>

# Universidad Católica del Uruguay

## Facultad de Ingeniería y Tecnologías

### Programación II

# Primera entrega

<br>

En esta primera instancia nos enfocaremos fuertemente en el modelado del problema. A continuación se detallan los artefactos entregables para la primera instancia del proyecto y el formato de cada uno de ellos.

## Medio de entrega

Se entregará en una tarea de WebAsignatura un link al repositorio del equipo conteniendo todos los artefactos entregables.

Un integrante por equipo deberá completar la entrega.

**No se admitirán entregas fuera de fecha.**

**Sólo se admitirán entregas por WebAsignatura en la tarea provista con link a
GitHub y en la rama main[^1].**

[^1]: En caso de que WebAsignatura o GitHub no se encuentren en línea para realizar la entrega antes de finalizado el plazo de entrega se aceptará como excepción entrega por correo electrónico del repositorio completo en formato zip.

## Estructura del repositorio

El repositorio del equipo deberá organizarse de la siguiente manera:

```
docs/
src/
  Program/
  Library/
test/
  LibraryTests/
  ...
README.md
```

Todos los entregables que sean de documentación (diagramas, tarjetas,
documentos, etc.) deberán entregarse dentro de la carpeta `docs/`.

Los proyectos de código fuente deberán crearse dentro del directorio `src` como
es habitual.

Deberá existir ademas un archivo README.md en la raiz del repositorio para
incluír las notas del equipo. Véase [Notas](#notas).

## Entregables

- **Tarjetas CRC** de las clases, responsabilidades y colaboraciones
  identificadas para resolver el problema
  - Formato: png, jpg, jpeg, pdf, html o markdown.

- **Diagrama de clases** (UML simple) con las clases del modelo identificadas
  - Formato: png, jpg, jpeg, pdf, html o markdown.

- **Código C# de las clases de dominio**
  - Formato: .cs, .csproj

## Fecha de entrega

Véase [Tabla de Entregas](../README.md).

## Criterio de calificación

Los profesores vamos a mirar el cumplimiento de los siguientes criterios, alineados con la rúbrica del curso:

| Criterio | Peso |
| --- | ---: |
| Buen diseño orientado a objetos, aplica y documenta el uso de principios/patrones SRP, Expert, Polimorfismo, LSP | 50% |
| Uso de C# y biblioteca .NET Core | 5% |
| Consistencia entre tarjetas CRC, modelo UML, C# | 15% |
| Convenciones de código | 10% |
| Uso del repositorio | 10% |
| Unit tests de clases | 10% |

## Notas

Alentamos al equipo a que utilice el archivo de README en su repositorio para incluír notas de reflexión durante el desarrollo del proyecto. Estas notas pueden incluír:

- Qué desafíos de la entrega fueron los más difíciles

- Qué cosas aprendieron enfrentándose al proyecto que no aprendieron en clase como parte de la currícula

- Qué recursos (páginas web, libros, foros, etc) encontraron que les fueron valiosos para sortear los desafíos que encontraron

- Y cualquier otro tipo de reflexión, material o comentarios sobre el trabajo en el proyecto.
