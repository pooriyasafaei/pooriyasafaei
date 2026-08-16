### ✨ Welcome to My GitHub Profile
----------------------

##
<p align="justify">
I am an M.Sc. student in Computer Science at <a href="https://en.sharif.edu/">Sharif University of Technology</a>, where I study the trustworthiness of machine reasoning in the <b>Trustworthy and Generative Machine Learning (TGML) Lab</b>, under the supervision of <b>Dr. Fatemeh Seyyedsalehi</b>. I received my B.Sc. in Computer Science from the same institution in 2023. My M.Sc. thesis, entitled <b>Trustworthiness in the Reasoning Process of Large Language Models</b>, asks a question I consider foundational to reliable AI: when a model emits a natural-language reasoning trace under test-time scaling, does that reasoning actually <i>cause</i> the answer it produced, or is it a post-hoc narrative that accuracy and plausibility are both unable to distinguish from genuine reasoning? How much do reasoning methods improve faithfulness alongside accuracy, and can we design a method that targets both? Working from these questions, I study the causal faithfulness of chain-of-thought, the effect of <b>test-time scaling and inference-time search</b> on unsupported reasoning, and post-hoc interpretability for models whose internals are inaccessible. In my work on black-box interpretability, <b><a href="https://arxiv.org/abs/2608.02879">Interpreting Black-Box Large Language Models with Sentence-Level Energy Landscapes</a></b>, we introduce an energy-based surrogate that attributes closed-API model outputs to the influential sentences of a prompt without further queries to the target model after training. I am also a co-author of <b><a href="https://arxiv.org/abs/2606.01282">KG-FairDiff</a></b>, an inference-time framework for demographically and culturally fair text-to-image generation, presented as a poster at the <b>Culture × AI Workshop at ICML 2026</b>, and I am currently extending trustworthy-AI principles to vision-language models through work on reliability-aware zero-shot anomaly detection. Alongside my research, I spent three years building production-scale LLM systems in industry — retrieval-augmented generation, model serving and inference optimization, evaluation harnesses, and safety guardrails — experience that shapes how I write research code: reproducible, instrumented, and built to be run by someone other than its author. My research interests are in AI safety and trustworthiness, faithful and causal reasoning, interpretability, uncertainty and calibration, and reliable multimodal systems.
</p>

## ⚗️ Current Research Projects
<table style="width:100%">
  <tr>
    <th width="25%">Faithful Reasoning</th>
    <th width="25%">Energy Landscapes</th>
    <th width="25%">KG-FairDiff</th>
    <th width="25%">TZ-SAD</th>
  </tr>
  <tr>
    <td><img src="Figures/FaithfulReasoning_Logo.svg" alt="Causal faithfulness of chain-of-thought reasoning in large language models"></td>
    <td><a href="https://arxiv.org/abs/2608.02879"><img src="Figures/EnergyLandscapes_Logo.svg" alt="Sentence-level energy landscapes for black-box LLM interpretability"></a></td>
    <td><a href="https://arxiv.org/abs/2606.01282"><img src="Figures/KGFairDiff_Logo.svg" alt="Knowledge-graph-guided prompt refinement for fair text-to-image generation"></a></td>
    <td><img src="Figures/TZSAD_Logo.svg" alt="Trustworthy zero-shot anomaly detection with vision-language models"></td>
  </tr>
  <tr>
    <td align="justify"><sub>I ask whether a reasoning trace <b>causally supports</b> the answer it accompanies. I measure faithfulness under test-time scaling, and design inference procedures that improve it rather than merely improving accuracy.</sub></td>
    <td align="justify"><sub>I build post-hoc attribution for closed-API LLMs. An <b>energy-based surrogate</b> learns prompt–response consistency, and its energy landscape drives a reusable sentence-level interpreter.</sub></td>
    <td align="justify"><sub>I contributed to inference-time debiasing for text-to-image models, where a culture/bias <b>knowledge graph</b> guides prompt rewriting, gated by a validation loop that preserves semantic fidelity.</sub></td>
    <td align="justify"><sub>I am developing reliability-aware zero-shot anomaly detection with frozen VLMs, targeting cross-modal hallucination, <b>calibration failure</b>, distribution shift, and temporal inconsistency.</sub></td>
  </tr>
</table>

## 📄 Selected Publications

