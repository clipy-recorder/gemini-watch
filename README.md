# Watch: let Gemini CLI watch any video

This is a [Gemini CLI](https://github.com/google-gemini/gemini-cli) extension.
Point `/watch` at a YouTube video, a Loom link, an X (Twitter) post or a video
file on your machine, ask a question, and Gemini answers with the timestamps
that back it up. It is made by [Clipy](https://clipy.online), the open-source,
AI-native screen recorder.

## Install

```bash
gemini extensions install https://github.com/clipy-recorder/gemini-watch
```

Then, in any Gemini CLI session:

```text
/watch https://www.youtube.com/watch?v=<id> what are the three main steps?
/watch https://www.loom.com/share/<id> list every bug the speaker points out
/watch https://x.com/<user>/status/<id> what does this demo show?
/watch ./demo.mov summarize this
```

If another extension also defines `/watch`, Gemini prefixes this one with the
extension name (`/gemini-watch.watch`).

## How it works

The command runs the Clipy CLI (`@clipy/cli`). If you do not have it installed,
it runs through `npx -y @clipy/cli@0.24.0`, so the only requirement is Node.js
18.17 or later. Each import turns the video into an AREC file, with the
transcript, the key moments and timestamps in plain Markdown, which Gemini
reads to answer.

AREC is the open format that makes a recording readable by AI agents. The spec
is public domain (CC0); read it at [arecformat.org](https://arecformat.org).

## Learn more

- [Can Gemini watch videos?](https://clipy.online/learn/can-gemini-watch-videos) What Gemini takes on its own, and
  when this helps.
- [Let your AI agents watch videos](https://clipy.online/ai-watch-videos): the same thing for Claude Code, Codex and
  Cursor.

## Privacy

No Clipy account and no login. YouTube captions and Loom transcripts are
fetched on your machine. A video file is transcribed on your machine with an
on-device model, and so is an X post, whose video is downloaded to your machine
from X's public embed service with no X account. Nothing is uploaded to Clipy
unless you add `--sync`, which needs an account. Gemini CLI reads the AREC file
to answer you, so what is in it goes to the Gemini model you use.

## Source and issues

This repository holds the packaged extension. The command is generated from the
`/watch` skill in
[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy/tree/main/plugins/gemini-watch),
so please open issues and pull requests there. The same command is available
for [Claude Code](https://github.com/clipy-recorder/clipy/tree/main/plugins/watch).

The Gemini CLI version was contributed by
[Kelpy2004](https://github.com/Kelpy2004).

License: Apache-2.0.
