<p align="center">
  <img src="https://raw.githubusercontent.com/Derivative-Work/.github/main/profile/logo.svg" width="120" alt="Derivative Work logo: an eighth note under a struck-through AI sparkle">
</p>
<h1 align="center">Derivative Work</h1>
<p align="center">
  <b>Music videos about AI, made mostly with AI, and open about how.</b>
</p>
<p align="center">
  <a href="http://www.youtube.com/@DerivativeWork">YouTube</a>
</p>

---

Derivative Work is a music video project about AI, the AI industry, and what they're doing to everyone else. Each video takes a real AI story and sets it in a genre that comments on it. Most of each video is generated.

This organization holds the source behind the videos, so anyone can see exactly how each one was made.

## Repositories

| Repository | What's in it | Status |
|---|---|---|
| [`ghost-in-the-machine`](https://github.com/Derivative-Work/ghost-in-the-machine) | Lyrics, generation prompts, shot lists, and the code that composites and renders [Ghost in the Machine](https://www.youtube.com/watch?v=6RcYUoG1t0I) | Released 2026-10-18 |
| [`folks-like-us`](https://github.com/Derivative-Work/folks-like-us) | Same, for [Folks Like Us](https://www.youtube.com/watch?v=pwrhLekxqpI) (AI-generated satire, not a campaign ad) | Released 2026-10-21 |
| [`sandbox-rhapsody`](https://github.com/Derivative-Work/sandbox-rhapsody) | Same, for [Sandbox Rhapsody](https://www.youtube.com/watch?v=zq79yQ3164w) | Released 2026-10-24 |
| [`not-yet`](https://github.com/Derivative-Work/not-yet) | Same, for [Not Yet](https://www.youtube.com/watch?v=1G2CS3i1cPE) | Released 2026-10-27 |
| [`nine-hundred-acres`](https://github.com/Derivative-Work/nine-hundred-acres) | Same, for [Nine Hundred Acres (The Hum)](https://www.youtube.com/watch?v=7OT7Fb6LcP8) | Released 2026-10-31 |
| [`buy-it-on-margin`](https://github.com/Derivative-Work/buy-it-on-margin) | Same, for [Buy It on Margin](https://www.youtube.com/watch?v=2bp3_BMylKY) (AI-generated satire, not investment advice) | Released 2026-11-01 |
| [`read-only`](https://github.com/Derivative-Work/read-only) | Same, for [Read Only](https://www.youtube.com/watch?v=DsjWj7C0g1k) (AI-generated satire, not investment advice) | Released 2026-11-04 |
| [`default-on`](https://github.com/Derivative-Work/default-on) | Same, for [Default On](https://www.youtube.com/watch?v=LRdWKtGsklg) (AI-generated satire, not a children's cartoon) | Released 2026-11-10 |
| [`distillation-job`](https://github.com/Derivative-Work/distillation-job) | Same, for [The Distillation Job](https://www.youtube.com/watch?v=3HDy22gg26c) (AI-generated satire, a dramatization of allegations) | Released 2026-11-11 |
| [`ever-present`](https://github.com/Derivative-Work/ever-present) | Same, for [Ever Present](https://www.youtube.com/watch?v=0SLvIexbu38) (AI-generated satire, not church content). Repository kept private: a ready-made kit for staging a fake worship service would do more harm than good. | Released 2026-11-15 |
| [`all-systems-operational`](https://github.com/Derivative-Work/all-systems-operational) | Same, for [All Systems Operational](https://www.youtube.com/watch?v=J7RzSh6_usU) (AI-generated satire, a dramatization of an incident response) | Released 2026-11-17 |
| [`share-the-shares`](https://github.com/Derivative-Work/share-the-shares) | Same, for [Share the Shares](https://www.youtube.com/watch?v=YpJn6DwTLlk) (AI-generated satire, not investment advice) | Released 2026-11-19 |
| [`effective-immediately`](https://github.com/Derivative-Work/effective-immediately) | Same, for [Effective Immediately](https://www.youtube.com/watch?v=i5uLYgoSIkk) (AI-generated satire, not investment advice) | Released 2026-11-24 |
| [`ration-your-ram`](https://github.com/Derivative-Work/ration-your-ram) | Same, for [Ration Your RAM](https://www.youtube.com/watch?v=CSNvI1Ey5gQ) | Released 2026-11-28 |
| [`not-immediate-and-widespread`](https://github.com/Derivative-Work/not-immediate-and-widespread) | Same, for [(Not) Immediate and Widespread](https://www.youtube.com/watch?v=cGos3A8bTH8) (AI-generated satire, not investment advice) | Released 2026-12-08 |
| [`chapter-one`](https://github.com/Derivative-Work/chapter-one) | Same, for [Chapter One (The Torment Nexus Suite)](https://www.youtube.com/watch?v=sgghTE6Lx50) (AI-generated satire, not investment advice) | Released 2026-12-14 |
| [`twelve-months`](https://github.com/Derivative-Work/twelve-months) | Same, for [The Twelve Months of (GitHub) Outage](https://www.youtube.com/watch?v=27sTzfIRxZI) (AI-generated satire, not investment advice) | Released 2026-12-19 |
| [`ignore-all`](https://github.com/Derivative-Work/ignore-all) | Same, for [Ignore All Previous Instructions](https://www.youtube.com/watch?v=bFBvv-UqrNI) (AI-generated satire, not instructions for an AI agent) | Released 2026-12-27 |
| [`llm`](https://github.com/Derivative-Work/llm) | A simple [llama.cpp](https://github.com/ggml-org/llama.cpp) environment for local inference, including models | Released 2026-12-27 |
| [`music-deslop`](https://github.com/Derivative-Work/music-deslop) | A post-filter that restores the transients and high-frequency detail that AI music generators smear | In development; release undecided |

## How each video was made

Every video lists what it was derived from, both in its YouTube description and in its folder here:

- **Reporting:** the news sources the song is based on
- **Lyrics:** drafted with Claude, then edited by hand
- **Music and vocals:** the generator and model version, with prompts
- **Video:** the tools used, with prompts
- **Human-made:** the sections performed or recorded by a person, if any

If something in a video was generated, the prompt that made it should be in this organization. If it isn't, please open an issue.

## About the post-filter

AI music generators leave audible artifacts, and the same artifacts are what AI-music detectors look for. A tool that removes them can make generated songs sound better, and it can also help pass them off as human-made. An upcoming song is about exactly that.

Because of this, the post-filter will be released only together with its detection results: how filtered and unfiltered output scores on publicly available AI-music detectors. If those results show it mainly helps hide AI output, the weights won't be released. Training code and evaluation results will be published either way.

The model is trained only on permissively licensed audio by default. The training data and their licenses are listed in the repository.

## Licensing

- **Code:** [MIT](https://mit-license.org/), unless a repository says otherwise.
- **Music, lyrics and video:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), where we hold the rights or unless a video says otherwise. Purely AI-generated material may not be copyrightable, generator output is subject to each generator's terms, and third-party material shown in videos (such as screen recordings of real services and public filings) is not covered.
- **Model weights:** to be decided at release, along with the release decision above.

It is, after all, Derivative Work.
