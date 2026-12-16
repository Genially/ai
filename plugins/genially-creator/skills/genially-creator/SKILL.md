---
name: genially-creator
description: >-
  Creates a complete interactive genially (presentation, lesson, escape room, game, dossier…) from a topic or the user's own document and a style reference, with the Genially connector and editor, in Genially's cloud or a local browser. Plans it with the user, generates its pictures, videos, sound effects and voiceovers through the connector, writes a deck.js that builds the whole genially from them, runs it in the editor, reviews every slide and fixes it until it looks finished; uses the AI Builder only for the interactive pieces, the editor's library for ready-made ones, and windows and tooltips for secondary information. Use it when asked to "make me a genially / a presentation / an escape room about…", "with this style", "with interactive pieces" or "with sound", and to add slides, pieces or sound to a genially the user already has (also: "hazme un genially sobre…", "una presentación sobre…", "un escape room sobre…", "añade a mi genially…", "cambia este genially", "convierte este documento en un genially").
---

# genially-creator (v0.29)

Makes geniallys like a 22-slide history presentation with 5 AI Builder pieces and 8 audio clips, or an 11-slide escape
room. The reference deck is the `deck.js` in [references/studio/examples/studio_tour/DECK.md](references/studio/examples/studio_tour/DECK.md),
a 10-slide product tour, with the asset request it uses ([assets.json](references/studio/examples/studio_tour/assets.json)):
native buttons, windows laid out from their box, native questions and flip cards, a library widget and music, an AI
Builder piece with its full prompt, a phone of layers shown on click with sounds, entrance animations, links wired at
the end and the run log. Copy its patterns, in the style of the genially you are making, and write it in the language
of the genially being built.

Paths in this file are relative to its folder, which holds everything it reads. When you pass one to another agent or
to the terminal, make it absolute from the folder you read this file from.

## What it needs

- **The Genially connector** (its tools: `create_genially`, `brand_kit_get`, `genially_assets_*`,
  `genially_creation_manage`). If they are missing, tell the user to connect Genially in the app they are using
  and stop.
