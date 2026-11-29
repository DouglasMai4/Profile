---
title: "What if artificial intelligence were part of my desktop?"
description: "How my curiosity about small AI models led me to build GNOME Copilot, a local, private AI assistant integrated into Linux."
pubDate: 2026-11-29
tags:
  - Linux
  - GNOME
  - Artificial Intelligence
  - Rust
  - Open Source
---

# What if artificial intelligence were part of my desktop?

Anyone who knows me knows how much I enjoy Linux. Besides being the operating system I use every day, it is also an environment that allows me to experiment, customize, and explore different ways of interacting with my computer.

Recently, I started exploring something that caught my attention: small artificial intelligence models capable of performing tasks directly on a device without relying on cloud infrastructure.

That's how I came across [Cactus Compute](https://cactuscompute.com/).

What surprised me the most was discovering that some of their models were only a few dozen megabytes in size. Quite different from the multi-gigabyte models we usually come across when researching local AI.

And that got me thinking about an interesting possibility:

What if I could use these models to interact with my own operating system?

That's how [GNOME Copilot](https://github.com/DouglasMai4/gnome-copilot) came to life.

## Artificial intelligence beyond conversations

When we think about artificial intelligence today, we often associate it with a chat interface.

We type a question, receive an answer, and depending on what we need to do, use that information in another application.

But does this always have to be the way we interact with artificial intelligence?

With GNOME Copilot, the idea is a little different.

I want to be able to ask my computer to open an application, adjust the volume, enable dark mode, or find a particular setting without having to manually navigate through different menus.

These are relatively simple tasks that, individually, might not even justify the use of artificial intelligence.

But what makes this interesting is the possibility of creating a different way to interact with the operating system.

Instead of needing to know exactly where a particular feature is located, I can simply express what I want to do.

And all of this without sending a request to an external server.

## Do we always need such large models?

One of the most interesting aspects of this project is exploring a different approach to using artificial intelligence models.

We're used to seeing increasingly capable models being released, with billions of parameters, large context windows, and impressive abilities.

But to open Firefox, do we really need a model capable of solving complex mathematical problems or writing an entire application?

In GNOME Copilot, I use three different models from Cactus Compute:

- **Needle 3**, approximately 35 MB, responsible for interpreting requests and identifying actions.
- **Whistle**, approximately 17 MB, responsible for speech transcription.
- **Mirage**, approximately 22 MB, responsible for reading text displayed on the screen.

Each model has a very specific responsibility.

Needle doesn't need to understand images, just as Mirage doesn't need to decide which actions should be performed on the system.

There is a separation of responsibilities that, interestingly enough, resembles concepts we already use in traditional software development.

Instead of relying on a single, extremely capable model, we can combine specialized tools to solve a larger problem.

And perhaps there is still plenty of room to explore this approach in applications that use artificial intelligence.

## When models start working together

One of the features I find most interesting in GNOME Copilot is the ability to interact with elements that are visible on the screen.

Imagine asking the assistant to click a button labeled "Save."

Needle interprets my request and identifies that a click action needs to be performed. Mirage analyzes the screen and identifies where that text is located. The application then uses this information to perform the action.

Needle doesn't need to know the coordinates of the button, and Mirage doesn't need to interpret my intent.

Each model solves a different part of the problem.

This same approach makes it possible to chain actions together. For example, I can ask the assistant to open the system settings and click on the Bluetooth option.

These are small interactions, but they demonstrate some interesting possibilities when we start combining different models with the capabilities offered by the operating system itself.

And there is an important detail: decisions about which actions are allowed remain under the application's control. Sensitive operations, such as shutting down the computer or executing shell commands, require confirmation.

Artificial intelligence interprets the intent, but it doesn't need unrestricted control over the system.

## A different perspective on accessibility

During development, I also started thinking about the possibility of interacting with the assistant using voice.

At first, we might see this simply as a matter of convenience. After all, speaking a request can be more comfortable than typing it.

But this possibility also opens the door to thinking about accessibility.

Someone with motor impairments, for example, could benefit from an alternative way of performing certain actions on a computer.

Besides interpreting voice commands, GNOME Copilot also allows users to dictate text directly into other applications and select text displayed on the screen, even in situations where the application itself doesn't allow text selection.

There are still limitations. The speech transcription model, for example, doesn't currently support Portuguese.

But I find it interesting how a project involving artificial intelligence can explore possibilities beyond productivity and automation.

I don't intend to present GNOME Copilot as a complete accessibility solution, but I believe there is a promising direction worth exploring.

## Exploring a different ecosystem

Another interesting aspect of this project is the opportunity to work with technologies outside my usual toolkit.

GNOME Copilot consists of a GNOME Shell extension, a daemon written in Rust, communication through D-Bus, and a preferences application built with GTK4 and libadwaita.

Much of my professional experience revolves around developing web applications and backend services.

Building something that integrates directly into a desktop environment involves a different context, with different tools, limitations, and possibilities.

I've also been exploring Rust, and this project represents another opportunity to become more familiar with the language and its ecosystem.

It's one of the things I enjoy most about developing personal projects: being able to experiment with technologies and ideas that might not otherwise find a place in my professional routine.

We don't always need to build something with the intention of turning it into a product. Sometimes, the experience of building it is what makes the project worthwhile.

## Privacy as part of the architecture

From the initial concept of GNOME Copilot, local processing has been a core characteristic of the project.

Requests, voice recordings, and screen captures are processed directly on the computer. An internet connection is used to download models, not to interpret user requests.

This becomes particularly relevant when we're building a tool capable of accessing information displayed on the screen or using the microphone.

That doesn't mean every AI application needs to run locally, nor that small models can replace larger ones in every context.

But I believe it's worth questioning when we actually need to send information to external infrastructure.

If we can solve a particular problem directly on the user's device, why not explore that possibility?

## There is still much more to explore

GNOME Copilot is a recent project and is still evolving.

There are limitations in the models, features that can be improved, and many possibilities I'd still like to explore.

One of them is adding a lightweight conversational model, allowing the assistant to answer questions while maintaining its local-first approach.

But beyond building an assistant for Linux, this project has been an opportunity to explore a different way of using artificial intelligence.

We don't always need the most powerful model, the largest infrastructure, or the most complex technology available.

Sometimes, we just need the right tools working together to solve a specific problem.

And perhaps one of the most interesting things about the future of artificial intelligence isn't just how much models will be capable of doing, but also how close they can become to our everyday lives.

If you're curious about the project, the source code is available on [GitHub](https://github.com/DouglasMai4/gnome-copilot). Contributions, suggestions, and feedback are always welcome!
