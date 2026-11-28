[English](README.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Tiếng Việt](README.vi.md) · **Español**

<p>
<a href="https://scenewords.dictationtrainer.com/?lang=es#dive_verb_01"><img src="media/thumb/dive_verb_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#bakery_noun_01"><img src="media/thumb/bakery_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#colorful_adj_01"><img src="media/thumb/colorful_adj_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#warehouse_noun_01"><img src="media/thumb/warehouse_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#whale_noun_01"><img src="media/thumb/whale_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#chef_noun_01"><img src="media/thumb/chef_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#luggage_noun_01"><img src="media/thumb/luggage_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#elephant_noun_01"><img src="media/thumb/elephant_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#supervisor_noun_01"><img src="media/thumb/supervisor_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#pottery_noun_01"><img src="media/thumb/pottery_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#ice_cream_noun_01"><img src="media/thumb/ice_cream_noun_01.webp" width="128" alt=""></a>
<a href="https://scenewords.dictationtrainer.com/?lang=es#violin_noun_01"><img src="media/thumb/violin_noun_01.webp" width="128" alt=""></a>
</p>

# Scenewords

600 palabras en inglés para el trabajo y la vida diaria. Cada una tiene su propia ilustración y una oración que describe la imagen.

Creado por Dictation Trainer · basado en la TOEIC® Service List 1.2

**600** palabras · **600** ilustraciones · **600** oraciones de ejemplo · audio de cada palabra en inglés estadounidense · definiciones en 中文 · 한국어 · 日本語 · Tiếng Việt · Español · CC BY-SA 4.0

