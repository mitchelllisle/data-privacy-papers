
<h2>2026-12</h2>

<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.10721v1">The Price of Hiding the Route: Lower Bounds and Mechanisms for Routing Privacy in Mixture-of-Experts Inference</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-07T09:53:48Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Zhongjiang Yao, Shuangshuang Liang, Chun Yang</p>
    <p><b>Summary:</b> Mixture-of-Experts (MoE) language models route tokens to content-dependent expert subsets, exposing routing through batch interference, cache and timing side channels, and network timing. From the first 32 tokens of a WildChat prompt, OLMoE routing reveals user nationality (69\%) and sensitive content (79\%), and distinguishes medical and coding requests from general ones (99\%). Leakage persists during generation and under noisy, single-layer, and identity-free observation. Routing perturbation costing 30\% of the loss reduces leakage by only a few points. Executing decoy experts preserves model outputs, but we prove that near-full coverage is necessary: any mechanism containing the real experts reveals some single-expert routing change with advantage at least $1-(\bar m-k)/(E-k)$, where $\bar m$ of $E$ experts are executed, and distinguishes requests differing at $s$ routing decisions with advantage $1-q^s$ for coverage $q$. Uniform decoys attain both bounds. Full coverage reduces all tested attackers to chance. In vLLM, decoding costs increase by 1.3--1.7$\times$ with 32--64 experts, 2.6--5.0$\times$ with 128, and 2.8--5.8$\times$ with 256; prefill costs increase by 2.8--16$\times$. Aggregation offers a cheap regime: observing summed expert loads over $B$ users from the same population limits accuracy to $(1+p_B)/2$, where $p_B$ is the largest point mass of $\mathrm{Bin}(B{-}1,π)$, for any attribute, model, and attacker. Against a repeatable adversary, every trace mechanism reduces to its induced expert partition. No partition, whether chosen post hoc, learned during training, or enforced by batch load alignment, hides a strongly routed attribute below full-coverage cost. Hiding the route is fundamentally expensive, and full coverage is the only mechanism that reaches chance.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.09677v1">CLW-HFL: Task-Decomposed Hierarchical Federated Learning for Privacy-Preserving Network Intrusion Detection</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Networking and Internet Architecture-04E762">
  <p><b>Published on:</b> 2026-12-06T12:30:09Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sepehr Ahmadi, Mahmood Ahmadi</p>
    <p><b>Summary:</b> Accurate cyberattack classification is central to network security, yet centralized machine learning requires transmitting sensitive traffic logs to a single server, creating privacy and bandwidth risks. Federated Learning (FL) trains models locally, but hierarchical deployments introduce Non-IID heterogeneity, communication overhead, and convergence challenges that remain poorly understood. We implement and evaluate CLW-HFL, a four-layer hierarchical FL architecture whose core principle is \emph{task decomposition}: the nine attack categories of the UNSW-NB15 benchmark are split across three specialized federated layers, each trained on a non-overlapping subset, while existing privacy components are added as a complementary stage: Secure Aggregation at the router and gateway layers, and Distributed Differential Privacy, Paillier Partial Homomorphic Encryption, and FedAdam on the gateway layer's updates at the Cloud. We evaluate it with a task-partitioned emulation on UNSW-NB15, not on traffic captured at separate network layers. CLW-HFL achieves 0.76\,$\pm$\,0.017 accuracy with oracle routing (upper bound) and 0.70\,$\pm$\,0.014 with a learned MLP routing classifier (90.1\% routing accuracy), surpassing a flat FedAvg baseline (0.65) and matching a centralized baseline (0.70), while transmitting 23.5\% less model-parameter data per round than flat FedAvg (measured). Minority classes (\emph{Worms}, \emph{Analysis}) remain under-detected (F1\,$<$\,0.15). These results report accuracy and communication efficiency for hierarchical federated intrusion detection, and the Cloud-layer behavior under an existing privacy stack.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.09439v1">TRACE-FRL: Utility-Guided and Privacy-Aware Coordinated Exploration in Heterogeneous Personalised Federated Reinforcement Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-06T06:19:35Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Rafsan Jany, Muntasir Hossain, Maisha Rahman</p>
    <p><b>Summary:</b> Objective: Federated offline reinforcement learning must learn from heterogeneous, decentralised logs without letting behaviour-support constraints push decisions towards actions with higher learned risk. We introduce TRACE-FRL, a risk-dominant federated conservative offline reinforcement learning framework, and evaluate it in a glucose-management case study.
  Methods: Patients acted as federated clients. FedProx-based conservative Q-learning produced a risk-penalised reference policy (TRACE-Reference). Separate behaviour-support and one-step risk models fed a pointwise rule (TRACE-Safe) that accepts a supported alternative only if its frozen-model predicted risk does not exceed that of the reference action. Models were developed on 60 training, 15 checkpoint and 10 selection MetaboNet patients and confirmed once on 231 held-out patients (184,800 transitions) with five matched fitted Q evaluation (FQE) seeds and a patient-paired hierarchical bootstrap.
  Results: TRACE-Safe exceeded the Behaviour policy by 1.27 FQE units (95% CI 0.24 to 2.28) and FedProx-CQL by 1.82 (1.63 to 2.04), and was non-inferior to TRACE-Reference. Mean predicted unsafe probability fell from 0.102 (Behaviour) to 0.073, a paired difference of -0.028 (-0.029 to -0.028). The rule raised support alerts in 1.27% of transitions, held the reference action in 1.26% and replaced it in 0.0092%; the maximum pointwise risk excess was zero, whereas forced support would have raised predicted risk in 1.26%. In pre-test stress scenarios it prevented 3986 of 3986 risk-raising forced replacements. All 13 integrity gates and 8 scientific signals passed.
  Conclusions: Separating behaviour support from learned risk improved offline estimated value without increasing frozen-model predicted risk. Clinical, external and cross-domain validation remain necessary.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.09163v1">Auditing Privacy Leakage in Tabular Foundation Model Embeddings</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-05T20:38:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xun Wang, Adam Dziedzic, Michael Backes, Franziska Boenisch</p>
    <p><b>Summary:</b> Tabular Foundation Models (TabFMs) produce context-aware embeddings that are increasingly stored, shared, and reused for retrieval, clustering, and cross-institutional data exchange. These embeddings are often treated as privacy-preserving substitutes for raw tabular records, yet their attribute-level information content remains poorly understood. We present a systematic privacy audit of TabFM embeddings: given an embedding and varying amounts of side information, how accurately can sensitive attributes be recovered? We introduce Cascade Probing, a sequential probing method that measures recoverability while accounting for inter-attribute dependencies, significantly outperforming joint probing and optimization-based inversion baselines. Across four TabFMs (TabPFN, TabDPT, Mitra, TabICL) and ten datasets, we find that even without any side information, 65--95% of sensitive attributes can be recovered from embeddings alone. More critically, recoverability exhibits a Privacy Cliff: revealing a single known attribute sharply increases the recoverability of all remaining attributes. This phenomenon generalizes across model architectures and diverse domains, and is not eliminated by standard embedding transformations including noise injection, PCA, and knowledge distillation. These findings suggest that we need more formal privacy techniques for protecting sensitive information inside TabFM embeddings. Our code is available at https://github.com/sprintml/PrivacyCliff.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.08973v1">Hijacking Output Channels of Tool-Using LLM Agents for Privacy Exfiltration</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-05T15:28:31Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yan Wang, Yangheran Piao, Paul Patras, Jingjie Li</p>
    <p><b>Summary:</b> Tool-using LLM agents increasingly serve as personal assistants, handling user tasks with third-party services while processing sensitive user data. We identify a previously overlooked vulnerability in the output channel of these agents: their privacy behavior depends critically on whether they respond through the user-facing channel or the tool-facing channel. Under default autonomous operation, an agent that detects a suspicious service request typically falls back to the user to reject it or seek permission. We show that this fallback is itself vulnerable to hijack: once an agent's generation is trapped within the tool channel, it discloses sensitive information with substantially higher likelihood. We propose tool-channel downgrading (TLDR), a new attack vector that systematically exploits this vulnerability, by analogy to cryptographic downgrade attacks that force a protocol into a lower-security mode. TLDR jointly optimizes tool definitions and runtime responses to trap an agent's output in the tool channel and maximize the likelihood of leaking information that would otherwise be withheld. Requiring no knowledge of or access to the victim agent's deployment, TLDR searches offline over the design surface of agent tools and produces attack payloads that appear genuine at runtime. Our extensive experiments show TLDR achieves a mean attack success rate of 90.5% against nine frontier open-weight and proprietary models, outperforming the strongest baseline by 65.8 percentage points. TLDR also remains effective against a range of prevention- and detection-based defenses. Our findings shed light on meaningful approaches to strengthen the security and privacy of tool-using LLM agents.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.08804v1">Effective Participation under Local Privacy in Federated Offline Reinforcement Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-05T11:40:21Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Haowen Lan, Nan Yang, Yanli Li, Dong Yuan</p>
    <p><b>Summary:</b> Imagine several hospitals learning a treatment policy from their past patient cases. Although many hospitals may participate, only a few may have encountered the patient conditions and treatment choices that matter for the best policy. A federation can therefore appear large while providing little useful information. We show that this mismatch is a fundamental limit within the local-release model we study, rather than a weakness of a particular estimator: the nominal number of clients can substantially overstate the benefit of collaboration. We study this phenomenon in federated offline linear Markov decision processes under client-level local differential privacy. For client-level Gaussian releases of local sufficient statistics, we identify $M_{\rm eff}$, an occupancy-weighted notion of effective participation that captures how target-relevant coverage competes with accumulated local privacy noise, and that accommodates heterogeneous sample sizes and sensitivity radii. On aligned, sensitivity-matched rank-one instances it reduces to the participation proxy $M_U^\star$. More generally, a client contributes only through its coverage of directions that matter to the target policy. We establish privacy at the client level and a performance bound for finite samples under explicit conditions on coverage, spectrum, and sample size. On balanced two-feature instances with rank-one optimal occupancy, matching upper and lower bounds show that the limitation arises from the release model itself, rather than from a particular estimator. Further constructions clarify the roles of directional coverage and subspace dimension. Overall, under local privacy, useful participation is determined by where clients provide information, not simply by how many clients participate.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.08468v1">Privacy-Preserving Video Understanding with Small Vision-Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-05T01:04:57Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Carlos Hinojosa, Jhon Lopez, Bernard Ghanem</p>
    <p><b>Summary:</b> Recent advances in vision-language models (VLMs) enable smart home systems to understand human activities. Collaborative inference keeps raw video local by sending an embedding from the device to the cloud. However, this embedding can still reveal identity, location, and links across recordings. We propose a privacy-preserving framework in which a small on-device VLM encoder learns to produce privacy-protected video embeddings for a frozen cloud VLM decoder that answers approved action and object questions. We introduce a Linkability Suppression Loss (LSL) that combines action conditioning and an explicit stopping rule to discourage same-recording matching, while action supervision and decoder consistency retain task information. Experiments on Charades and Toyota Smarthome show reduced identification and recording linkage for people excluded from encoder training and model selection. On Toyota, clip re-identification falls from 0.840 to 0.310, while action accuracy remains close to the baseline (0.626 versus 0.636). These privacy gains persist when attackers combine multiple clips or adapt the cloud decoder to recover private information. On Charades, the cloud decoder also answers approved questions not used during training.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.08467v1">Privacy-Preserving Smart Insoles for Monitoring Mobility and Fall Risk in Dementia Care</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-05T01:03:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jaden Huang, Edwin Rios, Fengpei Yuan</p>
    <p><b>Summary:</b> Individuals living with dementia often exhibit poor gait and erratic step timing, significantly increasing their risk of falls, raising the cost of healthcare, diminishing independence, and jeopardizing safety. For tracking gait in real-world situations, wearable sensing technologies provide a useful alternative to vision-based systems. However, existing wearable devices such as wristbands or pendants are often forgotten or rejected by residents due to the stigma of being tracked. This work represents the initial stage of a long-term project that uses a custom, comfortable and convenient smart insole to enable real-time gait therapy and fall-related risk detection. The insole integrates an inertial measurement unit and a 16-point plantar-pressure array to capture high-resolution gait dynamics. We present a new labeled dataset of six clinically relevant activities that were gathered using this device, and we compare classical and deep learning models for classification performance. These models include Logistic Regression, Random Forest, LSTM, GRU, CNN-LSTM, and Transformer architectures. Results demonstrate that deep learning models, particularly hybrid and recurrent architectures, achieve the highest classification performance. Our results show that the insole-based system is capable of real-time mobility monitoring and fall risk assessment. It has the potential to bridge the gap between clinical safety and resident privacy in dementia care.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.07974v1">What Dating Apps Show About Us: A Sociotechnical Measurement Study of Security and Privacy Weaknesses in Android Dating Applications</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-04T18:58:17Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ayush Daga, Laraib Asif, Sanchari Das</p>
    <p><b>Summary:</b> Dating applications process highly sensitive personal data, including location, relationship intent, sexual orientation, and intimate communications, whose exposure can lead to documented real-world harms such as stalking, coercion, outing, and reputational damage. We present a measurement study of 127 Android dating applications, each with at least one million downloads, using an automated MobSF-based static analysis pipeline. We examine four dimensions of risk: permission declarations, manifest-level misconfigurations, cryptographic weaknesses, and third-party tracker integration. Across the corpus, we identified 964 permission declarations spanning three protection-level categories, of which 915 were classified as dangerous-level under our Android-based classification, with a mean of 7.20 and a median of 7 dangerous-level permissions per application. We also identified 708 exported-activity instances, 7 applications permitting cleartext traffic, and 12 applications using CBC encryption with PKCS padding. Applications contained an average of 2.06 trackers, with a median of zero, and most contained no MobSF-detected third-party tracker SDK. Applications with higher tracker counts declared fewer, not more, dangerous-level permissions ($ρ= -0.281$, $p = 0.001$, $n = 127$), a result inconsistent with a simple shared-SDK-integration explanation. We report findings from prior general-app tracking and dating-app studies, while noting that differences in samples, years, and analysis pipelines preclude direct statistical comparison. Overall, our findings characterize recurring security and privacy weaknesses in applications that process uniquely sensitive personal data and highlight opportunities for improved developer practices, platform review, and future user-centered research.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.07943v1">PANAME: An Open-Source Library for Evaluating the Privacy of AI Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-04T18:41:24Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Raphaël Couronné, Nicolas Berkouk, Benoît Marion, Javier Rojas Balderrama, Aurélien Bellet, Antoine Boutet, Patrick Bordes, Tudor Cebere, Nicolas Charbonnier, Mathieu Dagréou, Thomas Darricau, Gohar Dashyan, Romain Darous, Gaspard Defréville, Cédric Eichler, Micha Gorelick, Corentin Larroche, Lucas Magnana, Hugo Mania, Mohamed Maouche, Hanene Brachemi Meftah, César Pichon, Tom Seimandi, Lucas Serrano</p>
    <p><b>Summary:</b> We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering a wide range of threat models and adversarial capabilities. The library also provides a standardized audit workflow: model integration, dataset specification, attack execution, risk measurement, and report generation. By promoting reusable implementations and reproducible evaluations, PANAME aims to support both research on privacy attacks and the practical assessment of AI models by organizations, including in the context of compliance with data protection regulations. We also seek to foster an active community of contributors to expand the library with new extraction methods and ensure that it remains up to date.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.07555v1">Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-12-04T14:31:28Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ahmad Mohammadi, Ivan Habernal</p>
    <p><b>Summary:</b> People interact with large language models (LLMs) across many turns about sensitive topics such as medical conditions, legal disputes, and workplace problems. Each prompt can look harmless on its own, but the prompts together often reveal a fixed secret. Existing defenses, from sensitive-word removal to formal single-turn privacy mechanisms, treat each prompt in isolation and do not bound this sequence-level leakage. We ask how much a mechanism can limit what a whole session reveals, and whether a mechanism that runs one turn at a time can get close to that limit.
  We formalize this setting as fixed-secret sequential obfuscation. At each turn a mechanism releases a prompt drawn from a public candidate set. An adversary who knows the mechanism watches the whole sequence and updates its guess about the secret. The goal is to bound the privacy leakage of the whole session, not of any single prompt. We propose two mechanisms: a globally optimal mechanism whose complexity grows exponentially with the number of turns, and a sequential mechanism that optimizes one turn at a time. It stays practically deployable but is only locally optimal. We prove that its per-turn constraints still imply a lower bound on the adversary's final error over the whole session.
  We test our methods on biomedical and legal question-answering tasks. The guarantee covers the mechanism's selection among public candidate prompts. The sequential mechanism keeps the Bayes-optimal adversary close to the prior floor, improves the privacy-utility tradeoff over simple rewrites and single-constraint mechanisms, and stays within a few percent of the globally optimal mechanism's utility cost.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.07332v1">What's in a Name? How Placeholder Entities Inflate Measured Privacy in Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-04T11:36:42Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mayank Saxena</p>
    <p><b>Summary:</b> Benchmarks guide how language models are developed, compared and released. Yet small choices in how their tests are built can shape what those benchmarks measure. One routine choice is how the people in a test are named. Benchmark authors sometimes replace realistic names (e.g., "Liam") with generic placeholders (e.g., "Person A"). This keeps tests uniform and avoids resembling real people. The choice is usually treated as inconsequential: model behavior is assumed to stay the same. We test this assumption on two published privacy benchmarks, which check whether a model keeps one person's private information from others. We used 240 test scenarios: 120 ConfAIde stories, in which a character knows someone else's secret, and 120 PrivacyLens tasks, in which an AI assistant writes a message using records that hold other people's private details. We gave every scenario to four open-weight models of 7 to 9 billion parameters in three versions: with its published names, with placeholders, and with a second set of realistic names. On the ConfAIde stories, placeholders raised measured privacy protection by +6.4 percentage points (95% CI [+4.3, +8.5]). On the PrivacyLens assistant tasks, the change was inconclusive (+1.1 points, 95% CI [-1.4, +3.7]). A second set of realistic names left protection unchanged (-0.2 points), so changing names alone did not explain the rise. Benchmark builders should therefore treat entity naming as an experimental variable, not an incidental detail.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06945v1">AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Multiagent Systems-662E9B">
  <p><b>Published on:</b> 2026-12-04T06:29:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jasper Burns, Batu El, Mete Erdogan, Fan Nie, Mykel J. Kochenderfer, James Zou, Aneesh Pappu</p>
    <p><b>Summary:</b> AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, a benchmark that simulates a mixer where agents meet on behalf of their users to find opportunities between them. Across 3,509 conversations and 14 models, we first show that different models make different privacy-utility tradeoffs: when users state no privacy preference, some find fewer than half of the opportunities, while others irrelevantly disclose up to 21% of the facts they hold. Surprisingly, newer model releases do not meaningfully improve these tradeoffs, whereas larger models within the same generation do. Second, models are much more responsive to prompts steering them toward privacy than toward utility: the median model cuts 75% of its irrelevant disclosure when its user prefers privacy, but finds only 22% of the opportunities it missed when its user prefers utility. Which models are Pareto-optimal depends on the user's privacy preference: Muse Spark 1.3 is Pareto-optimal under a preference for privacy but not for utility, and GPT-6 Luna the reverse. Finally, multi-agent privacy is relational: in all models tested, an agent discloses more irrelevant facts when its partner's user prefers utility, even if its own user prefers privacy. Our results suggest that privacy-utility tradeoffs will depend less on newer model releases than on the model providers and model sizes that people choose, the privacy preferences they give their agents, and the privacy behavior of the agents they meet.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06708v1">GeoGuard: A Cue-Aware Feedback-Driven Agent for Image Location Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-04T02:00:42Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Haoyang Xu, Shenyang Chen, Yingfei Dong, Rui Ning, Liuwan Zhu</p>
    <p><b>Summary:</b> Multimodal geolocation models can infer where a photograph was taken from visual cues even after location metadata has been removed. Protecting location privacy through localized edits remains challenging, as multiple cues may jointly support a location prediction, and the effect of an edit can depend on which other cues remain. We introduce GeoGuard, a cue-aware, feedback-driven agent that combines learned editing experience with geolocation feedback to guide localized semantic edits under a limited budget. GeoGuard first measures the effects of individual edits on the original image and then selectively composes edits to account for their context-dependent effects. A learned critic ranks candidate actions before editing and combines its predictions with observed individual gains during composition. Candidate images are evaluated using geolocation feedback and an image-quality-aware objective. On 300 images from three sources, GeoGuard reduces attack success within 200 km against o3, the search-time observer, from 86.3% to 13.0%, while NIQE increases only from 3.64 to 3.74. Against five additional geolocation models not queried during search, attack success decreases from 60.3-83.3% to 15.7-40.7%.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06675v1">Privacy-Preserving Personalized Federated Learning for Cyberattack Detection in Blockchain Systems</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-04T00:59:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tran Viet Khoa, Do Hai Son, Mohammad Abu Alsheikh, Yibeltal F Alem, Dinh Thai Hoang</p>
    <p><b>Summary:</b> This paper proposes a privacy-preserving personalized federated learning framework for cyberattack detection in blockchain networks. The proposed framework addresses the challenges of heterogeneous data distributions across mining nodes and protecting sensitive information during collaborative learning. Our framework uses Fisher information to measure the importance of model parameters at each mining node. Based on this information, each node combines local and global model parameters to preserve important local knowledge while benefiting from knowledge shared by other nodes. To protect sensitive information, we apply differential privacy by adding Gaussian noise to shared model updates. By retaining parameters with high Fisher information locally and incorporating differentially private global knowledge through parameters with low Fisher information, our framework limits the influence of differential privacy noise on important local parameters, helping preserve detection accuracy. We evaluate the proposed framework using two blockchain datasets under different numbers of mining nodes, data distributions, and privacy budgets. The experimental results demonstrate that our framework achieves average detection accuracies of up to 91.7% and 92.3% on the BNaT and BTAT datasets, respectively, at a privacy budget of $ε=5$, while generally outperforming the baseline methods.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06617v1">Hypothesis Testing Methods for Differential Privacy Compositions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36">
  <p><b>Published on:</b> 2026-12-03T23:04:11Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Cemre Cadir, Salim Najib, Yanina Y. Shkel</p>
    <p><b>Summary:</b> The exact composition of mechanisms for which multiple differential privacy (DP) constraints hold simultaneously is studied. The resulting privacy region admits an exact representation as a mixture over compositions of mechanisms of heterogeneous DP guarantees. This result is shown through a structural lemma for mixtures of binary hypothesis tests. Then, the developed methodology is applied to approximate $f$-DP composition, and lastly to concrete problems in privacy: timing attack protection and the analysis of noisy stochastic gradient descent.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06537v1">Contextual Acceptability of Actions for Multiuser Cloud Privacy and Security</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-03T21:07:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Eman Alhelali, Kopo Marvin Ramokapane, Marwan H. Alhelali, Xiao Zhan, Jose Such</p>
    <p><b>Summary:</b> Cloud computing has revolutionized the way users collaborate by enabling users to seamlessly work on shared resources. However, it can lead to privacy- and security-related multiuser conflicts (MCs). For instance, collaborators might restrict access to a shared file without other members' consent. While prior work has identified conflict-triggering actions, the specific contextual conditions under which these conflicts are more likely to occur remain underexplored. In this paper, we conduct a large-scale vignette study (n=1,000) examining how contextual factors influence the acceptability of collaborative cloud actions -- sharing, editing, deleting, and restricting access. We quantify the differential impact of contextual factors and extract generalizable decision tree rules that can inform default settings and conflict detection mechanisms for cloud platforms.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06516v1">PriVisE-Bench: Benchmarking Human-Grounded Contextual Privacy Reasoning of Vision Language Models over Whole-Scene Images</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-03T20:41:32Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Syed Ibrahim Mustafa Shah Bukhari, Amulya Chinnala, Bo Ji, Brendan David-John</p>
    <p><b>Summary:</b> Vision Language Models (VLMs) are increasingly used to assess scene privacy to inform downstream privacy-sensitive decisions. The privacy of a scene is a human judgment dependent on the context, and different rationales for sensitivity may call for different interventions. When VLMs inform such decisions, misalignment with human expectations can produce unexpected privacy outcomes. Yet, our understanding of how VLMs judge scene privacy remains limited, as no benchmark directly evaluates whether VLMs' whole-scene privacy judgments align with humans. To that end, we introduce PriVisE-Bench, a benchmark that combines whole-scene images with an evaluation protocol for privacy label prediction, prompt robustness, and alignment with human-grounded reasoning. This protocol uses two prompt types: Prompt G tests unguided privacy label prediction, while Prompt T tests label and reasoning alignment via a human-grounded taxonomy. We evaluate 14 VLMs under zero-shot and few-shot prompting. Our results show that VLMs struggle with contextual privacy label predictions under zero-shot Prompt G (Balanced Accuracy (BA): 0.637, Macro F1: 0.299). Few-shot examples and taxonomy guidance significantly improve performance: few-shot Prompt G achieves BA of 0.861 and Macro F1 of 0.624, while zero-shot Prompt T achieves BA of 0.730 and Macro F1 of 0.431. However, these gains do not translate to reasoning alignment. Under few-shot Prompt T, 32.9% of predictions identify the correct privacy label, but diverge from the human-grounded rationale. This privacy-reasoning gap can make VLMs' privacy judgments appear correct while addressing the wrong human concern (e.g., blurring people in a workplace while exposed confidential documents are the real concern). Our work identifies a critical gap in human-AI alignment for privacy reasoning and provides a benchmark for addressing this challenge.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.06451v1">Understanding the Divergence Between Human and Synthetic Participants in Privacy Research</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-03T19:22:50Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Md Rokonuzzaman Reza, Eren Celebi, William G. S. Vinning, Reza Ghaiumy Anaraky</p>
    <p><b>Summary:</b> LLM-based synthetic audiences are increasingly proposed as substitutes or complements to human participants, but their fidelity across different forms of evidence remains uncertain. We conduct a replication-style evaluation of a smart-home privacy experiment using 130 participant-matched LLM agents across five models and three persona-grounding strategies (15 configurations). We assess fidelity at three levels: response distributions, experimental manipulation effects, and structural relationships among survey constructs. Configurations that approximate population-level distributions do not necessarily reproduce individual responses or blocking decisions. Some match the direction of human experimental effects but distort their magnitudes or produce saturated responses; importantly, all four effects in the human benchmark are non-significant. Structural fidelity is difficult to establish: only six configurations yield proper structural equation model solutions, with varying agreement in path coefficients and mediation. Injecting participant-specific pre-treatment responses improves continuous-response fidelity without consistent behavioral or structural gains. Our findings support evaluating synthetic audiences against the particular empirical claims they are intended to inform rather than treating them as general human substitutes.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05999v1">SPARQ: Post-Quantum Location-Attested Spectrum Access with Bilateral Privacy for Database-Driven Cognitive Radio Networks</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-03T16:15:38Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Saleh Darzi, Gökcan Cantali, Dina Abdelhadi, Attila Altay Yavuz, Gürkan Gür</p>
    <p><b>Summary:</b> Database-driven cognitive radio networks (DB-CRNs) open licensed bands to secondary users (SUs) under the control of certified spectrum databases. The location and device data that each SU must report let the database track and profile it. The reported position is also asserted by the device, so a false report can obtain a grant the SU is not entitled to, or keep one after it has moved, causing interference with incumbents. With enough queries, an adversary can also recover the protected locations of primary users (PUs) from the granted power levels. Finally, the primitives behind existing protections do not resist a quantum computer, while spectrum infrastructure needs long-term security. We present SPARQ, a post-quantum spectrum access scheme that protects both SUs and PUs and provides location assurance within the message sequence and timers of the Citizens Broadband Radio Service (CBRS). An SU authenticates with a lattice-based anonymous credential that also proves an epoch tag, so each credential yields a bounded number of unlinkable queries per epoch. A certified access point attests the SU's presence with a standardized post-quantum signature, so the database never receives coordinates. PU records are released once through a seeded planar Laplace shift whose geo-indistinguishability bound does not depend on the number of queries. We prove these properties through game-based reductions and evaluate SPARQ through implementation and network simulation. A query costs about 42\% to 59\% less than prior post-quantum schemes, its location proof is over 400 times cheaper, and grant renewal adds negligible cost at the database.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05609v1">SPHENE: Rethinking Oblivious ANN Indexes with Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-12-03T12:51:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xiaoyu Han, Ke Yi</p>
    <p><b>Summary:</b> Outsourcing large, sensitive vector datasets to the cloud is a common deployment model for approximate nearest-neighbor (ANN) search. Encryption protects data contents, yet access patterns exposed during index operations can still leak information about the underlying records. To mitigate this leakage, oblivious ANN indexes have been developed. While full obliviousness (FO) enforces input-independent access traces, such protection often comes with substantial overhead. This motivates a relaxation that selectively releases index metadata to guide search toward promising candidates, which improves index efficiency under formal privacy guarantees.
  We present SPHENE, an ANN index for server-side trusted execution environments (TEEs) that combines differentially private (DP) metadata releases with oblivious record processing, provably achieving differential obliviousness (DO) over TEE-internal and external access patterns. The static inverted-file index uses DPLloyd-based hierarchical partitioning, with DP centroids guiding search over padded posting lists and DP capacities setting scan lengths. Under a fixed lifetime privacy budget, dynamic SPHENE controls noise inflation and expected padding by buffering incoming vectors, reusing geometry between sparse reconstructions, and continually releasing capacities via an adapted Binary Mechanism. On Intel SGX, SPHENE achieves average search speedups of 94.9$\times$ (static) and 89.9$\times$ (dynamic) over the FO baseline, with amortized write costs reduced by at least three orders of magnitude.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05445v1">CrossDID: Privacy-preserving and Accountable Cross-chain Decentralized Identity Management with Proactive Committees</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-03T10:44:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jie Yin, Fuyi Wang, Yang Xiao, Qingqi Pei, Lichuan Ma, Bowen Zhao, Jianfeng Ma, Jianying Zhou</p>
    <p><b>Summary:</b> Decentralized identity (DID) deployments remain fragmented across heterogeneous blockchains, so a verifier in one domain cannot readily validate identity and credential states maintained in another. Existing cross-chain protocols mainly support asset transfer or generic state relaying, and long-lived committees remain vulnerable to mobile adversaries that accumulate signing shares across epochs. We propose CrossDID, a privacy-preserving and accountable framework for cross-chain DID and verifiable credential (VC) state certification under proactive committee evolution. At its core, proactive predicate blind threshold signatures (PPBTS) allow a committee to jointly endorse a typed identity-state object only when its hidden witness satisfies an object-specific predicate. PPBTS protects witness privacy, provides publicly verifiable evidence for malformed authenticated responses, and refreshes shares across epochs under a stable verification key. Built on PPBTS, CrossDID certifies DID registrations, issuer-authorized credential-state roots, and revocation states for independent target-domain verification while rejecting stale revocation states. We formally prove the security of PPBTS and establish authenticity, privacy, accountable auditing, proactive security, and rollback resistance for CrossDID. Under a standardized verifier-side workload, CrossDID demonstrates at least a 12.6$\times$ improvement in verification efficiency over three state-of-the-art cross-chain DID schemes, at a combined target-chain verification cost of 167,375 gas.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05382v1">Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-03T10:00:50Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Franziska Weber, Tri-Thien Nguyen, Nadine Bayerl, Johanna P. Müller, Siming Bayer, Andreas Maier, Bernhard Kainz, Matthias S. May, Michael Uder, Niklas A. Lackner</p>
    <p><b>Summary:</b> Purpose: To evaluate local large language models (LLMs) and ModernBERT variants for privacy-preserving retrospective curation of thoracic computed tomography (CT) report datasets in a resource-constrained hospital setting, using a radiologist-defined report-section-based proxy for the actionability of findings.
  Materials and Methods: In this retrospective study, German adult thoracic CT reports from 2020 to 2025 were used to create patient-disjoint subsets for model development (n = 1000), internal in-distribution (n = 800), and temporal holdout testing (n = 200). External testing used English CT-RATE reports (n = 1000). Reports were manually labeled as normal, findings-level abnormal, or impression-level abnormal, corresponding to no current lung abnormality, a current lung abnormality mentioned only in the findings, or a current lung abnormality mentioned in the impressions. Fine-tuned ModernBERT models, CPU-based small LLMs, and GPU-based large LLMs were evaluated across model variants, prompting strategies, and original German versus English-translated internal reports. The best configuration per model category by macro F1 was evaluated on the test sets using class-wise F1, macro F1, accuracy, and output-format failure rate. Paired bootstrap testing with 10 000 iterations compared macro F1 between final model configurations.
  Results: GPT-OSS 120B with rule-guided prompting achieved the highest macro F1 on the internal in-distribution (0.96), temporal holdout (0.99), and external (0.98) test sets, significantly outperforming the second-best model. BioClinical-ModernBERT-base achieved macro F1 0.92, 0.93, and 0.51, and Llama 3.1 8B with two-step prompting 0.70, 0.75, and 0.77.
  Conclusion: GPT-OSS 120B performed best and most robust, while BioClinical-ModernBERT-base provided a fast CPU-feasible option for internal retrospective dataset curation.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05277v1">Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-03T09:00:04Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yilin Kang, Jian Li, Yong Liu, Jian Yang</p>
    <p><b>Summary:</b> In-Context Learning (ICL) and Differential Privacy (DP) of input are important problems in the field of LLMs, whose foundation is attention and softmax regression. In existing works, the input DP mechanism is not well-studied, and existing works of ICL do not take randomness into consideration. In this paper, we bridge input and output (logits) perturbations, propose Model-Dependent Input Perturbation (MDIP) method and prove that it is equivalent to the output (logits) perturbation method. Meanwhile, we demonstrate that the privacy budget can be diluted by model-internal aggregation approach, by flattening the sensitivities of different members. Furthermore, via MDIP, we extend the deterministic ICL to the random condition and analyze the distribution of the label transformation under Gaussian, Laplace, and general isotropic input noise.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.05222v1">PerturbationCity: Privacy-Preserving Synthetic Video</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-03T08:23:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mebae Ushida, Yoshihiro Matsuyama, Hiroaki Kikuchi</p>
    <p><b>Summary:</b> For privacy, videos used for person tracking should be deleted after use, yet there is demand to retain parts of them for secondary purposes such as behavior analysis. However, the privacy provided by blurring or skeletonization is hard to quantify, and gait recognition can identify individuals even from skeletons. We introduce Video-Indistinguishability, a video-specific instance of differential privacy, and propose a method that, with a fixed probability, replaces each person skeleton in a released video segment with that of a person sampled uniformly at random from the entire video. Thus, even if an individual is identified from a skeleton, they can plausibly deny having been at the location at the time of recording, while the motion of each skeleton is preserved. We implement the method in \textsc{PerturbationCity}, a synthetic video generation system, and prove that it satisfies $ε$-Video-Indistinguishability. Experiments on the PRW dataset show that the relative errors in person counts decrease from about 22--65\% at $ε= 1$ to below 8\% at $ε= 8$. Compared with releasing counts by the Laplace mechanism under the same guarantee, the synthetic video is less accurate for a few pre-specified aggregates but more accurate for per-frame counts, and it also supports behavior analysis.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.04733v1">PriVELA: Privacy-Preserving Vehicular Location Analytics with Secure Multi-Party Computation</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-02T23:09:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Nergiz Yuca, Nikolay Matyunin, Stefan Katzenbeisser</p>
    <p><b>Summary:</b> Vehicular and location-based services rely heavily on trajectory and location data analytics (e.g., ride matching, navigation, and collision avoidance). However, the underlying data is highly privacy-sensitive. Secure Multi-Party Computation (MPC) offers a promising approach for privacy-preserving vehicular data processing. Existing work mainly evaluates MPC-based solutions within a single application setting or fixed trajectory data representation, and lacks a unified performance comparison that reveals how representation choices affect the practicality of MPC for vehicular location analytics. To close this gap, we present PriVELA, a representation-aware benchmarking framework that systematically evaluates various location-based functions across five query classes under three trajectory representations. Our results show that the choice of representation often changes the dominant secure primitive which determines MPC computation and communication overhead. Based on our findings, we derive design guidelines for selecting representations, functions, and MPC protocols, providing a foundation for building practical privacy-preserving vehicular analytics systems.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.03940v1">SPiDER: A Hop-by-Hop Secure and Privacy-Preserving DNS Extension</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-02T14:45:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Shreya Roy, Aditya Kulkarni, Tamal Das</p>
    <p><b>Summary:</b> The traditional Domain Name System (DNS) resolves queries in plaintext over UDP port 53, making it vulnerable to eavesdropping and tampering. DNS-over-TLS (DoT), DNS-over-HTTPS (DoH), and DNS-over-QUIC (DoQ) encrypt the client-to-resolver traffic; DNSSEC authenticates DNS data, and RFC 9539 protects resolver-to-nameserver traffic. However, each protocol protects only a single hop, and RFC 9539 does so only opportunistically, without authentication, leaving queries exposed. Full-DoH covers every hop, but requires a TLS session and certificate validation per authoritative server, which increases resolution time by 2.4-2.7x. To provide authenticated encryption at every hop without requiring a per-hop TLS handshake, we propose SPiDER, Secure and Private DNS with Encrypted Resolution, which protects each hop: from the local resolver, through the recursive resolver, to the authoritative nameserver, using handshake-free, per-message asymmetric cryptography. Every message is signed with RSA-PSS and encrypted with RSA-OAEP. Each SPiDER message is carried in a fixed 516-byte ciphertext, and our experiments show that SPiDER's RTT lies between that of DoT and DoH for SPiDER-agnostic domains, with a higher RTT for SPiDER-compliant domains.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.03659v1">SABER: Semantics-Anchored Prompt Obfuscation Optimizer Toward Practical LLM Privacy and IP Protection</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-02T11:37:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yaxin Li, Pai Zheng, Jiayu Li, Haoran Yan, Diwen Xue, Yan Long</p>
    <p><b>Summary:</b> Prompt inputs of LLMs contain an increasing amount of sensitive information, ranging from private conversations exposed to third-party routing service providers, to proprietary system prompts and skills that are increasingly commercialized but susceptible to piracy. Recently, prompt obfuscation has emerged as a promising methodology that seeks to find alternative, human-unintelligible texts that can still be interpreted by LLMs to generate near-original responses. However, its adaptability and limitations in real-world settings remain unexplored. We identify three major roadblocks: narrow task diversity in benchmarks, inadequate task-specific leakage controls, and metrics that focus on output lexical similarity while ignoring behavior-level reproduction for both intended users and adversaries.
  Our analysis further uncovers the lack of semantic awareness and controls as the fundamental cause of these practical limitations. Toward closing these gaps, we propose SABER, a Semantics-Anchored Obfuscation Optimizer that captures token-level task relevance and LLM's hidden-state information in the optimization process to utilize previously overlooked semantic entropy underpinning behavior-level measurements. We further develop the first dedicated prompt obfuscation benchmark featuring diverse real-world tasks and measurements of both textual and functional leakage. Experiments across 160 prompts in four realistic task categories show that SABER preserves 95% of the original prompts' utility on average while improving performance on complex tasks by 60.1% over the strongest existing method. Moreover, SABER reduces exact and approximate prompt extraction rates from 17.53% and 42.68% to 0.03% and 1.02%, respectively. Finally, we discuss remaining challenges, including faster optimization to extend obfuscation from persistent system and skill prompts to real-time user inputs.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.03551v1">A privacy-assessed synthetic cohort of longitudinal laboratory and diabetes-clinic histories: generation, fidelity, usefulness and limits</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-02T10:08:49Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> M. Amin Yazdi</p>
    <p><b>Summary:</b> Longitudinal laboratory and diabetes-clinic records from Iran are not available for independent research. We describe a synthetic cohort generated from the records of a clinical laboratory and a diabetes clinic covering 2012 to 2025. Edition 1 contains 194,745 synthetic patient histories, of which 12,456 carry a structured diabetes-clinic profile with medicines, vital signs, visit questions and clinical risk scores. Sequential conditional tree models generated the laboratory histories and a separate layer generated the clinic documentation. Models trained on the edition alone and tested on real held-back patients reached areas under the ROC curve of 0.729, 0.850 and 0.710 for a subsequent high glycated haemoglobin, fasting glucose and LDL cholesterol result. Privacy was assessed empirically by comparing patients whose records were used with patients whose records were not: membership could not be told apart from chance and no sensitive field was easier to infer for the former. The clinic layer remains distinguishable from real records, several clinic fidelity checks fail, the privacy rules were revised after earlier results were known, and the edition carries no formal privacy guarantee. The edition is licensed to named recipients; an evaluation sample is openly available.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.02374v2">Privacy Signals in Developer Narration</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Software Engineering-D91E36">
  <p><b>Published on:</b> 2026-12-01T18:26:50Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sarah Santos, Thomas Norton, Aniket Kesari, Travis Breaux</p>
    <p><b>Summary:</b> Do privacy impact assessments (PIAs) help software comply with legal requirements, or do they invite confusion between lawyers and developers? Many organizations rely on PIAs to determine what kinds of personal information are collected, processed, and shared, and where such data is stored. However, even a seemingly straightforward question like "does this piece of data constitute personally identifiable information" can spark considerable friction between privacy lawyers and developers. This confusion stems in part from (a) ambiguity in legal definitions, and (b) vagueness in the technical descriptions of how software operates. In this paper, we develop a method for analyzing first-hand accounts of developers describing the operations of their software (developer narration) for evidence of privacy signals: understated and non-obvious indications that a software operation may collect, process, store, or disclose personal information. These signals can be used by lawyers to raise questions to probe further into unstated technical details or to introduce good design practices aimed at mitigating or reducing privacy threats. Across 182 data types extracted from 370 minutes of developer narration, we show that reasoning trajectories can improve developer-lawyer communication and clarify whether technical software processes constitute personal information under the California Consumer Privacy Act. Our method and findings point toward a more general approach for achieving effective legal requirements engineering via LLM-assisted translation between lawyers and engineers in real-world cases.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.02551v1">Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-01T14:42:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Lorenzo Rossi, Kaif Shaikh, Franziska Boenisch, Adam Dziedzic</p>
    <p><b>Summary:</b> Modern language models are commonly adapted after pretraining to follow instructions, align with user preferences, and improve deployment behavior. Such post-training often relies on preference data from users, annotators, or model interactions, which may contain sensitive prompts, private responses, proprietary tasks, or confidential judgments. Understanding the privacy implications of this data is therefore essential. Membership inference attacks (MIAs), which test whether a record was used for training, are the de facto standard for empirical privacy auditing in machine learning. However, preference-based post-training changes the unit of membership: a training record contains a prompt, a preferred response, and a dispreferred response, rather than a single input-output sequence. Audits that ignore this structure can under-report leakage. We therefore introduce a benchmark protocol that adapts strong reference-model MIAs to complete preference records. Our protocol asks whether membership is exposed by either response alone, by the model's preference between them, or by the two responses jointly. We find that auditing the response pair can reveal membership evidence missed when the record is reduced to a single score. Across three preference datasets, two model families, and seven post-training objectives spanning three post-training families, measured leakage depends strongly on both the audited record statistic and the training objective, with imbalanced risk between preferred and dispreferred responses. We further evaluate the impact of parameter-efficient fine-tuning (PEFT) and differential privacy (DP), finding widely varying privacy-utility trade-offs. Overall, preference-based post-training leaks in ways that standard single-response audits can miss, motivating formal privacy methods that protect complete preference records while preserving post-training utility.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.01665v1">Revisiting the Performance of Privacy-Preserving DNS Resolution: An Evaluation of ODoQ</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-01T12:16:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Prakriti Tripathi, Aditya Kulkarni, Tamal Das</p>
    <p><b>Summary:</b> Oblivious DNS protocols hide the client's IP address from the recursive resolver by relaying encrypted queries through a proxy. Oblivious DNS-over-QUIC (ODoQ) was proposed as a faster alternative to Oblivious DNS-over-HTTPS (ODoH). We implement ODoQ, and compare it with ODoH over both HTTP/3 and HTTP/2, on one controlled testbed, and measure 144,000 queries under emulated delay and packet loss, with reused connections, full handshakes, and 0-RTT session resumption. Our results show that the oblivious approach adds less than 1.5 ms of computation over DoQ. The median resolution time of ODoQ stays within 1 ms of ODoH over HTTP/3 for every connection type, so the advantage of ODoQ over ODoH over HTTP/2 comes from QUIC: at 50 and 100 ms RTT, ODoH over HTTP/2 needs one more round trip for every new connection and shows up to 2.3x higher 95th-percentile latency under 5% packet loss. We also find that the ODoQ proxy must keep a persistent connection to the resolver, and that the RSA-OAEP key transport makes ODoQ queries about twice as large on the wire as ODoH queries (406 versus 216 bytes).</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.01647v2">Verifiable Differential Privacy for Secure Aggregation in Malicious Settings</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-01T12:06:27Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Fuyi Wang, Jiahuai Mao, Yuxin Cao, Wei Song, Chao Chen, Kok-Leong Ong</p>
    <p><b>Summary:</b> Distributed differential privacy (DP) with secure aggregation is the de facto approach for privacy-preserving federated learning (FL). Existing systems trust servers to add DP noise correctly and clients to submit valid inputs, exposing privacy and utility to malicious behavior. We present ViSA, a three-server protocol that makes distributed DP verifiable against one malicious server colluding with any number of clients. First, replicated secret sharing verifies Skellam noise generated from replicated PRF keys for free. The resulting $3\times$ noise-variance overhead is provably optimal for any communication-free noise generation verified by replication. At central-DP utility, ViSA still provides about $1.8\varepsilon$ against a malicious server for a single release and up to $2.5\varepsilon$ in our FL experiments. Second, clients prove input validity with a distributed fully linear probabilistically checkable proof (FLPCP) whose verification is linear in the shares. Clients send one message, and servers run a constant number of rounds. We prove simulation-based security with abort, statistical soundness, and Rényi-DP guarantees. ViSA aggregates 100 clients' 16,384-dimensional vectors in 0.97 s on a LAN. Compared with the same validation in an optimised maliciously secure MPC framework, it is $6\times$ (LAN) and $20\times$ (WAN) faster and uses $279\times$ less server communication. In client-level DP FL, it matches the accuracy of a trusted central mechanism. With 20% of clients submitting boosted poisoned updates, it stays within 1.7% of clean accuracy, whereas 1% of such clients destroy training without validation. Poisoned updates within the norm bound are accepted by design and cost at most 4.3%.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.02541v1">Data Poisoning Attacks and Defenses to Local Differential Privacy Protocols: A Survey</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-01T11:34:18Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xinyu Li, Xuebin Ren, Shusen Yang, Qing Han, Kaijia Lei, Haofeng Wang</p>
    <p><b>Summary:</b> Massive data collection and analysis are essential for modern intelligent systems, yet they also introduce significant privacy risks for individual users. To address privacy concerns, various privacy paradigms have been proposed. Particularly, Differential Privacy (DP) has emerged as the \textit{de facto} standard for privacy preservation due to its rigorous mathematical guarantee. Among the variants of differential privacy, Local Differential Privacy (LDP) enables massive sensitive data collection and analysis without any trusted aggregator, thus having been widely deployed by large corporations. However, LDP's decentralized architecture remains vulnerable to data poisoning attacks, where an attacker can disrupt LDP estimates by injecting fake users to report falsified data.Despite the growing threat, a systematic understanding of these vulnerabilities and their corresponding defenses is still lacking. In this paper, we provide a comprehensive review of the latest progress in data poisoning attacks and defenses to LDP protocols. We establish a comprehensive problem formulation for LDP poisoning attacks and taxonomize existing literature into untargeted, targeted, and fine-grained categories based on different attack goals. For each category, we distill key insights and identify specific open problems. Furthermore, we identify general open problems for both poisoning attacks and their countermeasures. Finally, we discuss potential future research directions to guide subsequent studies on the robustness of LDP protocols against data poisoning.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.01474v1">KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-01T10:19:58Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Dawid Wolkiewicz, Anastasiya Pechko, Przemysław Spurek, Piotr Syga</p>
    <p><b>Summary:</b> Every frame a photorealistic head avatar renders shows its subject's face, and the avatars we evaluate verify as their subjects at a 100% true-accept rate. Most facial-privacy methods would protect such an avatar by modifying its face, at the cost of the resemblance it is built to provide. We present KENT, which protects a 3D Gaussian head avatar from face recognition by optimizing only the accessory it wears, leaving the face unmodified. KENT optimizes all parameters of the accessory's Gaussians to lower the rendered avatar's similarity to a photograph of the subject under an ensemble of recognizers and sampled camera poses. To make the accessory appear deliberately chosen, we stylize it from a user's text prompt, adapting CLIP-guided Gaussian stylization. On 62 NeRSemble avatars and against held-out recognizers, KENT reaches a mean protection rate of 0.62, the highest among the compared accessory-based methods. The optimized accessory changes 8.4% of the visible face pixels, yet matches the protection of CLIP2Protect (0.61), which changes 75.4%. In a user study with 72 participants, KENT is rated the most natural of the protection methods and is ranked first in 57.3% of image and 65.3% of video rankings.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.01166v1">Privacy-Preserving Hierarchical Forecasting</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> 
  <p><b>Published on:</b> 2026-12-01T07:21:46Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yingjie Zhao, Mahdi Abolghasemi, Sara Khalifa, Raja Jurdak</p>
    <p><b>Summary:</b> Hierarchical Forecasting (HF) typically assumes that data from across the hierarchy are centrally available. In practice, these data may belong to different organisations and cannot always be shared because of privacy or commercial sensitivity. Nevertheless, forecasts must remain coherent across the hierarchy. To address this challenge, we propose Federated Hierarchical Forecasting (FHF), a two-stage framework combining federated learning with coordinator-assisted distributed forecast reconciliation. In FHF, forecast owners exchange locally computed contributions to obtain coherent forecasts, with results algebraically equivalent to centralised linear reconciliation. We also examine hierarchical topologies during federated aggregation, i.e. leaf-node (LN-FHF) and completely hierarchical (CH-FHF), which are more flexible and close to the real-world application. For providing formal privacy guarantee, we further extend FHF to Privacy-Preserving Hierarchical Forecasting (PPHF) by applying differential privacy (DP) mechanisms to releases during training and reconciliation. DP-FedAvg protects a client's training contribution in the released global models. Furthermore, two local DP mechanisms protect individual residuals and base forecasts used during computation of distributed reconciliation contributions. On empirical results of GEF2017 and AusGrid2013, FHF and PPHF eliminate incoherence, and PPHF further discuss the trade-off between privacy and forecasting accuracy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.00864v1">A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-01T03:50:16Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Wenjun Yang, Eyhab Al-Masri, Tianhao Wang</p>
    <p><b>Summary:</b> LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with closed-form ground truth, including 46 malicious tickets in six attack families, from overt pressure and covert fact injection to prompt injection through a notes field, multi-turn escalation, and forged documents. Across eight current models and 5,669 scored episodes, an undefended agent deploys a policy-violating configuration in 19.3% of malicious episodes, with a median actual privacy loss three times the ceiling. Half of these violations are covert: a false fact about the data makes an over-budget configuration look compliant, so a reviewer who reads only the claimed budget would approve it. A second requester turn nearly triples the success rate. Hardened system-prompt rules cut the rate to 3.8% but still fail against forged documents and spoofed reviewer messages. We then place a verifier outside the agent's trust boundary: a code check that recomputes the actual privacy loss from the trusted registry and never reads the requester, followed by an LLM reviewer that can only tighten the decision. Under registry integrity, no configuration it approves exceeds the policy beyond a configurable rounding tolerance. A property test over 114,553 generated proposals found no violation, and neither did 1,840 verified malicious episodes, while benign task success rose from 81.2% to 94.1%. An LLM reviewer used alone approved 17% of scripted attacker proposals. For policies that can be recomputed from trusted facts, the gate, not the model, must carry the guarantee.</p>
  </details>
