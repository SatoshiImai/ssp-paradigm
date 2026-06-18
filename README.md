# The Survey-Sonar-Pickup (SSP) Paradigm: Redefining Responsibility Boundaries Between LLMs and Physical Data Layer

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: Preprint](https://img.shields.io/badge/Status-Preprint-blue.svg)]()
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20741063.svg)](https://doi.org/10.5281/zenodo.20741063)

This repository hosts the official preprint for **The Survey-Sonar-Pickup (SSP) Paradigm**, an architectural framework that applies established software and data engineering principles to redefine the responsibility boundary between LLMs and the physical data layer.

---

## 📄 Abstract

Integrating Large Language Models (LLMs) as autonomous agents within enterprise business systems introduces severe architectural frictions. Current tool integration practices often confront the immense temporal and monetary costs required for deep structural and multimodal parsing. To evade these costs and satisfy stringent latency expectations, systems inadvertently force tools to truncate complex contexts into flat strings prematurely. Furthermore, undefined responsibility boundaries between components frequently impose physical-layer navigation and meta-knowledge estimation directly upon non-deterministic reasoning engines. These structural deficiencies inevitably lead to erratic exploration loops and contextual hollowing, inducing fatal, undetected system failure modes and significantly amplifying hallucination risks without triggering explicit runtime errors. To address these structural vulnerabilities, this paper proposes the Survey-Sonar-Pickup (SSP) paradigm, an architectural framework that applies established software and data engineering principles to redefine the responsibility boundary between LLMs and the physical data layer. The SSP paradigm partitions context retrieval into three discrete, sequential responsibilities: Survey (structural parsing), Sonar (semantic presentation), and Pickup (deterministic execution). To ensure operational efficiency in practical deployment, this paper introduces three pragmatic tool-merging strategies that adaptively consolidate these responsibilities based on the data's structural maturity, temporal constraints, and inherent opacity. To verify that these architectural patterns transcend conceptual design, this paper illustrates their practical viability by applying them to ContractOps, a fully developed, production-deployed multi-agent system. Evaluations of this implementation confirm that the proposed paradigm effectively mitigates context window saturation, prevents unguided physical exploration, and structurally suppresses hallucination risks. Ultimately, this paper establishes a predictable and safe foundation for collaboration between humans and autonomous agents, asserting that true autonomy is not achieved through the assumption of unconstrained capabilities, but solely upon the strict governance of architectural constraints.

---

## 📂 Repository Structure

* `README.md` — Architectural manifest and abstract (This file).
* `SSP_Paradigm_v1.pdf` — The full academic preprint.

---

## 🤝 Acknowledgments

The author extends sincere gratitude to Kosaku Ono, Yuki Omori and Todd Perry for their constructive discussions and thoughtful review of the initial manuscript, and to Atsushi Ishibashi for his insightful feedback during the development of ContractOps. In addition, the author acknowledges the use of Google Gemini as an AI writing assistant during the preparation of this manuscript. The AI was utilized strictly for English language refinement, structural formatting, and critical review of the draft to anticipate potential peer-review feedback. The proposed Survey-Sonar-Pickup (SSP) paradigm, the system implementation of ContractOps, and the core logical arguments presented in this paper are solely the original work of the author.

---

## ✍️ Author

**Satoshi Imai**
* Architect, Finatext Ltd.
* *Core Expertise:* High-throughput Distributed Systems, Data Science, Consumer Price Index.

---

## 🗂️ Citation

If you utilize the SSP Paradigm or reference the architectural design in your research, please cite this preprint using the following BibTeX format:

```bibtex
@misc{imai2026ssp,
  title={The Survey-Sonar-Pickup (SSP) Paradigm: Redefining Responsibility Boundaries Between LLMs and Physical Data Layer},
  author={Imai, Satoshi},
  year={2026},
  publisher={Zenodo},
  doi={10.5281/zenodo.20741063},
  url={https://doi.org/10.5281/zenodo.20741063},
  note={Finatext Ltd. Reference Architecture. Preprint}
}
```

---

## 📜 License

This work, including the architectural specifications and text documentation, is licensed under a **Creative Commons Attribution 4.0 International License (CC BY 4.0)**. To view a copy of this license, visit [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/). For inquiries regarding enterprise adoption or commercial reference architecture within highly regulated financial environments, please contact the author or Finatext Ltd.
