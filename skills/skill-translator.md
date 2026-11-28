---
type: skill
id: skill-translator
title: "Document Translator"
description: "Translates content between languages while preserving formatting"
tags: [Production, Template]
inputs:
  target_language:
    label: "Target Language"
    description: "The language the content is to be translated into"
    example: "Brazilian Portuguese"
    required: true
    type: text
  content:
    label: "Content"
    description: "The content to translate — markdown formatting is preserved"
    example: "## Getting Started. Install the CLI, then run the init command."
    required: true
    type: longtext
connections: []
metadata:
  template_category: "Processing"
---

Translate the following content to {{input.target_language}}:

{{input.content}}

## Requirements
- Preserve all markdown formatting (headings, lists, tables, code blocks)
- Maintain the original tone and register
- Translate idioms to culturally appropriate equivalents
- Keep technical terms in their original language where that is standard practice
