- All in-class notes are [here](https://docs.google.com/document/d/10D0VTNbmZrBQ71ymiH7Oz0us4tnvKmF8GuONDTJFFoQ/edit?tab=t.0)
- [Submit your assignments using this form](https://docs.google.com/forms/d/e/1FAIpQLScGqB0cqCAFKWgXMTIzJGxWQqRigSXid_uzSTo3JzcAmEYDVA/viewform?usp=dialog). 
- You can see your peers' work on [this spreadsheet](https://docs.google.com/spreadsheets/d/1um_KkSvezwi04d3NRpEXIp4NK2B9Ki5jdLMJk1xiP80/edit?resourcekey#gid=196398129) 
- [Sign up for office hours here](https://calendar.google.com/calendar/u/0/appointments/schedules/AcZssZ3ta2a4u-gElsSrutc42qq-OKV9FO41M19nl6rRjit-0b9huzFI_nlm-4mCxmeqxXQsAzpEFbOX?gv=true)

# Week 9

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

# Week 8
 
* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1U-mxwRERxrbrw7G1hxuKcwdF6fjC0sxd/edit?tab=t.0).
   - Work in pairs. Due in 2 weeks. Create and/or manipulate an image or video to create an alternative to the reality depicted in the source image. We will look at it/watch it for 1 minute, 2 times in class.
   - Consult resources from syllabus for inspiration. [Pixels Week 1](https://github.com/ITPNYU/ICM-2026-Media/blob/master/weeks/01_pixels.md) | [Pixels Week 2](https://github.com/ITPNYU/ICM-2025-Media/blob/master/weeks/02_pixels.md)

* READ AND WATCH:
   * [Why isn't the sky blue? and other questions about how we see(?) or construct color.](https://radiolab.org/episodes/211119-colors)
        * Start at 48:00 for "Why isn't the sky blue?" However the entire show is pretty interesting.
        * **OPTIONAL** [What would it mean to see a new color?](https://drive.google.com/file/d/1W8JGLUTbQF3G6XTS5x1tj6Kf0JzEUYbz/view?usp=sharing)
   * [Computational Color](http://printingcode.runemadsen.com/lecture-color/) (Don't worry about Rune.js example code.) | [Accompanying code examples written in p5.js](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
   * [Introduction to Neural Networks and Pixel Analysis](https://www.youtube.com/watch?v=aircAruvnKk) (20 minutes, but be prepared to spend an hour. Don't try to watch on 2x speed.)