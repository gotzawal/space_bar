<p align="center">
  <img src="pictures/logo.svg" alt="Space Bar" width="520">
</p>

<h2 align="center">This is the demo of Space Bar, the game.</h2>

<p align="center">
  <strong>We are planning the full game as an open world,<br>with more characters, more places and combat.</strong>
</p>

<p align="center">
  There's a bar at the far end of a space station. It closes at the end of the month, and its owner is missing.<br>
  One of his guests is calling him on a private line. You pick up.
</p>

<p align="center">
  <a href="https://gotzawal.github.io/space_bar/"><strong>Step inside</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gotzawal.github.io/morglay_test/tts/">Try her voice</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/gotzawal/morglay">Engine Source</a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@gotzawal"><strong>Follow on YouTube</strong></a><br>
  <sub>Runs on the Morglay engine, in your browser. About 12 MB, nothing to install.</sub>
</p>

![She stands at the bar, with the sea and a black hole behind her. Beside her, the talk hangs in the air over a small glowing globe.](pictures/cover.jpg)

**At its heart is technology for bringing one character to life.** To seem alive, she has to understand you, have something to say, and mean it. Then her voice, her face and her whole body have to show it in the same moment. We found a way to do all of that in one browser tab. There is no server behind her, and what you type never leaves the page.

Type whatever you like. The lines in blue are only examples.

