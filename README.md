# GuideRail

**Learn Unity by building your own game, step by step, right inside the Unity Editor.**

GuideRail is a free Unity Editor extension with two ways to learn:

- **Custom Content.** Describe a game you'd like to make ("a 2D brawler where street critters fight"). GuideRail plans a small learning project around it, like a Unity Learn course, and writes each tutorial for *your* project as you go. Then:
  - each step checks your work;
  - hints get more specific when you're stuck;
  - you can ask questions about the step you're on;
  - the detail level can be turned up or down;
  - if an instruction doesn't match what you see in your Editor, it gets fixed.
- **Unity Learn Content.** Search and follow tutorials and courses from learn.unity.com in a window docked beside your work, with your progress saved.

> GuideRail is an unofficial, third-party tool. It is not made, endorsed, sponsored or supported by Unity Technologies. Unity Learn content belongs to Unity Technologies or its owners and is loaded live from learn.unity.com under Unity Learn's terms.

## Requirements

- **Unity 6.6** (6000.6). Tested on Windows 11. macOS and Linux should work but haven't been tested yet.
- For Custom Content, an AI connection (see below). Unity Learn Content needs no AI.

## Install

1. Download `GuideRail-<version>.unitypackage` from [Releases](https://github.com/ngrigsby/GuideRail/releases).
2. In Unity, choose **Assets › Import Package › Custom Package…**, pick the file, and click **Import**.
3. GuideRail opens docked at the right edge of the Editor. You can reopen it any time from **Window › GuideRail** (Ctrl+Shift+L, or Cmd+Shift+L on macOS).

If the Console reports that `Newtonsoft.Json` is missing, open **Window › Package Management › Package Manager**, click **+ › Install package by name…**, and enter `com.unity.nuget.newtonsoft-json`.

To remove GuideRail, delete the `Assets/GuideRail` folder.

## Connect an AI

Custom Content uses an AI model to plan projects and write tutorials. In GuideRail, open **Settings**, turn on **AI features** and choose a provider:

| Provider | What you need | Cost |
|---|---|---|
| **Unity AI** | Unity's AI Assistant package, signed in, with the project linked to Unity Cloud | Uses your Unity AI credits |
| **Google Gemini** | A free API key from Google AI Studio | Free tier available, with daily limits |
| **Anthropic Claude**, **OpenAI**, **OpenRouter** | An API key from that provider | Paid by usage, billed by the provider |
| **Custom** | Any OpenAI-compatible server, such as a local model | Depends on the server |

GuideRail shows how many requests each action uses before you click it, and keeps a count of your usage. Your API key is stored only on your computer, in Unity's per-user preferences, never in your project.

## Your work and your data

- Your learning projects are saved in your Unity project, in a `LearningProjects` folder next to `Assets`.
- GuideRail never changes your scenes, scripts or assets. You do the work; it reads your project to write tutorials that fit and to check your steps.
- GuideRail has no servers and collects nothing. See [PRIVACY.md](PRIVACY.md) for exactly what is sent to the AI provider you choose.

## Feedback

Found a bug, an instruction that didn't match your Editor, or have an idea? [Open an issue](https://github.com/ngrigsby/GuideRail/issues/new/choose). The **Send feedback** button in GuideRail's **Settings › About** opens this page with your GuideRail and Unity versions filled in.

## License

Free to use, all rights reserved. See [LICENSE.md](LICENSE.md).
