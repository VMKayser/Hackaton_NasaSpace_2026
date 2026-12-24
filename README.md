# Galaxy Match

Web que ayuda a elegir qué lugar de la Tierra sirve para estudiar o ensayar una tarea de Marte o la Luna, y muestra los datos que respaldan esa elección.

**Segundo lugar en NASA Space Apps Challenge 2026, sede Sucre.** Proyecto en equipo, hecho el 14 y 15 de noviembre de 2026.

## Qué hace

- Compara 37 lugares de la Tierra con 9 objetivos de Marte y 7 de la Luna.
- Ordena los lugares según el propósito, por ejemplo probar un rover o estudiar lagos antiguos.
- Muestra cada puntaje separado por dimensión (pendiente, rugosidad, temperatura, aridez, presión, geología y otras), con su valor y su fuente.
- Permite ver el terreno de los dos lugares en 3D, lado a lado.
- Está en inglés y en español.

## Cómo se calcula

No se entrena ningún modelo. Cada lugar es una lista de mediciones, se calcula una similitud de 0 a 1 por dimensión y luego una media ponderada. El detalle está en [docs/metodo-similitud.md](docs/metodo-similitud.md) y las mediciones con sus límites en [docs/valores](docs/valores/README.md).

## Tecnologías

React, TypeScript, Vite, MapLibre, Zod y Vitest en la web. Python para medir el terreno y el clima con datos abiertos de NASA, USGS y otras fuentes.

## Ejecutar

```bash
cd web
npm install
npm run dev     # http://localhost:5173
npm run test
```

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `web/` | Aplicación web |
| `tools/` | Scripts de Python que miden los lugares y arman los datos |
| `modelo/` | Primera exploración del modelo de similitud |
| `docs/` | Método, catálogo de lugares, fuentes y registro de uso de IA |

Usamos Claude Code y Codex durante la hackatón. Lo que hizo cada uno está en [docs/uso-de-ia.md](docs/uso-de-ia.md).
