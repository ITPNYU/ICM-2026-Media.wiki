- All in-class notes are [here](https://docs.google.com/document/d/10D0VTNbmZrBQ71ymiH7Oz0us4tnvKmF8GuONDTJFFoQ/edit?tab=t.0)
- [Submit your assignments using this form](https://docs.google.com/forms/d/e/1FAIpQLScGqB0cqCAFKWgXMTIzJGxWQqRigSXid_uzSTo3JzcAmEYDVA/viewform?usp=dialog). 
- You can see your peers' work on [this spreadsheet](https://docs.google.com/spreadsheets/d/1um_KkSvezwi04d3NRpEXIp4NK2B9Ki5jdLMJk1xiP80/edit?resourcekey#gid=196398129) 
- [Sign up for office hours here](https://calendar.google.com/calendar/u/0/appointments/schedules/AcZssZ3ta2a4u-gElsSrutc42qq-OKV9FO41M19nl6rRjit-0b9huzFI_nlm-4mCxmeqxXQsAzpEFbOX?gv=true)

## Week 13
* DO: 
   - Go deeper.
   - Take a project (you can use an existing one) and make 5 changes in class that change the output in ways that are interesting to you. Be prepared to talk about why / how they are interesting to you.
   - Code changes should be small enough that you can make them in class by typing them out by hand.
   - Your changes should include both changes to data + changes to logic. 
   - Notes should be handwritten.
   - Post your change logs on [this spreadsheet](https://docs.google.com/spreadsheets/d/1pGEGELuszMmn2VbTBKhdaiAWNX7zW6XzLG3sCJz8exc/edit?gid=0#gid=0).

## Week 12
* READ AND WATCH:
   - Before you read: Spend some time looking at the [Random Word Scramble](https://editor.p5js.org/icm4.0/sketches/cgHx2OeKd) and try and formulate your own theory about how to improve the algorithm to be better at generating "sensical" sequences of words.
   - Read [Machines Beat Humans on a Reading Test. But Do They Understand?](https://docs.google.com/document/d/1WF1rGVh9t6jCggUFQTteHmirTyC9Mp_6ZT8v11VmlbI/edit?usp=sharing)
      * What does it mean to understand something?
         * Highlight 1 thing you understand.
         * And 1 thing you don't understand. 
         * Don't repeat what others have highlighted.
   - Optional: [What is a transformer?](https://medium.com/@b.terryjack/deep-learning-the-transformer-9ae5e9c5a190)

   - Watch [Teachable Machine: Image Classification](https://www.youtube.com/watch?v=kwcillcWOg0)
   - Extra: [More ml5 Examples](https://editor.p5js.org/ml5/collections/pUzWMkdmE) | [Documentation](https://github.com/ml5js/ml5-next-gen/blob/main/documentation.md)

* DO:
   - [Complete this Worksheet](https://docs.google.com/document/d/1YbUgVBIT_CVx_N-rxitnbN0Ebgxo-7lE/edit)
   - Start gathering questions, code samples and source material (images, sounds, colors, text) for your final project. 

## Week 11
* DO:
   - Work in pairs. Due next week. Build a 60s algorithmic sound composition. No visuals. Just sound. 
      - You can use samples, looping and interaction, but be sure to incorporate an algorithmic component to your composition. 
      - If you use `noise()` or `random()`, use `noiseSeed(0)` and `randomSeed(0)` so you generate the same series of numbers each time you run the sketch.
      - If the change happens through user interaction, plan out the interaction ahead of time so the change is both intentional and repeatable. We will experience each project 2x.
   - Ideas for what you could do. Go deep on 1 or layer them.
      - Design an algorithm to generate a melody. Use an existing scale or build the melody using your own scale with custom pitch ratios: [More about scales.](https://en.wikipedia.org/wiki/Scale_(music)) Amplify it with harmonies.
      - Design an algorithm to generate a rhythm.
      - Synthesize sound to play with **timbre** like in [this project](https://editor.p5js.org/nasif-co/sketches/QRYdhD3cB) from 2024. Design a set of frequencies with the oscillator and/or make use of [p5 Sound's post-processing features](https://p5js.org/reference/#/libraries/p5.sound): Delay, Filter, Reverb, Convolver etc.
      - Record bits of spoken word and loop them to create music. See [SoundRecorder() Looper](https://editor.p5js.org/icm4.0/sketches/FSIOKFpR4)
      - Use sound samples and [manipulate their playback rate](https://editor.p5js.org/icm4.0/sketches/mwnxfxQe5w) to control pitch instead of the oscillator.
      - **DON'T DJ** If you use sound files, manipulate them computationally. Design an algorithm to play from different cue points.  
   - Process:
      - Sit together with your partner and listen to the examples from class. Identify 2-3 things you noticed that might be interesting to explore.
      - Iterate on your algorithm at least 3 times. Each time, write down what you changed and how it affected the output. Pick one iteration to post below.
      - Watch your project at least 3 times with a timer. Each time, write down everything you notice along with a timestamp in seconds. 
      - Compile your iterations + observations on [this spreadsheet](https://docs.google.com/spreadsheets/d/1-QW6mpB7_wyR_ou3uFmODE2i2xSHVAeTK5XX9yqGDTg/edit?gid=0#gid=0).
      - Document how you worked together in a blog post. Describe what you did individually and what you did together. 

* READ AND WATCH:
   - [3 Tutorial Videos for Text Manipulation](https://github.com/ITPNYU/ICM-2024-Media/blob/master/weeks/05_text.md#tutorials)(~40mins)

## Week 10
* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1-Lzh8Th62ViAg1vdGhpaFuuc6BE3Zkdd/edit).
   - Listen to [Do-A-Deer](https://www.youtube.com/watch?v=drnBMAEA3AM) and then [train your ears](https://editor.p5js.org/icm4.0/sketches/ugARgFTL7) - Follow the directions at the top of the sketch. Save an image of your best attempt and [upload it here](https://drive.google.com/drive/folders/1xEl1CVcsnMsWp4DhK6U0gakuLSLYnx_a).

* READ AND WATCH:
   * [Watch: Notes and Neurons: In Search of the Common Chorus](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=0s) (00:26 to 01:14 ~48min)
      * [Is music the same if you already know what to expect?](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=1593s)
      * [Pitch, rhythm and timbre.](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=1940s)
      * [Is rhythm different across cultures?](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=2335s)
      * [Comparing musical predictions across cultures](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=2700s)
      * [Bobby McFerrin demonstrates the power of the pentatonic](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=3534s)
      * [Is music apart of speech?](https://www.youtube.com/watch?v=S0kCUss0g9Q&t=3850s)
   * Reflection: Come to class prepared to talk about: What are the parameters of music discussed in the Notes and Neurons panel? 
   * Short videos and articles:
      * [Why repeating words sound like music to your brain](https://www.theverge.com/2018/6/8/17443170/repeating-words-sound-to-song-auditory-illusion) - Focus on the last example: "But they sometimes behave so strangely."
      * [The Brain Injury that made Edward Freytag a Musical Genius](https://www.nytimes.com/interactive/2026/11/02/magazine/brain-injury-music-perfect-pitch-edward-freytag.html?unlocked_article_code=1.NlE.4fCD.5BHirmO13W1a&smid=url-share) | [Amadeus Dictation Scene with Animated Score](https://www.youtube.com/watch?v=dJ0AkP_BFhs)
   * If you're unfamiliar with solfege: [Solfege Tutorial](https://www.jonbjorkmusic.com/tutorials) | [Video](https://www.youtube.com/watch?v=mEopSLv5oas)
   * If you're unfamiliar with noise(): [Tutorial](https://www.youtube.com/watch?v=Qf4dIN99e2w) | [Reference](https://p5js.org/reference/#/p5/noise)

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