---
title: "My conference paper submission checklist"
date: 2026-12-07
layout: post
---

As a fourth-year PhD student, I have submitted quite a lot of conference papers
by now (with varying degrees of success lol)

Whenever I forget to do something for a paper I'm working on, I add it to my
checklist so that I never forget to do it again

It's good to have a checklist so that you don't have to worry about whether you
did or didn't do some obscure thing that will get your paper desk-rejected

Here is the current state of my checklist as of December 2026

I've tried to order these by the order I do them

# Writing checklist

*This is all stuff pertaining to the actual content of the paper*

- Make sure that the narrative of the paper comes through if you only look at
  the figures and tables and their captions
    - This is how most people "read" your paper, so you should make sure to
      cater to those people
    - This basically comes down to having a big "system architecture" diagram
      and making sure that your terminology is consistent across the captions
    - If the figures and tables don't tell a cohesive story, that usually means
      there is some critical component of your research that is under-explained

**Make sure that every figure (diagrams and charts) are legible even when viewed
in grayscale.**


# Submission checklist

*This is all stuff pertaining to the submission of the paper, not the content*

**Use `aspell` to spellcheck every word of your LaTeX source right before
submitting.**

Do this right after you and all your collaborators are done working on the paper
because it would suck to make a spellcheck pass only for someone to edit
something at the last minute and introduce new typos that slip through. I
usually encode this as a `Makefile` rule as seen below.

```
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
      insert `?` into the margins of the PDF output whenever you have a figure
      or table that is not referenced in the text
- Ensure that all citations and references have resolved correctly in the final
  PDF
    - You can do this by `Cmd F` searching for `??` which LaTeX will insert
      anywhere that it cannot resolve a reference