# A2 Enhanced LRC Format Guide

**LRC Flow** implements a dedicated parser (`parseA2LRC`) for **A2 Enhanced LRC** files alongside automatic fallback support for standard line-synced `.lrc` lyrics.

---

## Supported Header Tags

Metadata tags placed at the top of the file populate track info and baseline timing offsets:

```lrc
[ti:Voice Dust — Remind Me]
[ar:LRC Flow Rhodes]
[offset:0]
```

| Tag | Purpose |
| --- | --- |
| `[ti:...]` | Track title (used in headers, playlist drawer, and `.lrc` exports) |
| `[ar:...]` | Artist or source label |
| `[offset:±ms]` | Global lyric timing shift in milliseconds (combined with the live `±1000ms` tuner) |

---

## Line & Syllable Timestamps

Each lyric line begins with one or more `[mm:ss.xx]` line timestamps, followed by inline `<mm:ss.xx>` timestamps marking the onset of each word or syllable:

```lrc
[00:00.60]<00:00.60>Re<00:00.95>mind <00:01.30>me <00:01.58>to <00:01.86>call <00:02.22>Ma<00:02.52>ya<00:02.88>
```

### Trailing End Timestamps

Placing a closing `<mm:ss.xx>` tag after the final syllable sets an exact end timestamp for that syllable instead of inferring it from the following line:

```lrc
[00:05.60]<00:05.60>Sil<00:05.92>hou<00:06.24>ettes ... <00:08.96>floor<00:09.85>
```

### Multi-Timestamp Lines

Repeated chorus lines sharing identical lyrics can declare multiple `[mm:ss.xx]` prefixes on a single line; `parseA2LRC` expands and sorts them chronologically.

### Standard LRC Fallback

If a line has `[mm:ss.xx]` without inline `<mm:ss.xx>` tags, LRC Flow splits the line on whitespace and interpolates token durations proportionally by character count so the karaoke sweep remains smooth.

---

## Anti-Disjointed Word Grouping

Multi-syllable words such as `Re` + `mind` or `Sil` + `hou` + `ettes` must never split across wrapped lines or introduce kerning gaps. `buildWordDom()` groups syllables strictly on whitespace:

```html
<span class="lrc-word">
  <span class="lrc-syl">Sil</span><span class="lrc-syl">hou</span><span class="lrc-syl">ettes</span>
</span>
```

- `.lrc-word` enforces `display: inline-block; white-space: nowrap;` so multi-syllable words wrap as single units.
- `.lrc-syl` renders inline with zero margin or padding so typography and kerning stay continuous.
- Trailing spaces after a syllable remain outside `.lrc-word` as clean text nodes between words.
