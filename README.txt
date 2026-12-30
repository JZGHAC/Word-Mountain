Word Mountain Kung Fu (字山功夫) - Chapters 1 to 6

Play: unzip, keep the files together, open index.html in a browser.
Publish on GitHub Pages: upload all the files (not the zip) to the top level of a repository,
then turn on Pages in Settings, Pages.

index.html  the game
data.js     words, sentences and story (this is the file to edit)
art.js      the pictures
audio.js    the voices, music and sound effects
data2.js, art2.js, audio2.js   the same for Chapter 2, Market Town
hunt.js, audio3.js   the daily word hunt and the tournament: sentences, little enemies and voices
words.js    the P3 to P6 word bank and the Lantern Tower test words
strokes.js  stroke shapes and stroke order (see STROKES-LICENCE.txt)

Progress is saved in the browser on each device. To carry over progress,
put these files at the same web address as before.

If you change a Chinese line in data.js, its recording no longer matches,
so the device's own Chinese voice reads that line instead.

Characters are guided by MOE's character list. Words, sentences and story
were written for this game and are not MOE material. The voices were made
with the open Qwen3-TTS speech model. The music and effects were made for
this game.

Stroke data: Make Me a Hanzi (hanzi-writer-data), built from fonts by
Arphic Technology, used under the Arphic Public License.

Chapter 3, Snow Mountain
  data3.js, art3.js, audio4.js, strokes3.js
Reading aloud (stop 5) can use the microphone. The browser asks first, and it only
works on a web address that starts with https (GitHub Pages does). Recordings are
played back once on the device and thrown away. Without a microphone the stop still works.

Chapter 4, Blue Harbour
  data4.js, art4.js, audio5.js, strokes4.js
The picture stop (stop 7) also uses the microphone, in the same way as above.

Opening check (Daily page)
  check.js, audio6.js

Daily practice
  plan.js (word order, look-alikes, wrong answers), audio7.js, art5.js (courtyard, belts)
Progress backup is in Settings, Backup.

Story clues (Step 2)
  art6.js, audio8.js

Passages (Step 3)
  pass.js (stories, gaps, listening), audio9.js to audio12.js (loaded only when he reaches those words)
  Later words and passages (Step 5): audio17.js to audio22.js (loaded only when he reaches those words), audio23.js (more tap words)

Chapter 5 (Step 4), and talking and replying (Step 5)
  Chapter 5 (loaded only when he gets there): data5.js, strokes5.js, art7.js (pictures), audio13.js (voices)
  Talking and replying: talk.js (dialogues, messages, idioms, scenes). Loaded only when needed: art8.js, art9.js, art10.js (pictures), audio14.js, audio15.js, audio16.js (voices)

Chapter 6, Blank City
  data6.js, strokes6.js, art11.js, audio24.js (pictures and voices load only when he gets there)

Home Screen icon
  icon-180.png, icon-192.png, icon-512.png, manifest.json

Updating: upload the new files over the old ones, with the same names.
Progress stays, but save a backup first.

The city he rebuilds (Daily page, opens after Chapter 1)
  data7.js (places and lines), city1.js to city6.js (pictures, one file for each street), audio25.js (voices). They load when he opens the city.