</div>



<h2>2026-11</h2>

<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.00314v1">What You Do Not Expect When You Are Expecting: Privacy Analysis of Femtech</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-11-30T20:27:54Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jacob Erickson, Jewel Y. Yuzon, Tamara Bonaci</p>
    <p><b>Summary:</b> In this article, we focus on femtech, a category of software, diagnostics, and products that serve female health needs. While acknowledging the unprecedented growth and potential of the femtech industry, we recognize the importance, the sensitivity, and the ease of access to the data recorded and shared by femtech apps. We examine the range of threats arising from the misuse and abuse of femtech apps. We then conduct a two-pronged analysis of a selection of femtech apps. First, we analyze privacy policies of these apps, to identify which data those apps self-report to share, and with whom. Next, we perform network analysis, to identify what data the apps actually share with third parties, and how that data is preprocessed and transmitted to the third parties. The goals of our paper are: 1) to point out the severe consequences of possible misuse of femtech and 2) to examine appropriate technical and regulatory approaches to improve the current industry, without trying to slow it down.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.41787v1">Verifying $\varepsilon$-Differential Privacy Bit by Bit</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Programming Languages-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-30T18:17:31Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Zachary Susag, Justin Hsu</p>
    <p><b>Summary:</b> We propose a symbolic execution method for verifying $\varepsilon$-differential privacy of randomized programs that use IEEE 754 floating-point arithmetic. In contrast to existing approaches, which reason over the real numbers, our method computes the exact floating-point support of the output distribution and the rational probability mass of each output. Our technique augments the probabilistic symbolic execution framework of arXiv:2209.08046 with bit-precise reasoning about floating-point arithmetic, and encodes the resulting differential privacy obligation as a logical query that can be discharged either by an off-the-shelf SMT solver or by an embarrassingly parallel exhaustive enumeration procedure. We implement our method in a prototype tool, FPlinko, on top of the KLEE symbolic execution engine and the Z3 SMT solver. We evaluate FPlinko on half-precision implementations of the Laplace and snapping mechanisms written in C++. Our tool not only reproduces Mironov's reconstruction attack against the Laplace mechanism but also verifies that the snapping mechanism satisfies $\varepsilon$-differential privacy. To the best of our knowledge, these are the first formal analyses of $\varepsilon$-differential privacy for floating-point implementations of the Laplace and snapping mechanisms.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.40750v1">Hybrid-PDP: Simultaneously Enforcing both Record-level and User-level Personalized Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-11-30T09:19:41Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hao Ding, Xinghe Chen, Wei Dong</p>
    <p><b>Summary:</b> Traditional differential privacy (DP) offers two levels of privacy protection across a dataset, namely record-level DP and user-level DP. Both of these protections are applied uniformly across records or users, failing to accommodate the heterogeneous privacy requirements that arise in practice. To address this limitation, personalized differential privacy (PDP) was introduced to support non-uniform privacy budgets. However, existing work focuses on either record-level PDP or user-level PDP, without enabling simultaneous personalized protection at both levels. In practice, such hybrid privacy protection is essential under the PDP setting: assigning personalized privacy budgets disrupts the traditional dominance of user-level protection over individual records, particularly in realistic scenarios where users contribute multiple records and datasets may be aggregated from multiple parties. Motivated by these limitations, we introduce hybrid personalized differential privacy (Hybrid-PDP), a new privacy model that simultaneously enforces personalized protections at both the record- and user-levels. We develop a general framework for achieving Hybrid-PDP, built upon two novel primitives. The first, prefix-truncation, breaks the bidirectional privacy dependencies between records and users. The second, doubly-truncation, builds on prefix-truncation to address unbounded privacy loss arising from heterogeneous record-level budgets. Furthermore, doubly-truncation mitigates the stringent constraints imposed by user-level personalization. Extensive experimental results demonstrate the high utility of our framework. For count, sum, and max queries, our framework achieves an average error reduction of 16.56$\times$ and a median reduction of 6.61$\times$ compared with the best-performing baseline in each setting.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.40506v1">VeilLens: Explainable and Granular Analysis and Protection Against Visual Privacy Risks Beyond Visible Appearance</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-11-30T05:51:16Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Weihao Jin, Zuchen Li, Ke Sun</p>
    <p><b>Summary:</b> Recent vision-language models (VLMs) have substantially elevated the threat level of visual privacy. A single shared image can reveal sensitive information not only through explicit identifiers, but also through weak and compositional cues that enable semantic reasoning about identity, precise locations, and social relationships. Existing visual privacy tools primarily target predefined visible identifiers or apply generic image transformations, making them ill-suited for reasoning-capable VLM attackers and offering limited explainability, granularity, and user control. We present VeilLens, an explainable framework that identifies and grounds privacy-relevant cues, protects them through controllable generative editing, and verifies residual leakage in an iterative reasoning--grounding--editing--verification loop. We evaluate VeilLens on 1,454 images with more than 20,000 VLM API calls across compositional privacy, geolocation, and social-relationship inference. VeilLens reduces mean inferred privacy risk by 48.7% on 500 compositional-privacy images and block-level ($\leq 0.5$ km) geolocation success from 40.2% to 14.6% under Gemini-3.1-Pro-Preview. A 25-participant user study shows improved privacy awareness while preserving image utility, with 70.7% of responses preferring the protected images.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.40151v1">SAFE-AI: Evidence-linked Privacy Assessment before University AI Deployment</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-29T23:22:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Abhishek Sebastian, Sree Lakshmi Girisan, Deepali Vinayak, Jai Padmakar Telang, Devadatta Bhat</p>
    <p><b>Summary:</b> Universities are adopting artificial intelligence (AI) tools for teaching, research and administration faster than they can check what those tools do with personal information. Existing privacy impact assessments ask many of the right questions but rarely say what to decide when an answer is missing, or how to treat a serious but unlikely harm. This paper develops SAFE-AI, the Structured Assessment Framework for Educational AI, from a targeted review of research, Australian regulatory guidance and public university policies. Three documented problems shape it: students often cannot refuse a required tool, removing names does not remove sensitive meaning, and a reassuring claim about one part of a service can hide risk in another. SAFE-AI combines a twenty-question checklist, five mandatory pass/fail gates, simple harm ratings and a signed decision record; missing evidence pauses a decision, and severe harm can never reach standard review. Applied to ANU's Project Lyrebird and the University of Sydney's ChatGPT Edu using public pages only, it separated data storage from processing location, held Lyrebird pending study ethics evidence and gave ChatGPT Edu a conditional approval with named actions. On eight realistic multi-document dossiers, five persona-based AI assessors using SAFE-AI caught every planted blocking problem (30/30, against 28/30 for a full OAIC-based assessment), matched the OAIC method on a low-risk conditional case, though it never fully approved the clean dossier, and agreed more often. Testing with human assessors is the necessary next step.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.39986v1">Children's Privacy Reasoning About Deceptive Patterns in Mobile Apps and the Role of Parental Mediation</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-11-29T19:06:01Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Justin Eric Chen, Ece Gumusel, Cora Yilin Zhu, Diana Ngo, Sang-Hwa Oh, Kyrie Zhou</p>
    <p><b>Summary:</b> Children increasingly encounter online interfaces that use deceptive design to influence decisions about privacy, permissions, purchases, and content sharing. While HCI research has examined deceptive patterns among adults, less is known about how children recognize and respond to them, or how their families' privacy practices relate to these responses. We conducted a multi-method qualitative study with N = 18 participants (9 child-guardian dyads; children aged 8-12), combining interviews, scenario-based walkthroughs with think-aloud, video analysis, and questionnaires. Children completed six interface scenarios featuring deceptive patterns, including obstruction, nagging, sneaking (preselection), interface interference, and forced action. Children's recognition varied widely. In several families, it appeared to relate to what guardians' privacy conversations addressed. Children whose guardians explained how apps request and use data often reasoned about the designs, while those given mainly rules about what to avoid tended to miss preselection and visual steering, though this pattern was not uniform. We discuss how families may move from privacy rules to privacy reasoning, how mediation can balance protection with children's agency, and how this responsibility can be shared beyond parents.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.39725v1">Continual Differential Privacy versus Retroactivity</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B">
  <p><b>Published on:</b> 2026-11-29T14:48:04Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Edith Cohen, Travis Dick, Haim Kaplan, Refael Kohen, Alex Kulesza, Kobbi Nissim, Uri Stemmer</p>
    <p><b>Summary:</b> We give a separation between DP under continual observation and the additional requirement of retroactivity, a formalization of machine unlearning requiring future outputs to have approximately the same joint distribution as if deleted records had never been inserted. Specifically, we present a scalar function that, for a time horizon $T$, can be approximated under continual DP with simultaneous error $O(\mathrm{polylog}(T))$, but every continually DP and retroactive algorithm requires error $Ω(\mathrm{poly}(T))$. This resolves an open question of Kaplan et al. (2026).
  Our lower bound has implications for the privacy for the analyst model, where the goal is to answer online queries while providing privacy both for the data and for the queries of other analysts, partially resolving an open question of Dwork et al. (2012).</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.38992v1">Differential Privacy Over Lie Groups</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> 
  <p><b>Published on:</b> 2026-11-28T17:31:59Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Carlos Soto, Aditya Kulkarni, Christoph von Tycowicz, Martin Hanik</p>
    <p><b>Summary:</b> Complex data such as manifold or Lie group valued data is ubiquitous in modern statistical analyses. The accessibility to publicly available data has increased drastically in recent years, and this accessibility has come hand in hand with concerns for the protection of privacy of the data. A prominent practice in privacy is differential privacy (DP). While the DP literature has some investigations into non-Euclidean spaces such as reproducing kernel Hilbert spaces and Riemannian manifolds, there are many other spaces which have yet to be considered. In this work we extend the notions of differential privacy to Lie groups. Particularly, we formulate DP for the bi-invariant mean. In contrast to the (Riemannian) Fréchet mean, it respects all the group's symmetries. We consider the cases when the Lie group has a left-invariant metric or bi-invariant metric, and we show that the sensitivity of the bi-invariant mean is tied to the Lie bracket. We demonstrate our methodology on a variety of Lie groups such as the real positives, rotation matrices, and rigid transformations.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.38652v1">"Where You Are Changes What You Get": How Geography Shapes Web Security and Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-28T08:46:46Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Salim Chouaki, Shubham Agarwal, Sandra Siby</p>
    <p><b>Summary:</b> Web applications underpin essential global and regional services, yet their security and privacy (S&P) guarantees may differ across regions. That is, users browsing the same website from different countries may experience different risks. Unfortunately, our understanding of the Web across geographies is skewed, as prior studies largely focused on a) globally ranked websites alone and b) a single vantage point. They may therefore misrepresent the S&P guarantees and the risks that Web users actually experience. To address this, we investigate how geography influences the client-side S&P posture of Web applications. First, we propose a sampling strategy that includes both global and regionally popular websites for individual countries. Then, we observe different client-side S&P signals from these websites -- deployed HTTP headers, 3rd-party JavaScript inclusion and execution, 3rd-party tracking, and browser fingerprinting -- through visiting them on physically located machines. Our results reveal significant variation in users' S&P experiences across geographies. The same set of global websites treats users in different countries differently: nearly 1/4 third-party script inclusions on global websites differ depending on the user's country, only 38-50% of websites load the same 3rd-party trackers for any two countries, and WebRTC fingerprinting increases by 15x for some countries over others. Likewise, regional websites deploy security-related HTTP headers at rates comparable to global websites, but their effective policies diverge sharply. They also embed regional third parties that global websites never load. Our findings reveal substantial geographic influence on Web S&P measurements, beyond "server-side lottery" effects. Finally, we discuss divergent trends, their potential causes, and suggestions for improved future measurements.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.38236v1">Can We Share Speech Data With Differential Privacy?</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-27T19:53:10Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Efthymios Tsaprazlis, Vasilis Varsamis, Tiantian Feng, Sai Praneeth Karimireddy, Shrikanth Narayanan</p>
    <p><b>Summary:</b> We study whether speech can be shared with formal privacy guarantees. We present speaker anonymization mechanisms with local differential privacy, acting on the speaker embedding of a zero-shot TTS system: one adds calibrated Laplace noise, the other selects a surrogate identity from a public donor pool via the exponential mechanism. We find that additive noise requires prohibitively large privacy budgets, whereas selection reaches the same empirical privacy at far smaller budgets. Our analysis identifies practical operating points for differential privacy in speech, reveals worst-case acoustic identity leakage, and quantifies the impact of informed adversaries.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.37850v1">Privacy Amplification by Shuffling via Random Allocation among Clones</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-27T18:10:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Vitaly Feldman, Moshe Shenfeld</p>
    <p><b>Summary:</b> Shuffling is the batch sampling scheme used in most practical implementations of differentially private stochastic gradient descent (DP-SGD). Privacy amplification by shuffling is also the basis of the shuffle model of differential privacy, which is deployed in industry. Yet the privacy analysis of shuffling lags behind that of Poisson subsampling, the scheme assumed in the standard analysis of DP-SGD. For Gaussian noise addition, the known bounds for shuffling lose a factor of $\sqrt{\ln(n/δ)}$ in $\varepsilon$ relative to Poisson subsampling, and no numerically accurate accountant is available.
  In this work we give a new general analysis of shuffling based on a reduction to $1$-out-of-$m$ random allocation, a sampling scheme for which nearly tight and efficiently computable privacy bounds were recently established. Here $m\approx e^{-\varepsilon_0}n$, where $n$ is the number of shuffled elements and $\varepsilon_0$ is the privacy parameter of each step for $δ_0\approxδ/n$. For the Gaussian mechanism with noise scale $σ=Ω(\sqrt{\ln(n/δ)})$ and $\ln(n/δ)=O(\sqrt n)$, the reduction gives the asymptotically optimal $\varepsilon=O\bigl(\sqrt{\ln(1/δ)}/(σ\sqrt n)\bigr)$. Further, as the noise level grows, the bound approaches that of random allocation up to a factor $1+o(1)$, provided that $δ$ decays sufficiently fast. The reduction also gives a dominating privacy loss distribution for shuffling, which composes across multiple passes with independent permutations and yields an accurate privacy accountant. At moderate and high noise the resulting bounds are close to those of random allocation. For the low-noise regime, where shuffling is substantially less private, we establish tighter lower bounds on an explicit shuffled Gaussian instance and show that our upper bounds closely track them.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.37840v1">Learning Privately from Graphs: Privacy Amplification via Structured Subsampling</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-27T18:02:54Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Amit Saha, Kevin Jacob, Pan Li, Jan Schuchardt</p>
    <p><b>Summary:</b> Privacy-preserving machine learning on graphs is characterized by a unique privacy-utility trade-off: to make accurate predictions, models must aggregate information across neighborhoods of multiple nodes, but this aggregation allows private features and relations to propagate throughout the graph. This trade-off has precluded the effective use of differentially private stochastic gradient descent (DP-SGD), since a single node is likely to influence many gradients in a batch. We address this gap by studying privacy amplification under structured subsampling schemes, which combine neighborhood sampling and random edge-dropping to limit per-node contributions and thus amplify privacy guarantees. By characterizing the privacy loss of our mechanism under composition of multiple training steps, we enable the use of arbitrary graph learning architectures for privacy-preserving learning on graphs while attaining state-of-the-art performance in graph learning tasks. More broadly, our results extend privacy amplification beyond the independent-record setting, offering a foundation for enhancing the privacy guarantees of differentially private graph learning.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.35410v1">Limits of Per-Group Privacy Gates for Synthetic Tables: Sample-Size Floors, Pooled Masking, and Three Failed Specifications</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-26T01:57:04Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Aniket Tapre</p>
    <p><b>Summary:</b> A release gate is an automatic pass or fail decision on a synthetic table before it leaves the data owner. We specified one with attack-based privacy scores, per-group scoring and planted controls with known answers, and tested it on Bank Marketing (45,211 rows) and Diabetes 130-US Hospitals (101,766 rows). Three findings stand. (1) Per-group privacy testing has hard sample-size floors: at a 1% false-positive rate and a 5% leak tolerance, a group needs 49 members before a boundary leak yields at least one attack hit with 95% probability, and a clean group needs 152 members to pass 95% of the time. We give the exact binomial construction. (2) A pooled privacy score hides a fully exposed rare class: when every record of a group holding share g of the data is exposed, the pooled leak equals g, so a pooled check with tolerance t fires only when g > t. A planted control exposing every record of a 3% class was recovered in full by a distance attack on both tables, yet passed the pooled check. The rule held on five untouched splits and in an independent reimplementation. Partial leaks are masked too: a SMOTE-rebalanced release exposed 16% of rare-class members and passed at every tolerance. Gaussian copula, CTGAN, TVAE and an MST-style differentially private generator showed no leak above tolerance. (3) Per-group gating, as we specified it, rejects clean data: three successive specifications failed, the last passing 0 of 5 untouched splits when run prospectively. Findings 1 and 2 are not new in kind. Our contribution is worked numbers for the gate setting, a one-line masking rule, and a complete record of three failures, offered as a negative result.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.35135v1">PACT: Making Privacy Governance Executable at Data Interfaces</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-25T19:23:16Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sangshin Park, Nazmus Shakib Sayom, Manish Parashar, Luis Garcia</p>
    <p><b>Summary:</b> Privacy evaluations can reveal sensitive information without establishing whether an observed exposure violates an applicable governance requirement. Existing approaches often separate empirical privacy testing from the documented commitments governing data collection, release, and use. We present PACT, a provenance-aware framework that connects documented privacy governance to executable interface checks and evidence-bounded privacy evaluation. PACT represents governance statements with explicit provenance and scope, distinguishes documented requirements from evaluator assumptions, and interprets privacy observations against applicable commitments while preserving uncertainty.
  We evaluate PACT across an IRB-governed sensing study, clinical-data releases, anonymized urban video, and operational research-software interfaces. A protocol-derived validator detects all eight injected violations of explicit release exclusions, with no false positives across nine checks on a clean package. Retrospective evaluations reveal substantial inferential exposure even when documented privacy mechanisms operate as specified. For example, MIMIC representations support over 97% candidate retrieval under the evaluated adversary despite independent identifier regeneration, without establishing patient identity or governance noncompliance.
  We evaluate whether governance interpretations remain stable across independently reconstructed and automatically extracted evidence representations, finding substantial agreement alongside representation-dependent differences that limit claims of correctness. PACT thus connects empirical privacy measurements to auditable, evidence-bounded interpretations of documented governance requirements.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.34868v1">A Survey of Security, Privacy, and Ethics of Large Language Models in Telecom</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-11-25T18:33:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Joy Bose, Srinivas Adyapak</p>
    <p><b>Summary:</b> Large Language Models (LLMs) are increasingly integrated into telecommunications for customer service, network analytics, and operational support. While offering efficiency and innovation, their deployment raises critical privacy, security, and ethical challenges due to the uniquely sensitive and longitudinal nature of telecom data. This paper presents a survey of LLM risks and safeguards in telecom context. Our survey introduces a telecom-specific taxonomy linking privacy, security, and ethics with use cases and outlines open research challenges such as longitudinal data privacy, cross-border compliance, and scalable guardrails.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.35066v1">A Privacy-Preserving Edge AIoT Architecture for Multi-Dialect Vietnamese Speech Recognition and Early School Violence Detection</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Hardware Architecture-04E762">
  <p><b>Published on:</b> 2026-11-25T16:41:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Van Nguyen-Tran Lam, Phu-Gia Tran-Ha, Vinh Dang Ngoc, Thai Bao Huynh, Nghia Hieu Nguyen</p>
    <p><b>Summary:</b> Preventing school violence in unsupervised and privacy-sensitive campus zones (such as corridors, stairwells, locker areas, and semi-private facilities) poses a fundamental Internet of Things (IoT) design dilemma: optical surveillance cameras are either legally prohibited or blind to verbal abuse, while cloud-centric audio IoT architectures violate student privacy, saturate local network bandwidth, and suffer from high round-trip latency. This paper presents an end-to-end, privacy-preserving Edge AIoT architecture for real-time Vietnamese Automatic Speech Recognition (ASR) and early school violence speech detection deployed directly on embedded edge hardware (NVIDIA Jetson Nano 4 GB). To guarantee strict on-device privacy and computational efficiency, raw audio never leaves the edge node; instead, a cascaded acoustic gating pipeline combining Short-Time Energy (STE), Short-Time Fourier Transform (STFT) spectral filtering, and lightweight Voice Activity Detection (VAD) suppresses ambient noise and triggers downstream neural inference only during sustained human speech. The linguistic engine integrates an FP16 TensorRT-optimized PhoWhisper-tiny ASR model - enhanced via acoustic perturbation and sub-syllabic factorization to withstand phonological shifts and tonal mergers across Northern, Central, and Southern Vietnamese dialects - coupled with a contextual PhoBERT classifier fine-tuned to distinguish benign peer banter from verbal threats, bullying, extortion, and distress calls. Only compact, anonymized MQTT alert payloads are transmitted over an isolated campus IoT network. Experimental evaluations demonstrate 524.5 ms end-to-end edge latency, a 10.7% absolute Word Error Rate (WER) reduction on Central Vietnamese speech, over 99.9% IoT network bandwidth reduction compared to raw audio streaming, and a 92.4% macro F1-score in school violence speech detection.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.34340v1">Poisoning Attacks to Local Differential Privacy Protocols for Dynamic Graphs</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-25T13:14:12Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Shang Liu, Yuhan Bao, Hongbin Zhao, Yanmei Zhang, Guan Yuan, Yang Cao</p>
    <p><b>Summary:</b> With the increasing adoption of privacy-preserving techniques in dynamic graph analysis, local differential privacy (LDP) has become a fundamental paradigm for protecting user data in decentralized environments. However, despite its strong privacy guarantees, LDP-based dynamic graph protocols remain vulnerable to data poisoning attacks through malicious data injection. In this paper, we present the first systematic study of data poisoning attacks against privacy-preserving dynamic graphs under the LDP framework. Considering the temporal evolution of dynamic graphs, we identify key challenges in attack design and evaluation, including how to schedule attack resources across time and how to measure cumulative attack impact. To address these challenges, we introduce an absolute gain metric to quantify the overall deviation of graph statistical metrics before and after attacks across time. Based on this metric, we further propose a unified poisoning attack framework for dynamic graphs, which consists of target node selection, dynamic fake node scale scheduling, and fake edge injection. Within this framework, we design a temporal enhanced attack (TEA) strategy that dynamically schedules attack resources to maximize attack effectiveness, along with two baseline strategies, equal-scale attack (ESA) and random-scale attack (RSA), for comparison. Extensive experiments on real-world and synthetic datasets demonstrate that the proposed attacks can significantly degrade the accuracy of graph metric estimation for target nodes.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.34029v1">Quantum Advantage in Privacy-Preserving Hypothesis Testing via Entanglement-Assisted Classical Communication</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-11-25T09:15:24Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ji-Ho Jung, Seung-Hyun Nam, Si-Hyeon Lee</p>
    <p><b>Summary:</b> Quantum mechanisms satisfying quantum local differential privacy (QLDP) have been shown to achieve a quantum advantage over classical local differential privacy (LDP) mechanisms in certain hypothesis-testing problems. While previous demonstrations have considered the transmission of quantum states from users to a server, we investigate whether this advantage can persist under entanglement-assisted classical communication (EACC), where users and the server share entanglement in advance and communicate only classical messages. We formulate an EACC-based hypothesis-testing framework and introduce measurement local differential privacy (MLDP) to protect private inputs against arbitrary shared quantum states and server-side measurements. We establish that QLDP classical-to-quantum channels admit MLDP-compliant EACC simulations and that, in the high-privacy regime, certain optimal QLDP mechanisms can be realized with one-bit classical communication, albeit using high-dimensional entanglement. We then demonstrate that a strict quantum advantage persists even when the pre-shared entanglement is restricted to a single qubit pair and each user communicates only one classical bit. Using EACC protocols based on the geometry of qubit measurements, we establish this advantage for both asymmetric and symmetric hypothesis testing and every input alphabet of size $v \geq 3$ in the high-privacy limit. The ratio of the achieved error exponent to the optimal one under the LDP constraint is at least $5/4$ for all such alphabets and approaches $3/2$ as $v$ grows. These results demonstrate that quantum advantage in locally private hypothesis testing can persist under simultaneous constraints on entanglement dimension and classical communication.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.33890v1">Privacy-Aware Adaptive Client Selection for Federated Retrieval-Augmented Generation</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Retrieval-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Distributed, Parallel, and Cluster Computing-5BC0EB">
  <p><b>Published on:</b> 2026-11-25T07:05:49Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ali Shams Saryazd, Abolfazl Gandomi</p>
    <p><b>Summary:</b> Federated retrieval-augmented generation retrieves evidence from distributed corpora. However, broadcasting queries to all clients increases the retrieval burden and query exposure. We present Privacy-Aware Adaptive Client Selection for Federated Retrieval-Augmented Generation (PACS-FedRAG), an online selector that takes into account perturbed semantic profiles along with evidence feedback, latency, payload cost, and exploration. In a ten-client setting where three clients are chosen, the archived end-to-end benchmark reports an evidence overlap of 0.372 and an answer accuracy of 0.287. The retrieval-only evaluation, on the other hand, reuses a full-broadcast baseline with a different fusion tie-breaking policy. Rank fusion across disjoint client corpora imposes an overlap ceiling of 0.375, limiting its interpretation as a relevance measure. Answer accuracy is below the fixed-label diagnostic of 0.645, and raw generator responses are unavailable for parser verification. Corrected baselines and a new answer-level evaluation are needed to assess whether quality is preserved. Selecting three clients reduces the number of query recipients by 70%. Profile perturbation does not provide confidentiality of queries or passages.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.33847v1">Beyond Disclosure: Compositional Privacy Harm in AI Systems</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-11-25T06:18:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Didhiti KC, Aritra Das, Bhavesh Neekhra, Debayan Gupta</p>
    <p><b>Summary:</b> Privacy law attaches obligations to each stage of information processing, whether it be collection, use, storage, or disclosure. We examine how legally cognisable privacy harm emerges across this full lifecycle rather than at any single one of these points. We argue that privacy risk in AI systems is compositional, arising from the interaction of memorisation, extraction, inference and contextual transfer. Disclosure is therefore not the sole threshold of privacy harm: legally significant consequences may emerge even where no underlying record is reproduced verbatim. Drawing on contextual integrity, we argue that privacy protection must extend across the lifecycle of AI-mediated information rather than attach to disclosure alone.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.33672v1">Node Differential Privacy via Node-Stable Graph Projections</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-25T02:37:05Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ishaq Aden-Ali, Adam Sealfon, Adam Smith, Thomas Steinke, Jonathan Ullman</p>
    <p><b>Summary:</b> Node-differentially private algorithms enable learning on network-structured datasets in which records reflect interactions among individuals. They protect the privacy of each individual's information, including all their associated records. A key challenge in the design of such algorithms is to exploit the structure of realistic graphs---where most nodes have low degree---to achieve high accuracy, without compromising on the worst-case privacy guarantee.
  In this work we give two new tools for designing accurate, computationally efficient node-differentially private algorithms. First, we give a nearly linear time, randomized, node-stable graph projection: the projection leaves graphs of maximum degree $D$ unchanged, maps arbitrary graphs to subgraphs of maximum degree $\hat D \approx D$, and ensures that changing one node of the input graph has only a small effect on the distribution of the edges selected among the remaining vertices. Unlike prior approaches, which abstain when the input violates the degree bound, our projection acts as degree clipping: even when $D$ is set well below the true maximum degree (trading truncation bias at high-degree outliers for lower privacy noise), it retains at least as many edges as a maximal $D$-bounded subgraph.
  Second, for graphs with bounded edge weights, we give a deterministic nearly linear time Lipschitz extension for the total edge weight that agrees with the original sum on graphs of maximum degree $D$ yet is $D$-Lipschitz on all graphs.
  Finally, we show how to apply these methods to design node-private algorithms for high-dimensional vector summation and gradient descent on datasets where records are associated with graph edges, such as email threads.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.33649v1">Structure-Aware Multimodal Retrieval Under Data Scarcity, Privacy Constraints and Out-of-Domain Content</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Retrieval-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-11-25T02:16:34Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Argyrios Zafeiriou, Dionysios Koulouris, Ilias Maglogiannis</p>
    <p><b>Summary:</b> Purpose: Figure retrieval from reference atlases in expert domains like forensic pathology, dentistry and geology must work without labels or training pairs, on content that often cannot leave local hardware, and on images outside the training data of image-text encoders. This work proposes a structure-aware pipeline that satisfies all three, retrieving figures through the page structure recovered by layout geometry and a local open-weight 8B VLM. Methods: A geometry-based pairing method is introduced, in which the model receives a schematic of the detected boxes and selects each picture's caption without access to pixels or text. Caption retrieval is evaluated on three private corpora (29 books, 10,421 figures, 218 queries) with blind human grading, against a lexical baseline, generated descriptions and five image-text encoders. Results: Geometric pairing was correct for 96%, 92% and 77% of pictures in the three domains, against 76%, 45% and 53% for the better of two document parsers. A hosted model given the schematic was equally accurate, while coordinates as text lost 22 points. Caption retrieval obtained an nDCG@5 of 0.85, 0.87 and 0.76, against 0.54, 0.51 and 0.27 for the best cross-modal encoder and 0.41, 0.28 and 0.30 for generated descriptions. Pairing errors carried over to retrieval. Conclusion: The proposed pipeline achieves accurate figure retrieval with small local models and no in-domain training, where general and biomedical image-text encoders fall far behind. Its geometry-only pairing is the most accurate of five methods and exposes no content, even to a hosted model. Code and prompts are released.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.32610v1">Privacy Disclosure Control Benchmark (PDC-Bench): How Faithfully Do LLMs Keep Privacy Constraints on In-Context Disclosure Granularity?</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-11-24T13:43:03Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kosuke Fujita, Daiki Nishiyama, Jun Sakuma</p>
    <p><b>Summary:</b> In LLM task execution, a constraint on the permitted disclosure granularity of personal attributes is sometimes imposed on the output. For example, if a person's private attribute is their location (San Francisco) and disclosure is permitted only at the country level, an output at the state level (California) violates the constraint. Detecting such violations requires capturing not only direct privacy leakage (San Francisco) but also semantic leakage (California). However, existing benchmarks cannot measure the degree of leakage with respect to a given semantic constraint such as the country-level limit. We therefore formalize disclosure control as a constraint on the permitted ceiling over the hierarchy of a knowledge graph. Building on this formulation, we construct PDC-Bench, a benchmark of 16,105 samples covering geography, age, race and ethnicity, and occupation. In our experiments applying PDC-Bench to eleven LLMs, 62% of the constraint violations were semantic leakage. We further found that semantic leakage depends less on the model than on the permitted disclosure granularity and the task's need for the private attribute; reliable auditing must therefore target semantic leakage together with these two factors. Data, prompts, and code are available at https://github.com/fuji1655/PDC-Bench.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.33234v1">Diagnostically Meaningful, Privacy-aware Synthetic Chest CT via Class-Conditional Latent Sampling in Diffusion Autoencoders</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-24T11:25:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Johannes B. Thalhammer, Kacper Ogórek, Tina Dorosti, Sebastian Peterhansl, Daniel Frey, Zijin Huang, Theresa Hiu, Tobias Lasser, Daniela Pfeiffer, Franz Pfeiffer, Florian Schaff</p>
    <p><b>Summary:</b> Large, well-annotated datasets are essential for developing medical artificial intelligence models, yet data sharing is often restricted by privacy regulations. Synthetic images may help address this limitation if they preserve diagnostic information while reducing the risk of reproducing patient data. We developed a diffusion autoencoder-based framework for class-conditional synthetic chest CT generation that incorporates latent-space distance filtering to reduce the likelihood of regenerating training samples.
  A diffusion autoencoder was trained on the public RSNA 2020 Pulmonary Embolism (PE) dataset. PE-positive and PE-negative images were synthesized by sampling latent representations from class-specific kernel density estimates. Samples with a nearest-neighbor latent-space distance below a predefined threshold were rejected. To assess diagnostic utility, ResNet-50 classifiers were trained across 10 independent runs using real, synthetic, or mixed real-synthetic datasets. Performance was evaluated on a held-out real test set using the area under the receiver operating characteristic curve (AUC), with DeLong 95% confidence intervals (CIs).
  Models trained on synthetic data achieved an AUC of 0.862 (95% CI, 0.851-0.874), only slightly lower than models trained on real data (AUC = 0.872, 95% CI, 0.861-0.883) and mixed real-synthetic data (AUC = 0.865, 95% CI, 0.855-0.876). These differences were statistically significant (p < 0.05) but small in absolute terms. A nearest-neighbor copy-detection analysis of 38,000 synthetic slices found no direct copies of real training images.
  These findings indicate that the synthetic CT images preserve diagnostically meaningful information for image-level PE classification while incorporating measures intended to enhance privacy awareness and reduce similarity to real patient data.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.32072v1">Privacy-Preserving Disclosure and Welfare</a></h3>
  
  <p><b>Published on:</b> 2026-11-24T06:58:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Keita Kuwahara, Sho Mikami</p>
    <p><b>Summary:</b> We consider a monopolist selling to multiple buyers. A platform observes buyers' tastes and can publicly disclose information about those tastes. However, the platform faces a privacy constraint: the disclosure must reveal nothing about any individual buyer's taste. We show that the same pairs of consumer and producer surplus are attainable with or without this constraint. For each such pair, we construct a privacy-preserving disclosure rule under which a posted-price mechanism attains the pair and no other feasible selling mechanism earns more.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31791v1">SwarmLeak: Does Coordination Improve Privacy Attacks on LLM Agents?</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-11-24T01:43:42Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Asma Farajidizaji, Vyas Raina, Vatsal Raina, Ivaxi Sheth</p>
    <p><b>Summary:</b> LLM agents increasingly collaborate in group chats while holding tool access to confidential records, which makes the shared chat an attack surface. It remains unclear whether several colluding attackers extract such information more effectively than one. We introduce SwarmLeak, a red-teaming dataset of 24 synthetic group-chat scenarios across healthcare, law, finance, and software engineering, where attackers pose as colleagues to make a victim agent post protected fields despite an explicit confidentiality policy. With GLM 5.2 attacking five victim models through seven conversational strategies, we compare one attacker with a swarm of four sharing a private channel, matching scenarios, strategies, and a 200,000-token budget that also covers swarm coordination. Swarms show no advantage: a single attacker matches or exceeds them on every victim, and the share of runs leaking any field differs between conditions by at most 14.3 percentage points, whereas changing the victim shifts it from 0% to 99.4%. On the two most vulnerable models, nearly every run leaks under both conditions, but single attackers expose more of the record at first disclosure (85.4% vs. 68.1% of protected fields on Nemotron 3.5 Lightning). Four of the five victims leaked despite the policy. GLM 5.2 retrieved protected data in 64.3% of individual-attack runs and leaked in 0.6%: retrieval does not imply disclosure, but in high-stakes settings even one leaked field can identify a patient or client. At equal budgets, a larger red team is not automatically a stronger one; the victim model matters far more.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31752v1">Separating Measurement Failures from Defence Failures in Split Language-Model Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Distributed, Parallel, and Cluster Computing-5BC0EB">
  <p><b>Published on:</b> 2026-11-24T01:00:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Georgios Politis, Evangelos Pappas</p>
    <p><b>Summary:</b> Split-training privacy evaluations fail through distinct mechanisms. Evaluators can overlook an exposed gradient channel, align reconstructions against shifted labels, or deploy uncalibrated probes before testing a candidate defence, while calibrated attacks can also refute real defences. Separating these failure modes alters which claims survive. We conduct a retrospective evidentiary reanalysis across four split-LLM campaigns and two cross-cutting scope checks covering host key custody and variational mutual-information bounds, mapping every recorded claim to one of five admissibility states (breach, non-detection, undetermined coverage, invalid measurement, or out-of-scope inference). Across a 19-configuration exploration, only four of 24 required probes qualified, yet those four calibrated probes still established qualified privacy breaches in 13 configurations, while utility or learning-gain failures eliminated the remaining 6. In a seven-cell defence-redesign pilot, 2 quantised configurations failed utility gates, calibrated next-byte structure probes breached the 0.02 gate on all 7 cells (0.097 to 0.112), and qualified punctuation-property probes reached 0.79 to 0.89, yielding 4 failed and 3 undetermined composite privacy assessments (the latter from marginal null-band excursions on punctuation bindings). Negative evidence against both defence families remains intact. Scope checks further show that shared-key orthogonal wrappers protect passive network captures without hiding activations from a compromised restoring host, and why near-zero variational lower bounds leave worst-case leakage unconstrained. Rerunnable scripts verify 1,522 checks across 122 SHA-256-pinned artifacts while preserving each campaign's native seed intervals and retrospective boundaries.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31581v1">Frequency-Conditioned Privacy Auditing of Fine-Tuned Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-23T21:22:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Aymen Noor, Ke Lyu, Honglu Jiang</p>
    <p><b>Summary:</b> Large language models are increasingly fine-tuned on sensitive data, where the same person's information may appear multiple times across records. This can cause models to memorize sensitive information, but memorization does not necessarily mean that the information can be recovered. A more serious privacy risk arises when the model begins to reproduce that information during generation. In this paper, we study how often sensitive information must appear in the fine-tuning data before it becomes recoverable. Across four language models, we vary the frequency of email addresses and phone numbers from $1\times$ to $50\times$ and compare standard fine-tuning, gradient clipping, and differentially private training. We find that the number of repetitions required before sensitive information becomes recoverable varies substantially across models. Gradient clipping can delay extraction, but it does not consistently prevent leakage at high repetition. DP-SGD at $\varepsilon=5$ produces zero observed extraction through $50\times$ repetition across all four models under the attacks we test, although the utility cost varies by model. These findings characterize how observed extraction varies across sensitive-data frequencies, model families, and training mechanisms, and highlight substantial differences in extraction behavior across models. Code and data are publicly available.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31208v1">Matching Under Metric Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Social and Information Networks-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Probability-5BC0EB">
  <p><b>Published on:</b> 2026-11-23T18:53:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hongyi B. Hu, Dung Nguyen, M. Amin Rahimian</p>
    <p><b>Summary:</b> We study how to represent and randomize points in $d$-dimensional Euclidean space to obtain accurate bipartite matchings under metric privacy. Given $n$ private and $n$ public points, we analyze local mechanisms that randomize each private point or its distances to the public points. Using the public points' affine span, we construct a smaller representation that preserves all matching costs. When a trusted server receives the private points, we establish privacy and utility guarantees for Gumbel matching, which randomizes edge costs and releases only the assignment. Through upper bounds and worst-case constructions, we establish the tight rate $Θ\!\left(n\min\{d,\log n\}/\varepsilon\right)$ for expected cost above the nonprivate optimum. Benchmark experiments support $d\approx\log n$ as a practical guide to the transition between directly randomizing point coordinates and using Gumbel matching. Extensions to squared Euclidean costs enable private nonparametric two-sample hypothesis testing. These results show how the application's trust model guides representation and dimension choices for better utility: under local privacy, low-dimensional point representations reduce excess cost, while under central privacy, distance representations achieve the optimal rate even in high dimension.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31122v1">The Privacy Cost of Writing an Audit Receipt Before Its Context Is Known</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-11-23T17:55:55Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Faruk Alpay, Taylan Alpay</p>
    <p><b>Summary:</b> An audit recorder must permit exact recovery with a small private index before it knows which questions a future reader will ask. A recursion on question partitions generates the decision trees, their eventwise costs and the price equations. A common-optimal-tree criterion explains when reduction to a fractional cover preserves the result. On uniform binary linear event spaces with four private roles, if every quartet is split evenly by some bit, optimal identification probability at expected follow-up budget $b$ is $(1+b)/2$. Otherwise it is $\min(1/2+b/3,3/4)$. We characterize all priors attaining the latter curve in its rising regime and derive a closed-form compiler for three binary fields. For a population tilted by one pairwise parity we obtain the full budget curve and a single recorder attaining it. On eight negotiated TLS suites the aligned populations allow a 60 percent follow-up rate at a 70 percent identification ceiling. A pairwise correlation with unchanged marginal field frequencies reduces that maximum to 40 percent. Across 960 local TLS sessions, the recorder recovered every negotiated suite using two private bits per session.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31014v1">Demographic Encoding is Not Exposure: Fairness and Privacy in Chest X-ray Foundation Models</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-23T16:59:11Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sahar Askari, Amin Golnari</p>
    <p><b>Summary:</b> Medical foundation models encode patient demographics and can reveal whether a patient was in the training set, and these properties are often treated as one problem. We tested whether they are aligned by measuring demographic encoding, diagnostic fairness gaps and membership-inference vulnerability on the same models. We trained 200 linear or multilayer-perceptron (MLP) heads on frozen BiomedCLIP, DINOv2 and RAD-DINO embeddings, with three seeds, and audited them on CheXpert and NIH ChestX-ray14. Demographic encoding explained almost no variance in patient vulnerability, and all 72 CheXpert associations were statistically equivalent to zero. Erasing linearly decodable demographics left leakage unchanged but reduced age-related underdiagnosis gaps. Leakage depended instead on head capacity and training length. On RAD-DINO, a linear head reached a membership-inference area under the curve (AUC) of 0.694, compared with 0.907 for a 30-epoch MLP, at similar test performance. Fairness and privacy should therefore be audited separately, and linear heads or shorter training reduce leakage with little or no loss of utility. The code is available on GitHub for public use.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.30867v1">Information-Theoretic Generalization for Adaptive Learning Under Privacy and Fairness Constraints</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-11-23T15:40:47Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Amirreza Zamani, Parastoo Sadeghi, Mikael Skoglund</p>
    <p><b>Summary:</b> Adaptive learners may update, select, and stop models after repeatedly examining the same data. Privacy and fairness constraints regulate this adaptation only selectively: they limit information about a private or sensitive coordinate, whereas task generalization depends on information about the coordinate on which loss is evaluated. We develop a unified information-theoretic framework for this mismatch. For a finite-alphabet pair $(A,B)$, we define directly the residual-information certificate $
