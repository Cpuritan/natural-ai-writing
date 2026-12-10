# Writing guidelines for more natural AI responses

## What makes writing sound like AI?

Ask whether a file was saved and you might get “The file-saving process has been completed successfully.” A colleague would probably say “Yes, I saved it.” Both answer the question, but the first makes the reader unpack a phrase about a process to find out what happened. That extra work is part of what gives writing an “AI voice.”

The same thing happens across a paragraph. Three neatly balanced bullets can turn out to be three versions of the same point. A sentence beginning with *therefore* can leave out the very step that would explain the conclusion. Even a short, confident answer can lose the limits of a finding when “It worked in our two trials” becomes “It works.” These guidelines pay attention to what the reader has to piece together and what they need to know to judge a claim.

## The given–new principle

The most useful place to look is often the boundary between two sentences. **Given** information is something readers already know from the question or the text so far. **New** information is what the sentence adds. Starting from something familiar gives readers a way into the next idea. Once that idea is familiar, a later sentence can build on it.

Suppose someone asks, *“Why did my old address come back when I refreshed the page?”*

**A first draft**

> The address field is populated from the server when the page loads. Furthermore, typing a new address updates the form in the browser. The Save button sends the new address to the server.

The facts are there. The reader still has to work backwards from the last sentence to figure out which address was on the server when they refreshed.

**A revision using given–new**

> Until you click Save, your new address is stored only in the browser form. Refreshing the page replaces what’s in the form with the address on the server. Since the server still has your old address, that’s the one you see again.

The revision starts with the **new address** from the question. The first sentence tells us where it is. Once **the form** is familiar, the second sentence can explain what refreshing does to it and introduce **the server**. The last sentence uses what we now know about the server to answer the question. Repeating the words *form* and *server* helps us follow the same two things throughout.

## Using the guidelines in Codex

[AGENTS.md](./AGENTS.md) contains the full instructions for writing in English and Chinese. They also cover when to split a sentence, when a heading earns its place, and when a passive construction helps keep a familiar subject in view. In Chinese, for example, an obvious subject can often be left out. In either language, the reader should be able to follow the explanation and see where the evidence ends.

For one project, place `AGENTS.md` in the project root. To use it across projects, place it in your Codex home directory, which defaults to `~/.codex/` (on Windows, `%USERPROFILE%\.codex\`). If you already have an `AGENTS.md` there, merge the writing guidance into it to preserve your other instructions. Start a new Codex chat in the project to pick up the file. [Codex guide to AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