[Explorar las imágenes](https://scenewords.dictationtrainer.com/?lang=es) · [Descargar](https://github.com/goodspeed2011/scenewords/archive/refs/heads/main.zip) · [Hugging Face](https://huggingface.co/datasets/goodspeed2011/scenewords) · [Mazos de Anki](https://github.com/goodspeed2011/scenewords/releases/latest) → **[Practica el dictado en dictationtrainer.com](https://dictationtrainer.com/es/series/picture-words-600?utm_source=scenewords&utm_medium=readme&utm_campaign=open-source)**

## Algunos ejemplos

| Imagen | Palabra | Oración | Tarjeta de vocabulario |
| --- | --- | --- | --- |
| <img src="media/thumb/deadline_noun_01.webp" width="72" alt="The designer is working late to meet the deadline."> | **deadline** n.<br>/ˈdɛdˌlaɪn/<br>fecha límite, plazo | The designer is working late to meet the **deadline**. | [Abrir](https://scenewords.dictationtrainer.com/?lang=es#deadline_noun_01) |
| <img src="media/thumb/luggage_noun_01.webp" width="72" alt="A woman is pulling her luggage past a row of empty seats."> | **luggage** n.<br>/ˈlʌɡədʒ/<br>equipaje | A woman is pulling her **luggage** past a row of empty seats. | [Abrir](https://scenewords.dictationtrainer.com/?lang=es#luggage_noun_01) |
| <img src="media/thumb/sunscreen_noun_01.webp" width="72" alt="She is putting on sunscreen."> | **sunscreen** n.<br>/ˈsʌnˌskrin/<br>protector solar, bloqueador solar | She is putting on **sunscreen**. | [Abrir](https://scenewords.dictationtrainer.com/?lang=es#sunscreen_noun_01) |

Las 600 palabras están en [la galería de imágenes](https://scenewords.dictationtrainer.com/?lang=es).

## Qué hay aquí y qué hay en el sitio web

<table>
<tr>
<td valign="top" width="50%">

**En este repositorio**

- Ilustraciones (WebP de 768 px y miniaturas de 256 px)
- Palabras, categoría gramatical, pronunciación en AFI (Alfabeto Fonético Internacional) del inglés estadounidense, definiciones en inglés y temas
- Definiciones en chino, coreano, japonés, vietnamita y español
- La oración de ejemplo de cada imagen
- Audio de cada palabra en inglés estadounidense
- La descripción de la escena que sirvió de base para cada imagen

</td>
<td valign="top" width="50%">

**En [dictationtrainer.com](https://dictationtrainer.com/es/series/picture-words-600?utm_source=scenewords&utm_medium=readme&utm_campaign=open-source)**

- Audio de todas las oraciones de ejemplo
- Traducciones de las oraciones
- 40 lecciones con corrección palabra por palabra
- Cuaderno de errores y repaso
- El mural de las 600 palabras

</td>
</tr>
</table>

## Archivos

```
data/words.json          600 entradas con todos sus campos
data/words.csv           lo mismo, una fila por palabra
data/topics.json         11 temas, con nombre en seis idiomas
media/img/               WebP de 768 px, uno por palabra
media/thumb/             WebP de 256 px
media/audio/word-us/     MP3, uno por palabra
docs/                    dataset.md · pipeline.md · quality.md
index.html, viewer/      la galería de imágenes
scripts/validate.mjs     comprueba los campos y los archivos multimedia
PUBLIC_MANIFEST.json     cada archivo con su tamaño y su SHA-256
```

Todos los campos se describen en [docs/dataset.md](docs/dataset.md). Para verificar una descarga, ejecuta `node scripts/validate.mjs --hashes`.

## Ábrelo en tu computadora o publica tu propia copia

- [Descarga el repositorio](https://github.com/goodspeed2011/scenewords/archive/refs/heads/main.zip), descomprímelo y haz doble clic en `index.html`. Funciona sin conexión.
- También puedes servir la carpeta con cualquier servidor web. Por ejemplo, ejecuta esto dentro de la carpeta:

  ```
  python3 -m http.server 8765
  ```

  y abre http://127.0.0.1:8765/ en tu navegador.
- Es un sitio estático que no necesita compilación. Para publicar tu propia copia en internet, sube la carpeta completa a cualquier servicio de alojamiento estático, como GitHub Pages, Cloudflare Pages o Netlify. Por favor, conserva los créditos al pie de la página: así lo pide la licencia CC BY-SA 4.0.

## Cómo se hizo

- **Palabras**: 600 de las 1,250 palabras de la TOEIC® Service List 1.2, elegidas porque se pueden dibujar.
- **Oraciones y definiciones**: escritas con ayuda de IA y comprobadas con un script. Cada oración contiene una sola palabra de la lista: la palabra objetivo.
- **Ilustraciones**: creadas con un modelo de IA de generación de imágenes, una por palabra, a partir de una escena descrita por escrito. Un revisor de IA comprobó cada una con una lista escrita de criterios: sin texto, sin logotipos, con la acción correcta y con el número correcto de manos. Se volvieron a generar 63. Además, quien mantiene el proyecto confirmó el resultado de la revisión de las primeras 235.
- **Pronunciación**: la transcripción en AFI del inglés estadounidense proviene del CMU Pronouncing Dictionary. El diccionario no tenía una forma adecuada para 73 palabras, y su transcripción la escribió una IA. El audio usa una voz sintética y se comprobó con reconocimiento de voz.
- **Traducciones**: escritas con IA; todavía no las han revisado hablantes nativos. Se agradecen las correcciones: [abre un issue](https://github.com/goodspeed2011/scenewords/issues).

Los detalles, y lo que todavía falta mejorar, están en [docs/pipeline.md](docs/pipeline.md) y [docs/quality.md](docs/quality.md).

## Licencia

| | |
| --- | --- |
| **Contenido** | Palabras, oraciones, definiciones, descripciones de escenas, ilustraciones y audio: [CC BY-SA 4.0](CONTENT_LICENSE.md) |
| **Código** | [MIT](LICENSE) |
| **Lista de palabras** | TOEIC® Service List 1.2, de Charles Browne y Brent Culligan, CC BY-SA 4.0 |
| **Ilustraciones y audio** | Generados con IA. Se licencian solo en la medida en que tengamos derechos sobre ellos. |
| **Transcripción fonética** | AFI, derivada en su mayoría del CMU Pronouncing Dictionary (licencia BSD) |

Para atribuir esta obra, escribe: Scenewords by Dictation Trainer, CC BY-SA 4.0, https://github.com/goodspeed2011/scenewords

---

<sub>TOEIC es una marca registrada de ETS. Este proyecto no está avalado ni aprobado por ETS.</sub>
