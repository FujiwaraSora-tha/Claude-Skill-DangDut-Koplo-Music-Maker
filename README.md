# 🥁 Dangdut Koplo Music Maker

**Claude skills that turn a one-line idea into a full dangdut koplo song you can open in your DAW.**

Type "make me a dangdut track in F minor at 160 BPM" and get a complete arranged MIDI file. Follow up with lyrics, a vocal melody, and an OpenUtau file for Kasane Teto with harmonies, all within one conversation.

---

## ✨ What you get

| Skill | What it does | Output |
|---|---|---|
| **dangdut-midi-composer** | Arranges a full song in koplo style: Stabs, Pad, Bass and Fill | `.mid` |
| **dangdut-lyric-melody** | Asks for genre and theme first, then writes lyrics and a vocal melody (Verse 1, Verse 2, Hook 1, Hook 2) over your backing track | single-track `.mid` with the lyrics embedded |

You can go further on your own: convert the melody to a `.ustx` file for **Kasane Teto** (hiragana only) with three harmony tracks, or add a piano bed that follows the chords.

## 🎛️ How it works

```
 key + BPM ──▶ dangdut-midi-composer ──▶ backing.mid (68 bars)
                                              │
   genre + theme ──▶ dangdut-lyric-melody ◀───┘  (reads chords and markers from the real file)
                              │
                              ▼
               vocal.mid  ──▶  open in your DAW  /  convert to .ustx for Teto
```

## 🚀 Quick start

1. Download the `.skill` files from this repo and upload them in Claude's Skills settings (if your account or organization allows it).
2. Ask for a full song, for example:
   > Make a dangdut song in F minor at 160 BPM, chord style B.
3. Send the resulting `.mid` back to the lyric skill and give it a genre and theme, for example:
   > Sad theme, being left without a goodbye. Lyrics in Indonesian, please.

## 🎼 Highlights

- **Authentic dangdut feel:** off-beat stabs, root-fifth bass, and short fills at phrase ends (fills are never a melody)
- **Whole song in one go:** Intro → Verse → Chorus → Dance → Outro, with markers showing lyric line numbers
- **Chord pace per section:** for example 2 bars per chord in the verse and 1 bar per chord in the hook for extra energy
- **A real ending:** the song closes on a held chord, not a loop that just stops
- **Melody written against the real file:** it reads the chord of every bar, the tempo, and the bars where the fill plays, then leaves room so the vocal never collides
- **Checked before delivery:** the output is read back to verify chords, vocal range and syllable count

## 📂 What's inside

```
dangdut-midi-composer/   SKILL.md · scripts/ · references/ · examples/
dangdut-lyric-melody/    SKILL.md
LICENSE.txt
```

## ⚠️ Limitations

- No drums or kendang. Those are up to you.
- The style comes from analysis of only five MIDI files, so treat the rules as tendencies, not laws of the genre.
- The `.mid` files contain no sound selection (no program changes). Choose your instruments in your DAW.
- For the `.ustx` file, set the singer name and phonemizer to match the Teto voicebank on your machine.
- Lyrics and melodies are original drafts. Check for yourself that the result does not copy existing works before you release it.

## 🙏 Credits

The style rules are derived from analysis of five MIDI transcriptions of existing songs by **Mizunari_P** https://www.youtube.com/@Mizunari_P_R , https://www.youtube.com/@Mizunari_P2 . The skills contain no melody, note sequence or lyric from those songs and must never be used to reproduce them.

## 📜 License

Free to use. Music created with the skills may be used commercially, with no credit required. You may **not** resell, modify or copy the skill files, and you must download them from this repository only. Sharing a link to this repo is welcome. See [`LICENSE.txt`](LICENSE.txt) for the full terms. For any other permission, open an Issue.

---

© Mizunari_P · Have fun, and share what you make 🎶
