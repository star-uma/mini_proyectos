# 🛠️ RR · Mini proyectos

Proyectos cortos y prácticos para la gente nueva. Si ya has terminado los talleres de [rr_welcome_kit](../../../rr_welcome_kit), este es el siguiente paso: coges un proyecto real, lo haces de principio a fin y aprendes por el camino.

> 📋 **Tablero de proyectos:** [ver Kanban](ENLACE_AL_PROJECT)

---

## 🚀 Cómo empezar

1. **Mira el tablero** y elige un proyecto de la columna **Disponible**. Si es tu primero, busca la etiqueta `fácil` o `good first issue`.
2. **Asígnate el issue** (botón *Assignees → assign yourself*) y muévelo a **En curso**.
3. **Trabaja en la carpeta del proyecto**. Si no existe todavía, cópiala de [`_plantilla/`](_plantilla/).
4. **Documenta lo que hagas** en el `README.md` del proyecto: qué hiciste, fotos y problemas que encontraste.
5. Cuando acabes, mueve el issue a **Revisión** y avisa a tu mentor.
6. Si todo está bien, se cierra el issue y pasa a **Hecho**. 🎉

¿Atascado? Pregunta. Para eso está el mentor de cada proyecto.

---

## 📦 Proyectos

| Proyecto | Área | Dificultad | Estado |
|---|---|---|---|
| [Colocador de insertos 3D](colocador-insertos-3d/) | 3D | 🟢 Fácil | Disponible |
| [Soportes de herramientas 3D](soportes-herramientas-3d/) | 3D | 🟢 Fácil | Disponible |
| [Robot STAR LOGO](robot-star-logo/) | Robótica | 🟠 Medio | Disponible |
| [Escuadras / mesa de trabajo y corte](escuadras-mesa-corte/) | Taller | 🟠 Medio | Disponible |

*El estado al día está en el [tablero](ENLACE_AL_PROJECT).*

---

## 🗂️ Cómo está organizado

```
rr_mini_proyectos/
├── README.md                  ← estás aquí
├── _plantilla/                ← cópiala para empezar un proyecto nuevo
├── colocador-insertos-3d/
├── soportes-herramientas-3d/
├── robot-star-logo/
└── escuadras-mesa-corte/
```

Cada proyecto sigue la misma estructura:

```
nombre-del-proyecto/
├── README.md     ← objetivo, material, pasos, fotos del resultado
├── cad/          ← archivos fuente editables (STEP, F3D, FCStd…)
├── stl/          ← piezas listas para imprimir
├── codigo/       ← firmware o scripts (si hay)
├── docs/         ← planos, esquemas, datasheets
└── fotos/        ← fotos del proceso y del resultado
```

No hace falta usar todas las subcarpetas. Borra las que tu proyecto no necesite.

### Normas para los nombres

- Carpetas en **minúsculas y con guiones**: `soportes-herramientas-3d`, no `Soportes Herramientas 3D`.
- Sin tildes, sin ñ y sin espacios.
- Archivos con nombre descriptivo: `soporte-destornilladores-v2.stl`, no `pieza1_final_bueno.stl`.

---

## 💡 Proponer un proyecto nuevo

¿Tienes una idea? Abre un issue con la plantilla **"Mini proyecto"** (*Issues → New issue → Mini proyecto*) y rellena el formulario. Si encaja, se añade al tablero.

---

## 🔗 Enlaces

- [rr_welcome_kit](../../../rr_welcome_kit): talleres de iniciación
- [Tablero de mini proyectos](ENLACE_AL_PROJECT)
