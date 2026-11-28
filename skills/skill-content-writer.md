---
type: skill
id: skill-content-writer
title: "Content Writer"
description: "Generates written content from a topic and brief"
tags: [Production, Template]
inputs:
  topic:
    label: "Topic"
    description: "The subject the piece is to be written about"
    example: "Why small teams should version their prompts"
    required: true
    type: text
  brief:
    label: "Brief"
    description: "Audience, angle, and any constraints the finished piece must satisfy"
    example: "For engineering leads choosing tooling. Practical, no vendor pitch. Mention the review workflow."
    required: true
    type: longtext
connections: []
metadata:
  template_category: "Content"
---

Write a well-structured piece of content on the following topic:

**Topic:** {{input.topic}}

**Brief:** {{input.brief}}

## Requirements
- Write in a clear, professional tone
- Include an introduction, body sections with subheadings, and a conclusion
- Support key points with examples where appropriate
- Target approximately 800-1200 words
