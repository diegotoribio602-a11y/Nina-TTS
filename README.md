# Nina TTS

Motor de voz propio de Diego, basado en Vocalizer X2 2.0.8 de Emmanuel el Fantasma
(idea creada, implementada y desarrollada por Emmanuel, el Fantasma, en
colaboración con Tutoriales para Ciegos). Adaptado por completo: nuestras
voces, nuestras actualizaciones, nuestras funciones.

## Voces

Las 12 voces (Premium high) están en el release `voces-1.0` y se descargan
desde aquí, desde la propia app. No hay que buscar archivos ni descomprimir
nada: con un toque se descargan e instalan.

- México: Angélica, Juan, Paulina
- España: Jorge, Marisol, Mónica
- Colombia: Carlos, Soledad, Ximena
- Argentina: Diego, Isabela
- Chile: Francisca

## Funciones propias

- Lectura de emoji activada por defecto.
- Números dígito por dígito por defecto (56 se lee cinco seis).
- Lectura de signos de puntuación, con interruptor (apagado por defecto).
- Voz de respaldo (Paulina por defecto, elegible en ajustes): si la voz en
  uso se queda sin audio, entra la de respaldo para no quedarse sin voz.
- Actualizaciones automáticas desde este repo (`version.json` + `apk/`).

## Actualizaciones

La app revisa `version.json` en este repo. El APK de cada versión va en
`apk/` (por ejemplo `apk/Nina-TTS-1.0.apk`) y su SHA-256 en `version.json`.
