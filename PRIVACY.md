# GuideRail privacy

GuideRail has no servers, no accounts and no analytics. The author receives nothing from your use of it. It talks only to the services listed below, and only when you use the features that need them.

## The AI provider you choose (Custom Content only)

AI features are **off** until you turn them on in **Settings**. When they're on, GuideRail sends requests to the one provider you selected: Unity AI, Google Gemini, Anthropic, OpenAI, OpenRouter, or a custom server you entered. Each request sends:

- **What you typed:** your project goal, your answers to the follow-up questions, your Unity and coding experience, questions you ask about a step, and reports when a step doesn't match your Editor.
- **Your learning project:** its plan and the tutorials written so far, with which steps you've completed.
- **A summary of your Unity project** (when writing a tutorial, checking a step, or answering a question). It contains:
  - your Unity version, render pipeline, input handling, key packages and operating system;
  - the open Editor windows, and the Editor's menu items;
  - the open scene's objects and components, with some of their settings (up to 120 objects);
  - the contents of up to 8 scripts in `Assets/Scripts`;
  - up to 8 recent Console errors;
  - whether Play mode is on.

  The summary is limited to about 16,000 characters.

GuideRail does not send your API key anywhere except to the provider it belongs to, in the request headers. It also doesn't send your assets, images, audio, other folders or files outside your project.

What the provider does with your data is set by **its** terms and privacy policy, and by your account settings with it. For example, some free tiers may use requests to improve their models. Check your provider's policy before sending anything you consider confidential.

## learn.unity.com (Unity Learn Content)

When you browse or open Unity Learn content, GuideRail loads pages, images and videos from learn.unity.com and the services it uses (including cdn.sanity.io and YouTube thumbnails), as a web browser would. Videos are played through a small server that runs only on your computer (127.0.0.1).

## What's stored on your computer

- **API keys and settings:** Unity's per-user preferences (EditorPrefs). Never in your project.
- **Unity Learn progress:** `%LOCALAPPDATA%\LearnWindow\progress.json` on Windows, or the equivalent local application data folder elsewhere.
- **Learning projects:** in your Unity project's `LearningProjects` folder. This includes your plan, tutorials, progress, and the questions you asked with their answers. It's in your project folder, so it's included if you share or commit the project.
- **Deleted learning projects:** moved to `LearnWindow\deleted-projects` in your local application data folder, so you can undo. Delete them there to remove them for good.

## Questions

Open an issue at https://github.com/ngrigsby/GuideRail/issues.
