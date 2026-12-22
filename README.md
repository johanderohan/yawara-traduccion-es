# YAWARA! — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/pc-engine-cd/yawara)**.

Traducción al **español de España** de *YaWaRa! A Fashionable Judo Girl!* para **PC Engine CD**, a partir de la edición japonesa.

Se distribuye únicamente un **parche xdelta**. Necesitas tu propia copia del juego; no se incluyen imágenes de disco ni BIOS.

## Descarga y estado

**[v0.5-dev — Versión de desarrollo](https://github.com/johanderohan/yawara-traduccion-es/releases/tag/v0.5-dev)** · [Todas las descargas](https://github.com/johanderohan/yawara-traduccion-es/releases)

**La traducción todavía no está terminada.** Esta publicación permite probar el trabajo actual y está marcada como *prerelease*.

| Parte | Estado |
|---|---|
| Guion y menús extraídos | 21 bancos revisados y 2510 cadenas válidas reinsertadas, incluidas cadenas de control y dos bancos alternativos |
| Sistema | 81 textos traducidos |
| Créditos | 87 referencias integradas, incluidas líneas vacías; un nombre conserva su escritura japonesa por lectura no resuelta |
| Subtítulos adicionales | 198 llamadas para 197 recursos. Son borradores experimentales pendientes de revisión de audio, escena y ritmo |
| Criterios lingüísticos | Castellano de España, biblia de traducción y glosario de 153 entradas utilizados durante el trabajo |
| Texto dibujado en imágenes | Título, Nueva partida/Continuar, graduación, rótulos de Jigoro, periódico de felicitación, bibliotecas y aeropuerto traducidos; otros textos ambientales se conservan cuando la escena o el castellano los explican |

## Novedades de la 0.5-dev

- Se han alineado las mayúsculas y minúsculas en diálogos, menús y subtítulos, incluidas las letras acentuadas.
- Se han añadido 13 subtítulos provisionales a escenas que solo tenían voz japonesa.
- Se han corregido ventanas que se oscurecían tras un fundido, quedaban tapadas o se desplazaban con la cámara. En algunos planos la voz empieza cuando termina el movimiento de cámara. El desplazamiento más largo dura unos 19 segundos antes de que comience la frase.

Las voces originales se mantienen en japonés. Los 13 textos nuevos se basan en transcripciones automáticas y en el contexto de la escena. La lectura, el momento de aparición y la legibilidad de algunos subtítulos siguen en revisión. Aún hay sonidos sin identificar y diálogos pendientes de cotejo.

## Comprobaciones

- El recorrido automático con mando llegó al final desde el arranque en frío con 2.392 selecciones de menú verificadas y sin errores del motor en los controles.
- La aplicación del parche a la pista original reproduce la imagen probada byte a byte. Se verificaron las cabeceras, EDC y ECC de los 503 sectores modificados.
- En Beetle PCE Fast se comprobaron 66 caracteres y la carga de la primera ranura tras reiniciar el núcleo, tanto con una partida de la 0.4-dev como con una de la 0.5-dev.
- Se ha vuelto a comprobar la transición de la voz 1319 y su regreso al menú. Quedan ramas sin recorrer y falta probar en consola.

## Cómo aplicar el parche

El parche modifica **solo la pista 2** de la edición japonesa con siete archivos BIN y un CUE. No se aplica al CUE, a una imagen CHD ni a una copia ya traducida.

1. Descarga `yawara-es-0.5-dev.xdelta` de **[Releases](https://github.com/johanderohan/yawara-traduccion-es/releases/tag/v0.5-dev)**.
2. Comprueba la pista original antes de aplicar el parche:

   | Dato | Valor |
   |---|---|
   | Archivo | `YaWaRa! A Fashionable Judo Girl! (Japan) (Track 2).bin` |
   | Tamaño | 311.146.080 bytes |
   | SHA-256 original | `e6f5dcf08a0fcac4a682cba6f193bbc353e42a4a0340954771750eb9d1bd00b9` |

   En Linux: `sha256sum 'nombre del archivo.bin'`. En macOS: `shasum -a 256 'nombre del archivo.bin'`. En Windows: `CertUtil -hashfile "nombre del archivo.bin" SHA256`.

3. Crea una carpeta nueva, por ejemplo `Juego-ES`, y copia allí el **CUE y las pistas 1, 3, 4, 5, 6 y 7**, conservando sus nombres. Guarda los originales aparte.
4. Aplica el parche con xdelta3. Desde la carpeta que contiene la pista 2 original, el parche y `Juego-ES`:

   ```sh
   xdelta3 -d -s 'YaWaRa! A Fashionable Judo Girl! (Japan) (Track 2).bin' 'yawara-es-0.5-dev.xdelta' 'Juego-ES/YaWaRa! A Fashionable Judo Girl! (Japan) (Track 2).bin'
   ```

   El archivo de salida es la nueva pista 2, dentro de `Juego-ES`, con el nombre que espera el CUE.
5. Comprueba el SHA-256 de la pista resultante:

   ```text
   7dbb4580d8c47c63c6543c42e7038a64fec0ed054d6b5a700fd8f941bedf8e29
   ```

6. Abre el **CUE de `Juego-ES`** en tu emulador de PC Engine CD. La carpeta debe contener las siete pistas; abrir un BIN aislado puede dejar fuera las pistas de audio.

Para copiar el juego a otro dispositivo, conserva la carpeta completa y configura por separado tu BIOS `syscard3.pce`. Arranca desde cero, sin cargar estados rápidos de versiones anteriores.

SHA-256 del parche:

```text
dcf9513a71c4509156b1430e50ee701dfe7302b89d072c47b413e744aa5bcc5d
```

## Aviso

Proyecto de traducción hecho por afición, sin afiliación con los titulares del juego. Se conservan los derechos y créditos de sus autores. Aquí se publica solo el parche; no se distribuyen el juego, sus pistas de audio ni la BIOS.

Puedes comunicar errores mediante [Issues](https://github.com/johanderohan/yawara-traduccion-es/issues), indicando versión, emulador, escena y pasos para reproducirlos.
