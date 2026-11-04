# Week 9

* RESOURCES FROM CLASS:
   - [Pixels Part 2: Color](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/02_pixels.md)
   - [push() pop()](https://editor.p5js.org/icm4.0/sketches/Ry2caYVmD)
   - [2D v 1D Pixelation](https://editor.p5js.org/icm4.0/sketches/c9f-jby_c)
   - [Mirror](https://editor.p5js.org/icm4.0/sketches/wP4mP8Ij4)
   - [Slit-scan](https://editor.p5js.org/icm4.0/sketches/zCLTiQ4su)
   - [Slit-scan video](https://editor.p5js.org/icm4.0/sketches/Cx6rvfvQD) <-- Using p5 v.1
   - [Time Delay: Caching video frames](https://editor.p5js.org/icm4.0/sketches/C7ojb8xqQ)
   - [createVideo(): Loading video file](https://editor.p5js.org/icm4.0/sketches/BFgBA8oI4)
   - [Color Theory Examples](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
   - Rothko's Cat: [p5 v2 code](https://editor.p5js.org/icm4.0/sketches/QhaSfqTDZ) || [p5 v1 code](https://editor.p5js.org/icm4.0/sketches/dGiRlKA72) <-- Use p5 v1 version by duplicating it into your p5 account.

* DO:
   - Work in pairs. Due next week. Manipulate an image or video **at the pixel level*** to create an alternative reality to the one depicted in the original image. No sound. The image should change over the course of the minute. What is revealed? What is obscured? Use the properties of color to focus our attention. 
   - Demo your experience in class:
      - If you use `noise()` or `random()`, use `noiseSeed(0)` and `randomSeed(0)` so you generate the same series of numbers each time you run the sketch.
      - If the change happens through user interaction, plan out the interaction ahead of time so the change is both intentional and repeatable. We will experience each project 2x.
      - Use the p5 editor's _**fullscreen**_ link to show your project fullscreen. You can access it through the File >> Share menu.
      - Use `createCanvas(windowWidth, windowHeight);`
      - Position and size screen elements in relation to the canvas width and height.
      - If your image is not big enough to fill the entire screen, be mindful about the color you select for the canvas.
      - Look at Rothko's Cat for [v2 code](https://editor.p5js.org/icm4.0/sketches/QhaSfqTDZ) || [v1 code](https://editor.p5js.org/icm4.0/sketches/dGiRlKA72)
   - Create a blog post documenting your process. Address / include the following:
      - How did you work together? What did each of you do independently? What did you do together? There should be some of both.
      - Sit together with your partner and work through each of the [Color Theory](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color) examples. Identify 2-3 things you noticed that might be interesting to explore.
      - Iterate on your algorithm at least 3 times. Each time, write down what you changed and how it affected the output. Pick one iteration to post below.
      - Watch your project at least 3 times with a timer. Each time, write down everything you notice along with a timestamp in seconds. 
      - Compile your iterations + observations on [this spreadsheet](https://docs.google.com/spreadsheets/d/1o4YcSt98CefN4UZBu_bLAU0_9NIqUUUhP6sWBALL5BU/edit?usp=sharing).
      - Include references to other projects that inspired or deal with similar ideas as your piece.
   - Consult resources from syllabus for inspiration. [Pixels Week 1](https://github.com/ITPNYU/ICM-2025-Media/blob/master/weeks/01_pixels.md) | [Pixels Week 2](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/02_pixels.md)

* READ AND WATCH:
   * [Sound Videos](https://thecodingtrain.com/tracks/sound/sound/1-loading-and-playing) Focus on: Loading + Playing, Timing, Jumps + Cues, Amplitude Analysis, Mic Input, Sound Viz | [Code](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js_sound)
      * Beware: loadSound() now works differently in p5 v2.0 using async/await instead of preload() | See [documentation].(https://p5js.org/reference/p5/loadSound/)
   *  Chapter 13 through Ex. 13.3 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) - [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728)
   * [More sound stuff](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/03_sound.md)

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch: Code](Link to Code), [Title of Sketch: Fullscreen](Link to Fullscreen)
   * Yuyuan& Hanna -- [Group Blog](https://app.notion.com/p/Week9-Pixel-40733caa0afd806683c8f9ffd77695fe?source=copy_link), [Flower](https://editor.p5js.org/zw3122/sketches/11N7l7FQN), [Flower](https://editor.p5js.org/zw3122/full/11N7l7FQN)
   * Kate & Yulan - [Kate's blog](https://app.notion.com/p/kateju/Color-assignment-40a3d290f794801495d5e2b4d35075c8?source=copy_link), [Neon Cat](https://editor.p5js.org/kakateju/sketches/E-7AgchFB), [Fullscreen](https://editor.p5js.org/kakateju/full/E-7AgchFB)
  * Doha& Elie - [Blog],(https://app.notion.com/p/W9_ICM_The-Illusion-of-Choice-in-Consumer-Culture-40e2ecda6110806986d8ce1a35bef35d?source=copy_link),[The Illusion of Choice in Consumer Culture],(https://editor.p5js.org/es7211/full/EOwYc7qWW), [Code],(https://editor.p5js.org/es7211/sketches/EOwYc7qWW)


***

# Week 8
* RESOURCES FROM CLASS:
   - [Cat](https://drive.google.com/file/d/1usJswZ21bim58dewVrh1WOF3q_fDI99p/view?usp=sharing)
   - [Pixels Part 1](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/01_pixels.md) | [Cheatsheet](https://docs.google.com/document/d/1xDKKYGmtY-IrgqN-FEIOnktDSXYflylJ/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true)
   - [All the ways to work with images](https://editor.p5js.org/icm4.0/sketches/_PURMKMsH)
   - [Pixelated cat with get(x,y)](https://editor.p5js.org/icm4.0/sketches/6cDiQM6mV)
   - [Converting x,y to i](https://editor.p5js.org/icm4.0/sketches/UkFZnKDee3)
   - [Slow pixelated video mirror with get()](https://editor.p5js.org/icm4.0/sketches/OGSIfgFgy) | [Faster version with pixels[] array](https://editor.p5js.org/icm4.0/sketches/ZsjXSIVi0)
   - [HSB background](https://editor.p5js.org/icm4.0/sketches/HyqN7eujX)  | [color functions](https://editor.p5js.org/icm4.0/sketches/gIO1MKZW6)
 
* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1ZuWfgZkUdPi-S4ibAzo5Mtncn_xuYz2E/edit?usp=sharing&ouid=109387785994057335338&rtpof=true&sd=true).
   - Work in pairs. Due in 2 weeks. Create and/or manipulate an image or video to create an alternative to the reality depicted in the source image. We will look at it/watch it for 1 minute, 2 times in class.
   - Consult resources from syllabus for inspiration. [Pixels Week 1](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/01_pixels.md) | [Pixels Week 2](https://github.com/ITPNYU/ICM-2025-Media/blob/master/weeks/02_pixels.md)

* READ AND WATCH:
   * [Why isn't the sky blue? and other questions about how we see(?) or construct color.](https://radiolab.org/episodes/211119-colors)
        * Start at 48:00 for "Why isn't the sky blue?" However the entire show is pretty interesting.
        * **OPTIONAL** [What would it mean to see a new color?](https://drive.google.com/file/d/1W8JGLUTbQF3G6XTS5x1tj6Kf0JzEUYbz/view?usp=sharing)
   * [Computational Color](http://printingcode.runemadsen.com/lecture-color/) (Don't worry about Rune.js example code.) | [Accompanying code examples written in p5.js](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
   * [Introduction to Neural Networks and Pixel Analysis](https://www.youtube.com/watch?v=aircAruvnKk) (20 minutes, but be prepared to spend an hour. Don't try to watch on 2x speed.)
