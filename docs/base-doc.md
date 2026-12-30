# Protocol Factory Harness 
## Architecture

| Component| Responsibilities   |
|----------|:-------------:|
| Skills   | Reusable knowledge and judgment criteria |
| Agents   | Task judgment and skill selection   |
| Tools    | Deterministic processing |
| Evals    | Quality measurement and regression detection |
| Examples | User-facing usage examples |

## SKILLS

### Scientific Search
exa + OpenAlex
• 引用した文献が実在するか
• 引用内容が原文の主張と一致するか
• 一次資料と二次資料を区別できているか
• 根拠が見つからない場合に、その旨を回答できるか

### opentrons-reference
#### local markdown
Infrequently updated / frequently referenced information
- markdown files of Opentrons docs
- markdown for index of docs

#### official documentation
latest release information

#### web search (tavily)
information not available locally

## Agents

### Initil step
create a single agent to use Skills

### Next step
create multiple agents

## Evals


| Grader| Evaluation target   |
|----------|:-------------:|
| Code-based   | Output format, required fields, and citation URL format |
| Model-based   | Clarity of explanation and consistency between answers and their supporting evidence   |
| Human-based    | Technical validity and answers that are difficult to judge |

### Metrics
- Task success rate
- Citation accuracy
- Unsupported claim rate
- Cost per task
- Latency
- Token usage

### Next step
- LLM as a Judge
- CI for Regression test
- Dashboard
