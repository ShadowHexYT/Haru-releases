# Haru

Haru is a Windows app for learning through conversations, songs, clips, and travel. Choose a course beside **Haru**. Each has 128 lessons, its own review deck, and a bookmark for where you left off.

| Course | A good place to start |
|---|---|
| Korean | Put Hangul letters into blocks. Hear 아이 (child) and try ordering a drink. |
| Japanese | Learn hiragana and katakana, then read everyday words in kanji. |
| Chinese | New to Mandarin? Start here with Pinyin, tones, and simplified characters. |
| Taiwan | Study Taiwan Mandarin with traditional characters, Pinyin, and Zhuyin. Stage 8 introduces Taiwanese Hokkien through 16 lessons with Tâi-lô readings. |
| Vietnamese | Learn all 29 letters, how the six tones are written, and how pronunciation varies by region. |

## Install

Get Haru from **Apps** in FrozenKingdom, or download the Windows x64 installer from the [latest release](https://github.com/ShadowHexYT/Haru-releases/releases/latest). Choose the file ending in `_x64-setup.exe`. Haru uses Microsoft Edge WebView2. The installer can download the runtime if it is missing.

Already have Haru? Go to **Settings → About Haru → Check for updates**. The app also checks for signed updates at startup and once an hour. Updating keeps your study history, cards, notes, and review dates. In-progress lessons and checks from 0.3.1 carry over.

Choose **Dark** or **Light** in **Settings → Appearance → Theme**. Haru uses that choice in all five courses, including the lesson desk and Explore. New profiles and profiles that used the old Signature theme open in Dark. Existing Dark and Light choices carry over.

## A first session

1. Select **Start first lesson** on Today. Press **Listen**, then **Slowly**. Select one colored piece to see how it works in the sentence.
2. Open the writing studio for your course. Trace a character, hear it in a word, and try writing again with the guide hidden.
3. Try a greeting in speaking practice. Choose **Take a role**, reply in a conversation, then switch parts.
4. Open **Explore** and look for a PC café, an arcade, a market, or a day trip. Save a phrase to your notebook.
5. Open **Review**. Finishing a lesson adds four examples. Choose **Again** to revisit a card in five minutes. Your daily goal and streak count practice in all five courses.

Use **Ctrl+K** to find places, songs, lessons, and phrases. Searching for ㅍㅅㅂ finds 피시방. In Japanese, try かめら to find カメラ. **Alt+Left** goes back. **Features & help** has a checklist and a tour you can replay.

## Check what you remember

A new chapter check starts with two builds. Try **Type instead** before looking at the tiles if you want to practice writing from memory. Six multiple-choice questions follow. You get two questions from each lesson. The score counts the answers you got on the first try without hints. After a miss or an answer reveal, finish the question and try it again at the end. When a missed question points to a single card already in your deck, Haru brings it back for review within five minutes.

A build checks one model sentence. Other translations can be valid. For Chinese and Taiwan, practice the script shown in the lesson. For Vietnamese, include the vowel shapes, tone marks, and spaces. Both common placements in words such as hòa and hoà are accepted. Early Japanese writing lessons ask for a specific script. Later lessons accept the kanji, the kana reading, or a combination of the two at the taught word boundaries. Put quotation marks around the speaker’s words in direct-quote exercises. You can use straight double quotes.

Try applying a pattern to a new situation. Order two drinks instead of one, change the meeting time, or tell the other person where to get off the train. The next day, try the same idea in **Review → Recall the phrase** before playing the model.

## Learn through a song

Open **Songs & clips → Songs**. Pick one of eight groups or browse all 32 titles. There are four songs each by NMIXX, LE SSERAFIM, IVE, KiiiKiii, MEOVV, ILLIT, BABYMONSTER, and Hearts2Hearts. Select a group to feature it on Today as well.

For ILLIT’s **Do the Dance**, picture a cat hiding under a chair. Go from 猫 (ねこ, cat) to 黒い猫 (a black cat) and then 椅子の下に黒い猫がいます。 (There’s a black cat under the chair.) Use **Test my memory** to practice all three, try the sentence aloud, or save the set for review. Choose **Korean** on the song to see 고양이 and learn the same idea in Korean.

Each song identifies the recording language. Each course uses the same 32 songs as memory cues for its own original exercises. The examples are separate from lyrics. **Find on Spotify** opens a search. **Play your copy** opens a local file.

## What you can study

- **Learning path** has 128 lessons, 32 chapter checks, and 512 examples per language. Follow eight stages or start at a chapter you’re interested in. Select a colored piece to see what it does. Missed exercises return at the end. Each chapter includes a listening activity and a four-line speaking set.
- **Writing** covers 19 Hangul consonants, 21 vowels, and 27 final forms. In Japanese, study all 46 basic hiragana and 46 basic katakana, then voiced sounds, combinations, borrowed sounds, and 100 starter kanji. Chinese introduces Pinyin and 114 character examples. Taiwan includes all 37 Zhuyin symbols, traditional characters, and Hokkien phrases. Vietnamese pairs letters with real words and contrasts tones and letter combinations.
- **Numbers** covers both Korean counting systems, 15 Japanese topics, and 11 topics in each new course. Try a time such as 4:08, a price such as 3,800, or a date such as 4/14. Play the reading, select a part, try **Say it**, or take a six-question drill. Your typed values stay out of the study history.
- **Build sentences** has 12 Korean patterns and 20 in each of the other courses, with four examples per pattern. Learn how particles and endings work, then put a sentence back together. **Everyday phrases** has 15 sets in each language, from greetings to proverbs and reported speech.
- **Listening room** has nine Korean conversations, six links to official K-drama clips, and four silent location videos with timed Korean descriptions. Japanese includes ten conversations and 16 guided skits from the [Japan Foundation](https://www.erin.jpf.go.jp/en/section/basic/). Try ten dialogues in Chinese, twelve in Taiwan, and ten in Vietnamese. Each scene has original practice lines.
- **Explore** includes 162 guides and 28 themed routes across Korea, Japan, China, Taiwan, and Vietnam. Each guide has things to try, a phrase, a map search, and a reference. Photos may illustrate a neighborhood or activity. Check the source for current hours, schedules, and entry conditions.
- **Notebook** collects saved phrases, personal flashcards, and notes on places and scenes. Removing a bookmark keeps the practice history.

## Speaking practice

| Mode | What to try |
|---|---|
| Listen and repeat | Play the line, pause, and say it back in one breath. |
| Read aloud | Read the line first, then hear the model. |
| Recall from English | Use the English cue. Reveal a hint if you get stuck. |
| Take a role | Choose a conversation and your part. At a PC café, ask for two hours, then switch to the attendant. |

Press **Speak** to use the microphone. A pause ends your take unless you switch that off in **Settings → Speaking practice**. You can stop manually or cancel. Takes last up to 20 seconds. Use **Play mine** to compare, try again, or send the line to **Speaking review**. You can also choose **I said it without recording**.

Haru includes the multilingual Whisper small model, about 181 MiB. Recognition runs on the CPU and needs AVX2, FMA, and F16C. It compares transcribed words with the example and gives a spelling hint when they differ. It can miss short sounds, names, or another valid reply. A match only tells you that the recognizer returned the expected words. Use **Play mine** to judge vowel length, pauses, pitch, and rhythm. You can confirm a valid reply with **I checked it myself**. Reading, listening, and playback remain available if transcription is unavailable.

For Taiwan Mandarin, Haru can compare speech transcripts across traditional and simplified characters. Spelling exercises still require the script being taught. For Hokkien, follow the Tâi-lô reading, play back your own voice, and check yourself. Mandarin speech recognition stays off for Hokkien.

## Bring a song or clip

Open a local audio or video file you can play on your PC. Try MP3, WAV, WebM, or H.264 MP4. Available formats depend on your Windows codecs. Choose **Open captions** for a timed LRC, SRT, or WebVTT file up to 3 MB. A bilingual file can put the English on a second line. **Add English** pairs a second file by overlapping times.

Select a line to play from its start. Adjust speed or timing, loop one line, hide the English, or practice filling in missing characters or letters. Without captions, set a start and end as the file plays and write a line for that passage. Export your work to WebVTT before closing or replacing the file. Haru includes no commercial songs, song lyrics, or episodes. Drama clips and skits open on the publishers’ websites and may vary by region.

## Pronunciation and privacy

Press **Listen**, a speaker button, or a playback control to hear a line. Opening a lesson is quiet. A matching human recording plays first. Haru includes 38 Korean recordings and 17 more for Mandarin, Taiwanese Hokkien, and Vietnamese. The five offline voices are computer-generated recordings of built-in course material. In the two Mandarin courses, the offline voice repeats an isolated character three times so you can follow its tone. Hokkien uses its own three human recordings and reading cues.

For custom cards, your own captions, or an unfamiliar number, add a local Windows voice. **Settings → Pronunciation → Add a Windows voice** opens Speech. Under **Manage voices**, choose **Add voices**, pick the language shown by Haru, and let Windows finish. **Add a language** opens Language & region for keyboards and optional language features. Select **Text-to-speech** when available. The language shortcut is also beside the lesson controls when Haru finds no local voice and under **Type instead**. Return to Haru to refresh the list. Press **Windows + Space** to change keyboards. You can choose the Windows voice or stay on **Haru · offline** for built-in examples. See [Microsoft’s voice guide](https://support.microsoft.com/en-us/accessibility/windows/narrator/appendix-a-supported-languages-and-voices) for supported voices.

Progress, notes, and cards are stored locally for your Windows account. Haru does not upload your media or microphone recordings. Each language can keep one open file and its captions in memory until you close the file, replace it, or quit Haru. A voice take and any transcript are discarded when you leave the turn. **Settings** can export or restore an unencrypted JSON backup. It includes phrases saved to cards. It excludes the original media files and unsaved captions. Keep backups private.

The lesson path, native recordings, street videos, and guides work offline. Update checks, maps, official clips, and external references use the internet. Opening a map sends the selected place name to Google Maps. Opening Spotify sends the artist and song title for a search.

See **Settings** and **Sources and credits** for searchable media credits and the [third-party notices](THIRD_PARTY.md) for licenses.

## Language references

Listen for how the final consonant of 국 changes before 물 in 국물. The [National Institute of Korean Language](https://www.korean.go.kr/front/onlineQna/onlineQnaView.do?mn_id=&pageIndex=1&qna_seq=313220) explains why it sounds like 궁물. Compare きって with ざっし in the [Tokyo University of Foreign Studies guide to small っ](https://www.coelang.tufs.ac.jp/mt/ja/pmod/practical/02-01-01.php). For examples of invitations with ませんか, see the [Japan Foundation’s Irodori lesson](https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L12.pdf#page=20).
