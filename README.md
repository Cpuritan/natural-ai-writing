# Natural AI Writing

## What makes a paragraph sound like AI?

> Flexible meeting points give delivery services more options. This flexibility, however, introduces new challenges for route planning.

The second sentence picks up *flexibility* from the first, so the paragraph reads smoothly. But what exactly has become harder to plan? The phrase *new challenges* could finish a paragraph about almost any change to a delivery service. The reader still has to supply the explanation.

This is one kind of writing people have in mind when they say a passage “sounds like AI.” A paragraph announces that a problem matters, calls it complex, and moves on just where the explanation ought to begin. The same habit can show up in a research introduction, a technical explanation, or an answer to an everyday question. This repository collects writing instructions for AI assistants working in English and Chinese. At their center is a question worth asking of any sentence: **What does the reader know at this point, and what can they now understand that they could not understand a sentence ago?**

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

`AGENTS.md` approaches natural expression through six choices a writer makes:

- **Where to begin and how much to explain.** Start with the reader’s main question. Give a direct answer when it is enough, and explain the reasoning when the reader needs it.
- **How to organize a paragraph.** Develop one main idea at a time. Each sentence should add something the reader needs. Use a list or table when the material is easier to compare or act on in that form.
- **How to connect one sentence to the next.** Follow the **given–new principle**. Begin with something the reader can already identify, then introduce the next idea. Repeat a key term when it helps the reader keep track of what is being discussed.
- **How to choose words and shape sentences.** Choose subjects and verbs that make clear who or what is doing what. Keep closely related ideas together, and split a sentence when its clauses and qualifications become hard to follow.
- **What sounds natural in each language.** In Chinese, an obvious subject can often be left unstated. In English, the passive voice can help a sentence begin with the person or thing the reader is already following.
- **How far a claim can go.** State the conclusion plainly and keep the conditions, scope, and uncertainty that affect its meaning. A reader should be able to tell what the evidence supports.

## Using the guidelines

The full instructions are in `AGENTS.md`. They cover Chinese and English prose, from short answers to extended academic and technical explanations.

To use them in a single Codex project, place `AGENTS.md` at the project root. To use them across projects, place it in your Codex home directory, normally `~/.codex/`. If you already have an instruction file there, merge in the passages you want to adopt. Start a new chat in the project to load the updated instructions. [Codex guide to AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
