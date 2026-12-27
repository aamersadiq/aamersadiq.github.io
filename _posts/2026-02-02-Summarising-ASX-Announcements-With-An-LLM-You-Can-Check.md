---
layout: post
title: "Summarising ASX Announcements With an LLM You Can Check"
date: 2026-02-02
last_modified_at: 2026-02-02
categories: [ai, architecture]
tags: [llm, evaluation, tracing, langfuse, claude, python]
description: "A pipeline that turns ASX company announcements into short summaries, and the tracing and evaluation around it that show whether those summaries can be trusted. Includes the real numbers: two failed test runs, what they taught us, and what it took to pass."
excerpt: "An LLM can summarise a company announcement in seconds. The harder question is whether the summary is right. This post walks through a solution for ASX announcements, and how tracing and evaluations got it to results we could accept."
---

Companies listed on the Australian Securities Exchange (ASX) publish a steady stream of announcements, usually as PDFs. If you follow a few of them, you want the main points quickly: the result, a capital raising, a change of director. Finding them often means reading several pages.

This is a good job for an LLM. Give it the PDF and it returns a clear, confident summary in seconds.

The harder question is whether that summary is *right*. One that says profit was $5 million reads just as well when the document says $3 million, and you would only find out by checking the PDF yourself.

This post walks through a solution I built for this. It covers what it does and briefly how it works, then focuses on **tracing and evaluations**: how we measured the summaries, what the first test runs got wrong, and what we changed to get results we could accept.

