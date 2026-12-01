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

Cada personaje tiene su personalidad visible: en el botón **«👥 Personajes»**
ves sus rasgos (por ejemplo, Elda: sabia, pausada, refranes) y lo que está
haciendo en ese momento. Esos mismos rasgos aparecen arriba del chat cuando
hablas con ellos.

| Personaje | Rol | Rasgos | Pista que da |
|---|---|---|---|
| Elda | Anciana sabia | Sabia, pausada, refranes, protectora | Da la misión y marca las 3 zonas de las gemas |
| Bram | Herrero | Ruidoso, directo, orgulloso | Vio un brillo cerca del estanque |
| Lira | Mercader | Astuta, regateadora, simpática | Vende pociones (5 monedas) y señala a Pipo |
| Tobías | Guardia | Serio, vigilante, leal | Advierte del borde del bosque |
| Pipo | Niño | Curioso, travieso, sueña despierto | Esconde su «tesoro» detrás del gran roble |

## 🚶 El pueblo vive solo: movimiento y charlas con Groq

Los personajes ya no están quietos esperando:

- **Movimiento con IA:** cada 30 segundos Groq decide a dónde va cada uno
  (plaza, estanque, gran roble, fragua, tienda, casa de Elda, borde del
  bosque) y qué hace allí, según su personalidad. El botón
  **«🎲 Que decida Groq»** fuerza una decisión inmediata y
  **«🚶 Movimiento IA»** lo enciende o apaga. Sin clave de Groq, se mueven a
  destinos aleatorios.
- **Charlas entre ellos:** cuando dos personajes se encuentran, Groq escribe
  un intercambio corto entre ellos (3 turnos) con su personalidad. Se ve en
  burbujas sobre el pueblo y queda registrado en **«Charlas del pueblo»** en
  el panel lateral. Sin IA, usan sus respuestas fijas.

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

## 🏘️ Modo Civilización (`civilizacion.html`)

El mismo pueblo, visto desde arriba, viviendo solo. Es un juego aparte
dentro del mismo repositorio:

- **Vista aérea grande** (mundo de 1600×1200, con zoom y cámara que se
  arrastra) y **más habitantes**: empieza con 12 y puede crecer hasta 45.
- **Se enamoran:** dos adultos solteros que pasan tiempo juntos (mejor junto
  a la fogata) forman pareja; Groq escribe la crónica del romance.
- **Tienen hijos:** las parejas con casa tienen bebés, que crecen hasta ser
  adultos. Groq les pone nombre y escribe su nacimiento en la crónica.
- **Pueden morir:** de viejos o de hambre, con lápida en el mapa y entrada
  en la crónica. Si el pueblo se extingue, hay que fundarlo de nuevo.
- **Tú colocas cosas:** 🌾 comida (5🪙), 🌳 árbol frutal (10🪙), 🏠 casa
  (30🪙), 🔥 fogata (15🪙) y 💐 flores (3🪙). La comida mantiene viva a la
  gente; sin casa, las parejas no tienen hijos. Cada adulto aporta 2🪙 al día.
- **Crónica del pueblo:** cada romance, nacimiento y muerte queda registrado,
  con Groq escribiendo las entradas si hay clave.
- El progreso del pueblo se guarda solo en tu navegador y usa la misma clave
  de Groq que el RPG.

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
