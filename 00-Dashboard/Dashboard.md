---
tipo: dashboard
---

# 📊 PANEL DE CONTROL DE PRODUCTIVIDAD

---

## 🎯 RESUMEN DE ESTA SEMANA 

```dataviewjs
// Resumen de esta semana
const semanaInicio = dv.luxon.DateTime.now().startOf('week');
const semanaFin = dv.luxon.DateTime.now().endOf('week');

// Horas totales de estudio esta semana
const estudioSemana = dv.pages('"02-Registro/Estudio"')
    .where(p => p.fecha && p.fecha.toMillis() >= semanaInicio.toMillis() && p.fecha.toMillis() <= semanaFin.toMillis());

const horasEstudio = estudioSemana.values.reduce((acc, p) => acc + (p.duracion || 0), 0);

// Horas totales de proyectos esta semana
const proyectosSemana = dv.pages('"02-Registro/Proyecto"')
    .where(p => p.fecha && p.fecha.toMillis() >= semanaInicio.toMillis() && p.fecha.toMillis() <= semanaFin.toMillis());

const horasProyectos = proyectosSemana.values.reduce((acc, p) => acc + (p.duracion || 0), 0);

// Ejercicio esta semana
const ejercicioSemana = dv.pages('"02-Registro/Ejercicio"')
    .where(p => p.fecha && p.fecha.toMillis() >= semanaInicio.toMillis() && p.fecha.toMillis() <= semanaFin.toMillis());

// Habilidades esta semana
const habilidadesSemana = dv.pages('"02-Registro/Habilidades"')
    .where(p => p.fecha && p.fecha.toMillis() >= semanaInicio.toMillis() && p.fecha.toMillis() <= semanaFin.toMillis());

// Métricas rápidas
dv.span(`
**📚 Estudio:** ${horasEstudio.toFixed(1)}h | 
**💻 Proyectos:** ${horasProyectos.toFixed(1)}h | 
**🏃 Ejercicio:** ${ejercicioSemana.length} sesiones |
**🎨 Habilidades:** ${habilidadesSemana.length} prácticas
`);
```

---

## 📈 DISTRIBUCIÓN POR ÁREAS (Últimos 30 días)

```dataviewjs
// Gráfico de barras simple con caracteres
const ultimos30Dias = dv.luxon.DateTime.now().minus({days: 30});

// Estudio por área
const estudio30 = dv.pages('"02-Registro/Estudio"')
    .where(p => p.fecha && p.fecha.toMillis() >= ultimos30Dias.toMillis());

const areas = {};
for (let e of estudio30) {
    if (e.area) {
        areas[e.area] = (areas[e.area] || 0) + (e.duracion || 0);
    }
}

dv.paragraph("### 📚 Horas de Estudio por Área:");
if (Object.keys(areas).length > 0) {
    for (let [area, horas] of Object.entries(areas)) {
        const barras = "█".repeat(Math.floor(horas));
        dv.paragraph(`${area}: ${barras} ${horas.toFixed(1)}h`);
    }
} else {
    dv.paragraph("*Sin datos en los últimos 30 días*");
}
```

---

## 🏆 RACHAS Y MÉTRICAS CLAVE

```dataviewjs
// Racha de ejercicio (días consecutivos)
const ejercicios = dv.pages('"02-Registro/Ejercicio"')
    .where(p => p.fecha)
    .sort(p => p.fecha, 'desc');

let rachaEjercicio = 0;
let fechaActual = dv.luxon.DateTime.now().startOf('day');

for (let ej of ejercicios) {
    let fechaEj = dv.luxon.DateTime.fromJSDate(ej.fecha).startOf('day');
    if (fechaEj.equals(fechaActual)) {
        rachaEjercicio++;
        fechaActual = fechaActual.minus({days: 1});
    } else {
        break;
    }
}

const totalEstudio = dv.pages('"02-Registro/Estudio"').values.reduce((a,p) => a + (p.duracion || 0), 0);
const totalProyectos = dv.pages('"02-Registro/Proyecto"').values.reduce((a,p) => a + (p.duracion || 0), 0);
const totalHabilidades = dv.pages('"02-Registro/Habilidades"').values.reduce((a,p) => a + (p.duracion || 0), 0);

dv.paragraph(`🔥 **Racha de ejercicio:** ${rachaEjercicio} días`);
dv.paragraph(`⭐ **Total horas estudio:** ${totalEstudio.toFixed(1)}h`);
dv.paragraph(`💻 **Total horas proyectos:** ${totalProyectos.toFixed(1)}h`);
dv.paragraph(`🎨 **Total horas habilidades:** ${totalHabilidades.toFixed(1)}h`);
dv.paragraph(`⏰ **Total horas productivas:** ${(totalEstudio + totalProyectos + totalHabilidades).toFixed(1)}h`);
```

---

## 📋 REGISTROS RECIENTES

### 🏃 Últimos 5 Ejercicios
```dataview
table fecha, actividad, duracion + " min" as Duración, intensidad as Intensidad
from "02-Registro/Ejercicio"
sort fecha desc
limit 5
```

### 📚 Últimos 5 Estudios
```dataview
table fecha, area as Área, tema as Tema, duracion + "h" as Duración
from "02-Registro/Estudio"
sort fecha desc
limit 5
```

### 💻 Últimos 5 Proyectos
```dataview
table fecha, proyecto as Proyecto, tecnologia as Tecnología, duracion + "h" as Duración
from "02-Registro/Proyecto"
sort fecha desc
limit 5
```

### 🎨 Últimas 5 Habilidades
```dataview
table fecha, habilidad as Habilidad, duracion + "h" as Duración
from "02-Registro/Habilidades"
sort fecha desc
limit 5
```

---

## ⚠️ PENDIENTES Y NECESITA ACCIÓN

```dataview
TASK
WHERE !completed
GROUP BY file.link
SORT file.day desc
```

---

## 📊 ESTADÍSTICAS GLOBALES

### 📚 Total Horas de Estudio
```dataview
TABLE WITHOUT ID SUM(duracion) AS "Horas"
FROM "02-Registro/Estudio"
```

### 💻 Total Horas de Proyectos
```dataview
TABLE WITHOUT ID SUM(duracion) AS "Horas"
FROM "02-Registro/Proyecto"
```

### 🎨 Total Horas de Habilidades
```dataview
TABLE WITHOUT ID SUM(duracion) AS "Horas"
FROM "02-Registro/Habilidades"
```

### 🏃 Total Sesiones de Ejercicio
```dataview
TABLE WITHOUT ID length(rows) AS "Sesiones"
FROM "02-Registro/Ejercicio"
```

---

## 📊 RESUMEN GLOBAL POR CATEGORÍA

### 📚 Estudio por Área
```dataview
TABLE area AS "Área", SUM(duracion) AS "Horas Totales"
FROM "02-Registro/Estudio"
GROUP BY area
SORT SUM(duracion) desc
```

### 💻 Proyectos por Tecnología
```dataview
TABLE tecnologia AS "Tecnología", SUM(duracion) AS "Horas Totales"
FROM "02-Registro/Proyecto"
GROUP BY tecnologia
SORT SUM(duracion) desc
```

### 🎨 Habilidades por Nombre
```dataview
TABLE habilidad AS "Habilidad", SUM(duracion) AS "Horas Totales"
FROM "02-Registro/Habilidades"
GROUP BY habilidad
SORT SUM(duracion) desc
```
