---
tipo: daily-note
fecha: <% tp.date.now("YYYY-MM-DD") %>
dia_semana: <% tp.date.now("dddd") %>
semana: <% tp.date.now("WW") %>
mes: <% tp.date.now("MM") %>
año: <% tp.date.now("YYYY") %>

bloques_totales: 4
bloques_completados: 0
horas_profundas: 0

ejercicio: false
estudio: false
proyecto: false
habilidad: false

energia:
animo:
productividad:

tags:
  - daily
  - productividad
---

# 📅 Día — <% tp.date.now("dddd DD MMMM YYYY") %>

---

```button
name 📚 Nueva sesión de estudio
type command
action QuickAdd: Nueva sesión de estudio
```

```button
name 💻 Trabajo en proyecto
type command
action QuickAdd: Trabajo en proyecto
```

```button
name 🎨 Practicar habilidad
type command
action QuickAdd: Practicar habilidad
```

```button
name 🏃 Registrar ejercicio
type command
action QuickAdd: Registrar ejercicio
```

---

# 🎯 Objetivos del día

- [ ]
- [ ]
- [ ]

---

# 🧠 Bloques de trabajo

| Bloque | Horario | Estado |
|------|------|------|
| B1 | 08:00 – 09:30 | ⬜ |
| B2 | 09:50 – 11:20 | ⬜ |
| B3 | 14:00 – 15:30 | ⬜ |
| B4 | 15:50 – 17:20 | ⬜ |

---

# 🏃 Salud

- [ ] Ejercicio

---

# 📊 Actividades registradas hoy

## 📚 Estudio

```dataview
TABLE area, tema, duracion
FROM "02-Registro/Estudio"
WHERE fecha=this.fecha
````

## 💻 Proyectos

```dataview
TABLE proyecto, tecnologia, duracion
FROM "02-Registro/Proyecto"
WHERE fecha=this.fecha
```

## 🎨 Habilidades

```dataview
TABLE habilidad, duracion
FROM "02-Registro/Habilidades"
WHERE fecha=this.fecha
```

## 🏃 Ejercicio

```dataview
TABLE actividad, duracion, intensidad
FROM "02-Registro/Ejercicio"
WHERE fecha=this.fecha
```

---

# 📝 Notas rápidas

---

# 📚 Aprendido hoy

---

# 📊 Reflexión

|Pregunta|Respuesta|
|---|---|
|Qué salió bien||
|Qué mejorar mañana||
|Productividad (1-10)||
