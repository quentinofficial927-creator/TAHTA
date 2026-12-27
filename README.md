# TAHTA

**TAHTA** (Uyghur تاختا — keyboard) is a keyboard typing practice website for
less-used languages, with pronunciation.

Most typing-practice sites show you a letter but never say it. This one pronounces
every target letter and word aloud in the target language, so you hear the sound
while your fingers learn where the key is.

## Languages

- Mongolian (Монгол)
- Kazakh (Қазақша)
- Uyghur (ئۇيغۇرچە)
- Tibetan (བོད་སྐད)
- Persian (فارسی)

## How it works

1. On entry, choose your main language in the popup. The whole site is then shown
   only in that language (right-to-left for Uyghur and Persian).
2. Optionally choose a second language (or none). Its equivalent letter or word
   translation is shown much smaller underneath the main-language letter or word,
   so you understand the meaning while you type.
3. Practice modes: all letters, top row, home row, bottom row, words
   (100 common words aligned across the five languages), and stories
   (10 short Aesop fables in each language, typed character by character
   with a listen button for the whole story).
4. Every new letter or word is pronounced automatically. Replay it any time with
   the replay button, by clicking the big letter/word card, or with the Space key.
5. Each on-screen key shows its physical QWERTY key in the bottom-right corner.
   You can type on a real keyboard or click the on-screen keys.
6. Live stats: speed, accuracy, correct count, errors, and streak.

## Run it

Everything — including all 726 pronunciation clips — is inside the single
`index.html` file. Just open it in a browser, or serve it from any static host
(GitHub Pages, your own website, a subfolder — all fine). No server, no build
step, no dependencies except an optional Google Fonts stylesheet that degrades
gracefully to system fonts.

## Pronunciation notes

- Letters are spoken by their letter names, the way a teacher names them.
- Clips were generated with AI text-to-speech voices: Microsoft neural voices
  for Kazakh, Mongolian and Persian; Gemini voices for Uyghur and Tibetan.
  Please check the respective providers' terms before redistributing the audio
  commercially.
- Native-speaker checking is in progress: Uyghur, Kazakh and Mongolian are being
  checked by native speakers; Persian and Tibetan are not yet native-checked.
  Corrections are welcome — open an issue naming the language, the letter or
  word, and what it should sound like.
