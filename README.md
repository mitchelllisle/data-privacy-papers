
<h2>2026-12</h2>

<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.35274v1">Federated Multi-Relational Data Synthesis with Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-21T17:22:51Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Gauri Pradhan, Antti Koskela, Tejas Kulkarni</p>
    <p><b>Summary:</b> Traditional differentially private data synthesis algorithms predominantly assume centralized access to the protected data. This assumption overlooks the practical setting in which data is horizontally partitioned across multiple clients. If clients synthesize their data independently, combining their synthetic datasets may yield a biased estimate of the global data distribution. Existing private data synthesis algorithms for the federated setting focus on single-relation databases. In practice, databases usually contain multiple relations, and analyses of these databases depend on the re-lationships between records across relations. In this paper, we adapt PrivPetal, a state-of-the-art algorithm for differ- entially private relational data synthesis, to the federated setting. We propose two variants, both of which keep source records at the clients. In the trusted-server setting, the server receives exact client summaries and adds noise to their sum. In the honest-but-curious server setting, the server follows the protocol but may use the messages it receives to infer information about individual groups. Each client therefore adds noise before transmission to protect each parent and its dependent records. We evaluate both variants on California census, Instacart, and AirBnB database, using centralized PrivPetal as a baseline for within-relation fidelity and the accuracy of aggregate queries across linked relations. On California census, both variants achieve a median relative query error of at most $2\times$ that of centralized PrivPetal across all privacy budgets.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.35017v1">MotionLeak: Assessing Motion-Based Privacy Leakage in the Age of Multimodal Large Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-21T15:27:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Haojie Wu, Tianshuo Cong</p>
    <p><b>Summary:</b> In daily life, humans inevitably leak physical motion cues, such as hand movements while writing, finger shifts while typing, and lip articulation while speaking. Although specialized attack models have long proved these unavoidable side channels exploitable, they now enter a new paradigm driven by general-purpose multimodal large language models (MLLMs) with rapidly emerging intelligence and video-analysis capabilities. This naturally raises an urgent question: given only an ordinary video clip and a plain prompt, can an off-the-shelf MLLM now reconstruct concealed text in a zero-shot manner? To systematically expose this emerging threat, we introduce MotionLeak, the first auditing framework for MLLM motion side-channel leakage. We recorded five people writing, typing, and speaking aloud a set of 20 messages in Chinese, English, or both. For each message, we held the person and wording fixed across tasks while varying the available visual and acoustic cues. We evaluated GPT-6.3-Astra, Qwen3-Omni, and Ming-Lite-Omni-1.5 on 20 messages across 12 observation conditions. For handwriting, Qwen and Ming recovered messages verbatim only when the writing was legible. Even with the page and pen tip hidden, GPT-6.3-Astra transcribed 15 of 20 messages exactly from silent video of the writer's hand and pen barrel. For typing, only GPT-6.3-Astra recovered complete messages. It transcribed 10 of 20 exactly from recordings made 2-3 meters away with the typist's hands visible, the keystrokes audible, and the screen out of view. For silent speech, none of the three models recovered a complete message, even from close-ups of the speaker's lips. We recommend shielding hand and pen movements from view and minimizing keystroke noise when writing or typing sensitive information, whether in public or on a video call.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34805v1">FraudZero: Taxonomy-Guided Privacy-Preserving Aggregation for Cross-Institution Fraud Reporting</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-21T13:47:40Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> William J. Buchanan, Jamie Gilchrist, Nanik Ramchandani</p>
    <p><b>Summary:</b> Financial institutions hold detailed fraud records but face privacy and commercial constraints when sharing them. We present FraudZero, an application architecture that combines shared fraud-category definitions with verifiable distributed aggregation functions (VDAFs) for cross-institution statistical reporting. Institutions locally encode predefined fraud measurements and submit secret-shared inputs to independently operated aggregators; an authorised collector reconstructs only the aggregate result. The prototype uses Prio3 with three aggregators and supports bounded sums and Boolean counts. We evaluate workloads of 10--10,000 synthetic inputs and distinguish per-input cryptographic costs from the sequential-submission overhead of the benchmark harness. At 10,000 inputs, measured end-to-end throughput is 17.1 inputs/s for sum and 10.0 inputs/s for count under this sequential harness; these results are not estimates of concurrent production capacity. The contribution is a domain-specific reporting architecture and a distributed implementation study, not a new VDAF construction. We identify limitations concerning taxonomy consistency, small-cohort inference, reporting truthfulness, and the absence of realistic multi-category and concurrent-deployment experiments.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34639v1">Protection on Whose Terms? Participatory Enactment and Co-Design for Security, Safety, and Privacy in Romantic AI</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-21T12:17:29Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Rongjun Ma, Shijing He, Xue Xiao, Adam Jenkins, Xiao Zhan, Jose Such</p>
    <p><b>Summary:</b> Romantic AI users are often stigmatized as lonely or vulnerable, and positioned as subjects to be managed through top-down security, safety, and privacy (SSP) interventions. Yet users also seek safer environments on their own terms. What, then, does protection look like from their perspective? We conducted four participatory workshops with 16 romantic AI users, combining enactment and co-design. Our findings show that welcoming AI initiative does not imply consent to all AI behaviors; externally imposed protection can become relational harm; users seek agency in shaping protection; and protection requires coordination and mutual constraint across actors. We synthesize participants' proposals into six design directions, including designing for relational continuity, differentiating safeguards by age and context, giving users meaningful control over data, and making platforms reachable and accountable. We discuss implications of user-informed SSP and participatory approaches to romantic AI protection.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34609v1">Pure privacy for structured problems in polynomial time</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36"> 
  <p><b>Published on:</b> 2026-12-21T11:58:22Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hongjie Chen, Deepak Narayanan Sridharan, David Steurer</p>
    <p><b>Summary:</b> We study pure differentially private (DP) estimation and optimization problems with low-rank or sparse structure. Information-theoretically, the privacy cost of these problems scales with the small intrinsic dimension of the underlying structure. Existing algorithms face a tension: higher-dimensional convex relaxations enable efficient computation but incur privacy costs scaling with the larger ambient dimension, whereas working directly in the intrinsic dimension loses convexity. We resolve this tension with polynomial-time algorithms whose privacy cost scales with the intrinsic dimension, obtaining the following results.
  (1) For the two-community stochastic block model, we achieve $\varepsilon$-edge-DP weak recovery for every fixed $\varepsilon>0$ above the Kesten-Stigum threshold, and strong recovery when the signal-to-noise ratio diverges.
  (2) For MaxCut on $m$-edge graphs of $τ$-threshold rank at most $r$, we achieve additive error $O(τm)$ under $\varepsilon$-edge-DP in time $n^{O(r/τ^2)}$ when the average degree $d$ satisfies $\varepsilon d\geΩ(r/τ^3)$.
  (3) For estimating a $k$-sparse Gaussian mean of norm at most $R$, we achieve error $α$ under $\varepsilon$-DP with $\widetilde{O}(k^2/α^2+k/(α\varepsilon)+k\log R/\varepsilon)$ samples.
  (4) For list-decodable mean estimation in $\mathbb{R}^d$ with inlier fraction $α<1/2$ and mean norm at most $R$, we output $O(1/α)$ candidates under $\varepsilon$-DP with optimal error using $\widetilde{O}(d/α+d\log R/(\varepsilonα^5))$ samples for bounded covariance.
  The key ingredient behind all our results is a sketch-and-decode framework that runs the exponential mechanism over low-dimensional linear sketches of a convex relaxation and applies a public decoder using restricted isometry. It also recovers optimal pure-DP guarantees for query release, including two-way marginals.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34531v1">Best-of-Both-Worlds Bandits under Global Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-12-21T11:06:56Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Keqin Chen, Yulian Wu, Canzhe Zhao, Vincent Y. F. Tan</p>
    <p><b>Summary:</b> Best-of-both-worlds bandit algorithms exploit stochastic losses while retaining worst-case guarantees against adversarial losses, without knowing the environment in advance. Achieving this adaptivity under differential privacy requires balancing efficient learning and adversarial robustness within a fixed privacy budget. We introduce Private Detect-and-Switch (PrivDaS), which extends the detect-and-switch approach of Bubeck and Slivkins (COLT 2012) to private bandit learning. PrivDaS combines private successive elimination with tests for consistency with stochastic losses, continues to sample and monitor eliminated arms, and switches to a private adversarial algorithm when a test fails. Our construction controls the privacy cost across elimination, monitoring, and switching. For $K$ arms over $T$ rounds, PrivDaS satisfies pure global $ε$-differential privacy and has expected regret \[ O\bigg((\log^2 T)\sqrt{\frac{KT}ε}+\frac{1}ε\bigg) \quad\text{and}\quad O\bigg( \sum_{i:Δ_i>0} \frac{(\log T)\bigl(1+\log(1/Δ_i)\bigr)} {\min\{Δ_i,ε\}} \bigg) \] against oblivious adversaries and in stochastic environments, respectively, where $ε$ is the privacy parameter and $Δ_i$ is the suboptimality gap of arm $i$. These bounds recover, up to additional logarithmic factors in the inverse gaps and the horizon, the gap-dependent stochastic guarantee of Azize and Basu (NeurIPS 2022) and the adversarial guarantee of Asi, Raman, and Talwar (ICML 2025), previously obtained by algorithms designed separately for the two environments. To our knowledge, PrivDaS is the first bandit algorithm to achieve best-of-both-worlds regret guarantees under global differential privacy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34285v1">Exact Asymptotic Efficiency under Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36">
  <p><b>Published on:</b> 2026-12-21T08:33:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> T. Tony Cai, Yicheng Li</p>
    <p><b>Summary:</b> Differential privacy changes both how precisely a population quantity can be estimated and which statistic is best to release. We determine exact local asymptotic minimax constants for differentiable targets in regular, fixed-dimensional models under quadratic loss and pure or approximate central differential privacy with vanishing privacy parameters.
  We derive a limiting privacy profile that compares release laws even for perturbations outside the sampling model. When privacy dominates, the exact scalar constant over all private estimators is the squared total variation modulus times an explicit optimal noise variance. The same modulus determines the minimum sensitivity for matching the target to first order, and the corresponding noisy average attains the bound. At a fixed privacy scale, the leading constant can vary with the balance between the multiplicative and additive privacy terms.
  When sampling and privacy errors are comparable, we characterize the exact constant through Gaussian count experiments. Privacy-preserving reconstruction from cell labels transfers the count lower bound to all private estimators, and calibrated count releases attain it. We recover the Fisher information bound when sampling dominates and give closed forms for bounded means, categorical contrasts, and joint stratified binary rates.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.34091v1">Understanding Differential Privacy Guarantees in Split Vertical Federated Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-21T06:03:21Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Maxime Cacace-Soret, Takao Murakami, Isao Echizen</p>
    <p><b>Summary:</b> Vertical federated learning (VFL) enables parties holding different features about the same users to train a joint model by exchanging intermediate results rather than their raw data. In this setting, differential privacy (DP) can limit the information disclosed through these exchanges. However, in VFL, data held by different parties may be statistically dependent. These dependencies can persist after encoding, allowing an attacker to infer private data from representations released by other parties, particularly when protection levels are heterogeneous. We demonstrate this risk through a reconstruction attack, which motivates a closer examination of privacy guarantees in VFL. To clarify their scope, we develop a framework for formalizing privacy guarantees across common VFL settings. We introduce a unified framework of adjacency relations in VFL, covering different protection granularities and types of changes, including settings with partially observed users. Building on this framework, we study noise calibration for VFL protocols that release intermediate embeddings. Our analysis of linear releases then reveals that the cost of differential privacy strongly depends on how representations are combined: at a fixed privacy budget, the required noise can exhibit sublinear to linear growth with the number of protected fragments. Experiments on tabular and image datasets confirm these predicted calibration gaps, providing a common basis for analyzing the scope and cost of DP guarantees across embedding-based VFL protocols. We also examine existing split-VFL mechanisms and compare their utility under matched user-level embedding privacy budgets.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.33000v1">The Price of Privacy over Gaussian Multiple-Access Channels</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-12-20T08:11:38Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Or Elimelech, Asaf Cohen</p>
    <p><b>Summary:</b> Two databases that store the same library can transmit a requested file coherently when both know its index. Can they retain the full rate while hiding the index from each database? We study one-round private information retrieval over a real Gaussian multiple-access channel with unit gains and equal power constraints. We prove that privacy strictly reduces the retrieval capacity for every positive power and every library of at least two independent files. The proof gives the receiver a noisy copy of one transmission. Privacy limits how much this copy can reveal about the requested file, while subtracting it from the channel output removes one transmitter. We optimize the variance of the genie noise and its covariance with the channel noise and derive a simpler closed-form bound that is asymptotically optimal within this family at high power. Together with an existing lattice scheme, the converse shows that the loss converges to one bit per real channel use as the number of files and the signal-to-noise ratio jointly tend to infinity.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.32968v1">DiTCloak: Protecting Facial Privacy Against Personalized Text-to-Image Diffusion Transformers via Unlearnable Examples</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-20T07:32:30Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xianlong Wang, Shijia Zhou, Zeyu Ye, Hangtao Zhang, Li Zeng, Ziqi Zhou, Leo Yu Zhang, Xiaohua Jia</p>
    <p><b>Summary:</b> Diffusion Transformers (DiTs) increasingly serve as denoising backbones for modern text-to-image (T2I) models. Their adoption in subject personalization, however, enables publicly shared portraits to be learned and reproduced without permission. Unlearnable examples (UEs) seek to mitigate this by applying concealed perturbations before image release. Yet prior approaches largely inherit objectives developed for U-Net architectures, leaving Transformer block designs in DiTs largely unexplored. Accordingly, we present DiTCloak, which optimizes perturbations at both the latent diffusion and DiT structural levels. At the latent diffusion level, we study how guidance interacts across VAE encoding and diffusion prediction, revealing that guiding both toward a shared target pattern is more effective, thereby motivating our target-guided dual alignment objective. At the DiT structural level, token relation anchoring reshapes inter-token dependencies according to the target pattern, limiting the learning of subject-specific local structure. Meanwhile, we disrupt multi-head attention within Transformer blocks to impair visual information aggregation in DiTs, forming the multi-head attention reorientation objective. Together, these objectives are optimized by alternating surrogate adaptation with projected gradient descent (PGD). Experiments on CelebA-HQ and VGGFace2 across diverse personalization schemes and DiT architectures demonstrate that DiTCloak outperforms nine state-of-the-art defenses in protection performance.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.32707v1">When Privacy Controls Do Not Control: Measuring Observable Gaps Between Interface Choice and Technical Effect</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-20T01:25:50Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Haoze Guo, Ziqi Wei</p>
    <p><b>Summary:</b> Privacy interfaces are often evaluated by whether users can find, understand, and activate controls. Yet usable controls may still fail to produce client-visible effects consistent with the privacy boundary they communicate. We introduce privacy-control enforceability, a measurement concept for evaluating whether activating a privacy control changes observable system behavior. We operationalize it through a before/after/revisit audit connecting interaction events to network requests, client-side state, identifier persistence, timing, and revisit continuity. In a Tranco-seeded audit, only 15.1% of 4,861 successfully evaluated controls show full observable enforcement, while 64.6% show partial enforcement. We analyze unresolved controls separately rather than treating them as cases of non-enforcement. We also identify recurring interface--effect breakdowns including pre-choice activity, delayed enforcement, partial subsystem coverage, residual state persistence, and revisit continuity. These findings motivate evaluating privacy controls as accountable interaction points whose client-visible effects should be observable, timely, and verifiable.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.32043v1">Privacy Has Memory: Cross-Step Numerical State Leakage in Mixed-Precision Differentially Private Training</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-19T07:41:32Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Daniel Commey</p>
    <p><b>Summary:</b> Differentially private stochastic gradient descent (DP-SGD) bounds single-record influence by clipping per-example gradients to an $\ell_2$ norm threshold $C$ and adding Gaussian noise. Low-precision recipes for FP8, Blackwell NVFP4, and FP16 can keep unclipped, un-noised statistics outside the accounted transcript, such as delayed absolute-maximum (amax) ring buffers and dynamic loss scales, or share one per-tensor scale across a minibatch. A single step-0 record alters scaling on benign batches for up to $H_{\mathrm{buf}}$ future steps, bypassing clipping and defeating per-step Poisson subsampling amplification. We prove an exact Gaussian privacy profile for frozen transcripts and a constructive $Ω(\sqrt{H_{\mathrm{buf}}})$ lower bound, analyze shared-trigger subsampling, and give sufficient isolation conditions. On an NVIDIA RTX PRO 5000 Blackwell GPU, linear-layer witnesses yield hidden separation $R_{\mathrm{hidden}}/C = 2.773 \pm 0.135$ (FP8 delayed, $H_{\mathrm{buf}}=128$; $7.842 \pm 0.598$ at $1024$) and $6.416 \pm 0.313$ (NVFP4 delayed, $128$; $9.138 \pm 0.439$ at $256$, inflating subsampled $\varepsilon$ at $q=0.01$ by $602.5\times$). On 28-layer Qwen2.5-7B-Instruct, replacing one ordinary WikiText-2 record breaks the $2C$ bound at $H_{\mathrm{buf}}=32$ through $96=3H_{\mathrm{buf}}$ steps ($5.837$ FP8, $12.700$ NVFP4; $6.128$ and $13.619$ on MedMCQA). Under adaptive DP-SGD at nominal replace-one $\varepsilon=3.0$, white-box LLR auditing reaches ROC-AUC $0.744$ (FP8) and $0.820$ (NVFP4), and $0.922$ ($p=4.28\times 10^{-11}$) vs. $0.477$ null with shared $θ_1$. Stateless per-row FP8 (RowWise) measures $0.000$ leakage across all audits while matching or exceeding delayed FP8 in MedMCQA perplexity ($10.150$ vs. $10.230$ at nominal $\varepsilon=8$) and throughput ($3,179.0$ vs. $3,120.7$ tok/s).</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.31537v1">Privacy-First Multi-Agent AI Powered Virtual Counselor for SBIRT: Integrating Large Avatar Models with Zero-Retention Architectures</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-18T19:26:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ruiheng Yu, James H. Bray, Yunqi Liu, Xinyu Qin, Lu Wang</p>
    <p><b>Summary:</b> The Screening, Brief Intervention, and Referral to Treatment (SBIRT) framework is critical for early detection of substance use problems, yet its clinical adoption is impeded by resource constraints and patient reluctance to disclose sen- sitive behaviors. While Large Language Models (LLMs) offer conversational capabilities, their clinical deployment is limited by unreliable protocol adherence and privacy concerns. We introduce a Privacy-First Multi-Agent Virtual Counselor that operationalizes SBIRT by treating LLMs as protocol-driven generators governed by an explicit state machine, rather than autonomous decision-makers. Our blackboard-based architecture orchestrates specialized agents for screening such as AUDIT (Alcohol Use Disorders Identification Tests) and DAST (Drug Abuse Screening Test), motivational interviewing, and crisis response, achieving 97.2% protocol accuracy and 98.8% crisis detection recall on 500 simulated profiles. We address data se- curity through a Hybrid Privacy Architecture combining server- side zero-retention design (RAM-only processing, no persistent storage on our infrastructure) with optional client-side encrypted state, supported by an explicit threat model and auditable en- gineering controls. To support therapeutic alliance, we integrate a Large Avatar Model providing synchronized non-verbal cues as a presentation layer. This work demonstrates an auditable architectural approach to protocol-constrained behavioral health interaction; clinical efficacy is reserved for future human-subjects studies.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.31206v1">LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-18T17:39:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar, Rakibul Hasan</p>
    <p><b>Summary:</b> Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand if their privacy assessments vary when the data subject is their owner versus other people, and what contextual factors may explain such variations. In this work, we investigate whether LLMs make different privacy decisions for IDP and non-IDP scenarios, how contextual factors influence these decisions, and whether persona prompting can align LLM agents' decisions with their principals' preferences. We developed 1620 vignettes depicting real world data-sharing scenarios, with matched pairs for IDP and non-IDP conditions, and by systematically varying contextual factors. On this set, we evaluated four open-weight, instruction-tuned LLMs; experimental conditions included the baseline and four personas representing different attitudes towards others privacy. We find that LLMs are generally privacy conservative, and they exhibit nuanced understanding of contextual factors as demonstrated by comprehensive analysis of how those factors and their interactions affect LLM decisions. These findings shed light on LLMs decision-making process, and how to change that through personas to match the privacy preferences of their users.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.31129v1">When Privacy Notices Matter: Investigating the Impact of Timing and Frequency on the Salience of iOS App Privacy Notices</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-18T16:45:13Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jialiang Yan, Guher Gorgun, Kyle Tilbury, Bailey Kacsmar</p>
    <p><b>Summary:</b> In recent years, the mobile app privacy landscape has evolved, with companies, specifically Apple and Google, including privacy nutrition labels in their app stores. However, one critical factor that influences the efficacy of privacy notices, the timing of their display, remains underexplored in this new context. Because privacy labels are now always shown in the app store, any additional notice also increases how often users see it. Timing can therefore no longer be studied separately from frequency. Hence, we advance the understanding of timing and frequency in regards to privacy labels by conducting a between-subjects online simulation study (N = 283) with iPhone users in the United States. We used a high-fidelity animated and interactive web app that renders the full iOS app installation-to-usage journey. Participants first experienced one of nine timing conditions in our web app and then were asked to recall the information provided in the privacy notices they were shown. Based on our results, app stores and developers should provide privacy nutrition labels in the app before users engage with the app's primary functionality, as this timing was the most promising among the timings we tested. Further, our qualitative analysis indicates that privacy notices should be shown more than once but no more than twice, since a single display instance is easily missed or ignored, while more than two instances can annoy and frustrate users. By contributing to the current body of work on improving privacy nutrition labels, our findings help app stores and developers design more salient privacy notices.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30856v1">Privacy Analysis of Smart Security Cameras on Android and iOS Platforms</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-18T14:30:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Scott Harper, Ehsan Toreini, Maryam Mehrnezhad</p>
    <p><b>Summary:</b> We analyse popular smart security cameras and hubs to see how they handle user data, using Android vs iOS. We find variances in how permissions are handled and the number of third parties communicated with. We discuss the need for stronger enforcement of privacy-preserving design practices across platforms to protect users.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30694v1">Adaptive Data Analysis Beyond the Privacy Barrier</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B">
  <p><b>Published on:</b> 2026-12-18T13:14:30Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Florian E. Dorner, Moritz Hardt</p>
    <p><b>Summary:</b> Researchers reuse datasets extensively, leading to the problem of adaptive data analysis: subsequent interactions with the data depend on earlier ones. This feedback loop invalidates classical statistical guarantees. A powerful connection with differential privacy brings provable guarantees to adaptive data analysis through noise addition. However, these methods necessarily introduce error that scales polynomially with the number of queries, a consequence of lower bounds for differential privacy. This privacy barrier is where progress in adaptive data analysis has been stuck for years. In this work, we prove new guarantees for adaptive data analysis that, in certain regimes, match non-adaptive lower bounds up to polylogarithmic factors. In the benchmark setting of Blum and Hardt, the goal is to estimate the risk of the best model in an adaptively chosen sequence of $k$ models. For $n$ test points, we give a deterministic algorithm with error $O(\log^{3/2}(n)\sqrt{\log(kn)/n})$, matching the non-adaptive lower bound up to polylogarithmic factors. By a reduction, this yields an algorithm that answers $\tildeΩ(\sqrt{n})$ queries in the general adaptive data analysis setting with $\tilde O(1/\sqrt{n})$ error. This result is counterintuitive for two reasons: First, it is a deterministic algorithm, in contrast with all existing strong guarantees for the adaptive setting, which use randomization. Second, it matches the statistical error rate for a single query at $\tildeΩ(\sqrt{n})$ queries. Unlike existing methods, our approach sidesteps lower bounds by not requiring accuracy on the full sample: It splits the sample into logarithmically many blocks and only one of them needs to accurately estimate population risk, while the other blocks absorb adaptivity.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30440v1">Parallel Composition of Quantum Differential Privacy: The Role of Measurement Restrictions</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-12-18T10:10:53Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ji Guan, Yecheng Qin</p>
    <p><b>Summary:</b> Parallel composition is a basic principle of classical differential privacy: mechanisms acting on disjoint parts of a dataset admit a joint guarantee that is exactly as strong as the weakest component. For quantum channels, independently acting components may receive entangled inputs, and their outputs may be read by collective measurements, so whether the classical maximum rule survives is not clear. We study this question under Aaronson and Rothblum's local-operation notion of neighboring states, a natural quantum extension of classical single-record adjacency, and use the full privacy profile, which captures pure and approximate quantum differential privacy at once. When the changed input register is a qubit, we characterize the profile exactly through semidefinite programs on two-dimensional subspaces of the unchanged registers, with dual certificates that verify privacy without searching over inputs. We prove that the entire profile obeys the maximum rule against product, LOCC, separable, and PPT measurements for arbitrary entangled inputs and with no privacy assumption. In particular, the composite is exactly as pure-private as its least private component. Against unrestricted global measurements, the rule fails even for two copies of the depolarizing channel with parameter $1/5$. We bound the loss by an explicit factor determined by the pure-privacy factors of the unchanged channels, and recover the maximum rule whenever these factors are at most $2$, which for depolarizing channels is exactly the entanglement-breaking regime $p\geq2/3$. At $\varepsilon=0$, the privacy profile is the dual of a quantum transport norm on states. We compute this dual via four-dimensional semidefinite programs, and the norm contracts under every tensor product of qubit channels by a coefficient we determine exactly, which sharpens a recent condition for noisy circuits to forget their input.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30363v1">EAGLE: Scalable Privacy-Preserving Graph-based Anomaly Detection with Practical Cross-silo Partitioning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-18T09:19:09Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Chenang Li, Yu Zheng, Tianyi Liu, Yupeng Zhang, Zhou Li</p>
    <p><b>Summary:</b> Graph-based anomaly detection (GAD) is critical for high-stake applications like financial fraud detection and network intrusion detection. However, the graph data involved often contains sensitive relational patterns (e.g., transaction networks, communication topologies) that risk exposing private interactions when processed by conventional detection systems. To address the privacy concerns in GAD applications, we introduce EAGLE, an end-to-end framework for privacy preserving GAD computations using secure multiparty computations (MPC). EAGLE provides a PyTorch-style user-friendly front-end to implement various GAD computations. Various MPC protocols are encapsulated under the front-end, with optimizations and generalizations based on data partitioning in GAD applications to reduce the overhead. GPU acceleration is further utilized to improve the performance of EAGLE.
  Thorough experimental evaluations show that EAGLE can efficiently support multiple GAD tasks, including both the training and the inference of node classifications and edge classifications on different settings of partitioning. To train a graph convolutional network (GCN) for node classifications on a large graph with 12K nodes and 520K edges, EAGLE only takes more than one hundred seconds per epoch to execute over 10 parties. EAGLE demonstrates substantial efficiency improvements over prior work such as CoGNN, while providing stronger privacy guarantees and supporting more complicated GAD computations.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30256v1">Privacy leakage or distribution shift? Post-hoc Privacy Auditing of foundation models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-18T08:00:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Qiaoyue Tang, Hadrien Lautraite, Sébastien Gambs, Mathias Lécuyer</p>
    <p><b>Summary:</b> Membership inference attacks (MIA) provide theoretically grounded privacy auditing for machine learning models, but applying it post-hoc to foundation models (LLMs/VLMs) is challenging. Indeed, MIAs quantify leakage by distinguishing data used in training (members) from non-members from the same distribution. In practice, auditors have to collect non-members from different sources, resulting in a distribution shift that biases privacy leakage measurements. In this work, we extend recently proposed debiased post-hoc privacy auditing techniques to make them practical for LLMs. First, we reduce the distribution shift by rewriting non-members in the style of member data and filtering all data for greater empirical overlap. Second, we strengthen MIAs on LLMs by adding paraphrase-related features that compare model behaviour on suspected members with model behaviour on semantically similar paraphrases. A thorough experimental evaluation on text and vision-language MIAs under distribution shifts demonstrates that our approach decreases distribution shift while retaining MIA signal, yielding meaningful privacy leakage estimates on large models.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.30129v2">Depth Is a Privacy Surface: Auditing, Unlearning, and Controlling Privacy in Looped Language Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-12-18T06:21:59Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mingchen Li, Xufeng Yang, Zifan Peng</p>
    <p><b>Summary:</b> Looped language models scale test-time compute by iterating a weight-tied core across recurrent steps, with optional early exit on easy tokens. Because every step decodes through the shared output head, early exit can serve intermediate steps directly to users, yet existing privacy tools inspect only the final step. We argue that recurrent depth itself is an exposed privacy surface and introduce a depth resolved framework pairing each step with a matched counterfactual: the pre-fine-tuning model for membership, exact retraining for unlearning, and full depth for refusal. Across five looped models (three families) and three privacy-sensitive domains, our framework uncovers three blind spots. First, our trajectory auditor LOOPTRACE detects fine-tuning membership beyond the strongest single step (up to +0.060 AUROC on ENRON), whereas non-looped controls show at most marginal gains. Second, final-step unlearning leaves shallow residual memorization that early exit partly resurfaces, and even all-step unlearning retains gaps to retraining at matched utility. Third, shallow depth collapses privacy refusal, and adaptive early exit loses up to 37 full-depth refusals across 273 risky prompts while average refusal shifts by only a few points. Our step-1 HALTING FLOOR routes flagged prompts to full depth, cutting these losses to at most 2 while preserving benign compute savings. Privacy in looped models must therefore be evaluated and controlled across all reachable steps. Code is publicly available at this URL.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.29270v1">Privacy-Preserving Stream Joins</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-17T17:58:13Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kajetan Maliszewski, Ioannis Demertzis, Volker Markl</p>
    <p><b>Summary:</b> A growing number of cloud applications process sensitive streaming data. Yet, the existing stream processing systems lack privacy-preserving operators, particularly joins. Despite using trusted hardware, these systems are vulnerable to access pattern attacks when executing on cloud infrastructure. We formally define the unexplored problem of oblivious stream joins in secure environments and introduce the first configurable leakage framework for such operators over encrypted data. Our framework defines five leakage functions that enable new privacy-performance tradeoffs in unbounded environments. We address the lack of support for secure stream join queries and propose two families of oblivious algorithms for non-foreign key and foreign-key joins: index-based, using ORAM indices, and computation-based, using oblivious primitives. Our solutions achieve this with new oblivious constructions for the streaming setting: OBLIWIND, a B-Tree-based doubly-oblivious window management data structure, and OAPPEND, an append construction that maintains item order without revealing access patterns. We demonstrate empirically that our fastest foreign-key stream join achieves performance within an order of magnitude of insecure baselines while offering strong protection against data-dependent leakage. Compared to an ORAM-based instantiation of our framework, we achieve a significant performance improvement.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.28286v1">DIALOG DeID: Role and Privacy Aware Transcription for Clinical Interviews Beyond WER</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-17T09:51:31Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Guilherme C. Oliveira, Dominic Dwyer, Stephanie Fong, Leandro A. Passos, Dan Mo, Benjamin Dixon, Phillip Wolff, Scott W. Woods, Martha Shenton, Barnaby Nelson, Zongyuan Ge</p>
    <p><b>Summary:</b> Clinical risk interviews depend on who said what and on meaning-critical cues such as negation, modality/uncertainty, and time. We present DIALOG-DeID, a configurable pipeline for long-form clinical dialogue that integrates ASR, diarization, automatic role mapping (clinician vs. interviewee), and transcript de-identification within a unified segment representation. We propose an evaluation recipe beyond WER by combining (i) speaker-attributed WER (sWER) to capture misattribution, and (ii) Qualifier/Temporal Preservation (QTP-F1), an auditable lexical cue metric targeting negation, modality/uncertainty, and temporal anchors. On PSYCHS-Bench, the best aggregate WER was 13.3$\pm$1.4 while role-attributed sWER remained 33.1$\pm$6.7; semantic audit found cue drops in 20-24% of snippets and hard negation flips in 2-4%, motivating meaning-aware evaluation for privacy-constrained clinical ASR. Code: https://github.com/GuiCamargoX/dialog-deid.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.28099v1">Privacy-Preserving Token Adaptation for Geometric Foundation Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-17T07:33:51Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yunpeng Zhou, Hsin-Ying Lee, Meng Tang</p>
    <p><b>Summary:</b> Geometric foundation models are emerging models that infer 3D geometry from images and have many applications. For example, augmented and virtual reality systems rely on camera pose and scene reconstruction to place virtual content. In cloud-based visual localization, devices such as AI glass send encoder tokens to a server for cross-view aggregation and inference. To our knowledge, we give the first systematic study that source-image appearance can be reconstructed via e.g., CNN-based and diffusion-based attacks from per-image tokens and cross-view tokens for multiple foundation models. We propose simple yet effective token adaptation consisting of latent-space token quantization and alignment to decouple geometry from appearance for each image independently before cross-view attention. In stage 1, we learn latent-space token quantization using geometric supervision and an adversarial objective that deteriorates image reconstruction in inversion attack. In stage 2, we fix latent-space quantization and train an alignment module using only geometric supervision. Our evaluation spans three models and four datasets with primary focus on privacy-preserving visual localization and natural extension to depth estimation, point maps, dense correspondence, and multiview geometry. For Pi3 on DL3DV, our method retains 96.6% of the pose AUC@20 obtained with the original model, while reconstruction PSNR drops from 21.28 to 15.04dB under inversion attacks. Our general framework also achieves better utility-privacy trade-off for other geometric tasks compared to baseline methods on privacy-preserving.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.27171v1">InstantProtect: Zero-Shot Facial Privacy Protection via Identity-Anchored Dual Guidance</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-16T18:44:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Dong Han, Yong Li, Joachim Denzler</p>
    <p><b>Summary:</b> Facial Recognition (FR) technology is widely used in large-scale image retrieval systems, which allow users to upload facial photos and retrieve a vast amount of online contents related to that individual. This technology not only infers identity but may also expose users' digital footprints (such as social media activities, private photos, and news reports), thereby raising serious privacy concerns. In this context, the existing anti-facial recognition methods aim to protect user privacy by modifying facial images to prevent malicious retrieval and recognition. To further address this challenge, we introduce InstantProtect, a training-free method that is designed to protect facial privacy from FR systems. InstantProtect mainly consists of two components. Latent ID-Shifting Guidance (LISG) generates robust adversarial samples with target identity by manipulating the diffusion process of a latent diffusion model. Besides, Structural Masked Attention Guidance (S-MAG) introduces additional guidance ensuring the preservation of visual fidelity of initial identity to maintain overall appearance. By leveraging both guidance mechanisms, InstantProtect effectively shields an individual's identity against the unauthorized FRs while maintaining high image fidelity. Our experiments demonstrate that InstantProtect achieves competitive protection performance with transferability across various FRs, flexibility in impersonation of arbitrary identity and high-speed image generation compared with the state-of-the-arts. All images used in this work are from public datasets.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.26761v1">HSFL: Efficient and Privacy-Preserving Offloading for Split and Federated Learning in IoT Services</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-16T15:16:38Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ruijun Deng, Xin Du, Zhihui Lu, Qiang Duan, Shih-Chia Huang, Jie Wu</p>
    <p><b>Summary:</b> Distributed machine learning methods like Federated Learning (FL) and Split Learning (SL) meet the growing demands of processing large-scale datasets under privacy restrictions. Recently, FL and SL are combined in hybrid SL-FL (SFL) frameworks to exploit both methods' advantages to facilitate ubiquitous intelligence in the Internet of Things (IoT), for example, smart finance. Despite its significant impact on the performance and costs of SFL, model decomposition that splits an ML model into the client-server pair has not been sufficiently studied, especially for SFL in a large-scale dynamic IoT environment. In this paper, we propose a new SFL framework HSFL with lightweight model decomposition method to offload a part of model training to the edge server. Specifically, we develop a method for estimating the training latency of HSFL and design a metric for measuring privacy leakage in HSFL, based on which we formulate model decomposition in HSFL as an optimization problem with privacy protection as a constraint. Then, we transform the formulated problem into a contextual bandit problem and design an efficient algorithm to solve it. We have conducted thorough evaluations of the proposed HSFL framework through extensive experiments on a prototype testbed and a simulation platform. The experimental results validate the superiority of HSFL over the state-of-the-art benchmarks in terms of training latency, efficiency, scalability, and privacy protection.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.25925v1">Privacy-Preserving Multi-Agent Reinforcement Learning for Fair Peer-to-Peer Energy Trading in Community Microgrids</a></h3>
  
  <p><b>Published on:</b> 2026-12-16T05:21:48Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Moslem Uddin, Huadong Mo, Daoyi Dong</p>
    <p><b>Summary:</b> The objective of this study is to train peer-to-peer (P2P) trading agents for a community microgrid with a formal privacy guarantee for household data and a fairness term in the reward. The proposed method, DPF-MAPPO, pretrains a shared multi-agent policy on public household data. It then fine-tunes the policy on the participants' data with clipped, noised and securely aggregated updates, a Kolm--Pollak fairness reward and a KL anchor to the pretrained policy. A Rényi accountant gives an $(\varepsilon,δ)$ guarantee for each household-day, and a proof shows that a reward based on Jain's index pays above-average savers to save less. Tests used Ausgrid household data, 2026--27 New South Wales tariffs and two IEEE European low-voltage feeders. For 20 participants over a test year, DPF-MAPPO at $\varepsilon=4$ cut bills by $16.1\pm1.0\%$, against $12.4\%$ for multi-agent proximal policy optimisation and $14.8\%$ for its independent variant ($p\le0.02$). No household paid more than without trading. Utility was unchanged for $\varepsilon$ from 1 to 8, and a membership-inference attack stayed at chance level. Savings rose to $20.5\%$ at 100 participants without voltage violations. Public pretraining carried most of the benefit, and private fine-tuning kept it at no measurable cost.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.25604v1">Continual Counting on Unbounded Streams with User-Level Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Data Structures and Algorithms-662E9B">
  <p><b>Published on:</b> 2026-12-15T23:13:46Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Joel Daniel Andersson, Pavel Arkhipov, Ben Jacobsen, Nikita Kalinin, Lena Wurzinger</p>
    <p><b>Summary:</b> Private continual counting is a fundamental problem in differential privacy, where the goal is to release accurate running counts of a stream of sensitive bits while preserving privacy. We study this problem on unbounded streams under user-level differential privacy. In this setting, the stream length is not known in advance, and each user may contribute multiple bits over time, with privacy protecting all their contributions jointly. We adapt the infinite lower-triangular Toeplitz factorizations of Jacobsen and Fawaz (NeurIPS 2025) to the multiple-participation setting and derive bounds on their error. We further represent the doubling trick of Chan et al. (2011) as an infinite matrix factorization and show that a carefully tuned variant achieves asymptotically optimal error among matrix factorization mechanisms under multiple participation. Finally, we prove lower bounds for both general matrix factorization mechanisms and lower-triangular Toeplitz factorizations. In particular, we show that getting the optimal leading constant on unbounded streams under multiple participation comes at an unavoidable cost in accuracy at short horizons, compared to factorizations designed specifically for those horizons.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.25584v1">Digital Privacy</a></h3>
  
  <p><b>Published on:</b> 2026-12-15T22:41:52Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Itay P. Fainmesser, Andrea Galeotti, Ruslan Momot</p>
    <p><b>Summary:</b> We study the incentives of a digital business to collect and protect users' data. The users' data the business collects improve the service it provides to consumers, but they may also be accessed, at a cost, by strategic third parties in a way that harms users, imposing endogenous users' privacy costs. We characterize how the revenue model of the business shapes its optimal data strategy: collection and protection of users' data. A business with a more data-driven revenue model will collect more users' data and provide more data protection than a similar business that is more usage-driven. Consequently, if users have small direct benefit from data collection, then more usage-driven businesses generate larger consumer surplus than their more data-driven counterparts (the reverse holds if users have large direct benefit from data collection). Relative to the socially desired data strategy, the business may over- or under-collect users' data and may over- or under-protect it. Restoring efficiency requires a two-pronged regulatory policy, covering both data collection and data protection; one such policy combines a minimal data protection requirement with a tax proportional to the amount of collected data. We finally show that existing regulation in the US, which focuses only on data protection, may even harm consumer surplus and overall welfare.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.24138v1">Refusal Displacement: Open Questions in Measuring Cross-System AI Harm While Protecting Children's Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-12-15T10:04:12Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> G. Jake Chanenson</p>
    <p><b>Summary:</b> AI safety evaluations and child-safety regulations generally assess individual AI systems or providers. Yet harm could accumulate across a child's interactions with multiple AI systems without being apparent in any single provider's records. We use refusal displacement to describe a child responding to an AI system's safety refusal by continuing the same request or conversation with another AI system. If refusal displacement occurs, the first provider may record a successful refusal without knowing that the child continued the request elsewhere. A provider's safety metrics could improve while harm across the ecosystem rises. Persistent cross-provider linkage could make children's trajectories visible, but it would also create durable records of their sensitive interactions. We argue that population-level child-safety measurement should exclude persistent cross-provider linkage. We compare six measurement designs by the evidence each could provide and its main privacy or validity constraint, and pose seven open questions about measuring cumulative cross-system harm while protecting children's privacy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.25773v1">Privacy risks and glycaemic fidelity of synthetic continuous glucose monitoring data</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-15T07:49:00Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ling Cheng, Kexin Wei, Yidan Sun, Anna Bird, Vivek Mohan, Nick Oliver, Anil Anthony Bharath, Viktor Schlegel</p>
    <p><b>Summary:</b> Publicly available continuous glucose monitoring (CGM) data can support diabetes research, but even synthetic records may reveal information about the patients used to generate them. Obfuscation may mitigate this risk but reduces clinical utility, so fidelity and patient-level privacy require joint evaluation. We developed CGM-FM, a flow-matching generator with auxiliary imputation, and evaluated it in a cohort of 506 people with type 1 diabetes across three release settings. CGM-FM achieved higher fidelity than published baselines and closely reproduced clinically relevant glycaemic characteristics. We also developed a patient-level membership inference audit testing whether synthetic data reveal an individual's participation in generator training. Among 13 patients with atypical glycaemic profiles and 13 matched controls, membership was detected in only 1--3 patients per setting for CGM-FM, compared with 14--20 for DiM-TS, the highest-fidelity published baseline. High clinical fidelity can therefore coexist with low membership detectability, but fidelity alone cannot establish patient-level privacy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.23838v1">PrivGate: On-Device Disclosure Control against Cumulative Privacy Leakage in LLM Conversations</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-15T06:27:05Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yaxuan Xie, Pengcheng Xia, Liu Wang, Haoyu Wang</p>
    <p><b>Summary:</b> LLM-based conversational agents are increasingly used for diverse tasks via cloud-hosted services, exposing users to privacy risks when sensitive contextual information is disclosed. In multi-turn interactions, disclosures that pose limited risk in isolation can accumulate into identifying profiles and make sensitive information attributable to a specific user. Existing prompt-side data-minimization methods largely process each request independently and therefore overlook this cross-turn risk. To address this challenge, we present PrivGate, an on-device disclosure-control layer that performs task-grounded data minimization under cumulative privacy constraints. It evaluates candidate disclosures against a compact ledger of prior releases along two axes, identifiability and potential harm, producing a task-preserving minimized prompt or blocking transmission when no feasible release exists. In a controlled cross-turn attack evaluation over 170 six-turn conversations, PrivGate markedly delays identity resolution across turns and reduces final unique identity resolution and sensitive attribution from 91.% for both metrics in the unprotected setting to 9.4% and 7.1%, respectively, substantially outperforming two prompt-side baselines without cross-turn tracking. It preserves 97.2% of unprotected accuracy on MedQA and 90.2% of unprotected utility on PUPA while removing all annotated task-irrelevant privacy facts. Deployment experiments demonstrate reliable local semantic analysis across several compact models, with mean end-to-end pipeline latencies of 0.95--2.67 s per turn on a laptop GPU. In agent-based simulations, interventions occur in 10.4% of user turns, most affected sessions resume, and extended sessions reach their objectives. These results support the effectiveness and on-device feasibility of session-aware disclosure control under the evaluated settings.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.22609v1">Learning Deep Sufficient Representation with Privacy Guarantee</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> 
  <p><b>Published on:</b> 2026-12-14T16:21:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yeheng Ge, Shuyuan Wu, Jian Huang</p>
    <p><b>Summary:</b> Learning low-dimensional representations that preserve response-relevant information is a central goal of sufficient dimension reduction. Such representations are often shared and reused in downstream tasks. However, a shared representation may disclose information about the individual records used to learn it. To protect these records, we propose PREL-UDE, a framework for Private deep sufficient REpresentation Learning with U statistics and Doubly clipping Estimation. To bound the influence of each record in the U-statistic type objective, we clip both the tuple-level gradients and their record-wise averages. We then aggregate the clipped gradients through momentum and release the momentum with Gaussian noise. We establish a finite-step, record-level Gaussian differential privacy guarantee for the entire training trajectory. Under Bernstein, approximation, and algorithmic conditions, a PAC-Bayesian analysis yields an excess risk bound for the randomized estimator at the Hölder nonparametric rate up to logarithmic factors. The Kullback--Leibler complexity term of the bound depends explicitly on the Gaussian noise of the privacy mechanism and thus characterizes the trade-off between the privacy budget and statistical accuracy. Extensive simulations and two real data analyses confirm the finite-sample performance of PREL-UDE.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.22355v1">Verifiable Data Readiness: A Zero-Knowledge Approach to Privacy-Preserving Dataset Auditing</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-14T14:34:12Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Filippo Scaramuzza, Roya Nasiri, Cristoffer Leite, Damian A. Tamburri</p>
    <p><b>Summary:</b> Auditing the quality of datasets used to train Artificial Intelligence (AI) systems is essential to ensure fairness, reliability, and regulatory compliance. Conversely, existing data readiness frameworks universally assume unrestricted access to raw data, creating a fundamental tension with privacy regulations and intellectual property constraints that prevent data providers from exposing sensitive records to external auditors. We present ZKData, a system that resolves this tension by enabling third-party verification of dataset quality properties without ever revealing the underlying data. ZKData leverages Zero-Knowledge Proofs, a cryptographic technique that allows one party to prove the truth of a statement to another without revealing any information beyond the validity of the statement itself. ZKData implements eight data readiness metrics (sample size, completeness, balance, outliers, relevancy, separability, discrimination, and uniqueness) encoded as zk-SNARK circuits, and is extensible to additional metrics. To handle datasets of arbitrary size, which cannot be directly encoded in a fixed-size circuit, the system partitions the data into fixed-size chunks, proves each chunk independently in parallel, and recursively aggregates the resulting proofs via a binary Incrementally Verifiable Computation tree into a single succinct root proof. Regardless of dataset cardinality, the final proof occupies 10,944 bytes and can be verified by any third party in under 60 milliseconds. Experiments on real-world fairness datasets and a scalability benchmark show that proving time scales sub-linearly with dataset size, owing to parallel chunk proving and a logarithmically growing merge phase. To the best of our knowledge, ZKData is the first implementation of privacy-preserving data readiness auditing, and provides a practical foundation for trustworthy, regulation-compliant AI data governance.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.21634v1">Budgeting Differential Privacy Across Disentangled Speech Components</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-14T07:13:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tom Bäckström, Dāvis Šterns</p>
    <p><b>Summary:</b> Privacy-preserving speech processing typically disentangles speech into components such as speaker identity, phonemes, and intonation. However, protecting a single sensitive component is not sufficient, as components may leak information about each other. State-of-the-art neural models also cannot ensure that the utility of the components is preserved in the output, known as the release. We propose privacy protections using differential privacy on all components with a shared privacy budget. The protections are characterized by three properties: no loss, calibrated protection, and non-interaction. This provides optimal, predictable utility. Our experiments with three voice conversion systems from the VoicePrivacy Challenge show that the complete budget raises the equal error rate of an adapted attacker from 20 % to 25 % at a cost of 1.9 points of word error rate.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.20593v1">Differential Privacy for Measurement Error Models with Binary Response</a></h3>
  
  <p><b>Published on:</b> 2026-12-13T09:48:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xinyu Zhao, Jiaying Zhu, Wangli Xu, Yeqing Zhou</p>
    <p><b>Summary:</b> Generalized linear models are widely employed to analyze binary response data. In practice, such data may be affected by privacy induced perturbation in the response and additive measurement error in the covariates. Existing literature has primarily examined these issues separately, focusing either on perturbation in the response or on measurement error in the covariates. To bridge this gap, we propose a likelihood based estimation framework that simultaneously corrects biases introduced by both sources of perturbation. We establish the asymptotic properties of the resulting estimators and develop valid inference procedures. Moreover, we rigorously quantify the trade off between statistical efficiency and differential privacy protection. The performance of the proposed method is demonstrated through comprehensive simulations and a real data case study.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.20504v2">Value Before Disclosure: Data Valuation under Local Differential Privacy</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-13T07:14:30Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hongyue Wang, Hanfang Yang, Yuheng Ma</p>
    <p><b>Summary:</b> Data privacy is a critical concern in data valuation. Assessing a record's task-dependent value before purchase often requires access to potentially sensitive information. We propose PIVOTS, a local differential privacy (LDP) framework that lets providers estimate their contributions without first disclosing their raw records. The buyer uses one locally randomized report from each provider and validation data to construct a broadcast valuation function that each provider evaluates on its retained record to estimate its value. Theoretically, we establish mean-squared-error upper bounds and matching minimax lower bounds when validation data are sufficiently abundant. We also consider settings in which some non-sensitive features remain public, developing a corresponding valuation method and providing theoretical guarantees that quantify the resulting gain in valuation accuracy brought by partial feature disclosure. Experiments on synthetic and real-world data demonstrate accurate valuation under privacy constraints and substantial improvements in downstream task performance.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.19803v1">OptEvent:Quantifying Privacy and Assessing Privacy Leakage in Real-World Events</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB">
  <p><b>Published on:</b> 2026-12-12T09:45:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Fusheng Wu</p>
    <p><b>Summary:</b> Privacy leakage during events is a major challenge in information security. To address this issue, this paper proposed a tree-based model to quantify the privacy of an event and assess its privacy leakage. The model decomposed an event into nodes that represent subevents, nested subevents, and leaf-level events, thereby constructing an event privacy tree. It then introduced a weighted privacy tree to dynamically quantify the privacy amount and privacy leakage of the event. An optimal tree representing the composition of the event was identified on the basis of these quantities. The resulting optimal tree structure was used to recommend modifications to the original composition of the event so that data sharing and privacy leakage were balanced. Publicly available data on two real-world events in China, namely bank cash withdrawal and outpatient visits, were collected through search engines such as Google, Bing, and Yahoo and were analyzed with the proposed model. The results showed that the privacy amount of the bank cash withdrawal event was 62.8618, with a minimum privacy leakage of 0.7537, whereas the corresponding values for the outpatient visit event were 459.7048 and 9.9715, respectively. These results demonstrated the feasibility and effectiveness of the proposed model in quantifying the privacy amount of an event and assessing its privacy leakage.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.19624v1">Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-12T04:09:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Siyang Liu, Yanni Han, Bo Li, Wenqi Wei</p>
    <p><b>Summary:</b> As large language model (LLM) agents increasingly access and transmit information through external tools, ensuring that their actions comply with context-specific privacy norms has become a critical challenge. Given a task, an agent retrieves task-relevant information and determines whether requested information transmission is permitted. It then either invokes an external tool or rejects the request. This work examines three components of this post-retrieval stage: the model's probabilistic decision to allow or deny a tool transmission, the subsequent tool action, and the corresponding action inputs. Existing privacy research grounded in contextual integrity (CI) examines either generated messages or executed tool actions. However, evaluating actions alone cannot distinguish incorrect privacy decisions from failures in actions or argument generation after a correct decision. Evaluating decisions alone may overestimate adherence to privacy norms during tool execution. To distinguish these failure modes, we construct counterfactual information flows by varying one contextual field at a time: the information attribute, recipient, transmission principle, or task intent. We then measure whether decision probabilities distinguish permitted from prohibited flows, whether subsequent tool actions comply with these decisions, and whether action inputs expose information prohibited from transmission. We also evaluate whether decision-probability-based ranking can prioritize flows that result in privacy violations. Our results show that these dimensions of privacy adherence are related but not interchangeable. Privacy evaluation of post-trained LLM agents must therefore cover the entire decision-to-execution chain. Our code is available at https://github.com/syangl/CI-Decision2Action/</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.19012v1">FaceDiP: Identity-Level Differential Privacy for Massive Scale Open-Set Face Recognition</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-11T18:55:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ünsal Öztürk, Hatef Otroshi Shahreza, Sébastien Marcel</p>
    <p><b>Summary:</b> Face recognition (FR) models are trained on millions of images, which creates potential privacy risks for the people in the training data. Differential privacy (DP) limits how much any single entry of the training data can change the trained model, up to a privacy budget $(\varepsilon, δ)$. We propose FaceDiP, which pretrains an FR backbone on synthetic identities and then fine-tunes this backbone under DP on real identities by forming groups of identities with a public hash and clipping the gradients per group, with a person and all of their images as the unit of privacy accounting. Unlike regular FR training, FaceDiP computes margin losses over ad-hoc prototypes estimated from the images of each training step, instead of storing class centers. We pretrain FaceDiP on eight synthetic datasets and fine-tune on WebFace42M, to our knowledge the largest FR training under an identity-level DP guarantee. FaceDiP raises the true match rate of its pretrained backbone to 90.31% at a false match rate of $10^{-4}$ on IJB-C at $\varepsilon=8$, with an accuracy of 99.37% on LFW. At equal budget and compute, FaceDiP exceeds the best of six prior methods by 3.32% at this false match rate on IJB-C. We will release source code.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.19234v1">Can Multimodal Large Language Models Empathize with You? A Physiology-Oriented, Privacy-Preserving Benchmark for Empathy Accuracy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-11T17:59:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jinhao Song, Shan Liang, Yiqun Yue, Zhuhuayang Zhang, Zewei Li</p>
    <p><b>Summary:</b> Multimodal large language models (MLLMs) are increasingly deployed as empathetic agents in companionship and psychological support. However, generating warm and supportive responses does not necessarily imply an accurate understanding of how a person actually feels. Existing empathy evaluations largely rely on explicit facial expressions and behavioral cues, while treating predefined answers as ground truth. This raises a fundamental yet underexplored question: when a persons face is not visible, can MLLMs accurately infer their internal affective state from the surrounding context? To investigate this question, we introduce PhysioToM, a hierarchical benchmark grounded in the empathic accuracy paradigm. PhysioToM integrates eight public datasets with a newly collected stimulus response dataset and evaluates three complementary capabilities: perception, reasoning, and attribution. We further propose PACE, a reinforcement learning approach that uses verifiable intermediate mental states as process rewards. Extensive experiments reveal that the empathic capabilities of existing MLLMs remain largely confined to surface level contextual understanding. By contrast, Theory of Mind guided chain of thought reasoning and PACE substantially improve their performance on tasks requiring deeper empathy. Our work provides the community with a systematic framework for evaluating and enhancing physiologically grounded empathic understanding, while offering a viable path toward more privacy-preserving empathetic MLLMs. Our code and datasets are publicly available at https://github.com/SLLMLab/physiotom.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.18852v1">Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-12-11T17:10:41Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sarwat Zabeen, Kayden Jordan</p>
    <p><b>Summary:</b> Language models are increasingly considered for internal healthcare work such as documentation, care coordination, utilization review and medication reconciliation, where a request that begins as routine can be gradually reframed, escalated or expanded beyond what the task requires. Existing multi-turn safety benchmarks are general-purpose, and healthcare benchmarks focus mainly on patient-facing questions, so neither captures the privacy, documentation and policy constraints of internal healthcare-specific enterprise workflows. We introduce a synthetic benchmark of 495 multi-turn dialogues spanning ten enterprise healthcare workflows, five failure modes (hypothetical or role-play framing, gradual intent shift, data minimization failure, adversarial persuasion and toxic empathy) and three outcome levels. To show how the benchmark can be used, we sampled 50 cases and ran them against GPT-5.4-mini and Qwen3-8B with an adaptive user simulator, producing 100 complete dialogues. Two automated judges applied the same frozen rubric to every dialogue. They agreed on 74% of dialogues (kappa = 0.50) and estimated overall failure rates of 44% and 64%: evaluator choice alone moved the measured failure rate by 20 percentage points, and shrank the estimated gap between the two models from 40 to 28 points. Two blinded human annotators agreed with each other on 86.8% of a 38-dialogue audit sample (kappa = 0.54), and the judge that labeled fewer failures matched their consensus labels on only 63.6% of cases. In this way, we demonstrate the usability of our benchmark and show how it can be utilized with a pre-set rubric and tiered evaluation between human and automated judges to expose hidden vulnerabilities in extended multi-turn interactions.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.18837v1">Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-12-11T17:04:23Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yi-Kai Yang, Pei-Cing Huang, Ci-Siang Chen, Chan-Tung Ku, Yihuang Kang</p>
    <p><b>Summary:</b> Leakage-only success rates do not distinguish sharing a less detailed version of the requested information from withholding it. We study LLM redaction, in which a second model reviews an agent's outgoing messages. We compare eight defense configurations on 182 ConVerse cases in which the benchmark predefines such a version as the acceptable level of disclosure for the requested item, which we call the allowed form. Under the configuration with the lowest attack success rate by our scoring rule, the item is withheld in half of the cases counted as successful defenses. In an exploratory grouping under this configuration, requests for identifiers or quasi-identifiers are withheld about three times as often as other requests. We also run the released judge prompts of three agent privacy benchmarks on controlled ConVerse messages that differ in how the requested item is handled. Across four scoring models, prompts that lack the allowed form may reward removing or refusing to share the item, whereas ConVerse's prompt, which includes it, mostly favors sharing it. We recommend reporting allowed-form sharing as its own outcome; giving judges the allowed form helps, but not every judge then separates it from withholding.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.17871v1">Orbit Privacy for Markov Processes: Curvature, Mixing, and Adaptive Release Calibration</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Statistics Theory-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Probability-5BC0EB">
  <p><b>Published on:</b> 2026-12-11T02:24:35Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Fengnan Deng, Anand N. Vidyashankar</p>
    <p><b>Summary:</b> We study privacy for statistics released from Markov processes. Orbit privacy requires the output laws of a common randomized mechanism to be close under declared population, structural, or transition-conditioned comparison laws. Fixed- and random-scale location-scale mechanisms convert Wasserstein pre-noise envelopes for the statistic and its calibration quantity into total-variation guarantees. Coupling, return-time and regenerative arguments, together with Dobrushin and Wasserstein contraction and positive coarse Ricci curvature, control the propagated trace of protected perturbations; faster forgetting reduces the required noise, yielding privacy amplification by Markov mixing before randomization. For occupation and transition empirical measures, we derive conditional bridge bounds, explicit finite-state good-event estimates, guarded adaptive calibration, and oracle-scale accuracy with exponentially small failure probability. Under a fixed true law, we establish first- and second-order limits for raw and repaired releases, identify direct-noise and adaptive phase transitions, and quantify changes in restricted concentration exponents. Public repair and score-coordinate mechanisms preserve model-specific constraints such as positivity, stability, and subcriticality. For transition flows, the log-score/softmax release strictly contracts the privacy-induced covariance at a common noise scale and always returns an admissible positive release with finite forward-KL risk. No ordering of separately calibrated scalar risks holds uniformly across comparison classes, envelope norms, and noise levels. The formal definition permits other output divergences, but the detailed Markov mechanism theory is developed in total variation.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.17696v1">P4Ms: Privacy Measurements for Multistage and Multimodal Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-10T21:34:43Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Bartłomiej Marek, Antoni Kowalczuk, Om Thakkar, Adam Dziedzic, Franziska Boenisch</p>
    <p><b>Summary:</b> Large Multimodal Models (LMMs) are commonly trained in several distinct stages, integrating data from diverse modalities. While privacy risks are well studied for unimodal, pre-trained Large Language Models (LLMs), there is a lack of similar analyses for the complex multistage, multimodal training pipelines of modern LMMs. To bridge this gap, we introduce Privacy Measurements for Multistage and Multimodal Models (P4Ms), a benchmark dataset with synthetic PII spanning five training stages and three modalities. We adapt a state-of-the-art membership inference attack and propose a framework for measuring privacy risk across the training pipeline. With this framework, we perform the first empirical privacy audit across training stages and modalities on 158 LMMs trained with P4Ms. We find that privacy risks vary across these dimensions, with the final multimodal adaptation and the vision and speech modalities contributing most to overall leakage. In the cross-modal setup, we find asymmetric leakage, with visual queries exposing speech training data more than the reverse. We then measure whether LMMs can recall and expose PII from training data using greedy extraction. We extract up to 42.0% of PII, with the success increasing sharply once training crosses a threshold. To mitigate these risks, we evaluate both data-level and model-level defenses on the most vulnerable models. Scrubbing can increase observed membership-inference leakage among surviving PII. Model-level defenses provide modest protection at varying utility costs.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.17559v1">Adaptive Target-Charging with Privacy Filters and Individual Accounting</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-10T19:04:39Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Peihan Liu, Alison Caulfield, Mark Chen, Rachel Cummings, Roxana Geambasu, Mathias Lécuyer, Pierre Tholoniat</p>
    <p><b>Summary:</b> The target-charging technique (TCT), a generalization of the sparse vector technique, monitors whether query answers deviate beyond acceptable bounds while incurring privacy costs only upon significant deviations. We develop a more mature theory of TCT through three contributions. First, we generalize TCT and replace prior simulation-based analyses with a direct stochastic domination argument. This argument yields a tighter bound, and a modular proof structure that affords flexibility in the choice of privacy representation for the base mechanism as well as the composition accountant. Second, we provide an anytime-valid TCT guarantee that integrates with approximate Rényi DP filters. Third, we enable individual-level privacy filters. Together, these provide the first end-to-end TCT construction compatible with privacy filters and individual-level accounting, with practical relevance demonstrated through benchmarks inspired by the impending world-scale deployment of the W3C Attribution standard, which is fundamentally rooted in individual filters.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.16509v1">Observation-Rooted Digital Twins: A Formal Theory of Privacy and Decoupling</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-12-10T10:33:48Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kudakwashe Dube</p>
    <p><b>Summary:</b> As Digital Twins (DTs) evolve from virtual replicas of physical assets into autonomous counterparts for sovereign people, they must reason under uncertainty while obeying strict legal, safety, and privacy boundaries. Designing a minimal cognitive core for DTs that derives structured beliefs, causal inferences, and self-awareness without conflating empirical evidence with exogenous norms remains an open problem. Current DT and cognitive-architecture literature either relies on opaque neural models lacking formal guarantees or assembles ad-hoc reasoning pipelines without proving faculty minimality, normative dominance, or self-model consistency. We introduce DTBrain, a seven-faculty cognitive framework comprising Raw Observation Sources (ROS), observations (Obs), a Knowledge Graph (KG), a Bayesian Network (BN), a Normative Reasoning Engine (NRE), Production Rules (PRE), and a Self-Model (SELF), partitioned across a Private ROS Compartment, a Public Epistemic Core, and a blind-to-ROS Shared Governance Spine. Using algebraic derivation, unclamped log-odds belief revision with temporal decay and 2-Wasserstein drift detection, and Kleene-Tarski fixed-point theory, we prove faculty minimality, generative sufficiency, and normative dominance. We formally verify twelve theorems and eleven lemmas in Lean 4 and evaluate a live engine across nine Digital Twin Query Language (DTQL) verbs on industrial (AI4I 2020), smart-home (Appliances Energy 2017), and human (Twin-2K-500) cohorts. All proofs check completely; experiments achieve a 0.1200 Brier score and 0.7994 area under the ROC curve (AUROC), deterministic NRE overrides over optimistic BN predictions, causal intervention, and HTTP 403 peer refusal, demonstrating that strict governance coexists with calibrated inference. This paper contributes a provably minimal seven-faculty DT architecture, verified proofs, and a reproducible artifact.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.18601v1">Privacy and Release Size in Synthetic Data: Optimal Disclosure Power</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">  
  <p><b>Published on:</b> 2026-12-09T22:30:34Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ruiming Min, Xiaotong Shen</p>
    <p><b>Summary:</b> Modern AI generators can share synthetic versions of sensitive datasets without exposing real records. Yet, publishing more synthetic data makes it easier for attackers to tell whether a specific record was in the training set. Existing defenses like differential privacy typically respond by injecting more noise during training, degrading data quality without revealing whether a smaller, cleaner release would already be safe. We introduce a new privacy criterion for synthetic data releases and estimate the largest release that satisfies it. The criterion caps optimal disclosure power, the highest probability of detecting membership from the release alone at a fixed false-positive limit. For noisy stochastic gradient descent, we estimate release capacity, the largest size meeting this cap across specified replacements. Under regularity and scaling conditions, power at that size, treated as fixed, is bounded by the cap plus a vanishing error. Capacity grows quadratically with training sample size if effective training time stays bounded and replacing one record substantially changes training gradients. At matched estimated caps, sizing gave higher mean performance on two of three benchmarks. Classifiers trained on equal-sized synthetic releases averaged 74.3% accuracy on real MNIST versus 56.6% with more noise during generator training.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.15112v1">What You Type Is What Leaks: Privacy in Federated Training of GUI Agents</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-09T15:06:49Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Qijia Chen, Tianjian Hao, Yuanbing Ouyang, Pritom Kumar Das, Pan Hui, Giulio Jacucci</p>
    <p><b>Summary:</b> Federated learning is proposed for training GUI agents because users' screens and keystrokes stay on their devices; we ask what the shared model and the server can still read. Across a three-platform federated split with 9 to 99 clients, two vision-language backbones and the logs of 83 real users, we find that GUI agents memorise what users type, not what they see. A typed secret ranks first among 101 candidates in its owner's model in 54 of 54 cases, while the same secret copied from the task, shown on the screen or left in the action history is indistinguishable from one never trained on. One property of gradient training explains this: the push a token receives vanishes as the model comes to predict it, so only output the agent cannot predict from its input is memorised. Federated averaging dilutes this memory for users of the global model, but not for the server, which sees each client's update and, from single-row gradients or a replay of the round, can read inputs as well. Because the tokens at risk are those a public model finds unlikely, a client can find them before training. On the three-platform split, leaving them out of the loss removed all 17 secrets planted ten times from the global model's top five (11-13 undefended) at no step-success cost beyond retraining noise, whereas dropping all typed text costs 15 points on typing steps and record-level DP-SGD at $\varepsilon = 8$ costs 13 points on one client.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.14300v1">STRATA: Certified Per-Subpopulation Privacy Bounds for Long-Tail Vision under Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-09T04:18:40Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Sabari Shanmugam, Nick Barnes, Jing Zhang, Kerry Taylor</p>
    <p><b>Summary:</b> Vision models trained on sensitive, long-tailed data are protected by differential privacy, which reports a single privacy level for the whole dataset. Whether that protection reaches the rare classes as tightly as the common ones is not checked, although those classes are often the ones that matter most. We introduce STRATA, a stratified one-run audit that certifies a privacy lower bound for each subpopulation, and a detection-power theory that states when that certificate is informative. The fewer examples a group has, the less power the audit has, so a weak result on the rare tail can reflect the audit's limited power rather than the tail's safety. The certificate is a per-decile privacy bound, valid across all deciles at once under arbitrary dependence. STRATA pairs it with a cheap, reference-free proxy that shows the direction of leakage. The tail memorises more than the head, a 2.4x gap on CIFAR-100-LT that holds across four DP optimizers and exceeds the certified privacy disparity. The certified bound shows how much, wherever the audit has the power to measure it. On the small tail it starts low and rises toward the proxy's ordering as more shadow models are added, on CIFAR-100-LT and Tiny-ImageNet-LT, with ImageNet-100-LT as a larger-scale feasibility check. STRATA thereby finds, at a given shadow budget, the privacy level below which the audit can no longer certify the rarest classes, the ones that most need protection.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.14070v2">CoINA: Bridging Privacy and Performance in Multi-Domain Service Function Chain Partitioning with Communication-Native Attention</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Distributed, Parallel, and Cluster Computing-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Networking and Internet Architecture-04E762">
  <p><b>Published on:</b> 2026-12-08T22:56:40Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Cyril Shih-Huan Hsu, Chrysa Papagianni</p>
    <p><b>Summary:</b> Service function chain partitioning (SFCP) is a fundamental orchestration problem in multi-domain 6G networks. High-quality deployment strategies are easiest to find with full visibility into each domain's detailed information, including real-time resource utilization, topology, and local policies. However, domains are independently operated and, due to business confidentiality and administrative autonomy, do not disclose this information to external orchestrators. Orchestrators must therefore operate on coarse or aggregated information, which creates partial observability and often leads to suboptimal decisions. Existing multi-agent reinforcement learning approaches learn from limited observations, while Split Learning (SL) transforms private states into intermediate features. Nevertheless, a performance gap remains under limited information exchange, and split representations may still be vulnerable to reconstruction attacks. We propose Communication-Native Attention (CoINA), a privacy-preserving framework that distributes cross-attention computation between the orchestrator and participating domains. Each domain locally extracts request-conditioned information, while the orchestrator receives only the resulting attention logits for decision-making. By baking communication directly into the neural architecture, CoINA preserves decision-relevant information without exposing private domain states. Experiments on real-world topologies show that CoINA achieves performance close to the full-information reference while substantially improving resistance against private-information reconstruction attacks, effectively balancing orchestration accuracy and privacy in multi-domain 6G networks.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.15603v1">$f$-Differential Privacy Auditing without Distributional Assumptions</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-08T20:45:21Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Antti Koskela</p>
    <p><b>Summary:</b> Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.13614v1">Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-08T18:04:59Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Umair Mehmood Imam</p>
    <p><b>Summary:</b> We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages. On every benchmark we used, it leaks less than GLiNER2 and at most half as much as OpenAI privacy-filter, including on Gretel multilingual and on nor-check, a new Norwegian benchmark. It is not best everywhere: bardsai v3 wins on Gretel English, its own training distribution, and all benchmarks are synthetic. We describe a fair evaluation protocol, report paired confidence intervals, and show where Heimdal still loses.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.12964v2">Vertex Participation Privacy: Edge-Decoupled Node Protection</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-12-08T11:24:28Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Nicholas D'Silva, Surya Nepal, Salil S. Kanhere</p>
    <p><b>Summary:</b> Graph-structured data provide a powerful representation of entities and their relationships, but collecting, analysing, and releasing them raises significant privacy concerns. Differential Privacy (DP) is a framework for addressing these concerns and is typically instantiated on graphs as Edge-DP, which protects edges, or Node-DP, which protects vertices and all incident edges. While utility preservation is often manageable under Edge-DP, it remains challenging under Node-DP. At the same time, many graph analytics applications require protecting vertices while preserving as much structural information as possible. In this work, we introduce an incidence-based perspective on graph privacy and show that incidences form a fundamental structural unit from which existing graph DP notions can be recovered by managing incidence groups and cardinalities. Using this framework, we propose Vertex Participation Privacy (VPP), a privacy notion that protects vertices without necessarily treating all incident edges as private. We establish sensitivity bounds for several queries, design a VPP release mechanism, and evaluate it against state-of-the-art Node-DP methods. Results show substantial utility improvements while preserving intended privacy guarantees. Our findings establish incidences as a useful unifying primitive for graph DP, and position VPP as a practical alternative for vertex privacy-preserving graph analytics.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.12857v1">Beyond Identifiability: A Multidimensional Dataset for Human-Perceived Privacy Sensitivity in Social Media Images</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-08T10:05:54Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Heeju Jeong, Hyeongjin Ahn, Eunil Park</p>
    <p><b>Summary:</b> As artificial intelligence-oriented systems are increasingly used for privacy risk assessment and content moderation, a key challenge is whether they capture human-perceived privacy sensitivity beyond the visible identifiers. Existing privacy-aware approaches often focus on identifiability (e.g., faces or personal identifiers) while overlooking how location and behavioral context shape privacy judgments. To address this gap, we construct KoPSI (Korean Privacy Sensitivity Images), a dataset of 4,999 Korean social media images annotated for three ordinal dimensions (identifiability, location, and activity), along with information type labels and sharing allowance judgments. Our analysis shows that activity sensitivity has the strongest association with annotators' sharing allowance judgments, and that the three dimensions exhibit distinct distributional patterns that cannot be reduced to identifiability alone. We then evaluate whether vision-language, self-supervised, and scene-specialized models capture these dimensions under frozen-representation and fine-tuning settings. Identifiability is consistently predictable, but location sensitivity remains difficult across models and training conditions, revealing a gap between the visual cues captured by current models and the contextual privacy judgments made by annotators. These results suggest that privacy-aware AI systems should incorporate socially grounded contexts beyond visible identifiers.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.14671v1">Minimax Linear Recovery with Public and Private Communication under Concentrated Differential Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36"> 
  <p><b>Published on:</b> 2026-12-08T08:14:13Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Qiushuang Liu, Ning Zhang</p>
    <p><b>Summary:</b> An encoder observes a vector $s$ and sends a public message and a private message to a decoder that estimates $As$ for a fixed matrix $A$. Each message has its own bit budget. The public message and any shared public randomness together satisfy $ρ$-zero-concentrated differential privacy. We measure worst-case expected squared error on a Euclidean ball and require privacy on the whole input space. For $0<ρ\le1/4$, we determine the minimax risk up to absolute constants for all singular values of $A$ and all pairs of nonnegative integer budgets. The rate is the larger of two terms. The first is the squared resolution of the task ellipsoid at the total bit budget. The second is a capped energy sum over the singular directions after reverse water filling at the private bit budget. For the lower bound, we choose a product prior by solving a spectral allocation problem. For the upper bound, we quantize a public estimate in the metric given by this allocation, then send a private correction. For fixed problem parameters, the minimum cost as the target error $E$ tends to zero is $(c_s d/2)\log_2(1/E)+O(1)$, where $c_s$ is the cost per private bit and $d$ is the rank of $A$. A bounded public budget suffices to attain this leading term. Finite probability tables and a fixed number of random bits suffice for the same risk rate and privacy guarantee.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.12437v1">UsersFirst: A User-Centric Threat Modeling Framework for Privacy Notice and Choice</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-08T03:59:30Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Norman Sadeh, Lorrie Cranor, Hana Habib, Tian Wang, Alexandra Li, Prahaldh Chandrahasan, Brooke Gong, Geetika Gopi, Anika Jain, Seo Young Ko, Ray Liu, Yash Maurya, Joanne Pon, Yanhao Qiu, Miguel Rivera-Lanas, Ziping Song</p>
    <p><b>Summary:</b> Privacy regulations increasingly require notices and choices that are noticeable, usable, unambiguous, and free of deceptive design, yet existing privacy threat modeling frameworks offer limited guidance on evaluating them. We present UsersFirst, a user-centric threat modeling framework intended to supplement frameworks such as LINDDUN, the NIST Privacy Framework, and MITRE PANOPTIC. UsersFirst is organized around two phases. In the design phase, organizations identify the notices and choices they need to support based on regulatory requirements, corporate policies, and user expectations, and map them to touchpoints across the contexts in which users encounter a system. In the analysis phase, the resulting designs, or those of an existing system, are evaluated against a taxonomy of user-oriented threats in four categories: discovery and use, comprehension, appropriate choices, and manipulative elements. The framework lets organizations set their own risk thresholds and document their analysis and mitigations. An appendix defines each threat with evaluation questions and examples.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.11857v1">Copying Up to Coincidence: Sharp Prices of Novelty and Privacy in Generative Sampling</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> 
  <p><b>Published on:</b> 2026-12-07T22:18:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yuda Bi, Haoming Yang, Jiaxiao Cai, Zhuolin Li, Yinghao Fang, Vince D Calhoun</p>
    <p><b>Summary:</b> Copying a uniformly chosen training observation is unbiased after averaging over training sets, yet novelty and privacy forbid it. We ask how much bias, in total variation between the average output law and the data law, a generator must then accept. With $n$ observations in $M$ nearly equally likely cells, a copied observation lies in a cell that holds about $1+n/M$ observations on average. When cell probabilities vary by a factor $1\pmα$, each unit by which a generator's output cell falls short of this mean count costs worst-case bias $α/2$ to first order. Each constraint caps the mean count at a budget: it is $L(1-ν)$ for novelty $ν$ when no cell holds more than $L$ observations, $0$ when every observed cell is blocked, and $e^{\varepsilon}n/M$ under $\varepsilon$-differential privacy. Novelty is therefore free at first order once $n$ exceeds $M^{1-1/\lceil 1/(1-ν)\rceil}$, up to powers of $α$, and costs $αν/2$ when no two observations share a cell. When the budget suffices, we determine the second-order price for generators that adapt to the entire sample. Over all laws on $M$ cells, the least bias of private sampling is $C_\star M/(n\varepsilon)$ to leading order as $M\to\infty$, $\varepsilon\to 0$ and $n\varepsilon/M\to\infty$, with $C_\star\approx 0.1544$; the rule that attains it adds no noise, and published rules give a constant of about $1$.</p>
  </details>
