# Natural AI Writing

## What makes a paragraph sound like AI?

> Flexible meeting points give delivery services more options. This flexibility, however, introduces new challenges for route planning.

The second sentence picks up *flexibility* from the first, so the paragraph reads smoothly. But what exactly has become harder to plan? The phrase *new challenges* could finish a paragraph about almost any change to a delivery service. The reader still has to supply the explanation.

This is one kind of writing people have in mind when they say a passage “sounds like AI.” A paragraph announces that a problem matters, calls it complex, and moves on just where the explanation ought to begin. The same habit can show up in a research introduction, a technical explanation, or an answer to an everyday question. This repository collects [writing guidelines](AGENTS.md) for people who use Codex or Google Antigravity in English and Chinese. At their center is a question worth asking of any sentence: **What does the reader know at this point, and what can they now understand that they could not understand a sentence ago?**

## The given–new principle

Consider how the delivery example reads when we follow the decision a route planner actually faces.

> Suppose a customer can meet a delivery van at either the library or the station. Which of those stops adds less travel depends on where the van goes before and after the pickup. Those neighboring stops can change as the planner tries different routes. A meeting point that saves a detour on one route may therefore add one on another.

*Which of those stops* refers to two places the reader can already picture. The sentence then introduces something new: the stops before and after the pickup. *Those neighboring stops* takes up that detail and explains why the choice of meeting point depends on the route. By the final sentence, the reader can see the planning difficulty that the first draft called a “challenge.”

This is the **given–new principle**. Begin with something the reader can already identify, whether it comes from the question, the preceding sentence, or shared knowledge. Use that familiar ground to introduce the next part of the explanation. Sometimes a repeated term does the job. Sometimes a short phrase brings two earlier facts together. After a sentence about growing flight demand and limited airport capacity, for example, *that gap between demand and capacity* gives the next sentence a clear subject. A word such as *therefore* earns its place when the reader has enough information to understand the inference.

## What else helps writing feel natural?

**Give background a job.** In an introduction about airport congestion, rising demand matters because the airport can handle only so many flights in a given period. That tension gives the reader a reason to care about scheduling. A broad opening about the importance of transportation delays the point where the paper’s own question comes into view.

**Choose a subject and verb that carry the meaning.** “Drivers can meet customers at several stops” lets the reader picture the arrangement immediately. “The implementation of flexible meeting arrangements” makes the reader unpack an abstraction before finding out who does what. The best choice also depends on the language. Chinese can often leave a familiar subject unstated. In English, a passive construction can be useful when it keeps the object already under discussion at the front of the sentence.

**Keep the limits of a claim where the reader can see them.** If a scheduling method reduced delays in two simulations, write “The method reduced delays in both simulations.” The final three words tell the reader how far the evidence reaches. Removing them would make the sentence shorter and the claim broader.

## What the guidelines cover

The instructions have three sections. The user's explicit requirements take precedence over the defaults.

- **General interaction, code, and LaTeX.** Use Simplified Chinese by default for conversation, task summaries, plans, and walkthroughs. In Python files and Jupyter notebooks, write comments in Chinese, label figures in academic English, and explain each plot in a Chinese comment immediately after the plotting code. Write LaTeX body text in paragraphs and preserve mathematical notation and template formatting. When shortening a passage, keep its claims within the limits of the original evidence.
- **Chinese writing.** Build each paragraph around one idea. A sentence can pick up a detail from the preceding sentence or bring together several earlier observations. Omit a repeated subject when the reader can still identify it. The section also covers sentence length, the use of bold in long-form prose, and how to choose a source that directly supports a claim.
- **English writing.** Give paragraphs a clear focus, use concrete subjects and verbs, and keep technical terms consistent. Choose tense and voice to suit the passage. When reporting a result, make clear how much certainty the evidence supports.

## Using the guidelines

Copy the contents of [AGENTS.md](AGENTS.md) to the file for your assistant and preferred scope. If that file already contains instructions you use, merge the passages you want to adopt.

| Assistant | Across projects | For one project |
| --- | --- | --- |
| Codex | `~/.codex/AGENTS.md` (default Codex home) | `AGENTS.md` at the project root |
| Google Antigravity | `~/.gemini/GEMINI.md` | `AGENTS.md` at the project root |

If you use both assistants in one repository, a single project-root `AGENTS.md` serves both. For details on how each assistant loads instructions, see the [Codex guide to AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [Google Antigravity rules guide](https://antigravity.google/docs/rules/).
