# Summarization Pattern

Use this pattern to create summaries of various lengths, styles, and purposes.

## Basic Template

```
Summarize the following text in {length}:

{input_text}

Summary:
```

## Structured Template

```
Summarize this {content_type} for a {audience}.

Requirements:
- Length: {length}
- Focus on: {focus_areas}
- Tone: {tone}

Content:
{input_text}

Summary:
```

## Executive Summary Template

```
Create an executive summary of this document.

Include:
1. Key findings (2-3 bullet points)
2. Main recommendations
3. Critical risks or concerns
4. Suggested next steps

Document:
{input_text}

Executive Summary:
```

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{length}` | Desired length | "2-3 sentences", "100 words", "1 paragraph" |
| `{content_type}` | Type of content | "research paper", "meeting notes", "article" |
| `{audience}` | Target reader | "technical team", "executives", "general public" |
| `{focus_areas}` | What to emphasize | "key decisions", "action items", "main arguments" |
| `{tone}` | Writing style | "formal", "casual", "technical" |

## Examples

### TL;DR Summary

```
Provide a TL;DR (one sentence) for this article:

{article_text}

TL;DR:
```

### Bullet Point Summary

```
Summarize this meeting transcript as bullet points.

Requirements:
- Maximum 5 bullet points
- Each point should be one sentence
- Focus on decisions made and action items
- Include who is responsible for each action item

Transcript:
{meeting_transcript}

Summary:
```

### Progressive Summary

```
Summarize this document at three levels of detail:

1. One-liner: A single sentence capturing the essence
2. Abstract: A paragraph (50-75 words) with main points
3. Detailed: 3-5 bullet points with supporting details

Document:
{document_text}
```

### Comparative Summary

```
Summarize and compare these two articles on the same topic.

Article 1:
{article_1}

Article 2:
{article_2}

Provide:
1. Summary of Article 1 (2-3 sentences)
2. Summary of Article 2 (2-3 sentences)
3. Key similarities
4. Key differences
5. Which article is more comprehensive and why
```

### Technical Summary

```
Summarize this technical documentation for developers.

Focus on:
- What the API/feature does
- Key parameters and options
- Common use cases
- Important limitations or gotchas

Documentation:
{technical_doc}

Developer Summary:
```

## Tips

1. **Specify length precisely**: "2-3 sentences" is better than "brief"
2. **Define the audience**: Summaries for executives differ from those for engineers
3. **Indicate what to preserve**: Key numbers, names, dates if important
4. **Specify what to omit**: Background info, examples, tangents

## Variations

### Abstractive vs Extractive

```
# Abstractive (rewrite in new words)
Summarize this text in your own words, capturing the main ideas:

# Extractive (pull key sentences)
Select the 3 most important sentences from this text that capture the main points:
```

### Query-Focused Summary

```
Summarize this document, focusing specifically on information related to: {query}

Document:
{document_text}

Query-focused summary:
```

### Update Summary

```
Here is the previous summary of an ongoing situation:
{previous_summary}

Here is the latest update:
{new_information}

Create an updated summary that incorporates the new information while maintaining 
context from the previous summary. Highlight what has changed.
```

### Multi-Document Summary

```
Summarize these {n} documents into a single coherent summary.

Document 1: {doc_1}
Document 2: {doc_2}
Document 3: {doc_3}

Requirements:
- Synthesize information across all documents
- Note any contradictions between sources
- Cite which document each key point comes from

Combined Summary:
```
