# LLM Agent Evaluation Tools & Benchmarks

_Based on survey paper https://arxiv.org/abs/2503.16416_

A comprehensive collection of evaluation tools and benchmarks for Large Language Model (LLM) agents, organized by capability area.

## Table of Contents

- [Core Agent Capabilities](#core-agent-capabilities-function-calling--tool-use)
- [General Multimodal & Reasoning](#general-multimodal--reasoning)
- [GUI & Agent Interaction](#gui--agent-interaction)
- [Video Understanding](#video-understanding)
- [Gym-like Environments](#gym-like-environments)
- [Evaluation Frameworks](#evaluation-frameworks)
- [Multi-Image Understanding](#multi-image-understanding)
- [Real-World Comprehension](#real-world-comprehension)
- [Visual Grounding](#visual-grounding)
- [Multilingual Multimodal](#multilingual-multimodal)
- [Text-only Evaluation](#text-only-evaluation)

## Core Agent Capabilities (Function Calling & Tool Use)

| Tool | Link | Description |
|------|------|-------------|
| **BFCL (Berkeley Function Calling Leaderboard)** | [Link](https://gorilla.cs.berkeley.edu/leaderboard.html) | Comprehensive leaderboard evaluating LLMs on function calling accuracy across multiple programming languages and API types |
| **ToolBench** | [Link](https://github.com/sambanova/toolbench) | Benchmark for evaluating LLMs' ability to use external tools and APIs in complex multi-step reasoning scenarios |
| **ToolAlpaca** | [Link](https://github.com/tangqiaoyu/ToolAlpaca) | Dataset and benchmark for training and evaluating LLMs on tool usage with over 3,000 tool-use instances |
| **APIBench** | [Link](https://github.com/JohnnyPeng18/APIBench) | Evaluation framework for testing LLMs on API recommendation and usage across different software domains |
| **API-Bank** | [Link](https://arxiv.org/abs/2304.08244) | Large-scale benchmark containing over 53 tools across 568 API calls for evaluating tool-augmented LLMs |
| **NexusRaven** | [Link](https://github.com/nexusflowai/NexusRaven-V2) | Specialized model and benchmark for function calling that outperforms GPT-4 on zero-shot function calling tasks |
| **ComplexFuncBench** | [Link](https://github.com/zai-org/ComplexFuncBench) | Benchmark focusing on complex function calling scenarios requiring multi-step reasoning and parameter dependencies |
| **APIGen** | [Link](https://apigen-pipeline.github.io/) | Automated pipeline for generating diverse API calling datasets to train and evaluate function calling capabilities |
| **StableToolBench** | [Link](https://github.com/THUNLP-MT/StableToolBench) | Stable and reproducible version of ToolBench with improved evaluation metrics and reduced variance |
| **NESTFUL** | [Link](https://arxiv.org/abs/2409.03797) | Novel benchmark for evaluating nested function calls and complex tool interactions in realistic scenarios |
| **API-Blend** | [Link](https://arxiv.org/abs/2402.15491) | Multi-modal API benchmark that combines text, code, and visual elements for comprehensive tool evaluation |
| **APIGen-MT** | [Link](https://apigen-mt.github.io/) | Multi-turn extension of APIGen focusing on conversational API usage and context-aware function calling |

## General Multimodal & Reasoning

| Tool | Link | Description |
|------|------|-------------|
| **MMMU** | [Link](https://arxiv.org/abs/2311.16502) | Massive multi-discipline multimodal benchmark testing expert-level reasoning across college-level subjects |
| **GAIA** | [Link](https://huggingface.co/spaces/gaia-benchmark/leaderboard) | General AI assistant benchmark requiring real-world tool use, web browsing, and multi-step reasoning |
| **MINT** | [Link](https://github.com/xingyaoww/mint-bench) | Multi-turn interactions benchmark evaluating agents on solving tasks through iterative tool usage |
| **AgentBench** | [Link](https://github.com/THUDM/AgentBench) | Comprehensive benchmark suite evaluating LLM agents across 8 distinct environments from coding to gaming |
| **τ-Bench** | [Link](https://arxiv.org/abs/2406.12045) | Benchmark for evaluating AI agents on dynamic, multi-step tasks that require adaptive planning |
| **MathVista** | [Link](https://arxiv.org/abs/2310.02255) | Mathematical reasoning benchmark combining visual context with complex mathematical problem solving |
| **MathVision** | [Link](https://arxiv.org/abs/2402.14804) | Multimodal mathematical reasoning dataset focusing on geometry and visual mathematical concepts |
| **MathVerse** | [Link](https://arxiv.org/abs/2403.14624) | Vision-language mathematical reasoning benchmark testing diagram understanding and mathematical logic |
| **DynaMath** | [Link](https://arxiv.org/abs/2411.00836) | Dynamic mathematical reasoning benchmark that evaluates robustness across problem variations |
| **WeMath** | [Link](https://arxiv.org/abs/2407.01284) | Human-like mathematical reasoning evaluation measuring whether models achieve human-level math understanding |
| **LogicVista** | [Link](https://arxiv.org/abs/2407.04973) | Multimodal logical reasoning benchmark requiring visual context interpretation and logical deduction |
| **MMBench** | [Link](https://arxiv.org/abs/2307.06281) | Comprehensive multimodal benchmark testing perception, reasoning, and knowledge across diverse visual tasks |
| **MMStar** | [Link](https://arxiv.org/abs/2403.20330) | Elite-level multimodal benchmark focusing on challenging visual understanding and reasoning tasks |
| **MMVet** | [Link](https://arxiv.org/abs/2308.02490) | Multimodal benchmark evaluating integrated capabilities combining vision, language, and reasoning skills |
| **MME** | [Link](https://arxiv.org/abs/2306.13394) | Comprehensive multimodal evaluation benchmark covering perception and cognition across 14 subtasks |
| **HallusionBench** | [Link](https://arxiv.org/abs/2310.14566) | Benchmark specifically designed to evaluate and reduce hallucinations in vision-language models |
| **BLINK** | [Link](https://arxiv.org/abs/2404.12390) | Benchmark testing whether multimodal LLMs can truly perceive and understand visual content beyond recognition |
| **AI2D** | [Link](https://arxiv.org/abs/1603.07396) | Science diagram understanding benchmark requiring interpretation of complex scientific illustrations |
| **OCRBench** | [Link](https://arxiv.org/abs/2305.07895) | Optical character recognition benchmark testing text reading capabilities in multimodal models |
| **ChartQA** | [Link](https://arxiv.org/abs/2203.10244) | Chart question answering benchmark requiring visual reasoning over statistical charts and graphs |
| **DocVQA** | [Link](https://arxiv.org/abs/2007.00398) | Document visual question answering benchmark testing understanding of document layouts and content |
| **TextVQA** | [Link](https://arxiv.org/abs/1904.08920) | Visual question answering benchmark requiring reading and reasoning about text within images |
| **InfoVQA** | [Link](https://arxiv.org/abs/2104.12756) | Information-seeking visual QA benchmark focusing on infographics and information-rich visuals |

## GUI & Agent Interaction

| Tool | Link | Description |
|------|------|-------------|
| **ScreenSpot** | [Link](https://arxiv.org/abs/2401.10935) | GUI grounding benchmark testing models' ability to locate and interact with specific screen elements |
| **ScreenSpot-v2** | [Link](https://arxiv.org/abs/2410.23218) | Enhanced version of ScreenSpot with more complex UI interactions and multi-step GUI tasks |
| **OSWorld** | [Link](https://arxiv.org/abs/2404.07972) | Operating system interaction benchmark testing agents in real Ubuntu, Windows, and macOS environments |
| **WindowsAgentArena** | [Link](https://arxiv.org/abs/2409.08264) | Large-scale Windows OS agent evaluation platform with diverse applications and workflows |
| **WebArena-Lite-v2** | [Link](https://arxiv.org/abs/2507.19478) | Streamlined web agent benchmark focusing on essential web navigation and interaction tasks |
| **SGP-Bench** | [Link](https://arxiv.org/abs/2408.08313) | SVG graphics program understanding benchmark testing comprehension of vector graphics and code |
| **VSI-Bench** | [Link](https://arxiv.org/abs/2412.14171) | Visual spatial intelligence benchmark evaluating spatial reasoning and memory in multimodal models |
| **ERQA** | [Link](https://arxiv.org/abs/2503.20020) | Embodied robotics question answering benchmark connecting visual understanding to robotic reasoning |
| **SpaCE-10** | [Link](https://arxiv.org/abs/2506.07966) | Comprehensive spatial intelligence benchmark testing compositional spatial reasoning abilities |
| **OmniSpatial** | [Link](https://arxiv.org/abs/2506.03135) | Extensive spatial reasoning benchmark covering diverse spatial relationship understanding tasks |

## Video Understanding

| Tool | Link | Description |
|------|------|-------------|
| **Video-MME** | [Link](https://arxiv.org/abs/2405.21075) | First comprehensive video multimodal evaluation benchmark with and without subtitle support |
| **MVBench** | [Link](https://arxiv.org/abs/2311.17005) | Multi-modal video benchmark testing temporal reasoning and video content understanding |
| **MMBench-Video** | [Link](https://arxiv.org/abs/2406.14515) | Long-form multi-shot video benchmark for holistic video understanding and temporal reasoning |
| **MLVU** | [Link](https://arxiv.org/abs/2406.04264) | Multi-task long video understanding benchmark covering diverse video analysis capabilities |
| **LongVideoBench** | [Link](https://arxiv.org/abs/2407.15754) | Benchmark specifically designed for evaluating understanding of long-form video content |

## Gym-like Environments

| Tool | Link | Description |
|------|------|-------------|
| **BrowserGym** | [Link](https://github.com/ServiceNow/BrowserGym) | Gym environment for training and evaluating web agents on real websites and browser interactions |
| **WebArena** | [Link](https://webarena.dev/) | Realistic web environment for evaluating autonomous agents on complex web-based tasks |

## Evaluation Frameworks

| Tool | Link | Description |
|------|------|-------------|
| **Databricks Mosaic AI Agent Evaluation** | [Link](https://www.databricks.com/blog/unpacking-function-calling-eval) | Enterprise-focused framework for evaluating function calling and agent capabilities in production |
| **LangSmith** | [Link](https://www.langchain.com/langsmith) | Comprehensive platform for testing, monitoring, and evaluating LLM applications and agents |
| **AutoGen** | [Link](https://github.com/microsoft/autogen) | Multi-agent conversation framework with built-in evaluation capabilities for agent interactions |
| **OpenAI Evals** | [Link](https://github.com/openai/evals) | OpenAI's evaluation framework for testing model capabilities with extensible evaluation templates |

## Multi-Image Understanding

| Tool | Link | Description |
|------|------|-------------|
| **Mantis-Eval** | [Link](https://arxiv.org/abs/2405.01483) | Multi-image instruction tuning evaluation focusing on interleaved image-text understanding |
| **MMIU** | [Link](https://arxiv.org/abs/2408.02718) | Multimodal multi-image understanding benchmark testing cross-image reasoning capabilities |
| **MuirBench** | [Link](https://arxiv.org/abs/2406.09411) | Robust multi-image understanding benchmark with diverse multi-image reasoning scenarios |
| **MMT-Bench** | [Link](https://arxiv.org/abs/2404.16006) | Multi-modal benchmark evaluating LVLMs towards multitask AGI with multi-image contexts |
| **MIRB** | [Link](https://arxiv.org/abs/2406.12742) | Multi-image reasoning benchmark testing perception, knowledge, reasoning, and multi-hop reasoning |

## Real-World Comprehension

| Tool | Link | Description |
|------|------|-------------|
| **RealWorldQA** | [Link](https://huggingface.co/datasets/xai-org/RealworldQA) | Real-world visual question answering benchmark using authentic images and practical questions |
| **MME-RealWorld** | [Link](https://arxiv.org/abs/2408.13257) | Real-world multimodal evaluation benchmark testing high-resolution scenarios difficult for humans |
| **WildVision** | [Link](https://arxiv.org/abs/2406.11069) | Human preference evaluation benchmark for vision-language models using wild, unfiltered images |
| **R-Bench** | [Link](https://arxiv.org/abs/2410.05474) | Robustness benchmark testing multimodal model performance on corrupted and challenging real-world data |

## Visual Grounding

| Tool | Link | Description |
|------|------|-------------|
| **RefCOCO** | [Link](https://arxiv.org/abs/1808.08754) | Referring expression comprehension benchmark requiring localization of objects from natural language |
| **POPE** | [Link](https://arxiv.org/abs/2305.10355) | Polling-based object probing evaluation designed to measure object hallucination in VLMs |
| **CRPE** | [Link](https://arxiv.org/abs/2402.19474) | Compositional referring expression evaluation testing complex spatial relationship understanding |

## Multilingual Multimodal

| Tool | Link | Description |
|------|------|-------------|
| **MMMB** | [Link](https://arxiv.org/abs/2406.02539) | Multilingual multimodal benchmark testing vision-language capabilities across multiple languages |
| **MTVQA** | [Link](https://arxiv.org/abs/2405.11985) | Multilingual text-centric visual question answering benchmark covering diverse languages and scripts |

## Text-only Evaluation

| Tool | Link | Description |
|------|------|-------------|
| **MATH** | [Link](https://arxiv.org/abs/2103.03874) | Mathematical reasoning benchmark with competition-level problems requiring step-by-step solutions |
| **AIME** | [Link](https://maa.org/maa-invitational-competitions/) | American Invitational Mathematics Examination testing advanced high school mathematical reasoning |
| **GPQA** | [Link](https://arxiv.org/abs/2311.12022) | Graduate-level science questions requiring expert domain knowledge across biology, chemistry, and physics |
| **MMLU-Pro** | [Link](https://arxiv.org/abs/2406.01574) | Enhanced version of MMLU with increased difficulty and improved discrimination between model capabilities |
| **C-Eval** | [Link](https://arxiv.org/abs/2305.08322) | Comprehensive Chinese evaluation suite testing language understanding across multiple academic disciplines |
| **GAOKAO-Bench** | [Link](https://arxiv.org/abs/2305.12474) | Chinese college entrance examination benchmark testing comprehensive academic knowledge and reasoning |
| **IFEval** | [Link](https://arxiv.org/abs/2311.07911) | Instruction-following evaluation benchmark testing precise adherence to detailed formatting and content constraints |
| **MMLU** | [Link](https://arxiv.org/abs/2009.03300) | Massive multitask benchmark covering 57 academic subjects from elementary to professional levels |
| **CMMLU** | [Link](https://arxiv.org/abs/2306.09212) | Chinese version of MMLU testing massive multitask language understanding in Chinese contexts |
| **TriviaQA** | [Link](https://arxiv.org/abs/1705.03551) | Reading comprehension benchmark using trivia questions paired with evidence documents |
| **NaturalQuestions** | [Link](https://arxiv.org/abs/1906.00300) | Question answering benchmark using real Google search queries with Wikipedia articles |
| **GSM8K** | [Link](https://arxiv.org/abs/2110.14168) | Grade school math benchmark testing basic arithmetic and multi-step reasoning capabilities |
| **HumanEval** | [Link](https://arxiv.org/abs/2107.03374) | Code generation benchmark evaluating programming capabilities through function completion tasks |
| **WinoGrande** | [Link](https://arxiv.org/abs/1907.10641) | Commonsense reasoning benchmark using adversarially constructed pronoun resolution problems |
| **HellaSwag** | [Link](https://arxiv.org/abs/1905.07830) | Commonsense natural language inference benchmark requiring selection of plausible sentence completions |
| **BBH** | [Link](https://arxiv.org/abs/2210.09261) | Big Bench Hard subset focusing on the most challenging tasks requiring complex reasoning abilities |

## Contributing

This list is compiled from research papers and publicly available benchmarks. If you know of additional evaluation tools or benchmarks that should be included, please feel free to submit a pull request or open an issue.

## License

This compilation is provided under MIT License. Individual benchmarks and tools may have their own licensing terms - please check their respective repositories and papers for details.
