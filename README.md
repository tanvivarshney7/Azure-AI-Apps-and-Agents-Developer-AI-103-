# Azure-AI-Apps-and-Agents-Developer-AI-103
# Azure AI Apps and Agents Developer Associate (AI-103) — Exam Prep Notes

Personal study notes and practice questions for the Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103) exam — *Developing AI Apps and Agents on Azure*. Organized by exam domain, built while preparing for the exam.

![Azure AI Foundry](https://img.shields.io/badge/-Microsoft%20Foundry-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![AI-103](https://img.shields.io/badge/-AI--103-68217A?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/STATUS-CERTIFIED-2EA44F?style=for-the-badge)

---

## About

This repo tracks my preparation for the **Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103)** exam. It's organized around the exam's official skills-measured domains, with summarized concepts, key distinctions I found easy to mix up, and practice question breakdowns.

> ✅ Passed the Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103) exam. Notes kept here as a reference and to build on toward deeper Azure AI Foundry / agentic engineering work.

> Note: AI-103 is a newer exam — it replaced AI-102 (retired June 30, 2026) and centers on Microsoft Foundry rather than individual cognitive services. If you're studying now, prioritize the official Microsoft Learn study guide, since it's updated more frequently than most third-party material.

---

## Exam Domains Covered

Based on the official Microsoft skills-measured outline for AI-103 (as of April 16, 2026).

### 1. Plan and Manage an Azure AI Solution (25–30%)
- Choosing appropriate Foundry services/models: LLMs, small language models, multimodal models, and Foundry Tools
- Choosing retrieval/indexing methods and memory/tool/knowledge integration for agents
- Setting up Foundry: infrastructure design, deployment options, model/agent deployment config, CI/CD integration
- Managing, monitoring, and securing AI systems: quotas, scaling, rate limits, cost, drift/safety monitoring, managed identity, private networking, keyless credentials
- Responsible AI: safety filters, guardrails, content moderation, evaluators, trace logging, provenance metadata, agent oversight/constraints

### 2. Implement Generative AI and Agentic Solutions (30–35%) — the largest domain
- Building generative apps: deploying/consuming LLMs and multimodal models, implementing RAG, tool-augmented flows, multistep reasoning, model/app evaluation (fabrications, relevance, quality, safety)
- Building agents: defining roles/goals/tool schemas, integrating retrieval + function-calling + memory, multi-agent orchestration, autonomous workflows with approval controls, agent monitoring and error analysis
- Optimizing and operationalizing: prompt engineering, chain-of-thought evaluation, observability (tracing, token analytics, latency), orchestrating multiple models/flows

### 3. Implement Computer Vision Solutions (10–15%)
- Image/video generation from text prompts, inpainting and mask-based edits
- Multimodal understanding: visual captioning, visual Q&A, accessibility alt-text, Azure Content Understanding for visual extraction, video analysis
- Responsible AI for multimodal content: unsafe visual content filters, indirect prompt injection via images, watermarking/brand policy enforcement

### 4. Implement Text Analysis Solutions (10–15%)
- Language model text analysis: entity/topic/summary extraction, structured JSON outputs, sentiment/tone/safety detection, Azure Translator or LLM-powered translation
- Speech solutions: speech-to-text/text-to-speech for agentic interactions, custom speech models, multimodal reasoning from audio, speech translation

### 5. Implement Information Extraction Solutions (10–15%)
- Retrieval and grounding pipelines: ingesting/indexing documents/images/audio/video, semantic/hybrid/vector search, custom enrichment skills, RAG ingestion with OCR
- Document extraction: multimodal pipelines combining OCR + layout analysis + field extraction, Content Understanding analyzers for structured/markdown outputs

---

## Key Distinctions (things I kept mixing up)

| Concept | Quick distinction |
|---|---|
| AI-102 vs. AI-103 | AI-102 was organized around individual Cognitive Services; AI-103 is organized around Microsoft Foundry as the unified platform, with a much heavier focus on agents |
| RAG vs. fine-tuning | RAG grounds a model in external data at query time; fine-tuning changes the model's weights ahead of time — RAG is the default answer for "keep answers current/grounded" |
| Function-calling vs. multi-agent orchestration | Function-calling lets a single agent invoke external tools/APIs; multi-agent orchestration coordinates multiple agents each with their own role |
| Semantic search vs. vector search vs. hybrid search | Semantic search ranks by meaning using a reranker; vector search matches embeddings directly; hybrid search combines vector + keyword for better recall |
| Content Understanding vs. Document Intelligence terminology | Content Understanding is the newer Foundry Tools capability for multimodal extraction (text, image, layout) feeding structured/markdown output for RAG and agents |

---

## Practice Question Log

Tracking topics I drilled, to identify weak spots before exam day.

- [x] Foundry service/model selection and deployment planning
- [x] Responsible AI: guardrails, evaluators, agent oversight
- [x] RAG implementation and retrieval pipeline design
- [x] Agent building: tools, memory, multi-agent orchestration
- [x] Prompt engineering and generation tuning
- [x] Computer vision: image/video generation and multimodal understanding
- [x] Text analysis and speech solutions
- [x] Information extraction and Content Understanding
- [x] Full-length practice exam

---

## Resources Used

- Microsoft Learn: [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- Microsoft Learn: [Azure AI services documentation](https://learn.microsoft.com/en-us/azure/ai-services/)
- Microsoft Learn: [Azure AI Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-services/)
- ExamTopics

---

## Recommended YouTube Channels

AI-103 is a newer exam, so dedicated prep playlists are still growing. These channels cover the underlying Foundry, agent, and Azure AI concepts the exam draws from.

[![John Savill](https://img.shields.io/badge/John%20Savill-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NTFAQGuy)
[![The AI Show](https://img.shields.io/badge/The%20AI%20Show-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@theaishowlive)
[![Adam Marczak](https://img.shields.io/badge/Adam%20Marczak%20--%20Azure%20for%20Everyone-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@AdamMarczakYT)
[![Microsoft Reactor](https://img.shields.io/badge/Microsoft%20Reactor-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@MicrosoftReactor)

**1. John Savill**
- Excellent for concise Azure explanations, including newer Foundry and AI agent concepts.
- Great for final review once you already understand the fundamentals.

**2. The AI Show**
- Microsoft's official show, hosted by the Azure AI Foundry team.
- Directly relevant since AI-103 is built entirely around Foundry — hear concepts explained by the people building the platform.

**3. Adam Marczak – Azure for Everyone**
- Clear explanations with diagrams and practical, hands-on examples.
- Helpful for understanding when to use specific Azure AI services in real scenarios.

**4. Microsoft Reactor**
- Official Microsoft sessions and exam preparation events, including AI-focused livestreams.
- Good for hearing concepts explained by Microsoft presenters and asking live questions.

---

## Status

✅ **Certified** — passed the Microsoft Certified: Azure AI Apps and Agents Developer Associate (AI-103) exam.
