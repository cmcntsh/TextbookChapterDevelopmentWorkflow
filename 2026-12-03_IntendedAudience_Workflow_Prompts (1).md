# Audience evidence-to-outline workflow: Prompts from this chat

**Updated:** December 3, 2026.

This file preserves the wording and chronological order of the **15 workflow requests** in this chat, including both prompt-compilation requests. Each request appears in its own code block. The project-context instruction is included in a separate code block where it appeared between workflow prompts 13 and 14. Assistant responses and automatically supplied environment notices are omitted.

Headings and notes outside the code blocks are organizational aids added for this compilation; they are not part of the original prompts. The `@` labels preserve the skill names used in the original requests.

For reuse, supply the relevant source files and intermediate outputs at the indicated stages, and wait for each response before submitting the next prompt. The source-analysis and synthesis steps use the named capabilities in the original prompts; make those capabilities and the relevant project guidance available when repeating the workflow. Adapt the research question, intended readership, subject-specific details, and paragraph references as appropriate for a new project.

## Prompt 1: Extract quotations and paraphrases from the Markdown sources

Context for reuse: The original source articles were supplied as Markdown files with PDF-page headings.

```text
@Quote and Paraphrase Extraction Please identify passages that address the question, "Why do writers need to identify their intended audience when doing clinical writing or professional writing or scholarly writing?" The original PDF files were converted to Markdown (.md) files. Text is shown under the original PDF page numbers. When creating the citations with page numbers, please use the page numbers indicated in the Markdown (.md) file above the relevant text.
```

## Prompt 2: Extract quotations and paraphrases from the additional PDF

Context for reuse: The original Chicca and Chunta (2020) PDF was supplied because its earlier Markdown conversion was unreadable.

```text
@Quote and Paraphrase Extraction Please identify passages that address the question, "Why do writers need to identify their intended audience when doing clinical writing or professional writing or scholarly writing?"
```

## Prompt 3: Request the evidence CSV download link

```text
Please provide the link to the .csv so I can download it.
```

## Prompt 4: Create synthesis statements

Context for reuse: A combined evidence CSV was attached as `2026-12-03_IntendedAudience_combined_output.csv`. Supply the combined evidence table at this stage; there was no separate request in this chat to merge the source-specific CSV files.

```text
@Synthesize Paraphrases Please create synthesis statements
```

## Prompt 5: Create and explain the organizational outline

```text
I want to turn the evidence and synthesis statements into an essay that describes why it is important for a writer to understand the audiences for whom the writing is produced. My anticipated audiences for the essay are undergraduate and graduate nursing students, faculty teaching writing, nurses interested in writing at all levels of practice, and potentially others interested in scholarly and professional writing who may or may not be nurses. I want to create an organizational outline for the synthesis statements that proposes a logical order for organizing the synthesis statements to present to the readers. Can you create an outline? When doing so, please explain the rationale for the ordering you propose. Please also suggest where analysis, examples, or transitions between topics may be useful for conveying the ideas to the readers in an understandable and cohesive manner.
```

## Prompt 6: Identify the organizational strategies represented in the outline

Context for reuse: The Scholarly Writing Feedback project sources were available, including the organizational-patterns synthesis, the reverse-outlining document, and the paragraph-development document.

```text
Which organizational strategies represented in the source files would you say are represented in this proposed outline?
```

## Prompt 7: Export the organizational-strategies response as Markdown

```text
Please format this response as a Markdown (.md) file so I can download it.
```

## Prompt 8: Create the paragraph-by-paragraph outline

```text
I like the proposed structure reflected in the outline. I need help translating that into specific paragraphs that I need to write. Please create an outline for the paragraphs that should go in each section. Please number the paragraphs (paragraph 1, paragraph 2, etc.). For each paragraph, specify the points that should be covered and the order in which to cover them.
```

## Prompt 9: Expand the synthesis support within the paragraph outline

```text
Please update the paragraph outline. Please write out the full synthesis statements with their APA citations rather than just listing the synthesis ID.
```

## Prompt 10: Create the sentence-by-sentence outline

```text
Please create a sentence-by-sentence outline for each paragraph. Have each sentence be a bullet point in the paragraph.
```

## Prompt 11: Compile the prompts for future reuse

This earlier export request is retained in its original position; the essay-development workflow continues below.

```text
Please compile all of the prompts in this chat into a Markdown (.md) file so I can download it. Please put each prompt in a separate code block. I'd like to be able to replicate this workflow in the future by following the same prompts in the same order.
```

## Prompt 12: Evaluate paragraph length and rhetorical development

Context for reuse: This prompt referred to the earlier 25-paragraph sentence outline, in which paragraphs 1–24 each had five sentence bullets and paragraph 25 had four. In a new run, adapt the paragraph numbers and counts to the outline actually produced.

```text
Why do all of the paragraphs in the sentence outline (except Paragraph 25) have 5 sentences? Does that really best meet the rhetorical needs for each paragraph? Are there any paragraphs where you might recommend making any changes?
```

## Prompt 13: Export the paragraph-development review as Markdown

```text
Please format this response as a markdown (.md) file so I can download it.
```

## Project context recorded before Prompt 14

This user-supplied project instruction is preserved separately from the numbered writing requests.

```text
# AGENTS.md instructions

<INSTRUCTIONS>
You are operating in the context of a wider project called Scholarly Writing Feedback. This project uses custom instructions, capabilities and data to optimize ChatGPT for a more narrow set of tasks.
</INSTRUCTIONS>
```

## Prompt 14: Revise every paragraph using the review

Context for reuse: Apply the preceding analysis and recommendations to the sentence outline. In this chat, the revision retained the eight sections and produced 26 paragraphs with three to six sentence bullets each.

```text
Please revise each paragraph in the sentence outline based on your analyses and recommendations.
```

## Prompt 15: Compile the complete updated prompt sequence

This is the current request, included to preserve the complete prompt sequence.

```text
Please compile all of the prompts in this chat into a Markdown (.md) file so I can download it. Please put each prompt in a separate code block. I'd like to be able to replicate this workflow in the future by following the same prompts in the same order.
```

