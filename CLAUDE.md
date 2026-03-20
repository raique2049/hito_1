# Proyecto: Hito 1 - Plan de Desarrollo Ingeniero de Soporte L1
## Empresa: Torsa Mining Services S.A.C.
## Autor: Rodrigo Alexander Aique Zelada (raique@torsaglobal.com)

## Contexto
Plan de desarrollo para certificación como Ingeniero de Soporte L1 del sistema CMS
(Collision Management System) usado en flotas mineras (Antamina, Marcobre, Antapaccay, Hudbay).

## Entregables del Hito 1
1. `docs/01_arquitectura_cms.md` — Documento resumen de arquitectura CMS (Web + DB + Onboard)
2. `docs/02_estructura_carpetas_onboard.md` — Estructura de carpetas y contenido onboard
3. `docs/03_matriz_comparativa_kits.md` — Matriz comparativa de kits (Standard, Alta Precisión, Excavadora, Light, IA externa)
4. `docs/04_informe_mejora_documental.md` — Informe de oportunidades de mejora documental

## Stack de herramientas
- Markdown para documentos
- Mermaid para diagramas (embebido en Markdown, renderiza en VSCode con extensión)
- Git para versionado

## Criterios de evaluación (checklist del Hito 1)
- Explica flujo completo de datos extremo a extremo
- Identifica puntos críticos por capa (Web / DB / Onboard)
- Diferencia responsabilidades por capa
- Identifica componentes por kit y diferencias funcionales
- Ubica documentación oficial y propone mejoras accionables

## Notas técnicas
- CMS = sistema anticolisión y antifatiga para flotas mineras
- Sensórica: GPS, IMUs, LiDARs, Cámaras IA
- Plataforma: TorsaCloud (monitoreo web)
- Comunicación: túneles SSH anidados (Paramiko)
