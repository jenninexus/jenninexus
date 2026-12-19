# Public Seed Network

Design your look in Theme Designer. Find your voice in Voice Seed. Use them in the other seeds. Each repo also works on its own.

| Seed | What it is for | How it connects |
| --- | --- | --- |
| [Theme Designer](https://github.com/jenninexus/theme-designer) | Design light and dark themes for your brand or website | Your palette goes to PDF Designer, Dashboard, Agency accents and Bot Seed |
| [PDF Designer](https://github.com/jenninexus/pdf-designer) ([Microsoft Store](https://apps.microsoft.com/detail/9PPCCT69XTKW)) | Turn your brand palette into résumés, documents and PDFs | Uses palettes from Theme Designer and writing voice from Voice Seed |
| [Voice Seed](https://github.com/jenninexus/voice-seed) | Design your narrative voice, with guides for spoken-voice tools | Your writing voice goes to Agency, Bot Seed and PDF Designer |
| [Syn Themes](https://github.com/jenninexus/syn-themes) | Color your code editor | Palettes to start a brand from |
| [Dashboard](https://github.com/jenninexus/dashboard) | See your own data in a private dashboard | Uses themes from Theme Designer |
| [Agency](https://github.com/jenninexus/agency) | Build a team of AI agents with clear roles | Uses voices from Voice Seed and optional accents from Theme Designer; plugs into any repo as a read-only submodule |
| [Bot Seed](https://github.com/jenninexus/bot-seed) | Welcome people to your Discord server | Uses your colors, words and characters |

## What you can share

| From | To | What you can share |
| --- | --- | --- |
| Syn Themes | Theme Designer, PDF Designer | Palettes to start from |
| Theme Designer | PDF Designer | Your light and dark palette, as JSON |
| Theme Designer | Dashboard, Agency, Bot Seed | CSS colors, or an accent hex for desks and Discord messages |
| Voice Seed | PDF Designer, Agency | How your writing should sound (plus spoken-voice guidance) |
| Dashboard | Agency | A dashboard to keep beside your agents |
| Agency | Bot Seed | Agent characters for your Discord server |

After cloning this repository, open [index.html](index.html) in a browser for the interactive map. Select any node to see its connections and repository link. Theme Designer ships the same viewer alongside its palette demo.

The viewer owns the public graph and appearance. The light and dark README images are renders of its desktop diagram with no project selected.
