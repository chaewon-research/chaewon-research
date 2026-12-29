# Chaewon Yoon

**Efficient and Reliable Machine Learning**  
Data Science, University of Wisconsin-Madison

I study how to make machine learning systems more efficient while preserving the computations and representations that matter for their behavior. My research spans numerical precision, inverse vision, scientific machine learning, mechanistic interpretability, and AI safety evaluation.

[**Research Résumé**](documents/Chaewon_Yoon_Resume.pdf) · [**Academic CV**](documents/Chaewon_Yoon_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/chaewon-yoon-542a14328) · [Hugging Face](https://huggingface.co/melover24) · [Email](mailto:chaewon.yoon.ds@gmail.com)

## Research Direction

> Which computations can we approximate or remove without changing the capabilities we need to preserve?

- **Efficient Machine Learning:** Mixed precision, quantization, activation sparsification, and computationally efficient neural operators.
- **Mechanistic Interpretability:** Neuron function, causal interventions, attention circuits, and internal representations in language models.
- **Reliable AI:** Model robustness, evidence auditing, experimental reproducibility, and AI safety evaluation.

## Research Affiliations and AI Safety Training

**Wisconsin AI Safety Initiative (WAISI)**

- **Scholars' Projects, Replication Team 2 (Fall 2026–Present):** Mentored AI safety research focused on reproducibility, robustness, and extensions of published findings. [Research program](https://waisi.org/research)
- **Technical AI Safety Fellowship (Fall 2026):** Technical readings and discussions on AI safety, model behavior, and alignment. [Fellowship program](https://waisi.org/programs)
- **Winter Upskilling (December 2026–January 2027):** Accepted into a three-week AI safety educational program involving facilitated discussions and critical analysis of AI safety literature. [WAISI programs](https://waisi.org/programs)

## Publications

**The Measurement Operator Changes Which Bits Matter: Operator-Conditioned Mixed Precision for Inverse Vision**  
**Chaewon Yoon** (sole author)  
*IEEE/CVF Winter Conference on Applications of Computer Vision (WACV 2027), Algorithms Track. Accepted.*

Introduces Operator-Susceptibility Matching (OSM), which uses sensing geometry to select mixed-precision schedules. In a controlled eight-stage study, OSM achieved **2.7% mean normalized operator-visible regret**, compared with **6.3%** for the best global-static schedule at the same three-stage high-precision budget. A separate native A100 timing evaluation measured **16.4 ms** per reconstruction versus **23.6 ms** for its FP16 reference (**1.44× speedup**). The quality and timing evaluations used distinct precision protocols.

[Paper](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/Yoon_WACV2027_Operator_Conditioned_Mixed_Precision_Author_Manuscript.pdf) · [Supplement](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/Yoon_WACV2027_Operator_Conditioned_Mixed_Precision_Supplement.pdf) · [Poster](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/WACV2027_Poster.pdf) · [Oral Presentation](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/WACV2027_Oral_Presentation.pdf) · [Research repository](https://github.com/chaewon-research/operator-conditioned-mixed-precision)

**What Does an SMT Verdict Establish? Evidence-Grounded Verification of LLM Financial Answers**  
Samraggi Ghosh, Debela Desalegn Yadeta, **Chaewon Yoon**  
*AAAI-27 Workshop on Neuro-Symbolic AI in Large Foundation Models (NeSy-FM). Accepted; non-archival.*

Introduces FinEntail-SMT, a neuro-symbolic framework separating evidence grounding, mathematical entailment, and semantic correctness. In a 500-case evaluation, **19.6% of scored SMT PASS cases relied on incorrect formalized values**, revealing limitations of solver-based LLM verification.

**EvidenceLens: A Declarative Evidence-State Interface for Human-AI Visual Inspection**  
**Chaewon Yoon** (sole author)  
*ACM UIST Adjunct 2026, poster publication.*

Introduces a declarative evidence-state interface for bounded human-AI visual inspection and review, focusing on how evidence is represented and managed during human-AI interaction.

[Publication DOI](https://doi.org/10.1145/3830397.3841901) · [Paper](https://github.com/chaewon-research/evidencelens/blob/main/paper/EvidenceLens_UIST_Adjunct_2026.pdf) · [Repository](https://github.com/chaewon-research/evidencelens)

## Selected Preprints

**Conditional Precision Bottlenecks and Quantized Defect Correction in Fractional Neural Operators**  
*Preprint, 2026.*

Investigates precision-sensitive failures in fractional-PDE neural operators through activation and weight quantization, physics-residual diagnostics, and selective defect correction. Experimental evaluations examine out-of-distribution prediction, numerical accuracy, and computational performance.

[Preprint](https://github.com/chaewon-research/qdc-fractional-neural-operators/blob/main/paper/QDC_Fractional_Neural_Operators_Preprint_2026.pdf) · [Code and reproduction](https://github.com/chaewon-research/qdc-fractional-neural-operators) · [Software DOI](https://doi.org/10.5281/zenodo.21977847)

**EvAudit: Latent Proxy-Evidence Auditing for Generative Data Mining**  
*Preprint, 2026.*

Develops an evidence-auditing framework to filter unsupported claims before downstream use. The research artifact includes calibration and stability checks, validation utilities, and reproducible evaluation protocols.

[Preprint and research artifact](https://github.com/chaewon-research/evaudit) · [Software DOI](https://doi.org/10.5281/zenodo.22026272)

## Research Collaborations and Open-Source Contributions

### Station House | Marin Neuron Hunt

Investigating neuron function, activation sparsity, and mechanistic explanations in Marin 32B.

- Developed neuron explanations using activation statistics, controlled contrast experiments, and revisions based on experimental findings.
- Designed a zero-ablation experiment for L40-N10819 and analyzed its robustness across six prompt constructions. The intervention reduced the target token's log probability in 22 of 24 prompts, with a mean reduction larger than those of all 100 sampled random-neuron controls.
- Conducted context-matched logit lens analysis across four neurons, identifying three activation poles with substantial next-token enrichment after two-token context matching.
- Designed and implemented a model-wide activation sparsification experiment across all 64 layers. A maintainer-executed evaluation found that retaining the 4,992 largest absolute MLP activations per token and layer increased next-token loss by 5.09%. The result was inconclusive against the prespecified 5% threshold.
- Extended the experimental runner to preserve random-neuron control sets and their measured effects for subsequent statistical analysis.

[Neuron explanations](https://github.com/Station-House/marin-neuron-hunt/pull/19) · [Causal ablation](https://github.com/Station-House/marin-neuron-hunt/pull/254) · [Logit lens analysis](https://github.com/Station-House/marin-neuron-hunt/pull/256) · [Sparsification experiment (open)](https://github.com/Station-House/marin-neuron-hunt/pull/261) · [Experimental results (open)](https://github.com/Station-House/marin-neuron-hunt/pull/266) · [Evaluation infrastructure](https://github.com/Station-House/marin-neuron-hunt/pull/248)

### Multilingual LLM Mechanistic Interpretability

Contributed to English-to-Spanish circuit discovery in Qwen2.5 and Llama-3.2 through exact activation patching, attention-path interventions, and held-out validation. Both studies evaluated frozen attention-head sets on 50 held-out FLORES examples against 100 layer-matched random controls. Additional experiments examined source-to-destination attention paths on separate evaluation sets.

[Qwen circuit discovery](https://github.com/arjunpil/circuit-targeted-language-intervention-multilingual-llm/pull/3) · [Llama circuit and path validation](https://github.com/arjunpil/circuit-targeted-language-intervention-multilingual-llm/pull/8)

### Station House | LLM Consciousness Self-Attribution

Developed OLMo 3 identity-spoofing elicitation pilots across SFT, DPO, and final Instruct checkpoints, covering 81 recorded conversations across three training stages. Evaluated transcript-screening and visualization tools for the project's existing model evaluation pipeline.

[Initial pilot](https://github.com/Station-House/LLMConsciousnessSelfAttributionRepo/pull/7) · [Training-stage extension](https://github.com/Station-House/LLMConsciousnessSelfAttributionRepo/pull/14) · [Evaluation tooling](https://github.com/Station-House/LLMConsciousnessSelfAttributionRepo/pull/16)

### Station House | ConspiracyBench

Contributed evidence-backed benchmark content and developed experimental protocols and evaluation tooling to investigate paraphrase sensitivity in LLM judge verdicts. The ongoing study examines response variability, control conditions, and evaluation reliability.

[Merged benchmark contribution](https://huggingface.co/spaces/Station-house/ConspiracyBench/discussions/77) · [Paraphrase robustness study](https://huggingface.co/spaces/Station-house/ConspiracyBench/discussions/460)

### AfriModal AI | Coding Agent Evaluation

Contributed to coding agent evaluation and trajectory analysis in a research collaboration associated with the Google Gemma 4 Developer Agent Competition. Reviewed the multilingual software-issue resource manuscript, clarifying the guarantees of protected-span validation and the handling of rejected records.

[Research resource](https://github.com/afrimodal-ai/swe-multilingual-resource) · [Contributor acknowledgment](https://github.com/afrimodal-ai/swe-multilingual-resource/blob/main/CONTRIBUTORS.md)

## Applied AI and Consulting

**Business AI Collective (BAIC), UW-Madison**  
*Fall 2026*

- **Forage Kitchen | AI Consulting:** Completed a semester-long consulting project for a ten-location restaurant group, evaluating AI-assisted recruitment, search optimization, technology costs, and implementation strategies. Presented final recommendations as part of the consulting team. [Presentation slides](consulting/BAIC_Forage_Kitchen_Presentation.pdf)
- **BAIC × AI Hub Mentorship Program:** Selected for the inaugural mentorship cohort and paired with [Siddhartha Agarwal](https://business.wisc.edu/board-member/profile/siddhartha-agarwal/), CEO of JazzXAI and member of the Wisconsin School of Business AI Hub Advisory Board.

## Research Software and Open-Source Engineering

- **CausationEntropy:** Corrected conditional mutual information estimation and optimized Gaussian CMI using a single joint correlation matrix. The merged optimization achieved **1.87× to 2.59× per-call speedups** across four benchmark configurations while preserving numerical agreement at the recorded precision. [Estimator fix](https://github.com/Center-For-Complex-Systems-Science/causationentropy/pull/48) · [Optimization](https://github.com/Center-For-Complex-Systems-Science/causationentropy/pull/43)

- **Medical-Imaging Robustness Study:** Contributed merged model-training, inference, and evaluation infrastructure, including dataset validation, prediction exports, and an ImageNet-pretrained baseline. [Dataset and training setup](https://github.com/SamsondareHUB/mammography-robustness-study/pull/3) · [Prediction exports](https://github.com/SamsondareHUB/mammography-robustness-study/pull/8) · [Baseline implementation](https://github.com/SamsondareHUB/mammography-robustness-study/pull/10)

- **StellarResearch, AdaptiveRL:** Implemented a LiDAR noise and dropout robustness benchmark for adaptive reinforcement learning. [Merged benchmark](https://github.com/StellarResearch/ARL/pull/306)

- **AladdinAI:** Contributed deterministic session-aware dataset splitting and document-processing reliability improvements. The inline-image ordering fix was recognized by the XERJ Corpus Hub. [Dataset splitting](https://github.com/aliyevaladddin/AladdinAI/pull/929) · [DOCX fix](https://github.com/aliyevaladddin/AladdinAI/pull/974) · [Contributor page](https://hub.xerj.org/contributors/chaewon-research)

## Selected Presentations

- **IEEE/CVF Winter Conference on Applications of Computer Vision (WACV 2027):** *The Measurement Operator Changes Which Bits Matter: Operator-Conditioned Mixed Precision for Inverse Vision.* Accepted oral and poster presentations. [Slides](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/WACV2027_Oral_Presentation.pdf) · [Poster](https://github.com/chaewon-research/operator-conditioned-mixed-precision/blob/main/WACV2027_Poster.pdf)
- **SIAM Conference on Computational Science and Engineering (CSE27), 2027:** *NumRank-Go: How Accurate Must a PDE Reference Be to Rank Scientific-ML Models?* Accepted oral presentation.
- **SIAM Conference on Computational Science and Engineering (CSE27), 2027:** *Finite-Precision Survival of Structural Guarantees in Neural Operators.* Accepted poster presentation.
- **16th Annual Plant Sciences Symposium, UW-Madison (2026):** *When Should AI Think More or Measure More?* [Poster](https://github.com/chaewon-research/research-posters/blob/main/Yoon_2026_UW_Madison_Plant_Sciences_Symposium_Poster.pdf)
- **UW-Madison Sustainability Symposium 2026:** *When Does Better AI Actually Save More Energy? Decision-Aware Adaptive Fidelity for Building Control.* [Poster](https://github.com/chaewon-research/research-posters/blob/main/Yoon_2026_UW_Madison_Sustainability_Symposium_Poster.pdf) · [DOI](https://doi.org/10.5281/zenodo.23750255)
- **WiSys SPARK Symposium 2026:** *Placement-Aware Quantization for Fractional-PDE Neural Surrogates.* [DOI](https://doi.org/10.5281/zenodo.22044287)
- **Pi Mu Epsilon Regional Undergraduate Mathematics Conference 2025:** *Numerical Stability and Convergence of Physics-Constrained Neural Networks in Vibration Modeling.* [DOI](https://doi.org/10.5281/zenodo.22044564)

## Selected Honors & Awards

- **Judge's Choice Award, Most Innovative Track (2026):** $500 prize for [PawSight](https://github.com/chaewon-research/PawSight), UW-Madison Tech Exploration Lab Demo Night.
- **First Place, Culver's Business Model Competition (2025):** UW Oshkosh, [CurbMap 360](https://github.com/chaewon-research/curbmap-360). [University feature](https://www.uwosh.edu/today/126855/uwo-student-entrepreneurs-ai-powered-map-for-people-with-mobility-challenges-tops-culver-pitch-contest/).
- **Calculus Prize Exam Winner (2025):** $1,000 mathematics scholarship.

Additional preprints, experimental results, and research software are available in my [research repositories](https://github.com/chaewon-research?tab=repositories).