- **Interpreting Black-Box Large Language Models with Sentence-Level Energy Landscapes.**  
  Maryam Rezaee, **Pooriya Safaei**, Maryam Asgarinezhad, Fatemeh Seyyedsalehi. *Preprint*, 2026.  
  [![arXiv](https://img.shields.io/badge/arXiv-2608.02879-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.02879)

- **KG-FairDiff: Knowledge Graph-Guided Prompt Refinement for Demographically Fair Text-to-Image Generation.**  
  Farbod Davoodi, Seyed Reza Tavakoli Shiyadeh, **Pooriya Safaei**, et al. *Culture × AI Workshop, ICML 2026 (Poster)*.  
  [![arXiv](https://img.shields.io/badge/arXiv-2606.01282-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.01282)

## 🧪 Open-Source Research Code

<p align="justify">
<b><a href="https://github.com/pooriyasafaei/academic-projects">academic-projects</a></b> is my curated portfolio of <b>30+ M.Sc.-level machine learning implementations</b> from Sharif University of Technology. Where the research question is about <i>how a mechanism works</i>, I write the mechanism from the mathematics up rather than importing it — masked convolutions, normalizing-flow coupling layers, Langevin samplers and contrastive divergence, DDPM noise schedules, group-relative policy optimization, Transformer attention blocks, and backpropagation implemented without autograd.
</p>

| Repository | What I built |
|---|---|
| [inference-time-scaling](https://github.com/pooriyasafaei/academic-projects/tree/main/inference-time-scaling) | Seven inference-time reasoning and search strategies, benchmarked on MATH-500 for accuracy, cost, and latency |
| [llm-rl-post-training-grpo](https://github.com/pooriyasafaei/academic-projects/tree/main/llm-rl-post-training-grpo) | SFT and a from-scratch GRPO pipeline for Qwen2-0.5B, written without an RL library |
| [energy-based-models-langevin-dynamics](https://github.com/pooriyasafaei/academic-projects/tree/main/energy-based-models-langevin-dynamics) | A joint energy-based classifier/generator with contrastive divergence and Langevin MCMC |
| [neurosymbolic-clevr-program-synthesis](https://github.com/pooriyasafaei/academic-projects/tree/main/neurosymbolic-clevr-program-synthesis) | Visual questions mapped to executable symbolic programs via seq2seq, REINFORCE, and in-context prompting |
| [symbolic-regression](https://github.com/pooriyasafaei/academic-projects/tree/main/symbolic-regression) | Closed-form expression recovery with Equation Learner networks and Transformer sequence models |
| [vlm-agents-visual-question-answering](https://github.com/pooriyasafaei/academic-projects/tree/main/vlm-agents-visual-question-answering) | A modular multi-agent VQA system with per-component ablations on synergy and compute trade-offs |

<a href="https://github.com/pooriyasafaei/academic-projects"><img src="https://img.shields.io/badge/Explore%20the%20full%20portfolio-30%2B%20implementations-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Explore the academic-projects repository"></a>

## 📊 GitHub Statistics

<p align="left">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=pooriyasafaei&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&theme=github_dark&hide_title=true" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=pooriyasafaei&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&theme=default&hide_title=true" />
  <img height="150" alt="GitHub statistics for pooriyasafaei" src="https://github-readme-stats.vercel.app/api?username=pooriyasafaei&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&hide_title=true" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=pooriyasafaei&layout=compact&hide_border=true&langs_count=8&theme=github_dark&exclude_repo=stdlib,numbro,apollo-universal-starter-kit,RestaurantManager,Flight-Service-Backend,Backend-Resarch-gRPC,NetworkTA,DataCoLab-Assessment,claude-code" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=pooriyasafaei&layout=compact&hide_border=true&langs_count=8&theme=default&exclude_repo=stdlib,numbro,apollo-universal-starter-kit,RestaurantManager,Flight-Service-Backend,Backend-Resarch-gRPC,NetworkTA,DataCoLab-Assessment,claude-code" />
  <img height="150" alt="Most used languages across research repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pooriyasafaei&layout=compact&hide_border=true&langs_count=8&exclude_repo=stdlib,numbro,apollo-universal-starter-kit,RestaurantManager,Flight-Service-Backend,Backend-Resarch-gRPC,NetworkTA,DataCoLab-Assessment,claude-code" />
</picture>
</p>

## 💻 Experiences

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white) ![HuggingFace](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white) ![TensorRT-LLM](https://img.shields.io/badge/TensorRT--LLM-76B900.svg?style=for-the-badge&logo=nvidia&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## 🌐 Contact

[![Gmail](https://img.shields.io/badge/-Gmail-c14438?style=flat-square&logo=Gmail&logoColor=white)](mailto:pooriyasafaei.edu@gmail.com) [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pooriya-safaei-457650293/)

<p align="justify">
I am currently applying for <b>Ph.D. positions</b> in trustworthy AI, interpretability, and reasoning for the Fall 2027 intake, and I am glad to discuss collaborations or research questions by email.
</p>

