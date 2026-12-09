---
title: "My research paper submission checklist"
date: 2026-12-07
layout: post
---

As a fourth-year PhD student, I have submitted quite a lot of conference papers
by now (with varying degrees of success). Paper submission deadlines (at least
in my lab) are unavoidably frantic and rushed, so I'm always looking for ways to
reduce stress on me and my collaborators whenever I can.

One useful thing I do is this: whenever I forget to do something for a paper I'm
working on, I add it to a monotonically increasing checklist so that I never
forget to do it again.

It's good to have a checklist so that you don't have to worry about whether you
did or didn't do some obscure thing that will get your paper desk-rejected.
So in this blog post, I am going to provide a snapshot of my current paper
submission checklist as of December 2026. I've tried to roughly order them in
the order in which I typically cross them off for each paper submission.

## Writing checklist

This section is all stuff pertaining to the actual content of the paper.

**Make sure that the narrative of the paper comes through if you only look at
  the figures and tables and their captions.**

This is how most people "read" your paper, so you should make sure to cater to
those people. This basically comes down to having a big "system architecture"
diagram and making sure that your terminology is consistent across the captions.
If the figures and tables don't tell a cohesive story, that usually means there
is some critical component of your research that is under-explained.

**Read through only the first paragraphs of each section and make sure the paper
still makes sense.**

If you read only the first paragraphs of each section and it reads as disjoint,
that is usually a symptom that your paper has some structural or flow issues
that need to be resolved. You should also use this pass to make sure that your
terminology is consistent throughout all the sections of your paper. It's pretty
common to use different words to refer to the same thing, especially if you have
collaborators working in different sections in parallel. For example, in my most
recent submission, we used the terms "storage node" and "data node"
interchangeably throughout the paper. This might not seem like an issue to you
as the person who did the research, but it is very confusing for readers who are
not as familiar with your work as you are.

When people skim a paper, they tend to pay the most attention to the paragraphs
that appear at the start of each section so you should write your paper such
that each section has a section summary paragraph at the start that gives
readers a broad-strokes preview of what to expect. Here's an example from
section 5 of the seminal Borg paper from Google.

People also use this summary paragraphs to decide which sections to read
in-depth and which to simply skip over.

*One of Borg's primary goals is to make efficient use of Google's fleet of
machines, which represents a significant financial investment: increasing
utilization by a few percentage points can save millions of dollars. This
section discusses and evaluates some of the policies and techniques that Borg
uses to do so.*

This is a good example of a simple paragraph that provides a concise overview of
the section that follows. Thye do not need to be very long!

**Read through the first sentences of each paragraph within a section and makes
sure that each section makes sense.**

When most people skim a section, they really only read the first sentences of
each paragraph, so you should put some time into making sure that the first
sentences of each paragraph tell a coherent story and link to each other. The
first sentence of each paragraph should really be the topic sentence for that
paragraph. You might argue that this is a bit too prescriptive and formulaic,
but I would reply that in research papers, being a bit on the formulaic side
allows your research ideas and contributions to shine through the clearest,
which is the most important part. Here's an example of what I mean from Google's
highly influential 2015 Borg paper:

***A Borg alloc (short for allocation) is a reserved set of resources on a machine
in which one or more tasks can be run; the resources remain assigned whether or
not they are used.** Allocs can be used to set resources aside for future tasks,
to retain resources between stopping a task and starting it again, and to gather
tasks from different jobs onto the same machine — e.g., a web server instance
and an associated logsaver task that copies the server's URL logs from the local
disk to a distributed file system. ...*

Notice how, in this example, if you read just the first sentence and not the
rest of the paragraph, you still have a good-enough understanding of what an
alloc in Borg is. If you are interested in the details, however, you can read
the rest of the paragraph.

**Make sure that every figure (diagrams and charts) are legible even when viewed
in grayscale.**

Most people print out paper submission to read and usually print them out in
black-and-white, so it is imperative that all the figures in your paper are
understandable in black-and-white. This means that you should not rely solely on
color to differentiate different bars or lines. If you are using Matplotlib to
make a bar graph, for example, you can use the `hatch` parameter to fill each
bar with a unique pattern. Below is a simple example of this.

```python
import matplotlib.pyplot as plt
x: list[int] = range(1, 5)
y: list[int] = range(1, 5)
plt.bar(x, y, hatch="/")
plt.show()
```

## Submission checklist

This section is all stuff pertaining to the submission of the paper, not the content.

**Use `aspell` to spellcheck every word of your LaTeX source right before
submitting.**

`aspell` is a wonderful command-line utility that can be used to spellcheck
LaTeX source files. You can install it via Homebrew like so:

```bash
brew install aspell
```

After it is installed, you can invoke `aspell` on an individual LaTeX file like so:

```bash
aspell --lang=en --mode=tex check paper.tex
```

It'll step through each instance of what it thinks is a typo as well as
suggested corrected spellings. You can also press `i` to ignore it or `a` to add
it to your personal dictionary. I find myself ignoring or adding words to my
personal `aspell` dictionary all the time because there is a lot of
domain-specific jargon and acronyms in computer science papers that `aspell`
flags as typos when they are really not.

Do this right after you and all your collaborators are done working on the paper
because it would suck to make a spellcheck pass only for someone to edit
something at the last minute and introduce new typos that slip through. I
usually encode this as a `Makefile` rule as seen below.

```Makefile
spellcheck:
  for f in *.tex; do \
    aspell --lang=en --mode=tex check "$$f"; \
  done
```

With this rule, you can just run `make spellcheck` and it will run `aspell` on
every `.tex` file in your source directory.

- Use the `refcheck` package to make sure that all figures and tables are
  referred to at least once in the text
  - You just do `\usepackage{refcheck}` somewhere in the preamble, and it will
    insert `?` into the margins of the PDF output whenever you have a figure or
    table that is not referenced in the text
- Ensure that all citations and references have resolved correctly in the final
  PDF
  - You can do this by `Cmd F` searching for `??` which LaTeX will insert
    anywhere that it cannot resolve a reference

**Read through every single word of the Call For Papers (CFP) and make sure you
are doing everything you can to not get your paper desk-rejected.**

You've worked so hard on your paper; it would be a real shame if you just forgot
to do something and your paper automatically gets rejected without even getting
seen by a reviewer.

In particular, the CFP might be very particular about the font size, margins,
page limit, whether to include copyright metadata or not. If the submission is
double-blind, this is also a good time to make sure that the paper does not
contain any identifying information about you, your collaborators, or your
institution.

In some cases, it's hard to perfectly anonymize your submission, though. Like
what if your lab has some unique experimental testbed that nobody else has? In
this case, just do what you can and ask your advisor(s) for guidance.

## Conclusion

I hope this was useful!

It's a very good idea to maintain an ever-growing log of paper submission
checklist items to reduce the stress and confusion associated with submitting a
paper (usually there is enough of that already).

Writing a paper is already hard enough so it's nice to be able to turn your
brain off and cross items off a checklist instead of guessing and worrying that
you forgot to do something essential.