- **Somewhere to build it: Genially's cloud browser, by default.** When the connector has `genially_studio_deck` and
  `genially_studio_browser`, build there, also when you have a browser of your own (the built-in browser of the
  desktop app, Chrome through its extension): it works the same in every app, needs no link and no sign-in, and
  holds each build to the slides it names. Read [references/studio/CLOUD.md](references/studio/CLOUD.md) before
  writing the deck: what each answer means and what to do when that browser stops. **A browser of your own** is for the
  three cases [With a browser of your own](#with-a-browser-of-your-own) names: the connector hasn't those tools, the
  cloud browser can't be used, or the user asks to watch the genially being built. With neither, say so at the
  start, before spending anything: this skill can't build a genially.
- **Nothing to load.** The editor, in the cloud or opened with `?ia-manage=true` in a browser of your own, loads the Studio runtime itself
  (`window.gsRuntime`, `gsDeck`, `L`, the `gs*` functions, `AIB`). Never paste a runtime into it.

The deck's documentation is in [references/studio/](references/studio/). Before writing `deck.js`, read
`DECK_API.md` (everything a deck may call, and on the first line of its code block the deck surface version), `DECK_CONTRACT.md` (the
shape of a deck and the rules that make it look finished) and `GUIDE.md` (design direction, composition, review and
report); `WIDGETS.md` lists the Components panel widgets, and its section of each one (`## wheel`) gives that
widget's fields: read only the sections of the widgets you use. Then
[references/LESSONS.md](references/LESSONS.md) (what was learned making real geniallys),
[references/API_FACTS.md](references/API_FACTS.md) (what the editor API does that is easy to get wrong) and
[references/EDITOR_PITFALLS.md](references/EDITOR_PITFALLS.md) (what the editor does that is not obvious): skipping
them has cost runs errors that they explain.

## Rules

- Speak in the user's language, as Genially does: close, enthusiastic, clear, never technical. No jargon, ids, JSON
  or tool names.
- **Two yeses, each asked once.** The plan (step 2), where nothing is spent yet; then what will be generated, with its
  exact price against their credits (step 4), before any credit is spent. Say what each thing costs: **each AI Builder
  piece takes 8-12 minutes and the credits of `studioAssets.aiBuilderPiece` in `ai_credits_get`, and they are made at
  the same time**; a video, 200 credits a second at
  720p (twice at 1080p); a voiceover, 5 credits plus 20 per 100 characters; a picture and a second of sound, the rates
  `ai_credits_get` gives (`studioAssets`: pictures are most of the cost of almost every genially, so never leave them
  out of what you say the plan will cost). Generating something again costs it again: say what and how much before. Don't ask again for what they
  approved.
- **The user sees what you write, not what you see.** The screenshots the tools give you are for you: in a chat the
  user may see none of them (on 19 Nov 2026, from a phone, they saw the generated pictures and not one screenshot).
  Never write "as you can see": say in a line or two what a slide looks like, and give the editor link when they
  should look for themselves.
- **Never a long silence.** Before the build and the review, say once about how long they take; then a line every
  five slides or so, with what you fixed. `GUIDE.md` §2 has the messages.
- **The MCP keeps the assets; the deck places them.** Pictures, videos, sound effects, voiceovers and AI
  Builder pieces go in
  the asset request (`genially_assets_generate`), each with its own id; the user's own pictures and audio files, and
  the ones you make for the genially (an SVG, a PNG drawn with code), are uploaded with `genially_assets_upload`, free,
  each with its own id too. Never a file or a URL you don't have: no made-up links, no stand-in for a file the user
  didn't give. **No links to other sites**: a picture or an audio from another site is uploaded first (`from_url`),
  or `open` refuses the deck and the runtime throws. `deck.js` builds the whole genially from
  them, one function per slide: texts, shapes, pictures, audio, AI Builder pieces, buttons, windows, questions,
  library pieces and widgets, animations, links and the genially's name. Saving and reviewing are yours, after the deck runs.
- **Rebuilding a slide empties it.** A build of a slide (`build` with `only`; `gsDeck.run({ only: ['Name'] })` in a
  browser of your own) draws it again from the deck: whatever
  you changed on it by hand (a piece's config) is gone. Make the fix in the deck.
- **The AI Builder only for the pieces made for this genially**: a component the editor's own elements cannot
  make, be it a game, an animation, a diagram that moves, a simulation or a small tool. Never for the whole
  presentation. Everything else is drawn by the deck so that anyone can edit the genially.
- **Secondary information in windows and tooltips** (definitions, help, "did you know…?", fact cards): they are
  lighter than a piece and anyone can edit them.
- **Something to discover on every content slide.** Every slide between the cover and the end has something to
  click, hover or play: a tooltip, a window, a reveal, a flip card, a question, a piece, a sound. Only video mode
  goes without.
- **How much is in view depends on how it is used.** Shown on a screen or played (a live presentation, a game, an
  escape room): the main idea in view, short (about 80 words besides the title), the detail discovered. Read alone
  (a lesson, a dossier, a course, a report): a full slide, with no word limit, organised so it reads at a glance:
  several blocks, each with its own short heading (cards with a fact, labelled columns, notes, a figure with its
  caption), never one long paragraph and never a slide left half empty. What is discovered there is the extra, not
  the content.
- **The editor's own piece before a drawn one**, by the table in `GUIDE.md` §4: a tooltip, a window, a reveal, a
  flip card, a native question, a widget, a button with a sound; the AI Builder for what none of them does. Never
  shapes and texts that imitate one of them, and never `gsAudio`'s player where a button with the sound will do.
- **Finished means animated and laid out, without being asked.** Every content slide gets entrance animations in
  reading order, and every window is laid out from its real box, clear of its edge and its close button. Recipes
  in [LESSONS.md](references/LESSONS.md#animations) and [LESSONS.md](references/LESSONS.md#windows-and-tooltips);
  step 11 checks both, with the review every build answers with and by looking. The person should never have to ask for this review.
- **The whole genially, too**: one page transition along the way it is read and a base background in the pages'
  colour, never white beside coloured pages ([LESSONS.md](references/LESSONS.md#the-base-background-and-page-transitions)).
- **Buttons as a designer would**: the interaction on the item when the item invites it, a button for an action
  that must be seen; no button that repeats the player's arrows (GUIDE §4).
- Work on a new genially made with `create_genially`, or on a genially of the user's they ask you to change
  ([Changing an existing genially](#changing-an-existing-genially)). Never on catalogue originals, and never empty,
  delete or redo a slide of theirs they haven't agreed to.
- Save without forcing (`save`; `gsSave()` in a browser of your own); on a conflict, stop and tell the user.
- **One editor at a time.** Before the first build, ask the user not to change this genially in their own editor
  while you work: their save and yours would collide. They look at it when you give them the link.
- **Nothing that matters lives only in a tab.** Built in the cloud, the deck is kept on Genially's servers
  (`genially_studio_deck`, where `get` reads it back); the plan, the asset request and its result go in files of the working folder when there is
  one, and stay in the conversation when there is none. In a browser of your own the deck is not on the server: `deck.js` is a
  file of that folder, and a reload of the tab wipes `window`: values you set there and need later go through
  `gsState.set('KEY', …)`; after a reload, `gsState.restore()`.
- **Don't publish, and don't offer to**: publishing from here isn't supported yet. If the person asks, tell them to
  publish it themselves from the editor ("Publish changes" / "Share").
- No keys in project files or in the conversation. The editor link `genially_creation_manage` gives (a browser of
  your own) works once and for 5 minutes: open it right away, never write it to a file, and never show it as a link to click.

## Flow

1. **Brief, as a conversation.** Find out what they want to make (topic and type: presentation, lesson, escape room,
   game, dossier), who it is for, what it is for (what the audience should know or do at the end), the tone, the
   language, the duration and the graphic style: offer two or three styles that suit it, or ask for a reference (an
   image, a brand, a genially). A couple of questions at a time, not a form; what they leave open, propose and say.
   Ask where the pictures and sounds come from: generated with their AI credits, their own files (free), made by you
   (an SVG, a diagram drawn with code, free), or a mix. For every file they attach, ask what it is for when it isn't
   clear: a picture to show in the genially, a reference for the style, or a source of information to read (a PDF, a
   photo of notes), which is never shown; an audio, as music, a voiceover or an effect.
   **When they give a document, their notes or their slides to turn into a genially**, read it whole first: the
   outline follows it, its facts are the genially's facts (add none of your own without saying which), and you ask
   only what it doesn't answer (who it is for, the style, how long). In the plan, say what you left out and why.
2. **Script** (`plan.md` in a working folder outside the plugin), as the guide's "The plan and its resources" says:
   - outline and text of each slide, with checked facts (verify what is claimed: dates, figures);
   - which slides get a window, a tooltip, a video, a sound effect, music or a voiceover, an AI Builder piece, and
     why;
   - ready-made pieces from the editor's library, placed by the deck with no credits: `gsPlace` (a dice, a timer, a
     chart, an illustration), `gsWidget` (a Components panel widget with its own texts), `gsLibrarySound` (a common
     sound). The asset request and the AI Builder only for what the library doesn't have;
   - **flip cards** are the editor's own (Compositions → Cards), with `gsFlipCards`: a real card that turns over with
     the editor's animation, not a drawn card with a layer that shows its back. One card per call (a row of four is
     four calls); a stack of three passes on a swipe and has no back. Details in
     [LESSONS.md](references/LESSONS.md#flip-cards);
   - **native questions** (`gsQuestion`) for quizzes instead of AI Builder pieces: details in
     [LESSONS.md](references/LESSONS.md#native-questions);
   - for each AI Builder piece, what it is and two things that shape it (`ASSETS.md`, "The prompt of an AI Builder
     piece"): **whether it ends** (a game or an activity has a start screen, an end screen and a "Continue"; an
     animation or a tool has none and works from the first moment) and **whether it has right and wrong**. One
     that has is **practice or graded**, which the user decides: practice can be done again and keeps no result;
     graded is one try each time its slide is opened and keeps each person's result. One that has not (an
     animation, a tool) has no feedback, no score and no mode;
   - navigation: the mode (standard, microsite, course or video, GUIDE §1), cover → … → end, and how each place is
     reached. Buttons follow the mode: none to go forward where the player's arrows or the course menu already do;
     in a microsite, a way in and a way back on every page. **Every part of the game must have a visible entry
     point** (in the escape room the button to the final chest was missing: the player finished and did not know how
     to go on). Details in [LESSONS.md](references/LESSONS.md#navigation);
   - the page transition and its orientation (horizontal, vertical or center, by how it is read) and the base colour
     (GUIDE §1);
   - for games, the full solution (codes, answers);
   - the style: palette (hex), fonts Genially has, graphic resources (tape, torn paper, grid, frames…) and the style
     of the pictures.
   Show it in plain prose, with how many AI Builder pieces, videos and voiceovers it has and what they cost by the
   rates above, each piece with what it is, and each one with right and wrong with the mode you propose and what
   it means, asking whether to leave them so or change any. Say about how long it will take (a few minutes for the pictures, 8-12 more with
   pieces, then about a minute a slide to build and review: 24 slides with 2 pieces took 36 minutes on 19 Nov
   2026). When the pictures, the pieces or a video are most of the cost, offer in one line a lighter version next to
   it: pictures only for the cover and the section openers and the rest drawn by you or from the library, native
   questions instead of pieces, no video. Say that you will give the exact price before generating, and wait for the user's yes. Nothing is
   spent yet.
3. **The genially.** `create_genially` (blank: 1200 × 675 by default) in the user's team and one of its spaces
   (`user_teams_get`, then `team_spaces_get`: it asks for both ids) and, if the team has a brand kit the user wants,
   `brand_kit_get`. Keep its id; its link for the user is the `editorUrl` that `open` answers with (step 6).
4. **Assets.** First the files that cost nothing: upload the user's pictures and audio files meant for the
   genially, and the ones you made, with `genially_assets_upload` (`references/studio/ASSETS.md`, "The user's own
   files": from their computer with the `curl` written there when you have a shell that reaches Genially, from a public
   link with `from_url`, an attachment in ChatGPT as `file`, and otherwise an upload link the user drops them on),
   each with its id, and keep the answers (real size, length) in the working folder.
   Then what is generated: the asset request (`assets.json` in the working folder, as `references/studio/ASSETS.md`
   says), only for what they don't have: one style for every picture, each picture with its id, each video with its id, what happens in it, its
   length and aspect ratio (a few minutes, 200 credits a second at 720p), each sound effect with its id,
   prompt and length, each voiceover with its id, its exact text and its voice, and each AI Builder piece with its id,
   its full prompt and the size of its rect (`studioAssets.aiBuilderPiece` credits and 8-12 minutes each). Price it with
   `genially_assets_ai_credits_estimate_get`. Then tell the user what will be made, in their words: each AI Builder
   piece (its mechanic, its texts and items, how it ends, how much of the slide it takes, its credits and minutes,
   and the wait, 8-12 minutes for all of them since they are made at the same time), each video (what moves in it, its seconds and its
   credits), each voiceover (its exact text and the kind of voice), the pictures and sounds as one line, and the total
   against their balance. Wait for their yes, then `genially_assets_generate`, and follow it with `genially_assets_get`
   until every asset is ready, with one line to the user as each piece is ready, not one per check. Ask again after
   the job's `retryAfterSeconds` (a minute while pieces are being made), never after a longer wait of your own (no
   `sleep` for the pieces' whole 8-12 minutes): write the deck between checks. Save the result:
   it has the real size of each picture. Look at the pictures before writing the deck; regenerating one that doesn't
   fit the style costs it again: say which and how much first.
5. **The deck.** Written from the plan, `DECK_API.md`, the contract and the asset result, and sent to the server in
   parts with `genially_studio_deck` and `put`: a head with everything shared, one part per slide and a tail
   (`CLOUD.md`, "The deck, in parts"). Every answer says the problems that would stop it from building: fix them
   with `patch` before opening. The deck names every asset by its id, generated or uploaded, never by URL, and sets
   the genially's name with `gsRename` in the cover's function (until then the name follows the cover's text and
   loses its line breaks).
6. **Open the editor.** `genially_studio_browser` with `action: 'open'`, the `geniallyId` and the `surfaceVersion`
   (the first line of the code block of `DECK_API.md`). There is no link to open, nothing to paste and no runtime to
   wait for. When it can't open it answers with the deck's problems, most often an asset still being made: wait for
   `genially_assets_get` to say every asset is ready, then open again. Every call answers within about 20 seconds:
   one that says `running` or `starting` is not done, so call `wait` with its `opId`. When the cloud browser can't be used
   (the cases [With a browser of your own](#with-a-browser-of-your-own) lists, an `open` that fails twice in a row
   among them), go on as that section says.
7. **Build.** `action: 'build'`. The first build draws every slide; later ones, only the slides whose parts changed
   (`only: ['Name']` to choose them, `all: true` for every one). It answers with the log (`ok` or `error` per slide)
   and the review of the slides it drew: fix the deck with `patch` for every `error` and build again. **Save as soon as
   a build is right**: its log has no `error`, its review has no errors left and the pictures of the slides it drew
   look right (after the first build, which sends none, a `shot` of each). Then `action: 'save'`; on a rebuild you
   expect to settle a slide, `save: true` on the build saves it as it ends. While something you saw is still to fix,
   build without saving and look first. Never leave a build that is right unsaved while you wait for the user or
   for an asset: the cloud browser stops after ten minutes without a call, and what was not saved is lost. A build touches only the slides it names, and stops
   with nothing changed before drawing over a slide that already has content (`CLOUD.md`, "A build touches only the
   slides it names").
8. **Videos and audio**, already in the deck: `await gsVideo(sid, VID.river, [x, y, w])` puts a video of the
   request on its slide (one side; the other follows its aspect ratio), from `window.__videos`. A fourth
   argument says how it plays, as the panel's "Playback options": a video behind a slide's content takes
   `{ autoplay: true, loop: true, hideControls: true }` (autoplay turns the sound off: a browser starts no video
   with sound by itself), and `gsVideoOptions(itemId, { … })` changes a video that is already there.
   Music and voiceovers go on a native button in the genially's style that plays and pauses them:
   `gsButton(sid, rect, '♪  Music', style, { sound: track.url, loop: true, volume: 25, playMode: 'playPause' })`
   (background music at about 20-30; the track comes from the editor's library, `gsLibrarySound`, or is a file of
   the user's, uploaded: music is never generated). `gsSound(ids, SND.door)` plays one on click, by the ids of the request, from
   `window.__audios`; a common sound from the library goes by its URL (`gsLibrarySound`). `gsAudio` puts the
   editor's player, a white card nothing restyles: only if the person wants to see the audio's time and scrub it. Details in
   [references/LESSONS.md](references/LESSONS.md#videos).
9. **AI Builder pieces**, already in the deck: each piece is an asset of the request (step 4), generated and
   published by the connector in several minutes; the deck puts it on its slide with
   `await gsAIBuilder(sid, PIECE.quiz, [x, y, w, h], { goTo: nextSlideId, sounds: { success: SND.win }, label: 'Sort the planets' })`, at the
   rect the request gave it, and fills its "continue" action and its sounds (an effect, music or a voiceover of the
   request); `label` is what a screen reader calls the piece, in the genially's language. A piece that does not end (an animation, a tool) has no "continue": no `goTo` for it. Its stock photos go with `images: { 'path.of.field': IMG.chest }`: the request's pictures in the style
   (the paths come from `AIB.images(sid)`, through `eval`, once the piece is on a slide; put them in the deck so a rebuild keeps them). Its prompt carries everything, since
   nothing asks back: the style of the genially, the exact mechanic, the texts and items, the solution and scoring,
   what it does when finished, the language, and no stock photos, plus the guide's
   three asks: fit its size exactly, "continue" only from its button, end screen buttons that answer clicks
   ([LESSONS.md](references/LESSONS.md#ai-builder) says what failed without them). A piece to fix:
   change its prompt in the request and generate it again (same id): the connector asks for a change to the piece it
   made.
10. **Review what was built.** `action: 'shot'` with a slide's name gives its picture as the editor's preview shows
   it, unsaved changes included: after the first build, one of every slide. `tour` plays one slide of the saved
   genially as a person would (it opens its windows, hovers its tooltips, turns its cards, answers its questions)
   and says what it found, with pictures; `interact` clicks, hovers or presses keys where you say. Both play what
   was saved, so `save` comes before them. On the editor canvas the pieces do not run; in these pictures they do.
   What the skill does in the editor's console (`gsOutline()`, `gsInspect('Name')`, `AIB.images(slideId)`, a piece's
   config) goes through `action: 'eval'`. In a browser of your own you look at the slides in the editor's preview
   (`gsPreview`), as step 10 of [With a browser of your own](#with-a-browser-of-your-own) says.
   **What a played slide hides until you wait or load again** (Studio's automatic review of the same slides, 12 Nov
   2026). The tour waits and plays for you; these are for what you play yourself with `interact`, or in a browser of
   your own:
   - **Entrances first.** An item still coming in with its entrance animation has no size yet: a click on it misses
     and a screenshot shows it missing. Wait until the slide's last entrance ends (its delays and durations, 3 s at
     most when the deck follows the rules) before you click a trigger or call something absent.
   - **One tooltip at a time.** The tooltip you left still fades on the page for a moment: move away, wait about a
     second, then hover the next one, or you read the previous text.
   - **Every native question twice.** A question takes one answer per load and then stays answered. Answer it wrong,
     read the message and look whether it is cut by the question's box or covers an answer; load the slide again
     (another `interact` on it; `gsPreview.go` to another slide and back in a browser of your own), open its window again if it is in one, and answer it right. A
     message cut off at the bottom means the question needs more height, or a shorter message.
   - **Questions inside windows** are played the same way, from the window's trigger. A window's content comes in with
     its own entrance once it opens: wait for it (a second or two) before you answer or call a question missing.
   **A piece is handed over as the AI Builder made it.** Check one thing, in a `shot` of its slide: that it loads (its first screen shows in
   its frame, not blank, not an error, not a spinner that stays). Do not play it and do not click in it: it may be
   a game, a tool or only something that moves, and what it does is the user's to try, which the report tells them.
   In a genially not moved with the player's arrows, give the slide of a piece that ends a button of its own to go
   on, outside the piece: nobody saw its "Continue" work. When a piece does not load, or the user tries it and says
   what is wrong:
   - stock photos that do not fit → `AIB.images(sid)` lists its image fields; add images of the request in the style
     and pass them as `gsAIBuilder`'s `images`;
   - a text, an option or an answer that is wrong: fix it in the piece's config (`setWidgetConfig`), free and at once;
   - layout that breaks on a correct answer, empty start screen, sound that does not play: change the piece's prompt
     in the request with the exact description of the failure, generate it again (tell the user what failed, and
     that the fix costs a piece's credits again and 8-12 minutes, before) and rebuild its slide. Say what you asked for, never
     that it worked: the changed piece is not played either.
11. **Self-review of animations and windows**, always, before showing anything to the person:
   - Every build answers with this review of the slides it drew (in a browser of your own, run `gsReview()`). It lists slides with no entrances, texts that pop in while the rest animates, slow or long
     sequences, animated backgrounds, more than one looping animation, overlapping texts, texts off the canvas or
     under the badge, texts with low contrast against the shape or the slide behind them (WCAG: 4.5:1, 3:1 from
     24 px), texts and clickable items covered by an image, a shape or a widget, window content outside its
     box, against its edge or under the close button, more than 80 words in view besides the title, audio players,
     a text that does not fit on its flip card's face, a button or a widget cut by the canvas edge, and, as
     "genially:" lines, a base background that isn't the pages' colour and more than one page transition. Lines that end in "(minor)" are worth a look and no more
     (small text, on flip cards too; a window whose content takes under 40 % of its box's height; a card face whose
     text takes under a third of it, off its middle; a native question too short for its answers and its message; a
     true / false left with "True" and "False"; figures split by a plain space; more than 80 words in view: right
     on a genially read alone, too much on one that is shown or played; a content slide with nothing to click, hover
     or play; a button that repeats the player's arrows; a window for a few words, which is a tooltip; a scroll
     text under four lines; the editor's default page transition); `errors` counts the rest.
     A text over a photo is left to the screenshots. Fix and
     build again until its `errors` are gone. If something is left on purpose (a text that overlaps a title by design),
     say which and why in the report.
   - Open **every window** and look at its picture (`tour` opens each one of a slide; in a browser of your own, click
     its trigger in `gsPreview` and take a screenshot): text cut off, a
     paragraph running past the box, the title glued to the edge, a close button lost on the box colour. Then
     watch a few slides enter (cover, one content slide, one game slide) and look at them after the entrances end
     (about 2 s: `interact` on the slide with a `waitMs`): nothing should jump, appear twice or arrive after the button.
12. **Full walkthrough**, from the cover to the end, following only what the user sees: `save`, then `tour` every
    slide that has something to open, and the cover and the end. A step with `settled: false` was pictured while its
    window was still coming in: look at it again with `interact` and a `waitMs`.
13. **Save and close.** `action: 'save'`, then `action: 'close'`: it stops the browser and reports the run, done when
    everything was saved. Always close, also when you only looked. Its `thumbnail` says whether the picture of the
    genially's card in their panel was asked for (`requested`: it shows up in a few minutes; `failed`: the editor
    makes it the next time someone opens the genially, changes the cover and leaves). A build lists under `others`
    the slides with content the deck doesn't build: ask the user before deleting any, and never in a genially of
    theirs.
14. **Report to the user**: what is on each slide, which pieces, that each is handed over as made and was not played (ask them to try it before sharing), and for one with right and wrong whether it is practice or graded, what was reviewed and what was not (the audio
    cannot be heard from here: say so), the automatic check of animations, contrast and windows: how many issues it
    found and that none is left, how many windows were opened and checked, that the thumbnail of their genially will
    show up in their panel in a few minutes (only if the report said `requested`), and the editor link (the `editorUrl` the answers give: the normal one, without `ia-manage`). Don't offer to publish (it isn't supported from here).

## Coming back to a genially left halfway

When the conversation was cut, or the user comes back to "the one we were making": don't start again, and don't ask
again for the plan or the price they approved.

1. **Find what is there.** The genially's id from the conversation or from its link (`…/editor/<id>`). `genially_studio_deck`
   with `get` lists the deck's parts on the server; with a working folder, `plan.md` and the asset result are there
   (and `deck.js`, when it was built in a browser of your own). `genially_assets_list` gives every asset the genially already has, ready or still being made:
   reuse them by their ids, never generate one again.
2. **Say it in one line and ask**: what is made (the plan, how many pictures, how many slides) and what is left, and
   whether to go on from there.
3. **Go on from the first step that is not done.** Open the editor again (step 6) and build: what was
   built and not saved is drawn again; nothing else is lost. The build stops first and lists the slides that already have content: name them in `redraw` only while the
   genially is still being made and nobody has changed it by hand; otherwise, only the ones the user asked for. (In a
   browser of your own the build draws every slide of the deck.)

If the deck is gone too (no working folder, and the server no longer has it: it keeps a deck nobody touches for a
week), the genially is as it was last saved: read it with `gsOutline()` (through `eval`) and go on as
[Changing an existing genially](#changing-an-existing-genially) says.

**When they ask for a change to one already finished** ("cambia la página 7", "añade un quiz al final"), it is the
same: find the deck, change only the slides it takes, build, review those and save. A slide drawn again is emptied
first, and a change of what every slide shares (the palette, a font, a helper) draws them all again: what the user
changed by hand on those slides is lost, so say which slides will be drawn again and ask before.

## With a browser of your own

The built-in browser of the desktop app you run in, or Chrome through that app's extension. Use it instead of the
cloud browser only when:

- **the connector hasn't the cloud tools** (`genially_studio_deck`, `genially_studio_browser`): not every account has
  them yet;
- **the cloud browser can't be used**: `open` answers that there is none (`CLOUD_BROWSER_UNAVAILABLE`), it can't
  build right now (`EDITOR_SAVES_BY_ITSELF`), or `open` fails twice in a row. Tell the user in one line that you go
  on in a browser of your own. When the person used up their day of it (`CLOUD_BROWSER_LIMIT`), ask them first: go
  on now in a browser of your own, or tomorrow in the cloud;
- **the user asks to watch it being built**: say that it will be built in the browser of this app, where they can
  see it.

With no browser of your own either, say what happened and stop: nothing that was saved is lost.

**Changing over in the middle of a genially.** Never two editors on one genially. `save` and `close` the cloud
browser first when it is open and still answers (when it was `open` itself that refused, there is nothing to
close). The deck is on the server: read every part with `genially_studio_deck` and `get`, and join them in name
order into one `deck.js` in the working folder. Then go on from step 6 below and build the whole deck: it draws
again the slides the cloud already built, the same as they were, and nothing is lost. The other
way round (from your browser to the cloud), save, close the tab and `put` the deck in parts.

Steps 1 to 4, 8, 9 and 14 are the same, and so are the rules, the deck's contract and the asset request. Step 11 is
the same too, with `gsReview()` and `gsPreview` where it says so. Save (`await gsSave()`) as soon as a build is right, by
step 7's measure. These replace steps 5 to 7, 10, 12 and 13:

5. **The deck.** `deck.js` in the working folder, from the plan, `DECK_API.md`, the contract and the asset result: the
   deck names every asset by its id, generated or uploaded, never by URL, and sets the genially's name with `gsRename` in the cover's
   function (until then the name follows the cover's text and loses its line breaks).
6. **Open the editor.** `genially_creation_manage` with `action: 'open'`, the `geniallyId`, the whole `deck` and the
   `surfaceVersion` (the first line of the code block of `DECK_API.md`). It checks the deck: if it comes back with problems, fix those
   lines and open again. Otherwise it returns the `runId`, the `assets` the deck uses by kind (`images` and `audios`:
   id → URL; `videos`: id → the team's video; `aibuilder`: id → the published piece), an `openUrl` that works once for
   5 minutes, and the `editorUrl`. Keep `runId`
   and `assets` in the working folder. In the browser:
   - **navigate** to `openUrl` (typed into the tab, never a click on a link: the editor refuses a link followed from
     another site). It lands on the editor of that genially, with `?ia-manage=true`, on a session that can only edit
     and save it; in a browser already signed in with the user's account, on that session. The link works only once:
     if it answers Unauthorized, call `open` again for a new one;
   - if it answers a bare Forbidden, the browser tool navigated as if from another site (some do) and the link is not
     spent: open it again from that same page, which the auth accepts, with the JavaScript tool:
     `setTimeout(() => location.assign(location.href), 0)`. The `setTimeout` lets the script return before the page
     changes (without it, the tool waits for the new page until it times out). Never open it from any other page
     (another tab, the editor, an iframe, `window.open`, `fetch`): the auth refuses it;
   - if it says another account is signed in, ask the user to sign out with the button on that page, then go on as
     above. Never build on `editorUrl`: it is the link for the user;
   - wait for the runtime: `window.gsRuntime` is set once it has loaded, and the editor fires `gsRuntimeError` when it
     can't load it (`await new Promise((ok, ko) => { if (window.gsRuntime) return ok(); addEventListener('gsRuntimeReady',
     ok, { once: true }); addEventListener('gsRuntimeError', () => ko(new Error('no runtime')), { once: true }); })`). On
     an error, reload the tab once; if it fails again, tell the user the editor couldn't load what builds the genially
     and stop. Check that `gsRuntime.surfaceVersion` is the one on the first line of the code block of `DECK_API.md`; if not, tell the
     user the editor and this plugin are out of step and stop.
   If the link expired or was used, call `open` again: it replaces the run before.
7. **Build.** Paste `deck.js` as is into the browser's JS tool (it defines `window.AG`), then
   `await gsDeck.run({ assets })`. It answers within 45 s: while `state` is `running`, `await gsDeck.wait()` again.
   When it is `done`, read the log (`ok`/`error` per slide, then the links) and fix the deck for every `error`. To
   rebuild some slides: paste the new `deck.js` and `await gsDeck.run({ only: ['Name', …] })`; the assets stay.
   After a reload: wait for the runtime again, paste the deck again and give it the assets again.
10. **Review in the preview**: the editor's own preview, the one of its Preview button. `await gsPreview(slideId)`
   opens it on that slide inside the editor tab and resolves when it is ready; `await gsPreview.go(otherId)` moves it
   with no reload; `gsPreview.close()` closes it. It shows the document as it is, unsaved changes included, and
   redraws on every edit: fix, `await gsPreview.ready()` (it resolves once the preview has painted the change) and
   look again, with no save and no reopening. `gsPreview.state().slideId` is the page it shows. Click, hover and screenshot in it as in
   any page. Windows open by clicking their trigger. On the
   editor canvas the pieces do not run; in the preview they do. `AIB.previewUrl(slideId)` in another tab is the
   saved, published-like version: use it once at the end (step 12), never by reloading the editor's tab.
12. **Full walkthrough** in the preview, from the cover to the end, following only what the user sees. Save first and
    do it once in another tab (`AIB.previewUrl`) to see what was really saved.
13. **Save and report the run.** `await gsSave()`. Then `genially_creation_manage` with `action: 'report'`, the
    `runId`, `state` `done` (or `failed` with why), and from `gsDeck.result()` the `log`, the `slides` and the
    `runtimeCommit`. A `done` report also asks for the genially's thumbnail, the picture its card shows in their
    panel, drawn from what was saved: save before reporting, or the thumbnail shows the genially as it was. Its
    `thumbnail` says how it went (`requested`: it shows up in a few minutes; `failed`: the editor makes it the next
    time someone opens it, changes the cover and leaves). Its `stale` lists slides with content the deck didn't build (a genially built before, with other
    slide names): ask the user before deleting them, and never in a genially of theirs (`keep`).
    After the report to the user (step 14), `gsState.clear()`: the working values of this genially are no longer
    needed in the browser.

## Changing an existing genially

In the cloud browser, follow `CLOUD.md`, "Changing a genially that already exists": the same steps with its own
tools, where a build names the slides it draws (`only`, `redraw`) and no other slide can change. The steps below
are written for a browser of your own, where `keep` is what protects the user's slides.

When the user wants to add to a genially they already have (new slides, a piece, sound, a quiz) or to redo some of its
slides, the flow above changes in these steps; the rest is the same.

1. **Which genially, and what to change.** Ask for its link (`…/editor/<id>`, the id is the last part). `open` only
   works on a genially they can edit; if it says it can't be edited, tell them and stop.
2. **Read it first.** Open the editor (step 6 of the section above) with a deck that builds nothing yet:
   `window.AG = { run: async () => { window.__deckLog = ['done']; } };`. Send it to `open` only to get the link, and
   don't run it: the `open` with the real deck later replaces that run. Each `open` gives a session for that genially
   alone (a tab on another genially gets 403 until it is opened again). Then `gsOutline()` gives its name, size,
   navigation mode and each slide's name, title, background, texts, widgets and clickable items;
   `gsOutline({ items: true })` adds every item with its rect, each text's font, size and colour, and each native
   button's text and style. `gsInspect(slideIdOrName)` reads one slide in full, without changing it: every item,
   each widget or AI Builder piece with the fields of its config and its action fields, and each flip card's
   texts with their card and face. Use it, never a made-up key in the deck, to see a piece's fields. Write what
   `gsOutline` returns to `outline.json` in the working folder (the one with `plan.md`)
   with your file tool, and look at a few slides in the preview to see the rest of its style.
3. **The plan** (step 2) says, slide by slide: what is new and after which slide it goes, which of their slides are
   redone (rebuilding one empties it: only with their explicit yes, named one by one; one with no name or a name
   another slide shares can't be redone: ask them to rename it in the editor first), and that every other slide
   stays as it is. A new AI Builder piece is shown with its mode, practice or graded, for them to decide, as in
   step 2. The new slides follow the genially's style: its backgrounds, fonts, colours, sizes and buttons
   from the outline, its layout from the screenshots. No `create_genially` and no `gsRename`, unless they ask.
4. **Its assets.** The pictures, audios and pieces the genially already has, generated or uploaded, are reused by
   their ids, like new ones: `open` gives the deck the ready ones it names. `genially_assets_list` lists them all with
   their ids, real sizes and lengths: call it before planning new ones. New ones are uploaded or go in a new asset
   request, as in step 4.
5. **The deck** builds only the new and the redone slides: `AG.run` draws only the deck's own slides, and `keep`
   (step 7) is what protects theirs. A new slide has a name the genially doesn't use and goes in its place with
   `L.slide(name, bg, { after: 'Their slide' })`; links to their slides go by their names, from `getSlides()`.
6. **Before building, a way back.** Save (`await gsSave()`) and note the latest saved version (`await gsVersions()`,
   the first one): the user can go back to it from the editor's version history. If the list is empty, there is no
   saved version to go back to: say so before building, and if anything of theirs is redone, suggest they duplicate
   the genially first from their panel.
7. **Build** with `keep`, the names of all their slides except the ones being redone (from the outline, empty names
   included): `await gsDeck.run({ assets, keep })`, and the same `keep` with `only`. `L.slide` then refuses to empty
   one of them, and no slide is deleted after the run, not even an empty one.
8. **Review and report** the new and redone slides, and the way in and out of them from the slides around them; in
   the report, the version noted in step 6 (or that there was none).

## Game templates that already work

- **Escape room**: cover → mission → map with stations (tooltip on each one) → station = scene + card +
  narration + piece that gives a digit → chest with code and diploma → end → review. "How to play?" button with
  a window, and a visible button to the chest on the map.
- **Presentation with pieces**: cover with audio → outline → sections with facts and one piece per block
  (anatomy with hotspots, comparator with sound, animated tour, mini-game) → final quiz → closing.
- **Notebook / lesson**: grid background, handwritten notes, sticky notes and tape; pieces that show a
  process in motion (phases of a construction, animated timeline).
