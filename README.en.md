# LJD BandChart

[中文](README.md) · [Sample PDF](band-chart/references/example.pdf) · [Changelog](CHANGELOG.md)

A Codex skill for turning a specific recording into a rehearsal chart with movable-do chord numbers, numbered melody, aligned lyrics, labeled instrumental fills and compact drum notation. The instructions and sample chart are in Chinese. Audio access, analysis and PDF rendering depend on the host. Check uncertain passages against the recording before a gig.

## Install

Extract the download and copy the entire `band-chart` folder, including `references`, to one of these locations. Back up any existing version first.

- Project scope — `.agents/skills/band-chart/SKILL.md`
- User scope — `~/.agents/skills/band-chart/SKILL.md`

Open Codex in the target project and type `$band-chart`. If missing, check for a duplicated folder level and restart Codex. See the [official guide](https://developers.openai.com/codex/skills/).

## Try it

Attach a WAV or MP3 mix. For edited stems, include the mix and starting offsets. For revisions, attach the previous score.

> $band-chart Make a complete PDF chart for this recording. Check bass inversions, verse hi-hats and chorus pickups. Mark uncertain notes with a question mark.

> $band-chart Check only the drums in bars 9–12. Preserve all other parts and line breaks.

## Reading the sample

*Last Ferry* is an original layout example. Each row contains four bars. Red headings mark sections, lyrics sit under melody notes, teal cues identify instruments, and the bottom staff shows the drums. The words 你听 enter on beat four of bar 8. 船 lands on the downbeat of bar 9.

![Last Ferry, a 16-bar band chart](preview.png)

Report the version, bar numbers, expected result and actual result. Avoid posting private or unauthorized recordings or lyrics. The [MIT license](LICENSE) covers this project and its original example. Third-party music supplied by users is outside its scope.
