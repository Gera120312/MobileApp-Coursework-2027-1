# MobileApp-Coursework-2027-1

<a href="https://github.com/gabrielhuav"><img src="https://avatars.githubusercontent.com/u/71236850?v=4&amp;s=160" width="84" height="84" alt="GitHub profile photo of Gabriel Hurtado Avilés"></a>

**Course directed by [M. en C. Gabriel Hurtado Avilés](https://github.com/gabrielhuav)** · IPN · ESCOM

[![Español](.github/assets/espanol.svg)](README.es.md)

Course materials and student portfolio for **Native Mobile Application Development (DAMN)**, semester **2027-1**.

[Download course materials · Units I–V](material/README.md) or read the [course context](README/README.md). The student project portfolio and submissions remain separate.

[Activity 5 · Mac prompt for documenting the App Store release (Spanish)](README/ACTIVIDAD_05_MAC_APP_STORE.md).

[Activity 6 — Final project submission by fork](ACTIVITY_06.md) is for group **7CV4**. It is separate from Activity 5 (App Store) and Practice 10.

## Submit your projects

1. **Fork** this repository with your GitHub account and create a branch such as `entrega/your-username`.
2. Add your semester projects under `proyectos/your-username/project-name/`. Use the [project README template](plantillas/README_PROYECTO.md). Cite the original repository and commit if applicable, and preserve credits and license terms for team projects.
3. Open a pull request from your fork to `main` in this repository. **Write the title and description in English.** Include what you submitted, how to run or test it, and where to find the evidence. The [Spanish guide](.github/PULL_REQUEST_GUIDE.es.md) explains the fields without changing the submission language.
4. Submit the **pull request URL** in Classroom. Do not attach an archive or a Word/PDF report.

## Semester portfolio

**5 portfolios · 14 projects.** Expand a submission to see its projects. Each project page is in [proyectos](proyectos/), with one folder per GitHub account.

<details>
<summary><b>Chieloni</b> · Freedom Knight · Ritmo Descontrolado</summary>
<br>

| Project | What is submitted | Page |
|---|---|---|
| Freedom Knight | Story Mode prototype in Godot 4 · [PR #11](https://github.com/gabrielhuav/Freedom-Knight/pull/11) | [Open](proyectos/Chieloni/FreedomKnight/README.md) |
| Ritmo Descontrolado | Original 2D rhythm game in Godot 4; source code not yet published | [Open](proyectos/Chieloni/RitmoDescontrolado/README.md) |

<a href="https://youtu.be/Wf9zA7XW_Wg"><img src="https://i.ytimg.com/vi/Wf9zA7XW_Wg/mqdefault.jpg" width="200" loading="lazy" alt="Freedom Knight video"></a>
<a href="https://youtu.be/FkVBnXNqU3s"><img src="https://i.ytimg.com/vi/FkVBnXNqU3s/mqdefault.jpg" width="200" loading="lazy" alt="Ritmo Descontrolado video"></a>

</details>

<details>
<summary><b>Gera120312</b> · ⚔️ Freedom Knight · 🏫 POW · 🗼 Torre Pixel</summary>
<br>

**Individual work:** contributions to two team games and one game of my own, tested on a physical Android phone (OPPO CPH2791, Android 16).

### ⚔️ Freedom Knight — Story Mode, Shadow Guardian and inventory

**Godot team action game for Android** · [Repository](https://github.com/gabrielhuav/Freedom-Knight) · [Project page](proyectos/Gera120312/freedom-knight/README.md)

![Godot](https://img.shields.io/badge/Godot-4.6.3-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-shader-355570)
![Android](https://img.shields.io/badge/Android-Google%20Play-3DDC84?logo=android&logoColor=white)

A knight fights hordes across three chapters. I built two features that are now in `main`:

- 📖 **Story Mode** · [PR #10](https://github.com/gabrielhuav/Freedom-Knight/pull/10), merged through [PR #12](https://github.com/gabrielhuav/Freedom-Knight/pull/12): 3 chapters with dialogue, an intro cinematic and the ally Aldric.
- 👺 **New enemies and bosses:** animated goblins, Grukk, the Shadow Guardian and the dragon Ascuarión, who calls reinforcements at half health.
- 🪙 **Economy:** gold from every enemy, two shops and a potion bag.
- 🌋 **Fire map:** lava drawn with a custom shader (soft edges, glow and embers) and invisible walls around it.
- 👻 **Shadow Guardian and inventory** · [PR #6](https://github.com/gabrielhuav/Freedom-Knight/pull/6), merged through [PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2): a two-phase boss with a telegraphed shadow wave in Arcade and Boss Rush.
- 🎒 **Backpack:** 12 slots, enemy loot and 4 items with attack/defense bonuses, saved with the game.

| | | |
|:---:|:---:|:---:|
| <img src="proyectos/Gera120312/freedom-knight/docs/img/catalogo_lava.jpg" width="250" loading="lazy" alt="Freedom Knight fire map with shader lava"><br><sub>🌋 Chapter 3: shader lava</sub> | <img src="proyectos/Gera120312/freedom-knight/docs/img/catalogo_guardian.jpg" width="250" loading="lazy" alt="Freedom Knight Shadow Guardian"><br><sub>👻 Shadow Guardian</sub> | <img src="proyectos/Gera120312/freedom-knight/docs/img/catalogo_inventario.jpg" width="250" loading="lazy" alt="Freedom Knight backpack and equipment"><br><sub>🎒 Backpack and equipment</sub> |

<p align="center">
<a href="https://youtu.be/pWk3d_x1iHk"><img src="https://i.ytimg.com/vi/pWk3d_x1iHk/mqdefault.jpg" width="420" loading="lazy" alt="Freedom Knight narrated video"></a><br>
<sub>▶ Watch the narrated Freedom Knight video (12:13)</sub>
</p>

---

### 🏫 Politécnico Open World — HUD attack hint

**Kotlin Multiplatform team game** · [Repository](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · [Project page](proyectos/Gera120312/politecnico-open-world/README.md)

![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin&logoColor=white)
![KMP](https://img.shields.io/badge/Kotlin_Multiplatform-Android-7F52FF)
![Android](https://img.shields.io/badge/Android-API%2037-3DDC84?logo=android&logoColor=white)

A small fix tracked end to end, from issue to merge:

- 🐞 **Problem:** the story HUD said “hold Y”, but **B** attacks and Y opens the menu.
- ✅ **Fix:** corrected the Spanish and English strings · [PR #161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161).
- 🧪 **Quality:** fork issue, QA matrix, local build, tests and detekt, plus an approving review by @EsaulTellez.

<p align="center">
<img src="proyectos/Gera120312/politecnico-open-world/docs/img/portada.jpg" width="420" loading="lazy" alt="POW HUD now says press B to attack"><br>
<sub>✅ The HUD now says “press B to attack”</sub>
</p>

---

### 🗼 Torre Pixel — tilt-controlled platformer

**Individual Flutter + Flame game for Android** · [Repository](https://github.com/Gera120312/AplicacionesMoviles_ESCOM/tree/main/TorrePixel) · [Project page](proyectos/Gera120312/torre-pixel/README.md)

![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter&logoColor=white)
![Flame](https://img.shields.io/badge/Flame-1.38-FF6F00)
![Android](https://img.shields.io/badge/Android-16-3DDC84?logo=android&logoColor=white)

Climb a tower that reaches space by tilting the phone. Everything is mine:

- 📱 **Accelerometer control** with a low-pass filter and a dead zone.
- 🧱 **4 platform types:** grass, moving metal, breakable wood and springs.
- 🦇 **Rising difficulty:** bats from 150 m and a sky that turns from day to space.
- 🛍️ **Coin shop** with 7 skins, high score and haptics.
- 🎨 **Pixel art drawn in code**, with no image files. Full source code included.

| | | |
|:---:|:---:|:---:|
| <img src="proyectos/Gera120312/torre-pixel/docs/img/02_tienda.jpg" width="170" loading="lazy" alt="Torre Pixel skin shop"><br><sub>🛍️ Skin shop</sub> | <img src="proyectos/Gera120312/torre-pixel/docs/img/07_murcielago_resorte.jpg" width="170" loading="lazy" alt="Torre Pixel bat and spring"><br><sub>🦇 Bat and spring</sub> | <img src="proyectos/Gera120312/torre-pixel/docs/img/10_nuevo_record.jpg" width="170" loading="lazy" alt="Torre Pixel new high score"><br><sub>🏆 New high score</sub> |

<p align="center">
<a href="https://youtu.be/3xWv-lUZhpg"><img src="https://i.ytimg.com/vi/3xWv-lUZhpg/mqdefault.jpg" width="420" loading="lazy" alt="Torre Pixel narrated video"></a><br>
<sub>▶ Watch the narrated Torre Pixel video (2:34)</sub>
</p>

</details>

<details>
<summary><b>Javier-Gamez</b> · EduTycoon · Agenda IA</summary>
<br>

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://youtu.be/24CzgLC0EOA"><img src="https://i.ytimg.com/vi/24CzgLC0EOA/mqdefault.jpg" width="320" loading="lazy" alt="EduTycoon"></a>
      <br><b>EduTycoon</b>
      <br><sub>QA on a physical phone (CP-R12 to CP-R14) and AI-use declaration for the rival difficulty PR · Kotlin and libGDX</sub>
      <br><a href="https://github.com/gabrielhuav/EDU_Tycoon/pull/10">PR #10</a> · <a href="proyectos/Javier-Gamez/edu-tycoon/README.md">Open page</a> · <a href="https://youtu.be/24CzgLC0EOA">▶ Watch video</a>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://youtu.be/D8VQOgi1uKE"><img src="https://i.ytimg.com/vi/D8VQOgi1uKE/mqdefault.jpg" width="320" loading="lazy" alt="Agenda IA"></a>
      <br><b>Agenda IA</b>
      <br><sub>Agent tools to edit and delete notes, and pending reminders · Kotlin and Compose</sub>
      <br><a href="https://github.com/jesusGoliat/Agenda_AI/pull/7">PR #7</a> · <a href="https://github.com/jesusGoliat/Agenda_AI/pull/8">PR #8</a> · <a href="proyectos/Javier-Gamez/agenda-ia/README.md">Open page</a> · <a href="https://youtu.be/D8VQOgi1uKE">▶ Watch video</a>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>JulioCesarCaballero</b> · EduTycoon</summary>
<br>

| Project | What is submitted | Page |
|---|---|---|
| EduTycoon | Day/night cycle, decision events, purchase rule, autosave and CI (Kotlin and libGDX); 37 unit tests · [integrated PR #13](https://github.com/gabrielhuav/EDU_Tycoon/pull/13) | [Open](proyectos/JulioCesarCaballero/README.md) |

</details>

<details>
<summary><b>LEXI: Práctica Dual</b> · NyaSanchez · Angelricardotgc · GoldPanter21 · Lexi · POW</summary>
<br>

Team portfolio for **Lexi**, a native Android Spanish–English vocabulary game (Kotlin + Jetpack Compose, Room) in a Google Play closed test, plus each member's contributions to **Politécnico Open World**.

| Member | Project | What is submitted | Page |
|---|---|---|---|
| **NyaSanchez** | Lexi | Initial development: repository, Android project, navigation, first 30 bilingual entries, game engine, practice and result screens, Room persistence · direct board input [PR #10](https://github.com/NyaSanchez/lexi-android/pull/10) · Delivery 2 record [PR #15](https://github.com/NyaSanchez/lexi-android/pull/15) · vocabulary and accessibility audit [PR #19](https://github.com/NyaSanchez/lexi-android/pull/19) | [Open](proyectos/NyaSanchez/lexi-android/README.md) |
| | Politécnico Open World | Multimedia gallery (Android) [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) · unified Collectibles gallery with search and zoom viewer (KMP) [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) · 26 PR reviews | [Open](proyectos/NyaSanchez/PolitecnicoOpenWorld/README.md) |
| **Angelricardotgc** | Lexi | Vocabulary expanded to 100 words with practice resume [PR #2](https://github.com/NyaSanchez/lexi-android/pull/2) · CEFR level selector with 70 % unlock rule [PR #13](https://github.com/NyaSanchez/lexi-android/pull/13) · Review screen [PR #18](https://github.com/NyaSanchez/lexi-android/pull/18) · tester manual [PR #9](https://github.com/NyaSanchez/lexi-android/pull/9) | [Open](proyectos/Angelricardotgc/lexi-android/README.md) |
| | Politécnico Open World | Llorona victory sound [PR #173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) · Charro Negro voices [PR #188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) · QA reviews | [Open](proyectos/Angelricardotgc/politecnico-open-world/README.md) |
| **GoldPanter21** | Lexi | Daily goal and streak · onboarding tutorial [PR #14](https://github.com/NyaSanchez/lexi-android/pull/14) · selector-handle fix in [PR #10](https://github.com/NyaSanchez/lexi-android/pull/10) · contributors screen · privacy policy · Google Play closed-test releases 0.1.0 and 0.2.0 · QA reviews | [Open](proyectos/GoldPanter21/lexi/README.md) |
| | Politécnico Open World | Robot Estudiantx voices and subtitles [PR #169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169) · La Tzitzimime voices and subtitles [PR #183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) | [Open](proyectos/GoldPanter21/politecnico-open-world/README.md) |

Videos: [Lexi (Angelricardotgc)](https://youtu.be/zM1knQq__Vo) · [POW (Angelricardotgc)](https://youtu.be/FmPemoPHijw) · Lexi and POW demos in each member's `docs/` folder.

</details>

<details>
<summary><b>jesusGoliat</b> · 🎮 EduTycoon · 📅 Agenda IA</summary>
<br>

### 🎮 EduTycoon — Campus en ruta

**Kotlin + libGDX tycoon game for Android** · [Repository](https://github.com/jesusGoliat/EDU_Tycoon) · [Project page](proyectos/jesusGoliat/edutycoon/README.md)

![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?logo=kotlin&logoColor=white)
![libGDX](https://img.shields.io/badge/libGDX-1.14-E74A45)
![Android](https://img.shields.io/badge/Android-API%2021%2B-3DDC84?logo=android&logoColor=white)

A campus tycoon where an optional AI rival competes for students. My work:

- 🛒 **Purchase rule:** blocks purchases and upgrades above the available balance, with unit tests and the team CI.
- 🤖 **AI rival institute:** student market-share model, gdx-ai state machine, HUD, Room migration and tests.
- 🎚️ **Difficulty and intelligence panel:** Easy/Normal/Hard profiles, next-decision panel, action log and balance simulator.
- 🧪 **Quality:** 139 unit tests and QA on physical Android devices.

| | | |
|:---:|:---:|:---:|
| <img src="proyectos/jesusGoliat/edutycoon/docs/img/edutycoon-victoria.png" width="250" loading="lazy" alt="EduTycoon victory"><br><sub>🏆 Victory</sub> | <img src="proyectos/jesusGoliat/edutycoon/docs/img/edutycoon-panel-rival.png" width="250" loading="lazy" alt="EduTycoon rival panel"><br><sub>🤖 Rival intelligence panel</sub> | <img src="proyectos/jesusGoliat/edutycoon/docs/img/edutycoon-estadisticas.png" width="250" loading="lazy" alt="EduTycoon market share"><br><sub>📊 Market share</sub> |

<p align="center">
<a href="https://youtu.be/m8nJje0Y58o"><img src="https://i.ytimg.com/vi/m8nJje0Y58o/mqdefault.jpg" width="420" loading="lazy" alt="EduTycoon video demo"></a><br>
<sub>▶ Watch the EduTycoon demo</sub>
</p>

---

### 📅 Agenda IA — Asistente de agenda con IA

**Native Android assistant with OpenAI function calling** · [Repository](https://github.com/jesusGoliat/Agenda_AI) · [Project page](proyectos/jesusGoliat/agenda-ia/README.md)

![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLite-3DDC84?logo=android&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)

One instruction or voice command becomes real actions on the phone. My work:

- 🧠 **Agent:** OpenAI `gpt-4o-mini` with function calling, a visible plan and a single confirmation.
- 📅 **Phone actions:** calendar events, alarms, reminders, notes, history, voice dictation and read-aloud.
- 💰 **Cost control:** offline mock mode, token and spending caps, and the API cost shown in the UI.
- 🧪 **Quality:** 56 agent tests, a test plan and setup documentation.

| | | |
|:---:|:---:|:---:|
| <img src="proyectos/jesusGoliat/agenda-ia/docs/img/agenda-plan.png" width="170" loading="lazy" alt="Agenda IA plan"><br><sub>✅ One-confirmation plan</sub> | <img src="proyectos/jesusGoliat/agenda-ia/docs/img/agenda-recordatorio.png" width="170" loading="lazy" alt="Agenda IA reminder"><br><sub>⏰ Reminder</sub> | <img src="proyectos/jesusGoliat/agenda-ia/docs/img/agenda-historial.png" width="170" loading="lazy" alt="Agenda IA history"><br><sub>🕘 Agent history</sub> |

<p align="center">
<a href="https://www.youtube.com/watch?v=wlpjtbnskVs"><img src="https://i.ytimg.com/vi/wlpjtbnskVs/mqdefault.jpg" width="420" loading="lazy" alt="Agenda IA video demo"></a><br>
<sub>▶ Watch the Agenda IA demo</sub>
</p>

</details>

## Course repositories and student portfolios

| Course or resource | Public repositories |
|---|---|
| Native Mobile Application Development (IPN · ESCOM) | [2026-1 portfolio](https://github.com/gabrielhuav/MobileApp-Coursework-2026-1) |
| Databases (IPN · ESCOM) | [2026-1](https://github.com/gabrielhuav/DB-Coursework-2026-1), [2026-2](https://github.com/gabrielhuav/DB-Coursework-2026-2), and [2027-1](https://github.com/gabrielhuav/DB-Coursework-2027-1) |
| Computational Theory (IPN · ESCOM) | [2027-1 portfolio](https://github.com/gabrielhuav/TC-Coursework-2027-1-) |

These links are references. Activity 6 is for **your DAMN 2027-1 projects**.
