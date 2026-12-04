name: Mini proyecto
description: Proponer o describir un mini proyecto para la gente nueva
title: "[Mini proyecto] "
labels: ["mini-proyecto"]
body:
  - type: textarea
    id: objetivo
    attributes:
      label: 🎯 Objetivo
      description: ¿Qué hay que conseguir?
    validations:
      required: true
  - type: dropdown
    id: area
    attributes:
      label: Área
      options:
        - 3D
        - Robótica
        - Taller
        - Electrónica
        - Otro
    validations:
      required: true
  - type: dropdown
    id: dificultad
    attributes:
      label: Dificultad
      options:
        - 🟢 Fácil
        - 🟠 Medio
        - 🔴 Difícil
    validations:
      required: true
  - type: input
    id: tiempo
    attributes:
      label: ⏱️ Tiempo estimado
      placeholder: "Ej.: 2 horas, una tarde, una semana"
  - type: textarea
    id: material
    attributes:
      label: 🧰 Material y herramientas
  - type: textarea
    id: terminado
    attributes:
      label: ✅ Está terminado cuando…
      placeholder: |
        - [ ] …
        - [ ] …
  - type: input
    id: mentor
    attributes:
      label: Mentor
      placeholder: "@usuario"
