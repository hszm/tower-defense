# Várvédők — Castle Defenders

A medieval tower defence game that runs in the browser. It is a single HTML file with no build step and no dependencies.

**▶ Play online: https://hszm.github.io/tower-defense/**

The Black Prince marches on the castle in fifteen waves: bandits, mercenaries, mounted raiders, armoured knights, battering rams and, at the end, the Prince himself. Build towers along the road, upgrade them, and don't let the walls fall.

![Gameplay (English)](screenshots/gameplay-en.png)

*[Magyar leírás lent ↓](#magyarul)*

## Playing

Open `index.html` in any modern browser. Nothing needs to be installed. The fonts load from Google Fonts; without a network connection the game falls back to system fonts.

The game also runs from any static host, such as GitHub Pages.

## Features

- **20 maps** across summer, autumn and winter, with rivers, bridges, ponds, forests and rocky passes. The later maps get progressively harder.
- **4 difficulty levels**: Easy, Normal, Hard and Legendary. Each one multiplies the enemies' hit points.
- **Two editions**, chosen on the start screen:
  - **Basic edition**: four towers, simple and quick to grasp.
  - **Extended edition**: eight defences, including traps placed on the road itself.
- **6 languages**, switched with the flag buttons: English, Hungarian, German, French, Italian and Spanish. The choice is remembered.
- **Records** per map, difficulty and edition, kept in the browser (localStorage).
- **Works on desktop and on phones.** It supports mouse, keyboard and touch.

![Start screen (English)](screenshots/start-en.png)

## Defences

| Defence | Edition | What it does |
|---|---|---|
| Archer Tower | Basic | Cheap and fast, single target; armour reduces its damage a lot |
| Crossbow Bastion | Basic | Heavy bolts that pierce armour; slow but long range |
| Catapult | Basic | Splash damage around the impact; cannot fire at close range |
| Tar Cauldron | Basic | Pours tar on the road: burns, ignores armour, slows everyone on the slick |
| Banner Tower | Extended | Does not shoot; makes nearby towers fire faster |
| Ballista | Extended | A spear that skewers every enemy along a straight line |
| Stake Wall | Extended | Placed on the road; wounds and slows, wears down, can be repaired |
| Bear Trap | Extended | Placed on the road; holds the first enemy, then rearms itself |

Every defence has three levels. Towers can be sold, and you can set their targeting to first, strongest or closest. Trees and rocks can be cleared for gold to make room.

## Controls

| Key | Action |
|---|---|
| `1`–`8` | Choose a defence to build |
| Click / tap | Build, or select a tower |
| Shift + click | Build several in a row |
| `Enter` | Start the next wave (starting early gives bonus gold) |
| `Space` | Pause; you can build while paused |
| `U` | Upgrade the selected tower |
| `F` | Change game speed (1×, 2×, 3×) |
| `Esc` / right click | Cancel |

On touch screens, tap a tile once to preview, then tap it again to build.

![Gameplay (German)](screenshots/gameplay-de.png)

## Technical notes

- Plain HTML, CSS and JavaScript in one file (`index.html`), drawn on a 2D canvas.
- All graphics are drawn in code and the sound effects are synthesised with the Web Audio API. There are no image or audio files.
- The interface language defaults to English. When the file is opened from the local disk it starts in Hungarian.

---

## Magyarul

**Várvédők**: középkori toronyvédelmi játék, amely böngészőben fut. Egyetlen HTML-fájl, nem kell telepíteni vagy fordítani.

A Fekete Herceg serege tizenöt hullámban vonul Bércvár ellen: útonállók, zsoldosok, lovas portyázók, páncélos lovagok, faltörő kosok, a végén pedig maga a Herceg. Építs tornyokat az út mentén, fejleszd őket, és ne engedd, hogy a várfal leomoljon.

![Kezdőképernyő (magyar)](screenshots/start-hu.png)

### Indítás

Online játék: **https://hszm.github.io/tower-defense/** (angolul indul, a magyar zászlóval átváltható).

Letöltve elég megnyitni az `index.html` fájlt egy böngészőben. Helyi fájlként megnyitva a játék magyarul indul.

### Mit tud?

- **20 pálya** nyári, őszi és téli tájon, folyókkal, hidakkal, tavakkal, erdőkkel és sziklás hágókkal.
- **4 nehézségi szint**: Könnyű, Normál, Nehéz és Legendás.
- **Két kiadás**:
  - **Alapkiadás**: négy torony.
  - **Bővített kiadás**: nyolc védőeszköz. Új benne a zászlós őrtorony és a ballista, valamint az útra rakható karósor és medvecsapda.
- **6 nyelv**, zászlós gombokkal váltható: angol, magyar, német, francia, olasz és spanyol.
- **Rekordok** pályánként, szintenként és kiadásonként.
- **Asztali gépen és telefonon is játszható.**

### Irányítás

`1`–`8` építés · `Szóköz` szünet · `Enter` hullám indítása · `U` fejlesztés · `F` tempó · `Esc` mégse

---

Szabolcs Horvath