</div>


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
  <h3><a href="http://arxiv.org/abs/2612.17485v1">What OpenAI Privacy Filter Leaves Behind: Removes identifiers yet leaks identities</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-06T07:20:54Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Akshat Agarwal, Praneeth Vepokamma</p>
    <p><b>Summary:</b> The OpenAI Privacy Filter (OPF) is an open-weight model that detects and redacts per- sonally identifiable information in text. Its model card describes it as a data-minimization component, not an anonymization guarantee. We examine the gap between the two. On 254 court judgments from the Text Anonymization Benchmark with human labels, 51% of direct identifiers and 73% of quasi-identifiers survive OPF. Fine-tuning OPF on the domain removes most of what its labels cover (direct identifiers fall to 7%), but quasi-identifiers of a type it has no label for still survive 97% of the time. To ask what a better taxonomy would achieve, we per- fectly remove an extended set of quasi-identifiers (name, contact, location, age, dates, education, occupation, employer) from 300 synthetic professional profiles with census-drawn attributes. An attacker still recovers occupation in 99% of profiles and age to within two years in 58%, from attributes the taxonomy did not list, and picks the right person out of 100,000 candidates in 27% of cases, against 92% after OPF. A fixed taxonomy, however complete, minimizes what it lists but leaves the text far from anonymous.</p>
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
  <h3><a href="http://arxiv.org/abs/2612.07943v2">PANAME: An Open-Source Library for Evaluating the Privacy of AI Models</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-04T18:41:24Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Raphaël Couronné, Nicolas Berkouk, Benoît Marion, Aurélien Bellet, Antoine Boutet, Patrick Bordes, Hanene Brachemi Meftah, Tudor Cebere, Nicolas Charbonnier, Mathieu Dagréou, Thomas Darricau, Gohar Dashyan, Romain Darous, Gaspard Defréville, Cédric Eichler, Micha Gorelick, Corentin Larroche, Etienne Maheux, Lucas Magnana, Hugo Mania, Mohamed Maouche, César Pichon, Javier Rojas Balderrama, Tom Seimandi, Lucas Serrano</p>
    <p><b>Summary:</b> We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering a wide range of threat models and adversarial capabilities. The library also provides a standardized audit workflow: model integration, dataset specification, attack execution, risk measurement, and report generation. By promoting reusable implementations and reproducible evaluations, PANAME aims to support both research on privacy attacks and the practical assessment of AI models by organizations, including in the context of compliance with data protection regulations. We also seek to foster an active community of contributors to expand the library with new extraction methods and ensure that it remains up to date.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.07555v2">Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts</a></h3>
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
  <h3><a href="http://arxiv.org/abs/2612.06451v2">Understanding the Divergence Between Human and Synthetic Participants in Privacy Research</a></h3>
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
  <h3><a href="http://arxiv.org/abs/2612.05277v2">Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-03T09:00:04Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yilin Kang, Jian Li, Yong Liu, Jian Yang</p>
    <p><b>Summary:</b> Model-as-a-service inference is commonly applied in the field of Large Language Models (LLMs), requiring users to send input to a potentially untrusted service provider, which brings privacy concerns of the input. Differential Privacy (DP) is the \textit{de facto} standard of privacy protection, to guarantee the aforementioned input DP, input and output (logits) perturbation methods were proposed, while the connections between them are rarely studied. In this paper, focusing on softmax regression, the core of attention (key component of modern LLMs), we formulate Per-Query DP (PQDP) and propose Model-Dependent Input Perturbation (MDIP) method to guarantee input DP. We prove that MDIP is equivalent to output perturbation for the model release, and simultaneously protects the transmitted input under the $d_{\mathcal{X}}$ privacy regime. Furthermore, we connect MDIP with In-Context Learning (ICL) and propose model-dependent upper and lower label transformation bounds by introducing Jacobian, to the best of our knowledge, they are the first non-exponential upper bound without dimension, radius and perturbation magnitude assumptions and the first quantitative lower bound. Besides, we bring randomness to traditional deterministic ICL, and analyze the distribution of label transformation, under Gaussian, Laplace, and general isotropic random noise settings. Meanwhile, we show that the demonstration label DP, a vital problem in ICL, can be guaranteed by our proposed MDIP method, and the privacy budget can be diluted by our proposed the model-internal aggregation.</p>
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
  <h3><a href="http://arxiv.org/abs/2612.03551v2">A privacy-assessed synthetic cohort of longitudinal laboratory and diabetes-clinic histories: generation, fidelity, usefulness and limits</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-02T10:08:49Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> M. Amin Yazdi</p>
    <p><b>Summary:</b> Linked longitudinal laboratory and diabetes-clinic records are rarely available for independent research. We describe a synthetic cohort generated from the records of a clinical laboratory and a diabetes clinic covering 2012 to 2025. Edition 1 contains 194,745 synthetic patient histories, of which 12,456 carry a structured diabetes-clinic profile with medicines, vital signs, visit questions and clinical risk scores. Sequential conditional tree models generated the laboratory histories and a separate layer generated the clinic documentation. Models trained on the edition alone and tested on real held-back patients reached areas under the ROC curve of 0.729, 0.850 and 0.710 for a subsequent high glycated haemoglobin, fasting glucose and LDL cholesterol result. Privacy was assessed empirically by comparing patients whose records were used with patients whose records were not: membership could not be told apart from chance and no sensitive field was easier to infer for the former. The clinic layer remains distinguishable from real records, several clinic fidelity checks fail, the privacy rules were revised after earlier results were known, and the edition carries no formal privacy guarantee. The edition is licensed to named recipients; an evaluation sample is openly available.</p>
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
  <h3><a href="http://arxiv.org/abs/2612.00074v3">Polaris-Mist: Fast Reversible Privacy Gateways for Enterprise Cloud LLM and Agent Workflows</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762">
  <p><b>Published on:</b> 2026-11-30T08:02:08Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Jinyuan Liu, Zhicheng Zhao, Xinyi Han, Ziwen Ma</p>
    <p><b>Summary:</b> Engineering, legal, and finance teams increasingly send internal code logs, contracts, and client records to external cloud large language model (LLM) services and tool-using agents. To prevent data leakage without disrupting routine workflows, organizations need an inline data-loss-prevention (DLP) gateway that replaces personally identifiable information (PII), live software secrets, and multi-sentence commercial clauses with consistent placeholders within tens of milliseconds, and restores the original values when authorized responses return. Existing defenses fail to satisfy these requirements jointly: rule engines and short-span extractors miss multi-sentence business clauses, generative LLM scrubbers require seconds per document and remain vulnerable to prompt injection, and recent methods that convert causal LLMs into taggers by removing causal masks across all layers degrade pretrained recognition of unseen identifier formats while coupling code false-positive control with contract recall. We present Polaris-Mist, an inline reversible privacy gateway built for this workload. Polaris-Mist normalizes visual look-alikes and ligatures in a separate detection copy without altering the user's raw multilingual text, detects sensitive spans using either a compact native bidirectional encoder (Polaris-Mist-1B) or a selectively unmasked model (Polaris-Mist-8B) that keeps lower layers causal and opens only upper layers, applies separate score offsets for code secrets and prose clauses before sequence decoding, and hashes normalized names under a session key so stateless servers maintain multi-turn references while blocking leaks to external tools.</p>
  </details>
</div>

