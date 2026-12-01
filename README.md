# 🌲 Villa Bruma — RPG con Groq

Un RPG sencillo para navegador: explora un pueblo, habla con sus personajes y
completa la misión de las 3 gemas de luz. Cada personaje tiene su propia
personalidad, impulsada por la API de **Groq** (modelo `openai/gpt-oss-120b`,
con respaldo en `openai/gpt-oss-20b`).

Todo el juego vive en un solo archivo: **`index.html`**. No hay servidor: la
clave de Groq se guarda **solo en el navegador** (localStorage) y las llamadas
a la API se hacen directamente desde el navegador.

## ▶️ Jugar

1. Abre `index.html` (o la página publicada en GitHub Pages).
2. Pega tu clave de Groq (gratis en https://console.groq.com/keys) y pulsa
   **«Probar clave y jugar»**. También puedes jugar **sin IA**, con respuestas
   fijas por personaje.
3. Muévete con **WASD o flechas** (en móvil, con el pad en pantalla).
4. Acércate a un personaje y pulsa **E** (o el botón «Hablar») para charlar.
5. Encuentra las **3 gemas de luz** (cerca del estanque, detrás del gran
   roble y en el borde del bosque) y vuelve con **Elda** para ganar.

El progreso (posición, gemas, monedas, pociones y charlas) se guarda solo en
tu navegador.

## 🧑‍🤝‍🧑 Personajes

| Personaje | Rol | Pista que da |
|---|---|---|
| Elda | Anciana sabia | Da la misión y marca las 3 zonas de las gemas |
| Bram | Herrero | Vio un brillo cerca del estanque |
| Lira | Mercader | Vende pociones (5 monedas) y señala a Pipo |
| Tobías | Guardia | Advierte del borde del bosque |
| Pipo | Niño | Esconde su «tesoro» detrás del gran roble |

## ➕ Añadir un personaje

En `index.html`, agrega un objeto al arreglo `PERSONAJES`:

```js
{
  id: 'nuevo', nombre: 'Nombre', rol: 'Su rol en el pueblo',
  color: '#ff5722', x: 300, y: 300,
  descripcion: 'Cómo es: carácter, forma de hablar, manías.',
  pista: 'Qué sabe del mundo o de la misión.',
  saludo: 'Lo primero que dice al hablar.',
  respuestas: ['Respuesta fija 1', 'Respuesta fija 2', 'Respuesta fija 3']
}
```

La `descripcion` y la `pista` forman el prompt del sistema que recibe Groq,
así que ahí vive su personalidad. Las `respuestas` solo se usan en el modo
sin IA o si Groq falla.

## 🚀 Publicar en GitHub Pages

1. Crea un repositorio público vacío (por ejemplo `rpg-groq`).
2. Sube `index.html` y este `README.md` a la rama `main`.
3. En **Settings → Pages → Branch: main / (root)** y guarda.
4. Tu juego queda en `https://TU_USUARIO.github.io/rpg-groq/`.

## ⚠️ Límites honestos

- El video no aplica aquí: todo es canvas + DOM, sin archivos de video.
- Las llamadas a Groq no se probaron en vivo desde este entorno (no había
  clave disponible); el código usa la API OpenAI-compatible de Groq y
  reintenta una vez con `gpt-oss-20b` si `gpt-oss-120b` falla.
- Sin clave, el juego funciona con respuestas fijas por personaje.
- No hay combate: es un RPG de exploración, charla y recolección.
