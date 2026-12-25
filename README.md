# Suikoden (Sega Saturn) en español

Traducción al español de **Gensou Suikoden** (幻想水滸伝, Sega Saturn, T-9525G), la versión del primer Suikoden que Konami lanzó solo en Japón en 1998. Incluye escenas que no están en la de PlayStation y nunca salió en otro idioma de forma oficial.

El parche se aplica directamente sobre el disco japonés original.

**Versión actual:** v1.0 · **Autor:** Darklink09

## Qué incluye

**Historia**
- Todos los diálogos y elecciones, con los textos de la traducción de foldo para PlayStation revisados y corregidos: ortografía, signos de apertura y frases con el sentido cambiado.
- Escenas y conversaciones exclusivas de Saturn, traducidas del japonés.
- Epílogos de los 108 personajes y créditos finales en español.

**Menús y sistemas**
- Menú principal, estado, equipo, objetos, runas, opciones, guardado y carga.
- Tiendas, armerías, herrero, tasador, posadas y almacén.
- Combates, duelos y guerras.
- Biblioteca, tablilla de las estrellas y minijuegos.
- Nombres completos de objetos, armas, runas, magias, enemigos y lugares, sin abreviar.

**Gráficos y video**
- Video de introducción con subtítulos en español.
- Carteles de las guerras, avisos de combate y texto de la pantalla de título.

**Letra**
- Letra nueva con acentos, ñ y signos de apertura. Cada letra ocupa su propio ancho, sin los huecos de la letra japonesa.
- Ventanas ajustadas para que el texto se vea completo y dentro de su cuadro.
- Pantalla de nombre con mayúsculas, minúsculas, acentos, ñ y símbolos.

**Lo que no cambia:** el logotipo del título se queda en japonés y las líneas de derechos de autor en inglés.

## Cómo aplicarlo

El parche está en **Releases** (archivo `.xdelta`). Necesitas el disco japonés en formato `.cue` con cuatro pistas `.bin` separadas. Solo cambia la pista 1; las otras tres son música y se quedan igual. Si tu copia es un `.chd` o un solo `.bin`, conviértela primero.

**Archivo base:** `Gensou Suikoden (Japan) (Track 1).bin`

| | |
|---|---|
| Tamaño | 278448576 bytes |
| MD5 | `daa7fa4d491533d1c77e68191a6ef78a` |
| SHA-1 | `b9c598f9dec783364ddde01af1a6aea5363bae27` |
| CRC32 | `1309C0E2` |

1. Haz una copia de la carpeta del juego y trabaja en la copia.
2. **Windows:** abre Delta Patcher o xdelta UI, elige el Track 1 como archivo original y el `.xdelta` como parche.
3. Borra de la copia el Track 1 original y ponle su mismo nombre al archivo nuevo: `Gensou Suikoden (Japan) (Track 1).bin`.
4. Abre el `.cue` de siempre.

**Línea de comandos** (en lugar del paso 2):

```
xdelta3 -d -s "Gensou Suikoden (Japan) (Track 1).bin" "Suikoden Saturn - espanol v1.0.xdelta" "Suikoden Saturn - espanol v1.0 (Track 1).bin"
```

Si al descargarlo el parche trae puntos en lugar de espacios en el nombre, es el mismo archivo: escribe el nombre tal como lo tengas.

**Resultado esperado:** pista 1 en español

| | |
|---|---|
| Tamaño | 296095632 bytes |
| MD5 | `d55f1525cebf5598ae28b735366c33f7` |
| SHA-1 | `20c00de52e87840a2048142a3fed08ad4e190086` |
| CRC32 | `BB48DFBB` |

## Compatibilidad

- Probado en emulador (Beetle Saturn, el núcleo de RetroArch), escena por escena. Falta una partida completa de principio a fin y probarlo en una consola real.
- El juego sigue siendo de región japonesa.
- Guarda siempre dentro del juego. Los *save states* hechos con otra versión traen de vuelta los textos anteriores.

## Créditos

**Traducción original de Suikoden para PlayStation**

Este proyecto existe gracias a ese trabajo: de ahí vienen el guion y los nombres de objetos, runas, magias y enemigos.
- **foldo:** traducción al español v0.8, publicada en [romhacking.net](https://www.romhacking.net/translations/5447/)
- **Pablito's / Vagrant Traducciones:** parche en el que se basa la versión de foldo
- **Pyriel:** corrección de los hechizos Clay Guardian y Guardian of Earth

**Versión de Saturn**
- **Darklink09:** adaptación a Saturn, revisión de los textos, traducción del contenido exclusivo, letra, gráficos y subtítulos

**Juego original**
- **Konami:** Gensou Suikoden

¿Buscas los dos juegos en PSP? Están en [suikoden-psp-espanol](https://github.com/Darklink09/suikoden-psp-espanol).

## Aviso

Este repositorio solo contiene el parche. No incluye ni enlaza el juego: necesitas una copia propia. Gensou Suikoden © Konami. Proyecto de fans sin fines de lucro y sin relación con Konami.

¿Encontraste un error o un texto que se sale de su cuadro? Abre un *issue* con una captura.
