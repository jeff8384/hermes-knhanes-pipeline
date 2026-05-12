---
name: github-repo-analysis-template
description: Standardized template for analyzing and extracting actionable insights from GitHub repositories.
tags: [github, research, template, analysis]
---

# GitHub Repository Analysis Template

When asked to analyze a GitHub repository, always follow this markdown structure. This ensures consistent, high-quality extraction of actionable insights for the user.

## Trigger
User asks to analyze a GitHub link, extract useful parts, and save to Obsidian knowledge base.

## Process
1. Inspect the repo using `gh repo view <owner>/<repo>` (or clone/search if deep dive needed). **Do NOT use the `--readme` flag** as it is invalid in newer versions of the `gh` CLI.
2. Extract the core value proposition, technical architecture, and development workflow.
3. Critically evaluate the repository's strengths and limitations.
4. Provide concrete, actionable integration points for the user's existing projects (e.g., Luna-Reasoner, amorepacific-cvc-ai).
5. Load the `obsidian-markdown` skill to ensure proper Obsidian formatting. Always include YAML frontmatter (Properties) such as title, date, tags, and aliases at the top of the document.
6. Write the analysis to Obsidian using the `write_file` tool to avoid shell escaping issues with literals.

## Output Format (Markdown)

```markdown
---
title: {Repository Name} Analysis
date: YYYY-MM-DD
tags:
  - github
  - analysis
  - {relevant-tech}
aliases:
  - {repo}
---

# {Repository Name}

## 1. 개요 (Overview)
- **GitHub:** [{owner}/{repo}](link)
- **한 줄 요약:** (이 프로젝트가 왜 세상에 나왔는지, 어떤 문제를 해결하는지 명확하게 요약)
- **핵심 가치:** (가장 돋보이는 특징 1~2가지)

## 2. 주요 기술 및 아키텍처 (Tech Stack & Architecture)
- **언어/프레임워크:** (사용된 핵심 기술)
- **아키텍처 설계:** (독특한 구조나 디자인 패턴이 있다면 발췌)
- **주요 기능:** (눈여겨볼 만한 핵심 기능 리스트)

## 3. 개발 방법론 및 워크플로우 (Dev Workflow & Best Practices)
- (프로젝트 관리, CI/CD, 테스트, AI 프롬프팅 도구 활용 등 우리가 배울 만한 개발 문화나 팁 정리)

## 4. 달링을 위한 실전 적용 포인트 (Actionable Insights for Darling)
- **강점 (Strengths):** (이 리포지토리가 유독 잘 설계된 부분, 타 프로젝트 대비 우위)
- **한계점 (Limitations/Risks):** (도입 시 주의해야 할 점, 아쉬운 부분, 혹은 해결되지 않은 기술적 제약)
- **연결 고리:** (Luna-Reasoner, amorepacific-cvc-ai, moai-adk 등 달링의 기존 프로젝트에 어떻게 접목할 수 있을지)
- **도입 제안:** (당장 가져다 쓸 수 있는 코드, 스킬, 아이디어 발췌)

## 5. 레퍼런스 (References)
- (관련 논문, 공식 문서, 유용한 링크)
```