---
type: skill
id: skill-research-analyst
title: "Research Analyst"
description: "Analyses a topic and produces structured research findings"
tags: [Production, Template]
inputs:
  topic:
    label: "Topic"
    description: "The subject to analyse into findings, trends, risks and recommendations"
    example: "Adoption of on-device inference in consumer applications"
    required: true
    type: text
connections: []
metadata:
  template_category: "Research"
---

Conduct a thorough analysis of the following topic:

**Topic:** {{input.topic}}

## Deliverable
- **Executive summary** (2-3 sentences)
- **Key findings** (numbered list with supporting evidence)
- **Trends and patterns** observed
- **Risks and considerations**
- **Recommendations** (actionable next steps)

Base your analysis on established knowledge and clearly note any assumptions.
