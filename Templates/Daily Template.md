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

# 📅 DÍA — <% tp.date.now("dddd DD MMMM YYYY") %>

```button
name 📚 ESTUDIO
type command
action QuickAdd: Nueva sesión de estudio
color blue
```

```button
name 💻 PROYECTO
type command
action QuickAdd: Trabajo en proyecto
color green
```

```button
name 🎨 HABILIDAD
type command
action QuickAdd: Practicar habilidad
color purple
```

```button
name 🏃 EJERCICIO
type command
action QuickAdd: Registrar ejercicio
color red
```

---

## 📋 REGISTRO DE ACTIVIDADES DE HOY

### 📚 Estudio de Hoy
```dataviewjs
const hoy = dv.current().fecha;
const estudios = dv.pages('"02-Registro/Estudio"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis())
    .sort(p => p.fecha);

if (estudios.length > 0) {
    for (let e of estudios) {
        dv.paragraph(`- 🕐 **${e.tema}** (${e.area}) - ${e.duracion}h`);
    }
} else {
    dv.paragraph("*Sin estudios registrados hoy*");
}
```

### 💻 Proyectos de Hoy
```dataviewjs
const hoy = dv.current().fecha;
const proyectos = dv.pages('"02-Registro/Proyecto"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());

if (proyectos.length > 0) {
    for (let p of proyectos) {
        dv.paragraph(`- 🕐 **${p.proyecto}** (${p.tecnologia}) - ${p.duracion}h`);
    }
} else {
    dv.paragraph("*Sin proyectos registrados hoy*");
}
```

### 🎨 Habilidades de Hoy
```dataviewjs
const hoy = dv.current().fecha;
const habilidades = dv.pages('"02-Registro/Habilidades"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());

if (habilidades.length > 0) {
    for (let h of habilidades) {
        dv.paragraph(`- 🕐 **${h.habilidad}** - ${h.duracion}h`);
    }
} else {
    dv.paragraph("*Sin habilidades practicadas hoy*");
}
```

### 🏃 Ejercicio de Hoy
```dataviewjs
const hoy = dv.current().fecha;
const ejercicios = dv.pages('"02-Registro/Ejercicio"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());

if (ejercicios.length > 0) {
    for (let e of ejercicios) {
        dv.paragraph(`- 🏃 **${e.actividad}** - ${e.duracion}min (${e.intensidad})`);
    }
} else {
    dv.paragraph("*Sin ejercicio registrado hoy*");
}
```

---

## 🎯 OBJETIVOS DEL DÍA

### Top 3 Prioridades
- [ ] 1. 
- [ ] 2. 
- [ ] 3. 

### Hábitos Diarios
- [ ] 🧘 Meditación/Mindfulness
- [ ] 📖 Lectura (30+ min)
- [ ] 💧 2L de agua

---

## ⏰ BLOQUES DE TRABAJO

| Bloque | Horario | Estado | Actividad Realizada |
|--------|---------|--------|---------------------|
| B1 | 08:00 – 09:30 | ⬜ | |
| B2 | 09:50 – 11:20 | ⬜ | |
| B3 | 14:00 – 15:30 | ⬜ | |
| B4 | 15:50 – 17:20 | ⬜ | |

---

## 🏃 SALUD Y ENERGÍA

### Ejercicio
- [ ] Ejercicio realizado hoy

### Registro de Energía (1-10)
| Hora | Energía | Ánimo | Contexto |
|------|---------|-------|----------|
| 08:00 | | | |
| 12:00 | | | |
| 16:00 | | | |
| 20:00 | | | |

---

## 💡 NOTAS RÁPIDAS E IDEAS

```

```

---

## 📚 APRENDIZAJES DEL DÍA

```

```

---

## 📊 REFLEXIÓN Y CIERRE DEL DÍA

### Métricas Automáticas
```dataviewjs
const hoy = dv.current().fecha;
const estudioHoy = dv.pages('"02-Registro/Estudio"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());
const horasEstudio = estudioHoy.values.reduce((a,p) => a + (p.duracion || 0), 0);

const proyectosHoy = dv.pages('"02-Registro/Proyecto"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());
const horasProyectos = proyectosHoy.values.reduce((a,p) => a + (p.duracion || 0), 0);

const habilidadesHoy = dv.pages('"02-Registro/Habilidades"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());
const horasHabilidades = habilidadesHoy.values.reduce((a,p) => a + (p.duracion || 0), 0);

const ejerciciosHoy = dv.pages('"02-Registro/Ejercicio"')
    .where(p => p.fecha && p.fecha.toMillis() === hoy.toMillis());

dv.paragraph(`
**Resumen de hoy:**
- 📚 Estudio: ${horasEstudio}h
- 💻 Proyectos: ${horasProyectos}h
- 🎨 Habilidades: ${horasHabilidades}h
- 🏃 Ejercicio: ${ejerciciosHoy.length} sesiones
- ⏰ Total horas productivas: ${(horasEstudio + horasProyectos + horasHabilidades).toFixed(1)}h
`);
```

### Reflexión Personal
| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué salió bien hoy? | |
| ¿Qué podría haber mejorado? | |
| ¿Cuál fue mi mayor logro? | |
| ¿Qué aprendí? | |
| Productividad (1-10) | |
| Energía promedio (1-10) | |
| Ánimo promedio (1-10) | |

### Plan para Mañana
- [ ] Revisar este daily
- [ ] Preparar objetivos para mañana

---

## 🔄 ENLACES RÁPIDOS
- [[Dashboard|📊 Ver Dashboard]]
- [[00-Dashboard/Horario|⏰ Ver Horario]]
- [[00-Dashboard/Bloques|📋 Gestión de Bloques]]