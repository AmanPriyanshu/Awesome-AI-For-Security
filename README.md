# Awesome AI for Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, papers, and datasets for applying AI to cybersecurity tasks. This list primarily focuses on modern AI technologies like Large Language Models (LLMs), Agents, and Multi-Modal systems and their applications in security operations.

Found this resource helpful for your security research? Consider adding a star ⭐ to support the ongoing curation effort.

## Contents

- [Related Awesomes Lists](#related-awesomes-lists)
- [Models](#models)
  - [Specialized Security Models](#specialized-security-models)
- [Datasets](#datasets)
  - [Pre-Training Datasets](#pre-training-datasets)
  - [IFT & Capability Datasets](#ift--capability-datasets)
    - [Security & Vulnerability Datasets](#security--vulnerability-datasets)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
  - [Vulnerability Assessment](#vulnerability-assessment)
  - [Threat Intelligence](#threat-intelligence)
  - [Offensive Security](#offensive-security)
  - [General Security Knowledge](#general-security-knowledge)
- [Publications](#publications)
  - [Models & Datasets](#models--datasets)
  - [Benchmarking & Evaluations](#benchmarking--evaluations)
  - [Other](#other)
- [Tools & Frameworks](#tools--frameworks)
  - [Adversarial ML](#adversarial-ml)
  - [Security Testing](#security-testing)
  - [Learning Environments](#learning-environments)
- [Security Agents](#security-agents)
  - [Autonomous Agents](#autonomous-agents)
  - [Red Team Agents](#red-team-agents)

## Related Awesomes Lists

Other collections and lists that may be of interest.

- [Awesome AI for Cybersecurity](https://github.com/Billy1900/Awesome-AI-for-cybersecurity) - Earlier comprehensive resource collection, focusing on pre-LLM machine learning applications.
- [Awesome ML for Cybersecurity](https://github.com/jivoi/awesome-ml-for-cybersecurity) - Established resource for traditional ML approaches in security, predating modern LLM era.
- [Awesome AI Security](https://github.com/ottosulin/awesome-ai-security) - Complementary list focusing on AI security rather than AI for security applications.
- [Awesome AI4DevSecOps](https://github.com/awsm-research/Awesome-AI4DevSecOps) - Recent integration of AI technologies within DevSecOps frameworks and methodologies.
- [Awesome-MCP-Security](https://github.com/Puliczek/awesome-mcp-security) - Definitive resource covering all aspects of Model Context Protocol security.

## Models

AI models specialized for security applications and scenarios.

### Specialized Security Models

- [Antares-1B](https://huggingface.co/fdtn-ai/antares-1b) - 1B parameter terminal agent for vulnerability localization; runs on a consumer GPU, navigating repos via shell commands to pinpoint files matching a given CWE, outperforming much larger models like GLM-5.2 (753B) and GPT-5 on VLoc Bench.
- [Antares-350M](https://huggingface.co/fdtn-ai/antares-350m) - 350M parameter terminal agent for vulnerability localization, small enough to run CPU-only; outperforms GPT-5 Mini, GPT-OSS-120B, MiniMax-M2.7, and other much larger models on VLoc Bench.
- [Foundation-Sec-8B-Reasoning](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Reasoning) - 8B parameter model extending Foundation-Sec-8B with reasoning capabilities, enabling test-time compute for complex security analysis and achieving state-of-the-art performance on CTI benchmarks.
- [Foundation-Sec-1.1-8B-Instruct](https://huggingface.co/fdtn-ai/Foundation-Sec-1.1-8B-Instruct) - Latest 8B parameter Foundation-Sec model with extended 64k context window, enabling processing of longer security documents and incident reports while maintaining strong performance on cybersecurity tasks.
- [Foundation-Sec-8B-Instruct](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Instruct) - Instruction-tuned 8B parameter security model, designed as a chat-native copilot for cybersecurity workflows including SOC automation, threat defense, and security engineering.
- [Foundation-Sec-8B](https://huggingface.co/fdtn-ai/Foundation-Sec-8B) - Base 8B parameter model with cybersecurity-specific pretraining, outperforming Llama 3.1 70B on cyber threat intelligence tasks with 10x fewer parameters.
- [Llama-Primus-Base](https://huggingface.co/trendmicro-ailab/Llama-Primus-Base) - Foundation model with cybersecurity-specific pretraining on proprietary corpus.
- [Llama-Primus-Merged](https://huggingface.co/trendmicro-ailab/Llama-Primus-Merged) - Combined model through pretraining and instruction fine-tuning.
- [Llama-Primus-Reasoning](https://huggingface.co/trendmicro-ailab/Llama-Primus-Reasoning) - Reasoning-specialized model enhancing security certification through o1-distilled reasoning patterns.

  
## Datasets

Resources designed for training and fine-tuning AI systems on security-related tasks.

### Pre-Training Datasets

- [Primus-FineWeb](https://huggingface.co/datasets/trendmicro-ailab/Primus-FineWeb) - Filtered cybersecurity corpus (2.57B tokens) derived from FineWeb using classifier-based selection.

### IFT & Capability Datasets
- [Primus-Reasoning](https://huggingface.co/datasets/trendmicro-ailab/Primus-Reasoning) - Cybersecurity reasoning tasks with o1-generated reasoning steps and reflection processes.
- [Primus-Instruct](https://huggingface.co/datasets/trendmicro-ailab/Primus-Instruct) - Expert-curated cybersecurity scenario instructions with GPT-4o generated responses spanning diverse tasks.

### Security & Vulnerability Datasets

- [AI AppSec Index](https://github.com/alpha-one-index/ai-appsec-index) - Open-source reference with 6 structured datasets covering AI remediation benchmarks, ASPM vendor matrix, 48+ real CVEs in AI-generated code, EU CRA compliance mapping, and SAST false positive rates. Available in JSON/CSV with an interactive dashboard.
- [AI Science Tracker Global Vulnerability Dataset](https://aisciencetracker.org/security.html) - About 470,000 CVEs and advisories joined from original sources (CVE, NVD, GHSA, OSV), with a flag for vulnerabilities found with AI. CC BY 4.0, full files on Hugging Face, also queryable through a free read-only remote MCP server.

## Benchmarks & Evaluation

This section covers frameworks and methodologies for evaluating AI systems within security contexts.

### Vulnerability Assessment

- [VLoc Bench](https://github.com/cisco-foundation-ai/vulnerability-localization-benchmark) - Two-phase agentic benchmark (500 tasks, 290 repos, 147 CWE types) evaluating terminal-based vulnerability localization and patch verification.
- [AutoPatchBench](https://engineering.fb.com/2025/04/29/ai-research/autopatchbench-benchmark-ai-powered-security-fixes/) - Benchmark for automated repair of fuzzing-detected vulnerabilities, pioneering evaluation standards.
- [SecLLMHolmes](https://github.com/ai4cloudops/SecLLMHolmes) - Automated framework for systematic LLM vulnerability detection evaluation across multiple dimensions.

### Threat Intelligence

- [CTI-Bench](https://huggingface.co/datasets/AI4Sec/cti-bench) - Benchmark suite for evaluating LLMs on cyber threat intelligence tasks.
- [SECURE](https://github.com/aiforsec/SECURE) - Practical cybersecurity scenario dataset focusing on extraction, understanding, and reasoning capabilities.

### Offensive Security

- [NYU CTF Bench](https://github.com/NYU-LLM-CTF/NYU_CTF_Bench) - Dockerized CTF challenges repository enabling automated LLM agent interaction across categories.
- [Practical AI Security Course](https://academy.8ksec.io/course/practical-ai-security) - AI/ LLM Security Course focusing on applying AI/LLMs to security problems and creating Pen-Testing Agents.

### General Security Knowledge

- [CyberSecEval 4](https://meta-llama.github.io/PurpleLlama/CyberSecEval/docs/intro) - Comprehensive benchmark suite for assessing LLM cybersecurity vulnerabilities with multi-vendor evaluations.
- [SecBench](https://huggingface.co/datasets/secbench-hf/SecBench) - Largest comprehensive benchmark dataset distinguishing between knowledge and reasoning questions.
- [MMLU Computer Security](https://huggingface.co/datasets/cais/mmlu/viewer/computer_security?views%5B%5D=computer_security_test) - Standard benchmark with dedicated computer security evaluation subset for general LLMs.
- [MMLU Security Studies](https://huggingface.co/datasets/cais/mmlu/viewer/security_studies?views%5B%5D=security_studies_test) - General benchmark's security studies subset providing broader security knowledge assessment.

## Publications

Academic and industry research on AI applications in security.

### Models & Datasets

- [Antares Technical Report](https://arxiv.org/abs/2608.02407) - Family of compact, open-weight models (350M, 1B, 3B) trained through SFT and RL with verifiable rewards for repository-scale vulnerability localization, achieving competitive performance against substantially larger frontier models.
- [Foundation-Sec Technical Report](https://huggingface.co/fdtn-ai/Foundation-Sec-8B/blob/main/Technical_Report.pdf) - Detailed methodology for domain-adaptation of Llama-3.1 for cybersecurity applications.
- [Primus Paper](https://arxiv.org/abs/2502.11191) - First open-source cybersecurity dataset collection addressing critical pretraining corpus shortage.

### Benchmarking & Evaluations

- [VLoc Bench](https://github.com/cisco-foundation-ai/vulnerability-localization-benchmark) - Repository-scale agentic vulnerability localization benchmark comprising 500 tasks across 290 real-world repositories, and 147 CWE categories.
- [SecBench Paper](https://arxiv.org/abs/2412.20787) - Multi-dimensional benchmark dataset with unprecedented scale for LLM cybersecurity evaluation.
- [NYU CTF Bench Paper](https://arxiv.org/abs/2406.05590) - First scalable benchmark focusing on offensive security through CTF challenges.
- [SECURE Paper](https://arxiv.org/abs/2405.20441) - Industry-focused benchmark targeting Industrial Control System security knowledge evaluation.
- [CyberMetric Paper](https://arxiv.org/abs/2402.07688) - RAG-based cybersecurity benchmark with human-validated questions across diverse knowledge areas.
- [SecLLMHolmes Paper](https://arxiv.org/abs/2312.12575v3) - Comprehensive analysis revealing significant non-robustness in LLM vulnerability identification capabilities.
- [LLM Offensive Security Benchmarking](https://arxiv.org/abs/2504.10112v1) - Analysis of evaluation methodologies for LLM-driven offensive security tools with recommendations.

### Other

- [OffsecML Playbook](https://wiki.offsecml.com) - Comprehensive collection of offensive and adversarial techniques with practical demonstrations.
- [MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) - Comprehensive security checklist for MCP-based AI tools by SlowMist.

## Tools & Frameworks

Software tools that implement AI for security applications.

### Adversarial ML

- [DeepFool](https://github.com/lts4/deepfool) - Simple yet accurate method for generating adversarial examples against deep neural networks.
- [Counterfit](https://github.com/Azure/counterfit) - Automation layer for comprehensive ML system security assessment across multiple attack vectors.
- [Charcuterie](https://github.com/moohax/Charcuterie) - Collection of code execution techniques targeting ML libraries for security evaluation.

### Security Testing

- [garak](https://github.com/leondz/garak/) - Specialized security probing tool designed specifically for LLM vulnerability assessment.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Open-source LLM red teaming tool for finding and fixing vulnerabilities. 100+ attack types, 250k+ users.
- [Snaike-MLFlow](https://github.com/protectai/Snaike-MLflow) - MLflow-focused red team toolsuite for attacking ML pipelines and infrastructure.
- [MCP-Scan](https://github.com/invariantlabs-ai/mcp-scan) - Security scanning tool specifically designed for Model Context Protocol servers.
- [GAUNTLEX](https://github.com/sanjoy1234/gauntlex) - Concurrent Builder + Breaker agents generate code and adversarial security tests at the same instant, producing an Adversarial Resilience Score gated in CI — tests the spec, not just the shipped code.
- [VibeShield & Vibe Security Checklist](https://github.com/zColdWater/vibe-security-checklist) - MIT pre-launch security guardrails for AI-built web apps (`.cursor/rules/security.mdc`, zero-dependency bundle secret scanner, 8 deployment/RLS configs) paired with a free passive 116-check live URL & Observatory header scanner.

- [SkillHawk](https://github.com/Berserk-hub150/skillhawk) - Zero-dependency static security scanner for Agent Skills, SKILL.md files, and MCP configurations; flags prompt injection, unsafe shell behavior, credential access, privilege escalation, and data-exfiltration patterns without executing the target.

### Learning Environments

- [Malware Env for OpenAI Gym](https://github.com/endgameinc/gym-malware) - Reinforcement learning environment enabling malware manipulation for AV bypass learning.
- [Deep-pwning](https://github.com/cchio/deep-pwning) - Framework for assessing ML model robustness against adversarial attacks through systematic evaluation.

## Security Agents

AI systems designed to perform security-related tasks with varying degrees of autonomy.

### Autonomous Agents

- [HackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) - Autonomous pentesting agent with corresponding benchmark dataset for standardized evaluation.
- [Agentic Radar](https://github.com/splx-ai/agentic-radar) - Open-source CLI security scanner for agentic workflows with automated detection.
- [EnigmAgent](https://github.com/Agnuxo1/EnigmAgent) - Local-first autonomous security agent for research infrastructure, CTF and pentest workflows, ML security experiments, and agent credential handling.
- [OWASP Agent Memory Guard](https://github.com/OWASP/www-project-agent-memory-guard) - Official OWASP framework for detecting and preventing AI agent memory poisoning (OWASP ASI06). Scans agent memory stores for prompt injection payloads, memory manipulation patterns, and data exfiltration attempts.
- [Fraim](https://github.com/fraim-dev/fraim) A flexible framework for security teams to build and deploy AI-powered workflows.
- [Cynative](https://github.com/cynative/cynative) - Agentic security CLI that runs code in a built-in sandbox to research AWS, GCP, Azure, Kubernetes, GitHub and GitLab. Read-only enforced by default.
- [rust-in-peace](https://github.com/scadastrangelove/rust-in-peace) - Agentic security-review harness for Rust projects that autonomously finds, triages, fuzz-verifies, reports, and patches unsafe/FFI memory bugs, panic-DoS, and deserialization-trust issues.
- [BlueCodeAgent](https://github.com/1mocat/BlueCodeAgent) - Blue-teaming agent that detects vulnerable code and malicious code-generation requests, using automated red teaming to generate risky cases, constitution summarization and dynamic code analysis (ICML 2026).

### Red Team Agents

- [HackGPT](https://github.com/NoDataFound/hackGPT) - LLM-powered tool designed specifically for offensive security and ethical hacking.
- [Darkmoon](https://github.com/ASCIT31/Dark-Moon) - Open source engine for autonomous AI penetration testing that orchestrates 80+ offensive tools through human readable Markdown playbooks and agentic reasoning over MCP, with a command and raw output evidence trail for every finding across web, cloud, Active Directory, Kubernetes and API.
- [agentic_security](https://github.com/msoedov/agentic_security/) - LLM vulnerability scanner specializing in agentic systems and workflows.
- [HunterX](https://github.com/nullc0d30/HunterX) - Open source AI-assisted vulnerability discovery, validation, and proof engine for security testing and red-team workflows.
- [BugTraceAI](https://github.com/BugTraceAI/BugTraceAI) - Open-source multi-agent platform for authorized web application security testing with validation, evidence capture, and reporting.
- [RedAmon](https://github.com/samugit83/redamon) - Open-source autonomous red team agent that chains reconnaissance, exploitation from a Kali sandbox and post-exploitation behind human approval gates, then opens pull requests that fix what it finds.
- [RedCodeAgent](https://github.com/1mocat/RedCodeAgent) - Autonomous red-teaming agent that attacks code agents, using an adaptive memory to select and combine attack tools and sandboxed execution to verify results (ICLR 2026).
- [DecodingTrust-Agent Platform (DTap)](https://github.com/AI-secure/DecodingTrust-Agent-Platform) - Red-teaming platform with an autonomous agent (DTap-Red) that searches for attacks on AI agents across 14 domains and 50+ simulated environments, plus a benchmark (DTap-Bench) (ICLR 2027).

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=AmanPriyanshu/Awesome-AI-For-Security&type=Date)](https://www.star-history.com/#AmanPriyanshu/Awesome-AI-For-Security&Date)

## License

[CC0](/LICENSE)