**The code is on GitHub: [github.com/aamersadiq/pdf-summaries](https://github.com/aamersadiq/pdf-summaries).**

## What it does

The announcements cover results, quarterly reports, capital raisings, director changes and trading halts. The solution takes each PDF, writes a short summary, checks it, and saves it in a database with a record of how it was made.

| The need | What we built |
|----------|---------------|
| Summaries without manual work | Drop a PDF in a folder. It is picked up, summarised and filed |
| The same shape every time | A headline, the announcement type, key points, and key figures with their page numbers |
| Nothing goes missing | Every PDF ends up as done, failed with a reason, or marked as a duplicate |
| Wrong figures caught early | Every figure is looked up in the PDF. If one is not found, the summary is held for a person |
| No advice or hype | A tone check holds wording that reads like a recommendation |
| A person has the final say | Reviewers approve, reject or ask for a new summary. A published one can be taken down at once, with a reason |
| No surprise bills | A daily and a monthly spending limit on live work |
| An answer to "where did this come from?" | Each summary records its model, prompt version, time and cost |

The rule behind all of it: **never put a figure or fact in a summary that isn't in the source document.**

## How it works, briefly

<img src="{{ site.baseurl }}/images/blog/asx-pdf-summaries/processing-flow.svg" class="fullsize-image" alt="A PDF is registered, summarised by Claude and checked by code. If the checks pass, it is published. If one fails, it is held until a person approves it, rejects it or has it run again.">

- **A worker** written in Python looks in the input folder every 30 seconds. It reads the announcement ID from the file name and hashes the content, so the same document isn't paid for twice.
- **Claude reads the PDF itself**, both text and page images, so tables and scanned pages aren't lost in a text conversion. The model returns structured data, and code turns that into the text people read.
- **PostgreSQL is the official record** of every document, summary, decision and model call.
- **A free local model**, through Ollama, stands in for Claude during development.
- **Everything runs in Docker Compose.** One command starts it, and one command removes it.

For now it takes documents of up to 10 pages. Longer ones are refused with a clear reason, because long documents need their own design and their own testing.

None of this is unusual. What makes the output usable is the next two sections.

## Tracing: seeing what happened

A normal application gives the same output for the same input. An LLM may not, and when a summary is wrong there is no stack trace to read. You need a record of what the model was sent, what it answered, and what happened next.

A **trace** is that record for one piece of work. Here, it's one attempt to summarise one PDF:

```
summarise-document
├─ register      announcement ID, file hash
├─ claim         which attempt this is
├─ summarise
│  └─ generation the model call: prompt, answer, tokens, cost, time
├─ checks
│  ├─ format
│  ├─ numbers
│  └─ tone
├─ save
└─ move
```

I used [Langfuse](https://langfuse.com), an open source tool for this, hosted alongside the application. Each check pins its result to the trace as a **score**, so a reviewer can open one page and see the prompt, the summary, and why it was held.

Three decisions worked well:

1. **The application decides, Langfuse shows.** The checks and the reviewer decide whether a summary is published, and the result is saved in our own database. Langfuse is where people look at it. If Langfuse is down, documents still get processed and held summaries stay held.
2. **Every model call is recorded, including the failed ones.** An answer in the wrong format still costs money, so it still gets counted.
3. **Reviews happen where the evidence is.** Held summaries go into a Langfuse review queue. The reviewer's decision comes back to the application, which checks it before publishing anything.

Tracing doesn't make the output better by itself. It gives you the evidence to work out *why* something was wrong, and evaluations depend on that.

## Evaluations: knowing whether it's good

"I read a few and they looked fine" is not a test. We used three kinds of checker, because each one catches things the others miss.

| Checker | What it's good at | When it runs |
|---------|-------------------|--------------|
| **Code** | Exact rules: is every number in the PDF? Is the headline too long? | Every summary. Free and instant |
| **An LLM as judge** | Meaning: does the PDF actually support this claim? | A 5% sample of everyday summaries, and all summaries when we try out a new prompt or model |
| **A person** | Judgement: is this one really wrong? | Summaries that failed a check. They are **held**: saved, but not published until a person decides |

They are used at two points: on everyday summaries as they are made, and on a fixed set of documents when we want to change something, such as the prompt or the model.

### Checks on every summary

Plain code checks the format, the numbers and the tone. The numbers check matters most: it takes each figure in the summary and looks for it in the PDF. If any check fails, the summary is held, not published.

After that, a stronger model grades a random sample from 1 to 5 for **faithfulness**: is everything in the summary supported by the document? A score of 3 or less takes the summary down and sends it to a person. If a person has already decided, their decision stands.

### The evaluation set that guards every change

Prompts are easy to change and hard to predict. A small edit that fixes one summary can quietly damage ten others. To catch that, you need an **evaluation set**: a fixed group of real documents, each with an answer key, that you test against every time.

Ours lives in the repo's [`evals` folder](https://github.com/aamersadiq/pdf-summaries/tree/main/evals):

| Part | What it is |
|------|------------|
| Documents | 33 real ASX announcements: results, quarterlies, capital raisings, exploration updates, trading halts and a few deliberately tricky ones. The PDFs themselves are kept out of the public repo |
| Answer keys | One per document: the facts a good summary must include, and the mistakes it must not make. The model drafted them and a person checked every one |
| Manifest | The list of documents, each with a fingerprint, so a changed file is noticed |

An answer key is short. This one, simplified, is for a trading halt:

```yaml
must_include:
  - Trading is halted at the company's request
  - The halt is pending news of a proposed capital raising
must_not_include:
  - The capital raising has already been completed
```

The evaluation set isn't used for everyday summaries. It's used when we change something, in what we call a **full run**:

1. The model writes a new summary of every document in the set.
2. Code checks each one for format, numbers and tone.
3. The judge marks each one against the PDF and its answer key.
4. The totals are compared with fixed limits, and the run passes or fails.

The limits live in a file under version control, so nobody can move them quietly.

## What happened when we ran it

This is where the work paid off, because **the first run failed.**

| Measure | Limit | Run 1 | Run 2 | Run 2, re-scored |
|---------|-------|-------|-------|------------------|
| Average faithfulness (1 to 5) | 4.5 | 4.88 | 4.91 | 4.91 |
| Lowest faithfulness | 3 | 4 | 3 | 3 |
| Key facts included | 85% | 91% | 89% | 89% |
| Correct format | 100%, later 95% | 87.9% | 97.0% | 97.0% |
| Numbers found in the PDF | 100% | 84.4% | 93.8% | 100% |
| Forbidden statements | 0 | 0 | 0 | 0 |
| **Result** | | **Failed** | **Failed** | **Passed** |

### Run 1: the checker was wrong, not the model

The numbers check failed on five summaries, which looked alarming. But when we compared the rejected figures with the PDFs, every one of them was there. **Our check was misreading the documents.** For example, it read "(35%)" as minus 35, because accountants put negative numbers in brackets.

So we fixed the check, and ran it again on the saved summaries. That cost nothing, because no model had to be called.

The format failures were real. Four headlines were longer than the 120 character limit. We changed one rule in the prompt, asking for about 12 words and never more than 15, and left everything else alone.

### Run 2: better, still not there

Headlines over the limit went from four to one. Two number failures were left, and again the figures were in the PDFs. In one, "850m" was a depth in metres, and the check had read it as 850 million.

The judge caught something the code never could. In that same announcement, the summary described a *depth* of 850 metres as a *length*. The number was right and the meaning was wrong. It scored 3 out of 5.

### The re-score, and a limit we changed

We fixed the two misreadings and scored the saved summaries again, still without calling a model.

We also changed a limit, and that deserves to be said openly. The format mark went from 100% to 95%. One headline that is a single character too long shouldn't fail a whole release, and in live use that summary is held for a person anyway. **The numbers limit stayed at 100%.** The original run is still recorded as failed, next to the re-score that passed.

A person then accepted that result as the baseline. The next prompt or model has to do about as well, or it doesn't go live.

The two full runs cost US$6.52 together, and each took under eight minutes. That is cheap for knowing whether a change helped.

## When something changes

This is the reason we created the evaluation set. Say you improve the prompt. The new summary of one document looks better, but what did the change do to all the others? You can't tell by reading a few.

So we keep the old prompt, save the new one as a new version, and do a **full run**: the new version summarises all 33 documents, and every summary is checked and marked against its answer key. If it passes the limits and holds up against the last accepted results, the new version can go live. If not, the old one stays.

The same idea works for any change, not only the prompt:

| What changes | How we test it |
|--------------|----------------|
| The summary prompt | Full run with the new version |
| The summary model | Full run with the new model |
| How the PDF is sent to the model | Full run |
| The judge, or its prompt | Full run, to set a new baseline |
| A check or a limit | Score the saved summaries again. No model is called, so it's free |
| The evaluation set itself | Full run, compared only on the documents both sets share |

### Changing the model

Models are replaced often, and a newer one isn't automatically better at your task. It may write longer headlines, leave out a fact the old one included, or cost more for the same result. The model name is a setting, so switching is easy. Deciding whether to switch is what the evaluation set is for.

1. **Run the same evaluation set with the new model and the same prompt.** The model is then the only difference.
2. **Check it against the fixed limits**, exactly as before.
3. **Compare it with the accepted baseline.** Average faithfulness may drop by no more than 0.1, and the key facts included by no more than 2 percentage points. A model can pass every limit and still fail here, because it's worse than what we already have.
4. **If it falls short, adjust the prompt as a second step.** A prompt tuned for one model may not suit another. Changing both at once would hide which one made the difference.
5. **Look at cost and time too.** Both are recorded for every run.
6. **A person accepts the result**, and only then does the live setting change.

### Changing the judge

A new judge may simply mark harder or softer, so its scores can't be compared with the old ones. The evaluation leaves that comparison out and says so in the report. The current summary model then needs a fresh run with the new judge, to set a new baseline.

## What I'd take to the next LLM project

1. **Write down what "good" means before tuning the prompt.** Without a limit, every result looks acceptable.
2. **Test your checks too.** Every numbers failure in our two runs was a fault in the check. If we'd trusted it blindly, we would have "fixed" a prompt that was already right.
3. **Use code where code will do.** It's free, instant, and gives the same answer every time. Keep the LLM judge for meaning.
4. **Save the outputs of every run.** Then you can improve a check and score again for free.
5. **Change one thing at a time.** We changed one rule in the prompt, so we knew what moved the result.
6. **Keep a person in charge of the exceptions.** The aim isn't to remove people. It's to send them only what needs a decision.

## What it doesn't do yet

- The numbers check doesn't cover dates, or numbers written as words.
- It takes documents of up to 10 pages. Longer ones need their own design.

## Try it

You need Docker and nothing else. The default model is local and free.

```
git clone https://github.com/aamersadiq/pdf-summaries.git
cd pdf-summaries
docker compose run --rm init
docker compose up -d --wait
```

The first start downloads several gigabytes, so give it time. Then drop a PDF into `data/input/`, with the 8-digit announcement ID in its name, such as `BHP_02791234.pdf`.

The repo also has the longer write-ups:

- [Tracing and evaluations](https://github.com/aamersadiq/pdf-summaries/blob/main/docs/TRACING_AND_EVALUATIONS.md): every check, score and limit, with a diagram of the full flow.
- [A guide to Langfuse](https://github.com/aamersadiq/pdf-summaries/blob/main/docs/LANGFUSE.md): for anyone new to it.
- [Architecture](https://github.com/aamersadiq/pdf-summaries/blob/main/docs/ARCHITECTURE.md): how the parts fit together.

## Final thoughts

Calling an LLM is now the easy part of a project like this. Trusting what comes back is the real work, and that trust has to be earned with evidence.

Tracing shows you what happened. Evaluations tell you whether it was good enough. Together they turn "it looks fine to me" into something you can measure, explain and improve, and they let you change a prompt or a model with confidence.

If you're starting your own LLM project, you don't need all of this on day one. Collect ten real documents, write down what a good answer must include, and check every change against them. You'll learn more from that than from any amount of prompt tweaking.

Thanks for reading. If you try the solution or have a different way of testing LLM output, I'd be glad to hear about it.
