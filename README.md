# Generative AI for Legacy Mainframe Documentation

Can a language model write usable documentation for decades-old COBOL programs? In my tests it could. A four-agent workflow using Claude 3.5 Sonnet averaged 10.8 out of 12 in human review, and the same workflow with a 9B open-source model running locally averaged 10.4.

Master’s thesis, MSc in Data Science for Economics, University of Milan, 2024. Written during an internship at Euronext Securities Milan.

**Read it:** [thesis (PDF)](MasterThesis_Sturla.pdf) · [slides (PDF)](Slides_Presentation.pdf)

The code and the project prompts are confidential, so this repository contains only the thesis and the slides.

## The problem

Many financial systems still run on mainframe code that few people can read. The developers who wrote it are retiring, and the documentation is often thin. The goal was to generate functional documentation directly from the source code.

## What I compared

- **Direct:** the whole program goes to one model. The open-source version writes the document section by section.
- **Chain (MapReduce):** the program is split into chunks, summarised, then recombined. This helps when the code does not fit in the model’s context window.
- **Multi-agent:** a generator, a reviewer, an improver and a polisher work on the document in turn, retrieving code snippets as they go.

The main test case was a COBOL application of about 7,000 lines. I also tried EGL and PL/I programs, with comparable quality.

## Results

Each document was scored from 1 to 3 on completeness, clarity, consistency and accessibility, for a maximum of 12.

| Approach | Model | Human score | LLM score | Time | Cost per document |
| --- | --- | --- | --- | --- | --- |
| Multi-agent | Claude 3.5 Sonnet | 10.8 | 12 | 1 min | about $5 |
| Multi-agent | CodeGeeX4 9B (local) | 10.4 | 12 | 10 min | no API cost |
| Direct | Claude 3.5 Sonnet | 10.4 | 12 | under 1 min | $2–5 |
| Direct | CodeQwen 1.5 7B (local) | 9.3 | 9 | 5 min | no API cost |
| Chain | CodeQwen 1.5 7B (local) | 8.6 | 8 | 50 min | no API cost |

- The multi-agent workflow brought a small local model close to a commercial one.
- The LLM judge was more generous than people on the strongest outputs, so human review still matters.
- Removing the comments from the code made the documentation noticeably less detailed.

## Scope

This was a feasibility study on a small set of real programs, not all of them scored with every approach, so the scores are indicative. Human scores are the average of two COBOL developers and me.

## Tools

Python, LangChain, Ollama, Claude, CodeQwen, CodeGeeX4, ROUGE and BERTScore.
