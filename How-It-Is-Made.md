[Games](Home) / How It Is Made

# How it is made

The games are a showcase of building a game from idea to public release with AI tools, on an ordinary laptop with no dedicated graphics card.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b1-made-painting.jpg" alt="1. The painting" width="230"><br><b>1. The painting</b><br><sub>Painted by an image model on the laptop.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b1-made-cutout.png" alt="2. The cut-out" width="230"><br><b>2. The cut-out</b><br><sub>A script cuts the figure out of its background.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b1-made-models.jpg" alt="3. In the game" width="230"><br><b>3. In the game</b><br><sub>The 3D models made from the paintings, in a battle.</sub></td>
  </tr>
</table>

## From idea to play link

One person gives the direction. AI tools do the rest, and every step is reviewed.

```mermaid
flowchart LR
    A[My idea and direction] --> B[Claude Code<br>research, design, game code]
    B --> C[Clickable sample]
    C -->|I review and decide| B
    B --> D[Prompts for each picture]
    D --> E[FLUX.3 Klein on my laptop<br>built-in Intel graphics, OpenVINO]
    E --> F[Cut-out script]
    F --> G[The game<br>one HTML page]
    H[Free CC0 sound packs] --> G
    G --> I[GitHub Pages<br>play by link]
```

## The parts

The same tools and the same laptop make every book. No cloud service, no paid image service.

| Part | How |
|---|---|
| **Direction** | Mine. I choose the style, reject what looks wrong and approve each sample before the next step. |
| **Design and code** | [Claude Code](https://claude.com/claude-code) as the coding agent. It writes the game and tests it in a real browser. The game code is shared by the books. |
| **Art** | Every picture is painted by the FLUX.3 Klein image model on the laptop, through [FastSD CPU](https://github.com/rupeshs/fastsdcpu) and OpenVINO. On the built-in Intel Arc graphics a full-size picture takes under a minute. |
| **Sound** | Recorded effects and orchestral music from public-domain (CC0) packs, matched to each move. Each land of Book Two has its own tune. |
| **Voices** | Every line is spoken by the [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) voice model on the laptop, one voice for each character: 733 voice files in Book One, 2,873 in Book Two, 4,292 in Book Three. |
| **Living clips** | Short looping clips behind the big story moments, made from the paintings with [LTX-Video](https://huggingface.co/Lightricks/LTX-Video): 9 in Book One, 12 in Book Two, 13 in Book Three. |
| **3D characters** | Heroes, townsfolk and monsters are turned from paintings into 3D models with [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2), then slimmed, coloured from the painting and given a skeleton in code. [three.js](https://threejs.org/) draws them. Book Three has 123 models, and every one of its characters is a 3D model. The models are saved small: the colour picture inside each one is kept as a JPEG, with the same shape and the same look. |
| **Hero stories** | One small engine for the chapters, the same in every book. Each evolved hero has two 3D models, one for battle and one for walking. Every person and monster of the chapters has a painting and a 3D model. |
| **The dragon's learner** | Plain JavaScript written for the game, in [`js/b2/dragontrain.js`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two/blob/main/js/b2/dragontrain.js). It counts what it saw on the cards and guesses from those counts. No AI service is called while you play. Book Three has the same learner, and the Sky Charts beside it, in [`js/b3/skycharts.js`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Three/blob/main/js/b3/skycharts.js). |
| **Technology** | One HTML page with plain JavaScript and a canvas, plus three.js for the 3D layer. No game engine, no framework, no build step. |

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b1-town.jpg" alt="A town in 3D, built from paintings." width="100%"><br><sub>A town in 3D, built from paintings.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b2-battle.jpg" alt="3D heroes and monsters in a battle of Book Two." width="100%"><br><sub>3D heroes and monsters in a battle of Book Two.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b2-worldmap.jpg" alt="The painted world map of Book Two." width="100%"><br><sub>The painted world map of Book Two.</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b3-town.jpg" alt="Kai and Lyra in Kitesend, a town of Book Three." width="100%"><br><sub>Kai and Lyra in Kitesend, a town of Book Three.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b3-battle.jpg" alt="Seven heroes in Book Three: three fight, four wait in reserve." width="100%"><br><sub>Seven heroes in Book Three: three fight, four wait in reserve.</sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Games/main/docs/b3-map-world.jpg" alt="The painted world map of Book Three." width="100%"><br><sub>The painted world map of Book Three.</sub></td>
  </tr>
</table>

## How it is checked

Each book has its own test tools, in its `tools/` folder.

- **A robot player** plays each book from the first scene to the ending, with the hero chapters.
- **A full play check** runs 52 parts in Book One, 172 in Book Two and 272 lines in Book Three.
- **A layout tour** visits every screen and looks for text that overlaps or is cut off.
- **Every voice file** is listened to by a Whisper speech model on the laptop and compared with the script.
- **Travel between the books** has its own test of 112 checks in each book, run with the three books side by side. The dragon's learner and the Sky Charts have their own tests too.
- **Each picture, clip and model** is looked at before it goes in.

## In the open

The prompts, the scripts and the sources are in the repositories.

- Book One: [`tools/`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-One/tree/main/tools) · [CREDITS.md](https://github.com/jeffrey2leong/Eclipse-Saga-Book-One/blob/main/CREDITS.md) · [How it was made with AI](https://github.com/jeffrey2leong/Eclipse-Saga-Book-One#how-it-was-made-with-ai)
- Book Two: [`tools/`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two/tree/main/tools) · [CREDITS.md](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two/blob/main/CREDITS.md) · [How it was made with AI](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two#how-it-was-made-with-ai)
- Book Three: [`tools/`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Three/tree/main/tools) · [CREDITS.md](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Three/blob/main/CREDITS.md) · [How it was made with AI](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Three#how-it-was-made-with-ai)
- The hero chapters: [`js/stories1.js`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-One/blob/main/js/stories1.js), [`js/b2/stories2.js`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Two/blob/main/js/b2/stories2.js) and [`js/b3/stories3_chapters.js`](https://github.com/jeffrey2leong/Eclipse-Saga-Book-Three/blob/main/js/b3/stories3_chapters.js)

---

**About:** **How It Is Made** · [Roadmap](Roadmap) · [About the Author](About-the-Author)
