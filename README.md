# Haru

Haru is a Windows app for learning Hangul and exploring Korea and Japan. Start with **아이** (child), build **하루** (one day), and work toward conversations about real plans, food, and music.

## Install

Get Haru from **Apps** in FrozenKingdom, or download the Windows x64 installer from the [latest release](https://github.com/ShadowHexYT/Haru-releases/releases/latest). Choose the file ending in `_x64-setup.exe`. Haru uses Microsoft Edge WebView2. The installer can download the runtime if it is missing.

Already have Haru? Go to **Settings → About Haru → Check for updates**. The app also checks for signed updates when it starts and once an hour. The signature file and update feed are for Haru’s updater. Updating from 0.1.0 keeps your progress, cards, and saved review dates. An unfinished 0.1.0 lesson keeps its original steps. Practice it again for the new exercises.

## A first session

1. Choose **Study now**. Compare 아 and 이, say them out loud, and build the first block. No Korean keyboard is required for tile exercises.
2. Open the layers button next to a word to see its starting consonant, vowel, and optional final consonant. Use **Letter studio** to try another combination or trace a shape with your mouse.
3. Select **Speak Korean** from Today. Choose **First five phrases** and say hello. In **Take a role**, try **From hello to goodbye** as the guest and then switch roles.
4. Open **Explore**, find **Your first PC bang**, and bookmark the question about nonmember access. Save the entire guide separately if you want to return to it later.
5. Open **Review**. A finished lesson adds four examples. Choose **Again** to revisit a card in five minutes. Other ratings move it to a later day. Extra practice leaves your due dates alone.

Use **Ctrl+K** to find places, songs, lessons, and phrases. Searching for ㅍㅅㅂ finds 피시방. **Alt+Left** goes back. **Features & help** has a checklist and a tour you can replay.

## What you can study

- **Learning path** has 128 lessons, 32 chapter checks, and 512 examples. Follow eight stages from reading your first blocks through full conversations. Choose any stage or chapter. Select a colored piece to see what it does. Missed exercises return at the end. Each check has eight questions, a best score, a listening activity, and a four-line speaking set.
- **Letter studio** teaches 19 consonants, 21 vowels, and 27 final forms. Hear the letter’s name, find it in a word, trace it, then hide the guide. Mix groups to prioritize difficult or due letters.
- **Numbers** covers the two counting systems and nine practical uses. Type a time such as 2:15, a price such as 12,500, or a date such as 6/15. Play the reading, select a part, try **Say it** for a private speaking turn, or take a six-question drill. Values typed here stay out of the study history.
- **Build sentences** has 12 patterns with four examples each. Select a topic, object, or ending, say the line, then put the sentence back together. **Everyday phrases** has 15 groups, from a first greeting or a game to encouragement, traditional proverbs, and reported speech.
- **Listening room** includes nine conversations, eight real song titles with vocabulary exercises, six guided links to official K-drama clips, and four silent location videos with timed Korean descriptions. The practice lines are original. Use the speaker for pronunciation. Record up to 20 seconds of your own voice to compare.
- **Field journal** includes 66 guides and 16 themed routes across Korea and Japan. Each guide has things to try, a local phrase, a map search, and a reference. Photos may illustrate a neighborhood or activity. Check the source for current hours, schedules, and entry conditions.
- **Notebook** collects saved phrases, personal flashcards, and notes on places and scenes. Removing a bookmark keeps the practice history.

## Speak Korean

| Mode | What to try |
|---|---|
| Listen and repeat | Play the line, pause, and say it back in one breath. |
| Read aloud | Read the Korean first, then hear the model. |
| Recall from English | Use the English cue. Reveal the first block if you get stuck. |
| Take a role | Choose a conversation and your part. At a PC café, ask for two hours, then switch to the attendant. |

Press **Speak** to use the microphone. A pause ends your take unless you switch that off in **Settings → Speaking practice**. You can stop manually or cancel. Takes last up to 20 seconds. Use **Play mine** to compare, try again, or send the line to **Speaking review**. You can also choose **I said it without recording**.

Haru includes the multilingual Whisper small model, about 181 MiB. Recognition runs on the CPU and needs AVX2, FMA, and F16C. It compares transcribed words with the example and gives a spelling hint when they differ. It can miss short sounds, names, or another valid reply. It does not grade accents. You decide when to move on. Reading, listening, and playback remain available if transcription is unavailable.

## Bring a song or clip

Open a local audio or video file you can play on your PC. Try MP3, WAV, WebM, or H.264 MP4. Available formats depend on your Windows codecs. Choose **Open captions** for a timed LRC, SRT, or WebVTT file up to 3 MB. A bilingual file can put the English on a second line. **Add English** pairs a second file by overlapping times.

Select a line to play from its start. Adjust speed or timing, loop one line, hide the English, or practice missing Hangul blocks. Without captions, set a start and end as the file plays and write a line for that passage. Export your work to WebVTT before closing or replacing the file. Haru includes no commercial songs, song lyrics, or episodes. The publisher’s drama clips open in your browser and may vary by region.

## Pronunciation and privacy

Haru includes 38 native Korean recordings. Try **Songs & clips** and **Native recordings** for short offline drills. Haru uses a bundled recording whenever a word or phrase matches. For other lines, it looks for installed Korean or Japanese voices available to WebView2. If no voice appears, add the text-to-speech voice for the language in Windows, reopen Haru, and preview it in Settings. [Microsoft’s voice guide](https://support.microsoft.com/en-us/accessibility/windows/narrator/appendix-a-supported-languages-and-voices) explains the available options. Reading exercises still work without a voice.

Progress, notes, and cards are stored locally for your Windows account. Haru does not upload your media or microphone recordings. The current file and its captions stay in memory until you close or replace them or quit Haru. A voice take and any transcript are discarded when you leave the turn. **Settings** can export or restore an unencrypted JSON backup. It includes phrases saved to cards. It excludes the original media files and unsaved captions. Keep backups private.

The lesson path, native recordings, street videos, and guides work offline. Update checks, maps, official clips, and external references use the internet. Opening a map sends the selected place name to Google Maps.

See **Settings** and **Sources and credits** for searchable media credits and the [third-party notices](THIRD_PARTY.md) for licenses.
