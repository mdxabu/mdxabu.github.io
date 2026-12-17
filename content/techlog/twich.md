---
date : '2026-12-17T23:09:37+05:30'
draft : false
title : ' A CLI for Twitch & YouTube Chat'
toc : false
comments: true
otherBlogs: true
audio: true
tags: ["Open source","YouTube","Twitch","CLI","Golang"]
image: "https://cdn.theatlantic.com/thumbor/6qfVcgYTpN7FB6ZDTYQTVhvGdAA=/0x104:2000x1229/1600x900/media/img/mt/2017/03/Aristotle1/original.jpg"
---


*How a practical streaming problem became a small terminal client for Twitch
and YouTube*

When I stream, I have only one monitor. I still want to keep an eye
on chat, but switching away from the game or stream dashboard is distracting,
and I do not always have another screen available. I wanted a simple chat
client I could leave in a terminal: one place to read Twitch chat, YouTube
Live chat, or both.

That is why I built **twich**. The goal was to enter a channel name or stream
identifier and start reading public chat without signing in or configuring
developer credentials. This post walks through the design, how the two chat
sources reach the terminal, and the trade-offs behind the implementation.

## What “no sign-in or API key” means here

The project does not ask the streamer or viewer to provide an account, OAuth
token, or developer API key. It uses Twitch's anonymous IRC connection for
public channel chat. For YouTube, it fetches the channel's public live page to
find the active video ID, then uses the Python `pytchat` package to read that
video's live chat.

So “no API key” is an accurate description of the user setup; “no network
interfaces or APIs involved” would not be. The client still makes network
requests and depends on public service behavior. In particular, YouTube page
parsing and third-party chat retrieval are not a guarantee of stable,
officially supported access. A platform change can break them, and private or
otherwise restricted streams are outside the project's scope.

## The shape of the solution

The command-line interface is written in Go with Cobra. Its `chat` command
accepts either or both sources:

```sh
twich chat --twitch streamer_name --youtube @channel
twich chat -t streamer_name
twich chat -y https://www.youtube.com/@channel
twich chat -y JFfPyuo67E8
```

For YouTube, the input can be a channel handle, a channel URL, or a video ID.
When given a channel, the client looks for its current live stream. Twitch
only needs a channel username. Neither source requires credentials.

At a high level, the data flow looks like this:

![](images/twich/twich-flow.png)

The two sources are started independently, so a user can choose Twitch,
YouTube, or both. Each source produces messages asynchronously, and the Go
process brings them together at the terminal rather than trying to combine
them through a separate server or database.

## Twitch: anonymous IRC

The Go code uses `go-twitch-irc` and constructs a `NewAnonymousClient`. It
registers a callback for incoming private-message events, joins the requested
channel, and connects. The callback takes the display name and message text
and sends them to the shared formatter.

This keeps the Twitch side lightweight: no account setup or token handling is
needed for reading public chat. It also means the tool is a reader, not a
moderation client. It does not authenticate as a moderator, send messages, or
provide privileged channel features.

## YouTube: resolve first, then read

A YouTube handle is not itself the live chat identifier. The Python proxy
bridges that gap in two steps:

1. It normalizes a channel input into a `/live` page URL (or accepts an
   11-character video ID directly).
2. It fetches the page with `httpx`, follows redirects, and searches the HTML
   for a video ID. The current implementation checks a canonical watch URL,
   embedded `videoId` data, and a `/watch?v=` URL.
3. It passes the resolved ID to `pytchat`, polls while the chat is alive, and
   writes each author/message pair as a JSON line to standard output.

The Go process reads those JSON lines, decodes them, and sends the messages to
the same formatter used for Twitch. This small line-oriented boundary keeps
the two implementations loosely coupled: Python owns YouTube-specific page
and chat handling, while Go owns the CLI and terminal presentation.

## Why combine Go and Python?

Go fits the command-line coordinator well. Cobra handles flags and help, and
goroutines make it straightforward to listen to both sources at the same
time. The Twitch IRC dependency is also available directly as a Go library.

For YouTube, the project reuses `pytchat` rather than implementing a chat
client from scratch. The Python script is embedded in the Go binary with
`go:embed`, so users do not need to locate a separate proxy script. When
YouTube chat is requested, Go writes the embedded script to a temporary file
and starts it with `python3`.

Embedding the script simplifies distribution, but it does not make the
application a completely self-contained executable: YouTube support still
needs Python 3 and the packages in `requirements.txt`. Twitch-only use does
not need the Python runtime. The Docker image packages both runtimes and
dependencies together for containerized use.

## Keeping concurrent output readable

Messages from both services can arrive close together. The formatter adds a
local receive-time timestamp, a source label (`[TW]` or `[YT]`), a username,
and the message text. It uses different colors for the two platforms and
assigns a color to each observed username, helping distinguish speakers in a
busy terminal.

A mutex protects the final terminal write so messages do not print on top of
one another. The timestamp is when this program receives and prints a message,
not a timestamp supplied by the originating platform.

## Installation and Docker

To build from source, install Go 1.25.5 or later. You also need Python 3 and
the project dependencies if you plan to read YouTube chat:

```sh
python3 -m pip install -r requirements.txt
go build -o twich .
./twich chat --twitch streamer_name --youtube @channel
```

The Dockerfile builds the Go executable in a Go builder image, then copies it
into a smaller Python runtime image and installs the Python requirements.
After building the image, the same CLI arguments can be passed to it:

```sh
docker build -t twich .
docker run --rm -it twich chat --twitch streamer_name --youtube @channel
```

This makes the container convenient when the host does not have Go or Python
installed. It still needs outbound network access to the selected chat
services.

## Trade-offs and current limitations

This project optimizes for a small, low-friction reader rather than a complete
streaming dashboard. That keeps the interface simple, but there are important
limitations:

- YouTube channel lookup depends on the structure of a public webpage. The
  implementation uses regular expressions against page HTML, which can change
  without notice.
- YouTube chat depends on `pytchat` and the service behavior it relies on.
  Neither that dependency nor the page structure should be treated as a
  permanent public API contract.
- The client is read-only and targets public live chat. It does not handle
  private streams, moderation, sending messages, or account-specific access.
- The Go process is designed to keep running while chat is active. More
  graceful cancellation, reconnect behavior, and clearer reporting of Python
  proxy failures would improve long-running reliability.
- The current terminal output is intentionally simple; it does not provide
  filtering, search, message history, or a configurable layout.

These are useful boundaries for a first version, not reasons to hide the
implementation's dependencies. A sensible next step would be to improve
failure reporting and shutdown behavior, then add integration tests around
input resolution and the subprocess message format.

## Why build it?

The project started with a personal constraint: I wanted to stream and read
chat without needing a second monitor. Building a small CLI let me turn that
constraint into a focused tool. It also made the architecture tangible:
connect to one source, resolve another source's live identifier, normalize
both into a common message shape, and present them in one place.

That is the core of **twich**: not a replacement for a full creator dashboard,
but a compact companion for keeping public Twitch and YouTube chat visible
from the terminal.

YouTube chat fetching is still under development, but it works fine for Twitch!

[Github Repo](https://github.com/mdxabu/twich)


> If you like this project, please consider sponsoring me. Your support motivates me to build more projects like this!

<iframe src="https://github.com/sponsors/mdxabu/button" title="Sponsor mdxabu" height="32" width="114" style="border: 0; border-radius: 6px;"></iframe>