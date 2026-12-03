# Curso 2026-2027
Tablero kanban para organizar las tareas de todas las asignaturas del curso.
Cada tarjeta es un issue del repositorio del curso.

## Columnas
| Columna | Significado | Cómo entra una tarjeta |
|---|---|---|
| **Todo** | Tareas pendientes, aún sin empezar | Automáticamente, al crear el issue |
| **Doing** | Tareas en curso (máximo 3 a la vez) | A mano, arrastrando la tarjeta al empezar |
| **Done** | Tareas terminadas | Automáticamente, al cerrar el issue |

## Normas

- Cada issue es una tarea concreta que se puede terminar en uno o pocos días.
- El título empieza por un verbo en infinitivo: "Resolver...", "Entregar...", "Repasar...".
- Cada issue lleva la etiqueta de su asignatura, el hito de la evaluación y un responsable.
- No se empieza una tarea nueva si ya hay 3 en Doing.
- 
## Cerrar una tarea desde git

Se incluye `Closes #n` en el mensaje del commit, donde `n` es el número del issue:
git commit -m "Ejercicios 11 a 20 resueltos. Closes #5"
git push
Al llegar el commit a `main`, el issue se cierra y la tarjeta pasa a Done.

## Vistas

- **Todas**: tablero completo.
- **Una vista por asignatura**: tablero filtrado por su etiqueta (`label:PIM`,
`label:BBDD`...).
- **Por asignatura**: tabla agrupada por etiqueta, con la columna del hito
