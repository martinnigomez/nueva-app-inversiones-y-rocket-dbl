# Avance · Nueva App Inversiones y Rocket (Consubanco)

Reporte ejecutivo del avance de la Nueva App Inversiones: Cuenta Digital N4 y Rocket, desarrollada con Ikitech.

**Link público:** https://martinnigomez.github.io/nueva-app-inversiones-y-rocket-dbl/

El reporte se actualiza **cada jueves a las 23:59 (CDMX)** con cinco fuentes:

1. **ClickUp** (espacio CSB-Ikitech): etapa de cada HU y avance de front y back.
2. **Hoja "Layout _Épicas y HU"**: alcance completo de épicas y HUs.
3. **Roadmap de Ikitech**: la presentación de roadmap que comparte el Product Owner. Desde el 3 dic de 2026 sustituye al Master Gantt xlsx de Google Drive, que dejó de actualizarse; para las fechas de dependencias manda el seguimiento de pendientes. Los archivos de origen nunca se guardan en este repositorio público.
4. **Registro de riesgos** (Google Drive): solo para dar contexto a los puntos de atención; los temas de seguridad y regulatorios nunca se publican.
5. **Seguimiento de pendientes** (Google Drive): avance de los pendientes con negocio, TI y el proveedor, solo como contexto de los puntos de atención.

## Archivo de Ikitech en Google Drive

Ikitech debe actualizar **siempre el mismo archivo** de Drive: editándolo directamente o con **Administrar versiones › Subir nueva versión**. Si sube un archivo nuevo con otro nombre, el reporte seguirá leyendo el anterior.

## Estructura

```
index.html              Página publicada (se genera, no editar a mano)
descargas/              PDF descargable del reporte
data/hus.json           HUs con etapa y avance front/back
data/reporte.json       Plan de Ikitech, textos, entregado y equipo
src/template.html       Diseño (look and feel Grupo Consupago)
src/build.py            Genera index.html y el PDF
src/assets/             Logo y favicon (guía de uso del logotipo de Consubanco)
RUNBOOK.md              Procedimiento detallado de la actualización semanal
```

Para regenerar el reporte a mano, corre `python3 src/build.py`. Requiere Playwright para el PDF.
