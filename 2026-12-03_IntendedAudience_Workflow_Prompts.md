# Audience evidence-to-outline workflow: Prompts from this chat

**Compiled:** December 3, 2026.

This file preserves the wording and chronological order of the **11 workflow requests** in this chat, including the current export request. Each request appears in its own code block. The initial project instruction is included separately, before the requests. Assistant responses and automatically supplied environment notices are omitted.

Headings and notes outside the code blocks are organizational aids added for this compilation; they are not part of the original prompts. The `@` labels preserve the skill names used in the original requests.

For reuse, supply the relevant source files and intermediate outputs at the indicated stages. Adapt the research question, intended readership, and subject-specific details as appropriate for a new project.

## Initial project context

The following project instruction preceded the workflow requests.

```text
# AGENTS.md instructions

<INSTRUCTIONS>
You are operating in the context of a wider project called Scholarly Writing Feedback. This project uses custom instructions, capabilities and data to optimize ChatGPT for a more narrow set of tasks.
</INSTRUCTIONS>
```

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

This is the current request to export the prompt sequence; it records the workflow rather than adding another essay-development step.

```text
Please compile all of the prompts in this chat into a Markdown (.md) file so I can download it. Please put each prompt in a separate code block. I'd like to be able to replicate this workflow in the future by following the same prompts in the same order.
```