Her voice is our own text-to-speech, and you can try it by itself: **[type any English text and hear her say it](https://gotzawal.github.io/morglay_test/tts/)**. That page has her plain voice. Her feelings are only in the bar.

- [What she is made of](#what-she-is-made-of)
- [We can make characters like her in large numbers](#we-can-make-characters-like-her-in-large-numbers)
- [Her voice, her acting and her looks are baked](#her-voice-her-acting-and-her-looks-are-baked)
- [How she understands you](#how-she-understands-you)
- [She gets to know you](#she-gets-to-know-you)
- [What it stands on](#what-it-stands-on)
- [Where this is going](#where-this-is-going)
- [License](#license)

## What she is made of

Each part takes its cue from the ones above it, so a single thought goes all the way down to the hem of her skirt.

| Part | What it does | Built on |
| --- | --- | --- |
| **Language** | Finds out what you meant | MiniLM sentence embeddings, cosine similarity |
| **Conversation** | Decides what she says next, from what you asked, what you two have shared and how close you are | Adjacency pairs, common ground, social penetration theory, Bayesian inference |
| **Attitude** | How she means it. There are 22, from shy to showing off, and every piece of every line carries one. Voice, face and body all follow it | Written into every line |
| **Voice** | Says any English sentence in that mood, and tells the body when each word falls | Our speech engine, baked. Source-filter synthesis, decision trees |
| **Body** | 75 gestures, timed to land on her words. Only her walk is a recorded clip | Our acting system, baked. Minimum-jerk paths, inverse kinematics |
| **Face and eyes** | Lips follow the sounds. Eyes hold yours, leave as a new thought begins, and come back before it ends | Visemes, and eye-contact studies from 1967 to 2016 |
| **Hair and clothes** | Follow whatever the rest of her does, and the wind | Our character tools, baked. Pose-space deformation, spring bones |

When we asked her what she drinks, she said "Whiskey," quite at ease. Then she turned shy. "It's warm milk. He put it in a whiskey glass. Don't tell the others." One finger went up for the whiskey glass, and a hand covered her mouth at the end.

Nobody animated that. Ask her again and she'll do it differently.

## We can make characters like her in large numbers

Her face, her hair, her clothes and all 75 of her gestures are **procedurally generated**. Nobody sculpted, sewed or animated them by hand. Our own tools made them, on top of a free base body.

Her voice was made the same way. Nobody recorded her lines in a studio. Our speech engine shaped a new voice for her, starting from public recordings, and it says any English sentence you give it.

An open world needs a lot of people, and this is how we get them. Another face, another haircut, other clothes, another way of moving or another voice is a new set of choices for the same tools. So we can **mass-produce characters** and still give each one a look, a voice and a body language of their own.

## Her voice, her acting and her looks are baked

They come from large systems of ours: one that acts, one that speaks, and one that makes characters. None of them would fit in a web page. So we had them play her ahead of time, kept what came out, and left the systems at home. We call that baking. How those systems work stays with us for now. What they made of her is all here.

- **Her acting.** 75 gestures in 22 attitudes. While she talks, minimum-jerk paths join one to the next, and inverse kinematics puts her hands where they belong. Interrupt her and she goes on from there.
- **Her voice.** Any English sentence, in six emotions, with 25 kinds of sighs, laughs and hums to put between the words. It is source-filter synthesis, with small decision trees for timing and pitch and the CMU Pronouncing Dictionary for the sounds. There is no neural network in it.
- **Her looks.** She has over 600 bones, and more than half of them are in her face. Her shirt and skirt use pose-space deformation, with shapes for more than a hundred positions of her arms and legs, blended as she moves. Spring bones swing her hair and hems on top of that.

## How she understands you

This part we can open up completely.

Making up a reply word by word takes a language model far too big for a web page, and a small one soon forgets who it is meant to be. So the work is split. A small model understands, rules decide, and the words were written for her. All of it runs in a thread of its own on your processor.

1. **Your sentence becomes a vector.** [MiniLM-L3](https://huggingface.co/sentence-transformers/paraphrase-MiniLM-L3-v2), a three-layer transformer, turns what you typed into an embedding of 384 numbers. Sentences that mean the same point the same way, whatever words they use. "How come he disappeared?" ends up beside "Why did he leave?"
2. **She looks for what lies closest.** Everything she can talk about is kept with many ways of bringing it up, and each of those has a vector too. The one with the highest cosine similarity is what you meant. From 0.54 up she is sure. A little below that she asks, "You mean...?", and answers it anyway. Below that she hasn't understood.
3. **Then she checks what you want to know.** The model hears what a sentence is about, but hardly what it asks for. To it, "Who owns the bar?" and "Where is the bar?" are nearly the same, and so are "I do" and "I don't." So rules look at the sentence itself. In conversation analysis a question and its answer are an *adjacency pair*, and the second part has to fit the first: a "who" is answered with somebody, a "when" with a time. If she has no such answer, she says that she doesn't know who, or when.
4. **Short replies belong to her last line.** "Why?", "you?" and "no way" mean nothing alone. Rules read them against what she has just said. Anything else you type is first taken to be about that, too, and a new subject has to match more clearly than one that follows on.
5. **It's her turn.** What you asked is answered before anything else, and nothing new is thrown in after it. If you didn't ask anything, she goes on with her story, comes back to something you told her, or asks you something. After two questions in a row she stops asking. A question you walked past is asked once more, and then let go. After something gentle she leaves a silence.
6. **She says it her way.** The line comes with its attitude. About half of her answers also get a sound or a small word with a reason to be there: a hum while she thinks, a laugh at a joke, a breath after something sad. So the same line doesn't come out the same twice, and the rest of her takes it from there.

### What a line looks like

Her lines are written as a conversation, in plain text. What you might say comes first, in several ways. Then comes what she answers, and how she means it:

```
< what do you drink | what's your favorite drink | do you drink
> (at ease) Whiskey. // (shy) ...It's warm milk. He put it in a whiskey glass. Don't tell the others.
```

There are more than 1,100 of them. Some have gaps for your name or your drink, and some are only said when you two are close enough, or on a certain day.

Because every line is written, nobody can talk her into being somebody else. If you try, she answers that before any search begins. Your own words only come out of her mouth if they pass a filter. And because every step is a rule or a distance, we can always look up why she said what she said, and put it right.

## She gets to know you

- **She gets an idea of who you are.** One more small layer on top of the model tells how likely each of eight kinds of people is to write what you wrote: the one who keeps her company, the detective, the joker, the one who tests her, and so on. Bayes' rule adds it up, line by line. Beside that she counts the chances you had to ask, to tell, to joke or to push back, and the ones you took. With our test visitors she was right 63% of the time after three lines and 90% after fifteen. Blind guessing would get 13%. She only goes by how you talk. She never guesses your age, sex, health, belief or origin.
- **She opens up as you do.** This is Altman and Taylor's social penetration theory: people open up a layer at a time, as they get closer. And as Jourard found, they do it in turns. If you told her something about yourself, she owes you something about herself. And if you push back, she doesn't push harder. She lets you pick the subject, since people who feel pressed do the opposite (Brehm's reactance).
- **She remembers.** Your name, what you like, who is close to you, what you said was coming up. She brings it up again later, which is how people build common ground (Clark). It stays in your browser, and only if you let her. You can also save it as a *record chip*, a small file that brings it all back on another computer.
- **Time passes.** The search for the owner moves on by real days. Come back next week and she'll know more.
- **She doesn't freeze when nothing happens.** Say nothing, and she still breathes, blinks and glances aside. After a while she tries again.

Before you, 24 made-up visitors talked to her, each with a temper, a patience and typos of their own. We read where she answered past the question and fixed it, which took those answers from 15% down to 4%.

## The room around her

- **The sea** is an FFT wave simulation on your graphics card, from a JONSWAP spectrum, the one oceanographers use for wind waves. You can see it through the glass floor, with the room mirrored on top.
- **The black hole in the sky** is a spinning one, a Kerr black hole. Its light is traced along geodesics through curved space, with fourth-order Runge-Kutta steps, and the side of the disk that comes toward you is brighter.
- **The globe on the counter** holds a small one that doesn't spin, the size of a cherry, with its light bent inside the glass. Its ring ripples when somebody speaks into it.
- **The bar's light** was path-traced ahead of time, with up to seven bounces, and stored in the corners of the model. There is not one texture in the room.

On a desktop with an RTX 3090 we measured over 100 frames a second at 1600 × 900.

| | |
| --- | --- |
| ![The bar as a pen drawing, with the name SPACE" "BAR written across the window](pictures/sketch.jpg) | ![The drawing opens where you drag, and the real bar shows through, line for line](pictures/open.jpg) |

The loading screen is a drawing of the real room. A pen writes the name, then sketches the bar behind it as the files arrive, so the drawing is the progress bar. Its lines were taken from the 3D model, seen from the same spot. When you click or drag, the paper opens and the real room is there, line for line.

## What it stands on

| | |
| --- | --- |
| Language | Reimers and Gurevych 2019 (Sentence-BERT) · Wang et al. 2020 (MiniLM) |
| Conversation | Schegloff and Sacks 1973 · Clark 1996 · Altman and Taylor 1973 · Jourard 1971 · Brehm 1966 |
| Voice | CMU ARCTIC · CMU Pronouncing Dictionary · EmoV-DB |
| Gaze | Kendon 1967 · Argyle and Cook 1976 · Binetti et al. 2016 |
| Movement and cloth | Flash and Hogan 1985 · Lewis, Cordner and Fong 2000 |
| Sea | Hasselmann et al. 1973 (JONSWAP) · Tessendorf 2001 |

## The engine is Morglay

Space Bar runs on [Morglay](https://github.com/gotzawal/morglay), our open-source game engine for the web. It draws with WebGPU and comes with an editor that opens in a browser tab. What you build there opens from a link, as this does.

The whole scene comes with it as an example. [Open the editor](https://gotzawal.github.io/morglay/), choose **File > Open Example: Space Bar** and press **Play**. You can look at how the scene is put together, change it, and press **Play** again.

## Why we built it this way

- **A conversation costs us nothing.** The site is a folder of files. Ten people talking to her or a million, nobody has to pay for a single reply.
- **It's private because there's nowhere to send it.** Your words are read on your own machine.
- **She answers at once.** There's no round trip and no queue.
- **She won't change overnight.** No company can update, limit or switch off the model she runs on. Keep the files and you keep her.

## Where this is going

We're opening the door of the bar.

This demo is one room and one guest. The full game is planned as an open world, with more characters, more places and combat, and you will enter it the same way, by following a link. We think that can work because one more person weighs so little. Her lines, her voice and her body language come to less than 1 MB together, and the model that understands you is shared by everyone in the world. The code that runs a conversation doesn't know who she is: a character is a folder. So a station full of people who hear you, talk back and remember you doesn't need a room full of servers. It needs a few more megabytes, and the tools that made her can make the people.

She'll tell you about the dock, the long corridor, and the place that does noodles. We'd like you to walk there.

Twelve guests got the closing notice. So far you've met one.

**Please follow [gotzawal on YouTube](https://www.youtube.com/@gotzawal)** to see the next characters and places as we make them. Star or watch this repository to hear when the next door opens.

## Run it yourself

This repository holds the built site. Serve the folder with anything that serves files:

```
npx serve .
```

You need a browser with WebGPU, such as a recent Chrome or Edge. Without it you get a still picture, and you can still talk to her.

## Where it stands

This is a demo. There is one room, and she speaks only English. The first visit takes longer than the next ones, because your graphics card has to prepare the scene once. It is laid out for phones, but we have only measured it on desktops.

We count anonymous steps, like how many people answer her. Nothing you type or she says is part of that.

## Credits

- Engine: [Morglay](https://github.com/gotzawal/morglay), AGPL-3.0, built on [Orillusion](https://github.com/Orillusion/orillusion), MIT. The player in `assets/` is part of it, unchanged
- Sea: [web-ocean](https://github.com/Noniv/web-ocean) by Maksymilian Dendura, MIT
- Black hole in the sky: [web-blackhole](https://github.com/theanandprasad/web-blackhole) by theanandprasad, MIT
- Her body is based on SiroinoSotai by Siroino Works
- Language model: paraphrase-MiniLM-L3-v2 by Nils Reimers and Iryna Gurevych, UKP Lab, Apache-2.0
- Her voice is synthetic. It starts from public recordings of the speaker "slt" in CMU ARCTIC and is not that speaker's voice. How she sounds when she's glad, sad or angry was learned from two performers in EmoV-DB, which **may be used for non-commercial purposes only**.

The full notices are in [NOTICE.txt](NOTICE.txt).

## License

This demo is under [CC BY-NC 4.0](LICENSE). You may share it and change it, as long as you

- **credit it**: "Space Bar by gotzawal", with a link to this repository, and say what you changed,
- **don't use it commercially.**

That covers what we made for the demo: the character, her voice, her movements, her lines, the bar and the code of the talk. It doesn't cover the full game, or the systems that made her, which are not in here.

Parts by others keep their own terms. The player in `assets/` is under AGPL-3.0, for example, and the emotions in her voice come under EmoV-DB's own non-commercial terms. They are all in [NOTICE.txt](NOTICE.txt).