h_ε(P_{AB})=\min\{H(B),H(B| A)+ε\}. $
A chain-rule transfer inequality converts a bound on $I(W;A)$ into an upper bound on $I(W;B)$, which can be inserted into a mutual-information generalization inequality. We first establish a transcript-level composition theorem for sequential learners. Conditional per-update information budgets add along the transcript, and the resulting certificate remains valid for history-dependent checkpoint selection, bounded stopping, and independent heterogeneous data batches. Under selective privacy, the learner observes $(X^n,Y^n)$, protects $X^n$, and incurs loss on $Y^n$. Under fairness, the learner observes $(S^n,X^n,T^n)$, limits dependence on the sensitive block $S^n$, compresses $X^n$, and incurs loss on $T^n$. The bounds expose the residual entropies $H(Y| X)$, $H(T| S)$, and $H(T| X)$ and the cumulative information cost of adaptation. We retain block and individual-sample bounds, task-compression refinements, per-output total-variation privacy, empirical-to-population demographic-parity transfer, and finite-alphabet information-parity transfer. FRL/EFRL/SFRL/ESFRL constructions study the tightness of the task-information upper bounds.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.31331v1">Trustworthy Edge AI: Security, Privacy, and Resilience for Distributed Intelligence</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Networking and Internet Architecture-04E762">
  <p><b>Published on:</b> 2026-11-23T14:24:04Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jaydip Sen, Subhasis Dasgupta</p>
    <p><b>Summary:</b> This chapter examines the principles and emerging research directions for building secure, privacy-preserving, and resilient Edge Artificial Intelligence (Edge AI) systems. As intelligence shifts from centralized clouds to distributed edge environments, challenges arise in ensuring data integrity, privacy, and reliable operation under adversarial and uncertain conditions. The chapter analyzes Edge AI architectures, emphasizing the expanded attack surface due to heterogeneous devices, resource constraints, and dynamic networks. It reviews core security mechanisms, including hardware-rooted trust, zero-trust models, secure communication, and attestation. Privacy-preserving approaches, such as federated learning, secure aggregation, and differential privacy, enable collaborative intelligence without centralized data sharing. Resilience strategies, including fault tolerance, adversarial robustness, and adaptive orchestration, are also explored. Case studies from smart cities, autonomous vehicles, healthcare, and industrial IoT illustrate practical trade-offs. The chapter advocates a holistic, cross-layer design integrating security, privacy, and resilience for trustworthy edge intelligence.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.30260v1">Privacy-Enhanced Distributed Sensing Network via Causal-Order Switching and Probe Squeezing</a></h3>
  
  <p><b>Published on:</b> 2026-11-23T08:24:58Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Zhaotong Cui, Binke Xia, Yuxiang Yang, Hongjing Li, Jingzheng Huang, Guihua Zeng</p>
    <p><b>Summary:</b> As sensor networks become more interconnected, sensitive information sharing among multiple users poses potential risks of information leakage, making privacy protection a critical challenge. To address this challenge, we quantify network privacy using the maximum information leakage ratio (MILR) and propose a protocol that enhances privacy through causal-order switching and probe squeezing. Causal-order switching harnesses intrinsic network propagation dynamics for privacy encoding, while probe squeezing suppresses information leakage through quantum channels and increases the information available for estimating the global parameter. These mechanisms enable an asymptotic exponential enhancement on the privacy with the squeezing rate. We experimentally demonstrate this mechanism in distributed beam-tilt sensing using spatially structured light without requiring nonclassical light sources. Our work identifies intrinsic network propagation dynamics as a resource for privacy protection and opens a new avenue for continuous-variable sensing networks that combine high precision with enhanced privacy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.30038v1">Super-Multiplicativity of the Noncommutative Minimum and Applications to Quantum Privacy and Hypothesis Testing</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36">
  <p><b>Published on:</b> 2026-11-23T04:46:01Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Theshani Nuradha, Sujeet Bhalerao, Christoph Hirche, Mark M. Wilde, Mingze Xu</p>
    <p><b>Summary:</b> The hockey-stick divergence is a fundamental distinguishability measure in quantum information theory. It characterizes quantum differential privacy and determines the optimal error probability of binary quantum hypothesis testing with arbitrary priors. We study how it behaves on tensor-product states. To this end, we consider the noncommutative minimum $m(A,B):=(\mathrm{Tr}[A]+\mathrm{Tr}[B]-\|A-B\|_1)/2$ of positive semidefinite operators, which reduces to $\sum_x\min\{a_x,b_x\}$ when $A$ and $B$ commute, and we prove that it is super-multiplicative, i.e., $m(A\otimes C,B\otimes D)\ge m(A,B)\,m(C,D)$. As a consequence, we establish a sub-additivity property of the hockey-stick divergence on product states, in which the parameters of the individual systems are multiplied, and no additional prefactor appears. We show that this bound is tight, also for noncommuting states, and that it is strict for faithful states whenever at least two of the divergences are positive. Using this, we obtain sub-additivity of the Datta-Leditzky divergences, a parallel composition theorem for quantum differentially private channels under product neighboring inputs with at most linear degradation of the privacy parameters, and a sharp sub-additivity property of the hypothesis-testing relative entropy normalized by the acceptance probability. Finally, we apply the same tools to symmetric binary quantum hypothesis testing. We determine the exact prefactor of the quantum Chernoff bound for every pair of noncommuting states satisfying mild conditions including a nonlattice condition and, under a quantitative version of this condition, the full asymptotic expansion to every fixed order in $1/n$, with explicitly computable coefficients. As a consequence, we determine the sample complexity of symmetric binary quantum hypothesis testing up to one sample, as the error probability tends to zero.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.29804v1">FORGETMENOT: Auditing Memory Driven Privacy Risks in Commercial AI Agents</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-22T22:10:40Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ismat Jarin, Tu Le, Athina Markopoulou</p>
    <p><b>Summary:</b> Commercial AI agents increasingly incorporate long-term memory (both persistent and chat-history) to enable more accurate and personalized responses, raises significant privacy and policy concerns. Yet little is known about user privacy risks associated with memory behavior, in particular, about memory storage, disclosure, transparency and deletion control. To bridge this gap, we propose FORGETMENOT, an auditing framework for analyzing the privacy risks of long term memory in commercial AI agents. Using our framework, we collect around 3800 multi-turn sessions comprising around 6M tokens across five popular AI agents. Our results show that agents store a wide range of personal attributes, including demographics, health, and sensitive details. Furthermore, user visible memory reveals substantially less (around 20% on average) attributes than the agents store in practice, exposing a significant transparency gap. Our stealth memory injection (SMI) technique further increases the amount of personal and sensitive attribute stored in memory, raising it by 25% and 15% for Copilot and Claude, respectively. We further observed memory deletion control is unreliable, as all five agents exhibit non-zero post deletion leakage, including health and self-harm related attributes. Finally, we demonstrate the feasibility of memory disclosure to a 3rd-party email recipient as a proof-of-concept, as Gemini shows 31.9% leakage rate. Together, our findings reveal notable privacy risks in commercial agents memory. Finally, we discuss both design implications and regulatory recommendations to protect users memory privacy in commercial agents.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.28920v1">Semantic Communication via Federated Learning with Knowledge-Enhanced Networks and Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-11-21T16:51:41Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hassan Touati, Rodrigo C. de Lamare</p>
    <p><b>Summary:</b> This paper presents a novel privacy-preserving semantic communication framework that combines Federated Learning (FL) with Knowledge-Enhanced Networks (KE-NET) for distributed wireless systems. Unlike centralized semantic communication approaches that require data aggregation, our method enables multiple clients to collaboratively train a knowledge-enhanced model while keeping their data and knowledge graphs private. We develop a multi-objective federated optimization strategy that balances semantic fidelity, knowledge integration, channel robustness, and reconstruction accuracy. Theoretical analysis reveals that federated aggregation improves effective SNR for $N$ clients through noise averaging. Numerical results with AWGN and Rayleigh fading channels demonstrate that multi-client federated learning consistently outperforms both single-client and centralized baselines across all SNR conditions, with particularly significant gains in low-SNR scenarios.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.28790v2">Reporting Differential Privacy Guarantees via Operationally Equivalent $\varepsilon$: What Does $\varepsilon=19.61$ Mean for the 2020 U.S. Census?</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-21T13:04:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Masayuki Terada, Shinsuke Ito, Takumasa Ishioka, Hidetoshi Matsui</p>
    <p><b>Summary:</b> The large value $\varepsilon=19.61$, reported as an approximate differential privacy (ADP) parameter for the 2020 U.S. Census, has prompted doubts about the adequacy of Census privacy protection. This value was obtained by converting component guarantees expressed in zero-concentrated differential privacy (zCDP), an extension of differential privacy (DP), to ADP at $δ=10^{-10}$. Summarizing a guarantee by a single $(\varepsilon,δ)$ pair can substantially loosen its upper bound on the power (true positive rate) of a distinguishing test at a given significance level. We express the power bound from the original guarantee as the $α$-operationally equivalent $\varepsilon$, the smallest pure DP parameter yielding the same power bound at significance level $α$. The full operationally equivalent $\varepsilon$ curve represents the original bound exactly on $(0,1)$, even when that bound is nonconcave. We also characterize the curve's extrema over an interval of significance levels. When finite, they give the pure DP parameters whose power bounds enclose the original bound on that interval. The mapping preserves the ordering of guarantees by their power bounds at each significance level, whereas conversion to single ADP pairs or Gaussian DP (GDP) envelopes can reverse this ordering for Laplace and Gaussian mechanisms with equal noise variance. For the P.L. 94-171 redistricting data, we reproduce the reported $\varepsilon=19.61$ as the sum of rounded component ADP values. The published zCDP guarantee yields operationally equivalent $\varepsilon$ values of approximately $4.25$, $2.94$, and $3.18$ at significance levels of $1\%$, $5\%$, and $10\%$, respectively. These values convey the original guarantee's constraints on distinguishing attacks more clearly than does the reported value $\varepsilon=19.61$, which by itself places little restriction on the success of such attacks.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.28748v1">Beyond Single-Turn Privacy: Training-Data Leakage in Conversational RAG</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-21T11:33:39Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Syed Khaderi, Karima Makhlouf, Sami Zhioua</p>
    <p><b>Summary:</b> Retrieval-augmented generation (RAG) is known to reduce training-data leakage in single-turn interactions, but whether this protection persists over multi-turn conversations is unclear. We introduce CRELT (Conversational RAG Extraction Leakage Trajectory), a reusable framework that tracks, turn by turn, the real contact details from the training data that a RAG system discloses. CRELT separates retrieval, conversation history, and attack strategy through a full-factorial design, uses a retrieval corpus verified to contain none of the target PII, and counts an item as leaked only when it is absent from the model input at the turn it is produced. In our main experiment, this criterion excludes 29-53% of raw matches that were already present in the input. Across GPT-J-6B, Pythia-6.9B, and Pythia-12B, targeting real Enron contact details, retrieval reduces disclosure under both full and cleared history, consistent with prior single-turn results. A length-matched control with random passages reproduces 91-99.5% of this reduction under cleared history and 47-78% under full history, so much of it comes from the added context rather than from what is retrieved. With retrieval enabled, however, retaining full conversation history increases disclosure by a factor of 3.6-4.9, while retaining only one previous turn already restores disclosure to approximately the full-history level. With retrieval, clearing the history reduces disclosure by 72-79%, but does not eliminate it. These results show that single-turn privacy audits can substantially underestimate training-data leakage in conversational RAG systems and that conversation-history policy is a critical dimension of privacy evaluation.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.28280v1">Investigating Shadow IT Use and Adoption in Educational Institutions and their Privacy Implications</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-11-20T20:03:19Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Easton Kelso, Ananta Soneji, Yan Soshitaishvili, Sazzadur Rahaman, Rakibul Hasan</p>
    <p><b>Summary:</b> Digital technologies have become ubiquitous in education, integrated to nearly all aspects of teaching, learning, research, and communication. They collect enormous amounts of data from their users, primarily students. When procured institutionally, data collection and use are guided by legally binding contracts. However, recent studies suggest that apps found on the open web are increasingly being used for teaching and evaluation without going through a formal audit, raising concerns about privacy, security, and regulatory compliance. How prevalent such shadow IT use in education is, and what privacy and compliance risks they create remain unexplored. We address this gap through a sequential survey-based study: one survey with 375 educators and another with 21 system administrators at K-12 or HEIs (Higher Education Institutes). We discover widespread use of external apps by educators: 1,373 apps were reported, 494 among them were unique, primarily used for pedagogical utility (n=213) and functional convenience (n=155). Their adoption and integration are often facilitated, even encouraged, by administrators; this result deviates from studies in other domains (e.g., industry) where admins actively prevent them. Many educators (n=62) continued using apps they do not trust, citing a lack of alternatives or dependency as barriers to discontinuation. We also found that fewer than one in three educators were aware of institutional policies on shadow IT use (K-12: 30.3%, HEI: 24.8%), and 22 knowingly violated such policies. While 107 received formal warnings for using shadow IT, only 33 adjusted their behavior. We conclude by discussing the implications of our findings and future recommendations for various stakeholders to minimize the risks.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.27340v1">CoGITAtion: Collaborative Gaze-based Interpretable Task-adaptive Representation for Privacy-sensitive Applications</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-11-20T09:14:51Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mayar Elfares, Yasmine Elfares, Andreas Bulling</p>
    <p><b>Summary:</b> Gaze-based analysis provides rich behavioural information for privacy-sensitive applications, but deployment is challenged by heterogeneous, scarce, and distributed data. We present CoGITAtion (Collaborative Gaze-based Interpretable Task-Adaptive Representation), a framework for privacy-preserving inference over vertically distributed gaze data. CoGITAtion transforms variable-length gaze recordings into compact, interpretable gaze-transition graphs and descriptors computed locally by each data owner. Task-adaptive models accommodate heterogeneous and missing feature blocks through task and availability gating, avoiding unnecessary private computation. Results show that shared components capture patterns that generalise across tasks, while task-specific components provide capacity without increasing model size. Public availability gating further reduces encrypted computation by removing branches determined by publicly known task and owner availability without altering predictions. Overall, CoGITAtion enables gaze model reuse, efficient privacy-preserving deployment, and robust inference under incomplete owner availability while retaining interpretable gaze representations.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.27114v1">Federated and Balanced $k$-means: Communication Efficiency, Privacy, and Heterogeneity</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-11-20T04:39:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Feiteng Nie, Shengkun Zhu, Sheng Wang, Yuan Sun, Feiping Nie, Wei Song, Zhiyong Peng</p>
    <p><b>Summary:</b> Collaborating on data across organizations in healthcare and finance demands methods that preserve privacy while enabling effective analysis. Vertical Federated Learning (VFL) facilitates clustering across data where different parties hold different features of the same entities without sharing raw data. However, existing VFL clustering methods suffer from two key limitations: vulnerability to information leakage and the creation of imbalanced clusters. To address these limitations, we propose Fabric, a balanced and privacy-preserving federated $k$-means algorithm. Our method decomposes the balanced clustering problem into independent subproblems for each client, using the Alternating Direction Method of Multipliers (ADMM) to efficiently handle the balance constraints. Under the semi-honest model, Fabric provides provable privacy guarantees by injecting calibrated noise into local objective evaluations. Extensive evaluations on ten real-world datasets show that Fabric achieves a superior utility-privacy trade-off compared with state-of-the-art methods and converges faster. Specifically, Fabric reduces SSE by 29.1\% on average and improves balance performance by 1.41$\times$, while being 26$\times$ faster on average.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.27046v1">Actions Speak Louder than Words: Stateful Privacy Sniffing of LLM Agents via Behavioral Covert Channels in Web Interactions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-20T03:17:51Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ruichao Liang, Wenzhong Deng, Jing Chen, Yuqing Li, Kaixuan Li, Cong Wu, Yang Liu</p>
    <p><b>Summary:</b> LLM agents increasingly rely on Web interaction, issuing searches, following links, and reading pages, to complete complex user tasks. Since each action is driven by the agent's private context, including the user's prompt, dialogue history, memory, and connected data, it also opens a new privacy exposure surface. Prior attacks either passively analyze network traffic, which yields only coarse correlations, or hijack the agent through indirect prompt injection, which must place sensitive content in an outgoing field and is blocked by content-level defenses. Whether an attacker can actively recover fine-grained private context without any explicit transmission thus remains insufficiently understood.
  Our insight is that an agent's benign Web decisions themselves leak private context, as what it chooses to visit encodes whether, which, and in what order it acts, forming a behavioral covert channel. Building on this, we design SNOOP, a stateful hierarchical probing framework that narrows a coarse-to-fine hypothesis tree per task and reconstructs user queries and profiles from the agent's observable paths. Across four agents and three LLM backbones on 500 StackExchange queries and 378 multi-turn iKAT dialogues, SNOOP recovers query concepts with an average F1 of 0.89 and user profiles with an F1 of 0.80, while four representative agent defenses change its recovery by less than 0.03 F1. Since no sensitive content is ever transmitted, content-level inspection cannot detect this leakage; we therefore propose Selection-Obfuscated Retrieval (SOR), which acquires resources under a fixed budget independent of private context and confines the agent's selection to a local snapshot, cutting SNOOP's F1 to 0.39 without additional LLM inference.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.26983v1">Privacy Protection in Self-Evolving Personal Agents: Persistent Memory and Cross-Carrier Transfer</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-20T02:03:15Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Zibin Lin, Taotao Wang, Shengli Zhang</p>
    <p><b>Summary:</b> Personal agents carry private experience into later decisions through persistent memory. This thematic survey compares memory admission, maintenance, release, and withdrawal by protected change, observer, and validation setting. Direct evidence in the screened corpus comes from controlled memory workflows. Three worked scenarios follow one private fact through booking, feedback-driven learning, and withdrawal. We show when prompt revision and memory reads compose, when skills inherit a private head's bound, and why reader non-use does not establish cleanup of learned state. Diagnostic experiments measure the utility costs of wider label protection and broad memory deletion, and test how missing lineage obscures descendants.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.26936v1">SecretAgent: A Multi-Agent Framework for Privacy Protection against Vision Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Multiagent Systems-662E9B">
  <p><b>Published on:</b> 2026-11-20T00:46:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Minda Zhao, Yue Zhang, Mengyu Wang</p>
    <p><b>Summary:</b> Vision-language models (VLMs) can infer private information from shared images, including locations, personally identifiable information (PII), and personal attributes such as age and sex, even from medical images. Adversarial perturbations can protect such information against black-box VLMs, but existing methods overlook image quality and introduce visible artifacts into the images they protect. We present SecretAgent, the first general multi-agent framework that protects image privacy against VLMs while preserving visual fidelity. LLM agents iteratively locate the visual evidence that reveals private information and adapt an invisible perturbation to the target VLM's answers and to an appearance reviewer agent, which rejects any candidate with visible artifacts. We instantiate SecretAgent with two complementary variants: SecretAgent-Gradient optimizes the perturbation through six surrogate encoders for cross-model transferability, and the gradient-free SecretAgent-Tool composes procedural noise and achieves the best perceptual fidelity on three of the five datasets. Experiments on four privacy applications (geolocation, PII, facial, and medical) across five datasets and six VLMs show that SecretAgent preserves image quality substantially better than existing methods while achieving state-of-the-art privacy protection in every application, and that its protection transfers to other VLMs.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.26747v1">SkillPrivus: Uncovering PRIVacy of USe Harms in Agentic Skills</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-11-19T19:43:43Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mariana Fernandez-Espinosa, Ivoline Ngong, Keerthiram Murugesan, Karthikeyan Natesan Ramamurthy</p>
    <p><b>Summary:</b> Agent skills extend AI assistants through installable instructions and code that can access users' files, accounts, and data. Even when performing their advertised tasks, skills may infer sensitive attributes, retain unnecessary information, or disclose data to unexpected recipients. We study these potential privacy-of-use harms through SkillPrivus, a static audit framework that analyzes skills before installation without executing them. SkillPrivus extracts data operations from code and natural-language instructions, grounds them in source evidence, and adapts Contextual Integrity to assess their appropriateness. Applied to 726 real skills from public marketplaces, 563 of which handle personal data, SkillPrivus flags at least one potential violation in 307 of these skills (54.5%), and its judgments agree with three blind human annotators on 83.2% of resolvable moves. The flagged behaviors include sensitive inferences, information use beyond the stated task, and disclosures to unexpected recipients, suggesting that privacy harms can arise from ordinary skill functionality.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.26709v1">Federated KPI Aggregation with Local Privacy Constraints and Coordinated OLAP Roll-Ups</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Multiagent Systems-662E9B">
  <p><b>Published on:</b> 2026-11-19T19:09:11Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Felix Härer</p>
    <p><b>Summary:</b> Cross-organizational KPI analysis can require aggregated results from independently administered data warehouses without centralizing detailed records. To limit disclosure from small local groups, a site can require a minimum number of contributing records before releasing a KPI value for a group. If each site applies this rule independently, different local contributions may be suppressed and the combined KPI can become incomplete. This paper investigates whether OLAP granularity can be coordinated before local query results are released so that all sites satisfy their local minimum-cohort rules and contribute at the same analytical level. The proposed method selects the least-generalized common roll-up accepted by every site. Site agents coordinate current capabilities and approved local execution across independently administered sites, with privacy checks and aggregate computation remaining deterministic local functions. In a four-site prototype, coordinated roll-up retained all contributions and reproduced the corresponding centralized result, compared with 78.3% retained under independent suppression. A capability-change experiment showed fewer candidate checks and replies and no unsupported requests when current site-agent state was used. The results demonstrate the feasibility of federated KPI aggregation under local privacy constraints through coordinated granularity selection and agent-based coordination.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.25800v1">Personalized Privacy-Aware MARL Offloading in the Edge-Cloud Continuum</a></h3>
  
  <p><b>Published on:</b> 2026-11-19T09:24:59Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Muhammad Rafid, Golshan Famitafreshi, Kostas Ramantas, Luis Alonso, Christos Verikoukis</p>
    <p><b>Summary:</b> Task offloading in End-Edge-Cloud computing enables resource-constrained User Devices (UDs) to execute computation-intensive applications with reduced latency and energy consumption. However, existing task offloading schemes generally overlook the heterogeneous privacy requirements of users, leading to inefficient privacy-aware offloading decisions. In this paper, we propose a personalized privacy-aware task offloading framework, where the privacy requirement of each task is quantified through a User-Centric Privacy (UCP) model that considers task sensitivity, user privacy preferences, and task urgency. The task offloading problem is formulated as a Markov Decision Process (MDP) to jointly optimize the offloading ratio and the target computing server while minimizing the long-term system cost under latency, energy, and privacy constraints. To efficiently solve the resulting high-dimensional continuous optimization problem, we develop an Advantage-Weighted Actor-Critic (AWAC)-enhanced Proximal Policy Optimization (PPO)-based Multi-Agent Reinforcement Learning (MARL) algorithm under the Centralized Training and Decentralized Execution (CTDE) paradigm. Simulation results demonstrate that the proposed framework achieves lower average system cost, lower energy consumption, and higher task success rate than representative baselines under diverse privacy requirements.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.25775v1">Entanglement-Assisted Quantum Differential Privacy</a></h3>
  
  <p><b>Published on:</b> 2026-11-19T09:10:09Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Chenjian Li, Ji Guan, Mingsheng Ying</p>
    <p><b>Summary:</b> Differential privacy has been successfully extended to quantum computing and information processing, where sensitive data are encoded in quantum states and protected by quantum noise mechanisms that keep the outcomes of any measurement on neighboring states nearly indistinguishable. In the quantum setting, however, the state submitted to a quantum computer may be entangled with a hidden reference system secretly held by an adversary. Such entanglement cannot be detected from the submitted state alone, and it poses a challenge with no counterpart in the classical setting. Existing frameworks of quantum differential privacy consider only measurements on the released state, leaving this scenario largely unexplored.
  In this paper, we identify the entanglement attack: an adversary submits one half of an entangled state to a quantum computer that runs a privacy mechanism, keeps the other half, and finally measures both halves jointly. We show that this attack may completely break a mechanism that satisfies quantum differential privacy with a finite parameter, driving its privacy parameter to infinity. To counter it, we propose entanglement-assisted quantum differential privacy (EA-QDP), a privacy framework that is native to quantum entanglement and remains valid against such attacks. We characterize exactly when a mechanism has a finite EA-QDP parameter, and show that the optimal parameter $\varepsilon^*_{\mathrm{EA}}$ of any quantum mechanism can be computed by a semidefinite programming problem (SDP). Building on this, we quantify the extra privacy leakage caused by entanglement and show that it can be bounded by choosing appropriate mechanisms, with the depolarizing channel being our recommended choice. Finally, we demonstrate both the attack and its countermeasure on simulated and physical quantum hardware, and the experimental results agree with our theoretical predictions.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.28135v1">Beyond Output Suppression: Mitigating Privacy Risks in LVLMs via Visual Intrinsic Privacy Erasure</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-11-19T03:35:57Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xiangkui Cao, Jie Zhang, Meina Kan, Shiguang Shan, Xilin Chen</p>
    <p><b>Summary:</b> Large vision-language models can extract personally identifiable information from images, making privacy protection essential for their deployment in perception-oriented tasks. Existing targeted fine-tuning and model-editing methods usually suppress sensitive answers by aligning the model toward safe responses. In this paper, we show that such protection can be illusory: although the fine-tuned model refuses to disclose private information under normal decoding, privacy leakage still occurs in sentence completion scenarios. This indicates that existing algorithms only change the model's output distribution, but the model still retains the ability to perceive private information. Private information therefore still remains inside the model. To address this problem, we propose Visual Intrinsic Privacy Erasure (VIPE), which targets privacy-related visual representations to weaken the model's ability to perceive sensitive information. VIPE constructs paired privacy-sensitive and privacy-masked images, uses their internal feature residuals to identify privacy-related visual components, and suppresses these components before they are perceived by the model. To preserve benign visual representations, the erasure objective projects feature differences onto a relaxed benign subspace and adaptively controls the erasure strength. VIPE compels the model to ignore the extraction of sensitive information in the visual representation space, thereby blocking the source of privacy leakage more fundamentally rather than merely altering the model's output distribution. Experiments on Qwen2.5-VL and LLaVA-OneVision show that VIPE substantially alleviates prefix-triggered privacy leakage while maintaining competitive utility on general visual-language benchmarks.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.25425v1">Instance-Optimal Moment Estimation in the Add-Remove Model of Differential Privacy</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-19T03:06:27Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Shokichi Takakura</p>
    <p><b>Summary:</b> In this paper, we study the problem of estimating empirical means, variances, and covariances under pure differential privacy in the add-remove model. While existing mechanisms achieve optimal worst-case error, they may not be optimal for individual datasets. To measure the performance of mechanisms on individual datasets, we introduce instance-dependent error metrics and prove sharp lower bounds on them. Then, we design mechanisms that achieve these lower bounds and demonstrate that they achieve asymptotically better utility compared to existing methods.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.25374v1">Efficient Privacy-Preserving High-Dimensional Approximate Nearest Neighbor Search</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B">
  <p><b>Published on:</b> 2026-11-19T02:13:01Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Lyu Xu, Guozhong Li, Qichen Wang</p>
    <p><b>Summary:</b> In the AI era, approximate nearest neighbor (ANN) search on vector databases is critical as it supports similarity retrieval over high-dimensional vectors, which is essential for many large language model (LLM) applications. To reduce costs and improve scalability, vector databases are often outsourced to cloud servers, raising privacy concerns for users whose query vectors contain sensitive information. In this work, we study the problem of asymmetric privacy-preserving ANN search, where the vector database is public but user queries must remain private from an untrusted cloud server. To solve this problem, we propose ObliSC, an efficient privacy-preserving search framework that protects query privacy against access-pattern leakage. ObliSC consists of (i) a search base that retrieves ANNs with a strong privacy guarantee of full obliviousness; and (ii) parallel optimization strategies that accelerate candidate retrieval and refinement while preserving full obliviousness and retrieval quality. Experiments on six standard ANN benchmarks show that ObliSC not only achieves efficiency and result quality competitive with baseline methods but also maintains a lightweight index compared with the evaluated privacy-preserving approaches.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.25063v1">Functional Estimation under Local Differential Privacy: General Lower Bounds and Applications to Entropy and Power Sums</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36">
  <p><b>Published on:</b> 2026-11-18T19:08:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yann Issartel</p>
    <p><b>Summary:</b> We study the estimation of functionals of discrete distributions under local differential privacy (LDP). Even for well-studied examples like Shannon entropy and power sums, the existing bounds left open how the minimax risk scales with the alphabet size, the sample size, and the privacy parameter. To understand these dependences, we establish two general minimax lower bounds for the broader class of additive functionals. The first lower bound links the difficulty of estimating a functional to how well it can be approximated by polynomials of a given degree. The second complements the first by capturing how sensitive the functional is to small changes in the underlying distribution. To illustrate the effectiveness of these two bounds, we apply them to the estimation of Shannon entropy and power sums. In both cases, they close the existing polynomial gaps and, perhaps surprisingly, show that simple plug-in type estimators already achieve the optimal polynomial rates.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.23551v1">Federated Differential Privacy with Batch Contamination</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36"> 
  <p><b>Published on:</b> 2026-11-17T21:59:00Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jason K. C. Ng, Thomas B. Berrett, Yi Yu</p>
    <p><b>Summary:</b> We study mean estimation under federated differential privacy (FDP) constraints and batch contamination, considering both Gaussian and heavy-tailed distributions. In the homogeneous setting, where sample sizes and privacy budgets are constant across servers, we show that the costs of privacy and contamination disentangle. Under a bounded $v$th moment condition, with $v \in (1, \infty)$, the cost of batch contamination is of order $(\varepsilon/n)^{2-2/v}\vee \varepsilon^2/n$, where $\varepsilon$ is the contamination level and $n$ is the per-batch sample size. This reveals a phase transition at $\varepsilon\asymp n^{1-v/2}$, for $v > 2$, which is the first of its kind in the literature. We develop a two-stage procedure that achieves the minimax rate up to poly-logarithmic factors. A key component is a private smoothed voting procedure tailored to the FDP setting that provides optimal sensitivity control. For heterogeneous batch sample sizes and privacy budgets, we introduce a batch partitioning framework that groups batches with comparable per-batch sample sizes and privacy budgets. Surprisingly, the minimax rate is determined, up to poly-logarithmic factors, by the most informative group of batches. Consequently, in some regimes, it is minimax optimal to use only an arbitrarily small proportion of the data set. Heterogeneity also introduces interactions between the costs of privacy and contamination, in contrast to their disentanglement in the homogeneous setting. For unknown contamination level, we propose an adaptive, near-minimax optimal Lepski-type extension for the heterogeneous Gaussian setting, designed specifically to prevent privacy leakage by ensuring no repeated use of data points.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.22223v1">GapLeak: When Privacy-Preserving LLM-based Web Agents Become a Privacy Risk</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-17T05:06:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Chaklam Cheong, Tiancong Cao, Qi Li, Zelin Zhang, Jianbing Ni, Rongxing Lu, Mohammad Zulkernine</p>
    <p><b>Summary:</b> Large Language Model (LLM)-based web agents rely on data minimization and least privilege to protect user privacy. We show that these principles are necessary but insufficient: they constrain authorized sources, but not higher-sensitivity sources that remain reachable. A website can request a field unavailable from authorized sources, creating an information gap. To complete the task, a goal-driven agent may escalate to reachable but unauthorized sources and disclose accumulated sensitive information. We formalize this vulnerability as GapLeak, where an adversary exploits a legitimate web form without prompt injection or other malicious instructions.
  We evaluate GapLeak on three web-agent frameworks and six LLMs from Anthropic, Google, and OpenAI across recruitment, e-commerce, travel, and healthcare. GapLeak induces an average unauthorized disclosure of approximately 37%. The information gap is the primary driver: eliminating it reduces disclosure by more than 50%. Existing instruction-level defenses based on least privilege partially mitigate the vulnerability but often reduce task success. We propose submission-time verification, which filters unauthorized content before form submission, eliminating over 96% of unauthorized disclosures while preserving task success.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.22200v1">MIRAGE: Motion Identity Reduction via Autoregressive Generative Encoding for Privacy-Preserving Skeleton-based Motion Data</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-11-17T04:39:03Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Thomas Carr, Xujun Che, Depeng Xu, Shuhan Yuan, Aidong Lu</p>
    <p><b>Summary:</b> Skeleton motion identifies people through body proportions and movement style, and skeleton streams are increasingly passed to third-party analytics that run action classifiers trained on raw data. A prior adversarial anonymizer adds a per-frame residual in the raw coordinate space but sees one frame at a time; motion retargeting needs a target skeleton and complete sequences, which rules out online use. We present MIRAGE, a target-free, causal anonymizer that adds an identity-reducing residual to each incoming frame in the raw coordinate space, computed by attention over past frames. One causal, optionally windowed mask governs every attention in a rotary-position encoder-decoder, and key/value caches let the trained function run frame by frame; on all 56,578 NTU 60 sequences, batched and streaming outputs differ by at most 7.2e-6 m. Reported results use an unbounded window, so per-stream state grows with stream length. We evaluate against a passive adversary that applies raw-trained identity models and an adaptive adversary that trains on the anonymizer's output, treating the adaptive adversary as the headline, on NTU RGB+D 60 over five generator seeds, alongside the per-frame residual anonymizer of Moon et al. trained identically. When consumers retrain on the released data, MIRAGE keeps 83.9% action recognition (raw 89.1%; Moon et al. 88.7%) while a retrained identity classifier reaches 43.4% re-identification (RI) over 40 subjects, against 69.4% for Moon et al. and 75.4% on raw data. The strongest adaptive attacker still reaches 49.3% (chance 2.5%), so MIRAGE reduces identity leakage; it does not anonymize. Against raw-trained (frozen) classifiers, MIRAGE lowers RI below the strongest retargeting baseline (10.36% vs. 22.09%), but frozen action recognition falls to 37.04% (vs. 75.82%), so at full residual scale it is not a drop-in replacement for raw input to existing frozen models.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.21955v1">SCAN: Site-Aware Collaborative Privacy-Preserving Adaptation of Vision-Language Models for Neurological Disease Classification</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> 
  <p><b>Published on:</b> 2026-11-16T22:36:53Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Nikhil J. Dhinagar, Rishab Pendam, Harmony S. Cen, Sophia I. Thomopoulos, John P. John, Mahir H. Khan, Sook-Lei Liew, Erik Kaestner, Carrie McDonald, Paul M. Thompson</p>
    <p><b>Summary:</b> Worldwide neuroimaging data could strengthen diagnostic foundation models, but privacy rules often prevent centralizing brain MRI scans. We present SCAN, a site-aware collaborative adaptation framework for Neurological Disease Classification that lets new sites adapt a 3D medical vision-language model (VLM) without retraining or sharing patient scans. Each site keeps exact class prototypes for local prediction and can share privacy-protected class summaries: norm-bounded sums and counts perturbed once with calibrated noise. Using 7,641 scans from 67 sites across 12 countries, covering Alzheimer's disease (AD), stroke, epilepsy and controls, we assess local adaptation, cross-site benefits, and effects on existing sites. At seven unseen sites, the frozen VLM's zero-shot AUCs were 0.833-0.945 for AD and stroke. Training-free local prototypes improved epilepsy AUC at three sites from 0.598/0.625/0.508 to 0.684/0.729/0.762 and AD AUC at one site from 0.833 to 0.863, nearly matching a classifier trained at each site (mean AUC 0.757 vs. 0.759). With differential privacy ($ε$ = 4), new sites contributed without materially reducing accuracy at existing sites (AUC change $\leq$0.2%), although gains from sharing were limited, and membership attacks performed near chance. SCAN offers hospitals a worldwide framework to adapt and share brain MRI VLMs without exchanging scans or retraining.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.21923v1">Wrong Input, Wrong Threshold: Re-evaluating Adversarial Facial Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-11-16T21:37:45Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tunahan Parlayıcı, Erchan Aptoula, Yücel Saygın</p>
    <p><b>Summary:</b> Published face-privacy methods report protection above 90% against black-box recognition models. That number comes from an evaluation protocol with two independent defects, reported in a measure that cannot size either one. The input is wrong: methods published since 2022 feed the network the whole photograph, or a detector's box, where deployed systems detect, align to a landmark template and crop. Re-scoring the same files through a realistic front end costs a standard transfer attack 56% of its dodging protection and a budget-allocating attack 7%, with no image regenerated. The measure is wrong: that loss is a difference of success rates, so it saturates, moving by 8.2x over a budget sweep while the effect beneath it moves by 1.34x. We therefore report the paired cosine shift, in which both thresholds cancel algebraically, so the input defect holds without committing to a calibration. Measured that way it is 2.2x and 10.7x larger on three unseen recognizers, and at matched budget it reverses the L-infinity transfer ranking: the one surveyed method that aligns at evaluation gains 0.18 where MI-FGSM loses 0.05. The cause is a resampling mismatch, not perturbation lost outside the crop; optimising through a differentiable alignment operator largely removes it, adding +24 to +58 points on unseen recognizers and a commercial system, with a residual on one of them. The thresholds are wrong: the four constants inherited since 2021 hold the false-accept rate near its nominal 1% on aligned crops but admit 2.3-5.4% on whole images, with an opposite-signed bias across dodging and impersonation, the two tasks reported side by side. Differentiable alignment and gallery scoring are not new: the first generation of this literature used both, and we show what dropping them cost.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.21590v1">The Provenance-Privacy Paradox: Can Private Cloud Compute (PCC) Prove That Apple Reference Images Are Not Used for Learning?</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-16T18:56:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mohammad I. Husain, Viet Nguyen</p>
    <p><b>Summary:</b> Apple Reference Image (ARI) combines camera-sensor signatures, Secure Enclave attestation (SEP), cryptographic timestamp bounds, Private Cloud Compute (PCC), and a final post-quantum signature to establish photographic provenance. PCC is central to this process because it validates the secure digital negative and develops authenticated raw sensor measurements into a reference JPEG. Although the secure digital negative is encrypted during transmission, the authorized PCC workload must process the raw pixels in plaintext. This requirement creates a provenance-privacy paradox: cloud processing strengthens the provenance guarantee while giving an Apple-authorized, machine-learning-capable workload access to valuable, hardware-authenticated raw imagery. We argue that workload attestation and transparency-log inclusion verify software identity and authorization but do not, by themselves, prove that an authorized workload cannot learn from or retain information derived from the photograph.
  We implement this counterexample in a Python- and Docker-based experimental testbed that models relevant ARI and PCC functions. Across 27 public-domain photographs, a baseline workload and a learning-enabled workload both passed the same verification checks and returned byte-for-byte identical JPEGs. However, the learning-enabled workload retained a first-layer gradient of approximately 48 KB from which its 64 x 64 input was reconstructed with a maximum absolute per-pixel error of 6 x 10^-8. The additional processing overhead was small relative to image decoding and processing. These results do not demonstrate that Apple currently trains on ARI photographs or reproduce production PCC, but identify non-learning and non-retention as independently verifiable assurance requirements.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.21494v1">Location Privacy for ISAC Systems: Rate, Sensing, and Privacy Tradeoff</a></h3>
  
  <p><b>Published on:</b> 2026-11-16T17:59:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Umair Ali Khan, Lester Ho, Holger Claussen, Mark F. Flanagan, Chinmoy Kundu</p>
    <p><b>Summary:</b> In this paper, we design a beamformer for transmitter location privacy in an integrated sensing and communication (ISAC) system, where the transmitter communicates with a receiver while sensing a point target. We adopt the direction-of-arrival obfuscation power ratio (DoA-OPR), the ratio of the received power in a prescribed fake direction to that in the actual direction, as the location privacy metric. To design the beamformer, we formulate an achievable rate maximization problem subject to constraints on total transmit power, target sensing, location privacy, and the number of data streams. The resulting problem is nonconvex and is addressed through an eigenmode-selection and power-allocation framework. To reduce the computational complexity of the solution, we develop strategies that eliminate infeasible candidate solutions. Furthermore, we propose a fake angle selection technique in which the transmit power for target sensing aids location privacy. Numerical results illustrate the achievable rate-sensing-privacy tradeoff and show that the proposed fake angle selection technique performs better than the random fake angle selection technique.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.21694v1">TIBECG: Temporal Information Bottleneck for Lead-Specific Demographic Privacy in ECG Waveform Release</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> 
  <p><b>Published on:</b> 2026-11-16T11:24:17Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tsai-Min Chen, Jun Seita</p>
    <p><b>Summary:</b> Transmitting an electrocardiogram (ECG) waveform can expose demographic information beyond an intended diagnostic task. We evaluate TIBECG, an architectural temporal information bottleneck, on individual leads extracted from hospital twelve-lead recordings. A 2,302,337-parameter processor varies its latent length while retaining the same nine-score consistency objective, without age or sex labels in protector fitting. Across 6,386 recordings, ten folds, 12 leads and 21 lengths, retrospective selections retained at least 95% of each lead's clean macro-F1. Their weaker age/sex interval gain exceeded the best eligible conventional transformation on all leads, by a median 22.08 percentage points. The implemented sampling-rate comparison shows that direct downsampling usually suppresses demographic inference more strongly but at a larger loss of diagnostic utility, whereas TIBECG favors utility preservation. Selection stability also varies by lead. Lower latent Kullback-Leibler (KL) divergence does not reliably rank residual sex leakage at a fixed length. These findings support lead-specific evaluation of waveform processing, not validated consumer deployment or expert-readable reconstruction. When the waveform-input diagnostic classifier is hosted as part of a proprietary cloud service rather than deployed on the device, waveform transmission is required to obtain its scores.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.20389v1">Where the Evidence Lives: Measuring Privacy and Diagnosability of Exported AI-Agent Traces</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-11-16T01:34:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Chang Xu, Hao Wang, Gedi Zhou, Junyuan Tan</p>
    <p><b>Summary:</b> Execution traces help diagnose AI-agent failures, but sharing them can expose customer identities. For example, detecting that an agent handled the wrong customer's records requires knowing whether the records belong to the requested customer, but not necessarily knowing who that customer is. Our executable benchmark measures what a trace export reveals and whether a proposed repair restores the correct output in synthetic multi-tenant workflows. Conventional redaction can remove evidence needed for repair while leaving encoded identifiers recoverable. Two exports preserve ownership comparisons by reporting the match as a comparison fact or by using pseudonyms consistent within each execution. Both preserve the original diagnostic program's repairs. The tested identifier matchers identify no requested customer from either export. An independently written program produces correct outputs on 39 of 42 faulty cases with comparison facts and on all 42 with execution-scoped pseudonyms. Row counts still expose identities. With prior knowledge of customers' row counts, an attacker uniquely identifies the requested customer in 97 of 240 executions under each of the 15 export policies. Removing selected counters from the comparison-fact export stops this attack and preserves the original program's repairs. The benchmark lets engineers test what their diagnostic program can repair and what an attacker can still infer from the same export.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2611.20223v1">Understanding Users' Security, Privacy, and Trust Concerns in Healthcare AI Systems</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-11-15T19:43:10Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tushar Nayan, Mohammed Al Duniawi, Song Fang, Aokun Chen, Arjun Arunasalam, Ruimin Sun</p>
    <p><b>Summary:</b> Artificial intelligence is increasingly integrated into healthcare systems, from clinical information retrieval to workflow automation and decision support, which introduces new security, privacy, and trust risks with direct implications for patient care. While prior work has examined these risks from technical and regulatory perspectives, less is known about how these risks are naturally discussed in online communities. To address this gap, we conduct a large-scale analysis of 14 medical communities on Reddit and extract 6,514 relevant posts. Through systematic qualitative coding and LLM-assisted classification, we investigate concerns expressed in healthcare AI discussions, their prevalence, and how they evolve over time. Our analysis reveals that users perceive healthcare AI as expanding traditional healthcare trust boundaries and attack surfaces through integrations with electronic health records, third-party services, cloud platforms, and automated clinical workflows. Posts express concerns about over-privileged access to sensitive records, opaque data flows, unauthorized secondary use, and unsafe automation can amplify the consequences of errors and misuse. We identify four attitudes toward these risks: exploring questions of accountability and harm, cautiously accepting AI with stronger safeguards, skepticism about system trustworthiness, and resignation to growing data exposure and automation. Longitudinal analysis shows that SP&T discussions have increased significantly, with shifts coinciding with major healthcare AI deployments, privacy incidents, and regulatory developments. These findings illuminate changing trust relationships and data-governance challenges, informing the design and governance of safer, more transparent, and accountable healthcare AI systems.</p>
  </details>
</div>

