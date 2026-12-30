
<h2>2026-12</h2>

<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.46744v1">Lower Bounds for Memorization, Privacy and Replicability from Not-So-Strong Data Processing Inequalities</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-29T14:57:02Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Vitaly Feldman, Xin Lyu, Kunal Talwar</p>
    <p><b>Summary:</b> Machine learning models are known to memorize significant amounts of information about their training data, including sensitive information that is irrelevant to the learning task. A natural approach to understand the amount of irrelevant memorization that is necessary for accurate learning is to lower bound the information that an accurate output must contain about its sample beyond the population parameters (or excess memorization, Brown et al. 2021). Such lower bounds are known for several classification problems (Feldman, Kornowski, and Lyu 2025), and Livni (2023) gives a lower bound of $\widetildeΩ(d/(nα^2)^5)$ on excess memorization for $d$-dimensional Boolean mean estimation with error $α$.
  We introduce a simple approach for proving lower bounds on excess memorization in estimation problems based on the strong data processing inequality (SDPI) framework in Feldman, Kornowski, and Lyu (2025). In contrast to the two SDPIs used there, we use a single SDPI between the population parameter and the sample. The contraction coefficient of this SDPI tends to one as the sample size grows, but we observe that this weak contraction suffices when the prior's uncertainty about the parameter is high. Using this approach we derive simple proofs of lower bounds for mean estimation, top-$k$ selection and principal component analysis (PCA). For example, estimating the means of $d$ independent Boolean coordinates with average error $α$ from $n$ samples requires excess memorization $Ω(d/(nα^2))$.
  As an application, we obtain simple lower bounds for private and replicable algorithms. We also give new lower bounds for replicable selection and PCA. In particular, for a constant replicability parameter, selecting $k$ out of $m$ coordinates with accuracy $α$ requires $Ω(k\log^2(m/k)/α^2)$ samples.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.46737v1">Sensing Privacy in ISAC: A General Design Framework Based on Misspecified CRB</a></h3>
   <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36">
  <p><b>Published on:</b> 2026-12-29T14:55:10Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Borui Du, Kaitao Meng, Kawon Han, Christos Masouros</p>
    <p><b>Summary:</b> Integrated sensing and communication (ISAC) introduces unprecedented privacy vulnerabilities, as it allows a passive sensing eavesdropper (Eve) to estimate target parameters from intercepted echoes. Existing sensing privacy designs mainly suppress or distort Eve's received signals. Less attention has been paid to how Eve's estimation accuracy is affected by the model misspecification arising from the lack of an explicit reference-channel model at Eve. In this paper, we derive the base station (BS) Cramér--Rao bound (CRB) and Eve's misspecified CRB (mCRB) of multi-target delay--Doppler (DD) estimation for multiple waveforms, incorporating the misspecification of Eve's channel model. We analytically characterize Eve's and the BS's physical sensing regions of interest (ROIs) and define a protected sector for sensing privacy within their overlap. Using these bounds, we optimize data-domain power allocation to maximize the worst-case ratio of Eve's mCRB to the BS's CRB in the protected sector under communication and legitimate sensing constraints, without requiring Eve's exact location. Numerical results show that, for orthogonal frequency division multiplexing (OFDM), the optimized allocation raises this ratio from -4.9 dB under uniform power allocation to 6.6 dB, indicating enhanced sensing privacy against Eve's estimation, whereas affine frequency division multiplexing (AFDM) and orthogonal time frequency space (OTFS) yield marginal gains.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.46454v1">MotionVIC: Privacy-Enhanced Video Individual Counting with Edge and Motion Vector Sensing</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-29T11:55:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Shang-Fu Chen, Tsung-Han Lin, Wen-Huang Cheng, Kai-Lung Hua</p>
    <p><b>Summary:</b> Video Individual Counting (VIC) aims to count the total number of unique pedestrians appearing in a video. Existing VIC datasets, however, rely on photometric imagery that retains identifiable appearance. We introduce MVCrowd, to our knowledge the first appearance-free VIC dataset and benchmark, consisting only of sparse edge maps and 2D motion-vector (MV) fields. It contains 34.5K frames and 306K pedestrian annotations across 18 indoor and outdoor scenes. Benchmarking representative MOT and VIC methods on MVCrowd reveals a core challenge, which we term cross-frame association ambiguity: without photometric appearance, pedestrian correspondence becomes substantially more difficult. To address this challenge, we propose MotionVIC, a motion-driven VIC framework that explicitly exploits the retained MV field for cross-frame association. Motion-Guided Deformable Cross-Attention (MG-DCA) guides cross-frame feature sampling toward motion-projected locations. A Motion-Aware Descriptor Encoder (MADE) then encodes MV direction and magnitude into pedestrian descriptors, while Geometry-Aware Flow Reasoning (GAFR) incorporates motion-derived geometry into optimal-transport matching. Together, these components exploit motion at the feature, descriptor, and matching levels. MotionVIC outperforms all evaluated MOT and VIC methods across all three counting metrics, demonstrating that sensor-observed motion can support reliable VIC without photometric appearance. Project page: https://shangfuu.github.io/MotionVIC/</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.46025v1">Exact Minimax Risk for Locally Private Unbiased Mean Estimation in the High-Privacy Regime</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Information Theory-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-29T06:23:20Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Hyun-Young Park, Sun-Moon Yoon, Si-Hyeon Lee</p>
    <p><b>Summary:</b> We consider unbiased estimation of the empirical mean of bounded scalar data under a local differential privacy (LDP) constraint.We characterize the exact minimax mean squared error (MSE) in closed form in the high-privacy regime $0<ε\leq 0.712$. For achievability, we propose a class of dithered sign mechanisms motivated by subtractive dithering. Each mechanism applies the sign mechanism of Kalinin and Steinberger (2025) with a random threshold and uses both the privatized sign and the chosen threshold to estimate the input. We show that every unbiased mechanism in this class has constant pointwise MSE, and minimizing this constant over the threshold distribution yields the optimized dithered sign mechanism. For the converse, the constant pointwise MSE reduces the proof of minimax optimality to finding a prior under which the optimized mechanism is Bayes-optimal. We identify a candidate among mean-zero priors by requiring that the optimized mechanism and a simple modification preserving privacy and unbiasedness have the same Bayesian MSE. Under this prior, we derive a dual lower bound on the Bayesian MSE and show that the optimized mechanism attains it throughout the high-privacy regime.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.45970v1">Privacy Leakage Before Exact Recovery: Spatiotemporal Mutual Information Bounds for Decentralized Federated Learning</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Distributed, Parallel, and Cluster Computing-5BC0EB">
  <p><b>Published on:</b> 2026-12-29T05:33:47Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Han Sun, Chenyu Zhang, Xinchen Lyu</p>
    <p><b>Summary:</b> Decentralized federated learning (DFL) removes the server but does not remove privacy leakage; it redistributes leakage over the communication graph and makes privacy exposure a spatio-temporal process. In this setting, honest-but-curious colluding nodes accumulate information by observing repeated exchanges over time, and two collusion sets of the same size can induce sharply different risks when they occupy different positions in the topology. This paper develops a mutual-information framework for quantifying that finite-horizon, placement-dependent leakage gap. Starting from the recursion for decentralized stochastic gradient descent (D-SGD), the paper derives a protocol-exact stacked observation model for colluding nodes. The resulting theory yields a projection bound on cumulative leakage under a quadratic Gaussian model. It also clarifies how posterior uncertainty contracts before ideal noiseless exact recovery is even conceivable. At a one-bit threshold, adding this bound raises the low-leakage certification rate from 54.2% to 84.8%. Earlier observations can help a coalition suppress interference in subsequent aggregate messages and reverse leakage rankings before exact recovery. Across five topology classes, a structural criterion established or ruled out second-round reversals in 94.3% of comparisons where neither coalition could isolate the target input. Experiments on MNIST, CIFAR-10, and CINIC-10 show that, under aggregation, coalitions selected by Gaussian mutual information achieve higher mean image reconstruction quality than those selected by distance. On CINIC-10, initial gradient separability is associated with higher mean reconstruction quality at matched distances. The overall security implication is that DFL privacy is jointly determined by topology, placement, and horizon rather than by collusion-set size alone.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.44822v1">Privacy-Preserving Edge-Cloud Agent Collaboration through Commitment-Boundary Verification</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-28T13:13:29Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Tao Huang, Guosen Wu, Yibo Liu, Xu Yang, Guolong Zheng, Chen Hou</p>
    <p><b>Summary:</b> Tool-augmented agents acting on private user records under complex policies face a sharp tension between cloud privacy exposure and standalone edge policy errors. Existing privacy-preserving frameworks adopt redacted cloud planning, inducing a structural deadlock. Removing sensitive entities and temporal cues blinds remote planners to relational semantics, whereas maintaining multi-turn coherence requires persistent aliases that expose linkable entity graphs to an honest-but-curious provider. Keeping plaintext local also defeats uncertainty routing because compact edge models exhibit silent overconfidence, yet routine read-only queries execute reliably while policy violations concentrate at commitment boundaries. Exploiting unidirectional privacy asymmetry, we propose Privacy-Preserving Control Offloading, a control-to-local paradigm where the edge retains plaintext execution authority while a stateless cloud critic audits only committal drafts over per-call randomized aliases, relation-preserving abstractions, and a fail-closed barrier, downlinking compact conditional branches resolved locally after rolling back polluted draft reasoning. Across diverse policy domains and external tool suites without domain engineering, our framework markedly surpasses redacted cloud planning, matches plaintext cloud reliability with far fewer remote calls, eliminates direct literal disclosure and cross-call alias linkability without a privacy utility tax, resists frontier inference attacks, and substantially accelerates edge execution.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.44616v1">PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-28T10:34:10Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Peng Ying, Zhongnian Li, Xinzheng Xu, Zhixiao Wang</p>
    <p><b>Summary:</b> When LLM agents combine specialized skills, intermediate outputs may contain both the findings needed for subsequent decisions and sensitive records. Cross-skill authorization ambiguity arises when users authorize each step of a workflow without specifying which parts of these outputs the agent may share with a given recipient. This ambiguity can lead to privacy leakage even when the agent delivers the correct results to the intended recipient. Strict controls can block legitimate submissions, while permissive checks may miss sensitive fields in attachments. We introduce PrivRepair, a runtime privacy defense for multi-skill workflows based on task-aware bidirectional tracing and repair. From the full task history, PrivRepair infers task requirements and permitted disclosures for each purpose and recipient. It traces dependencies backward from the current operation and forward from restricted fields to identify potential disclosure paths. PrivRepair recommends changing output fields or script settings along those paths. The agent checks that the regenerated file omits restricted fields and retains required content. We compare PrivRepair with no defense on SkillRelay and CompoSkill using Qwen3.8-Flash in OpenClaw. Across the two benchmarks, mean confirmed leakage falls from 59.90% to 1.04% and mean safe task success rises from 39.32% to 91.93%.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.44592v1">The Price of Joint Differential Privacy in Bandits</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> 
  <p><b>Published on:</b> 2026-12-28T10:10:36Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Chi Quan Luu</p>
    <p><b>Summary:</b> In a bandit problem with one new person per round, joint differential privacy (JDP) protects each person's data against all the others, who do not see that person's arm. Trace privacy is stronger: it protects the same data even if a log of all arms is visible. For $K\ge2$ arms, $T\ge K$ people, $0<\varepsilon\le1$ and $0<δ\le1/(100T)$, we show that the minimax regret under $(\varepsilon,δ)$-JDP is, up to logarithms of $K$, $T$ and $1/δ$, $\min\{T, (KT)^{1/2}+1/\varepsilon+\min\{K^{1/3}T^{2/3}, K^{1/2}(T/\varepsilon)^{1/3}\}\}.$ Up to these logarithms, privacy adds at most $K^{1/2}/\varepsilon$ to the nonprivate rate $(KT)^{1/2}$, against $K/\varepsilon$ for visible arms. Under pure JDP ($δ=0$) privacy can still add a term of order $K/\varepsilon$, but hidden arms help at short horizons: for $T=K^2$ and $\varepsilon=1/K$ the rate is $K^{5/3}$, against $K^2$ for visible arms. The two guarantees have the same rate for $T\ge K/\varepsilon^2$ and for constant $\varepsilon$. For fixed $K$ and privacy levels $0<\varepsilon_T\le1$, pure JDP permits the optimal nonprivate coefficient of $\log T$ on every fixed i.i.d. instance with rewards in $[0,1]$ if and only if $\varepsilon_T\log T\to\infty$. The gap between JDP and trace privacy also refutes a lemma that Vietri et al. use to derive lower bounds for private reinforcement learning. For every number of states and steps, their regret and PAC lower bounds fail on finite runs with many actions and small $\varepsilon$, if the constants are uniform in both. Hiding one action at a time gives a pure JDP sample bound whose privacy term is logarithmic in the action count. We also treat fixed-sample identification of a good arm, private contexts, and linear bandits with fixed arms of rank $d$, where $(\varepsilon,δ)$-JDP with $0<δ<1$ adds at most $d^{1/2}/\varepsilon$ up to logarithms of $K$, $T$ and $1/δ$.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.44538v1">InvFace: Privacy-Preserving Face Recognition using Identity-Distilling Inversion</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computer Vision and Pattern Recognition-F9C80E">
  <p><b>Published on:</b> 2026-12-28T09:28:32Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yichun Zhou, Yuxi Mi, Jianqing Xu, Qiuyang Yuan, Xuan Zhao, Shouhong Ding, Rizen Guo, Jun Wang, Jingyun Zhang, Shuigeng Zhou</p>
    <p><b>Summary:</b> Sharing unprotected images for face recognition can expose sensitive visual information beyond what is needed for identity comparison. Existing protection methods transform face images into identity-preserving and visual-obscuring representations, yet their effectiveness is validated mainly empirically, leaving privacy disclosure unquantified. This paper proposes a stepwise paradigm that decomposes monolithic protection into explicit, atomic transitions whose cumulative effects are auditable. It is instantiated as a novel protection method, InvFace. InvFace performs identity-distilling inversion, where an identity-conditioned diffusion model, inverted without the identity condition, produces noise-like yet recognition-exploitable latents. This is followed by mirrored classifier-free guidance, which strengthens identity retention and disrupts direct recovery, and quantization, which makes the representation finite-valued. Taken together, this design admits information-theoretic bounds on visual disclosure beyond identity and generic reconstruction error. Extensive experiments show that InvFace matches leading prior works in recognition utility while providing stronger resistance to multiple reconstruction attacks.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.43870v1">MedMAP: A Medically Grounded Multi-Modal Benchmark for Modality-Asymmetric Privacy</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-27T18:45:10Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kaushik Ningappa Doddamani, Karthick Krishna Mahendran, Janardhan Kulkarni, Abhradeep Guha Thakurta, Saurav Prakash, Krishna Pillutla</p>
    <p><b>Summary:</b> Multi-modal data is increasingly used in high-stakes domains such as healthcare, where different modalities often exhibit unequal privacy sensitivity. For example, clinical text reports or patient attributes may require stronger privacy protection than imaging data, while also containing highly informative signals for downstream prediction tasks. We study this setting of modality-asymmetric privacy, where only a subset of modalities is endowed with strong differential privacy (DP) guarantees. We introduce MedMAP, a medically grounded benchmark for modality-asymmetric privacy comprising multi-modal healthcare datasets (MIMIC-CXR, ABIDE, and PAD-UFES-20) spanning diverse modalities, prediction tasks, and subpopulations. MedMAP standardizes protected modalities, privacy units, baselines, and evaluation protocols, enabling reproducible evaluation of privacy-utility tradeoffs in this setting.
  We find that the added utility of the protected modality varies substantially, yielding large gains for ABIDE and PAD, but modest gains for MIMIC. Under formal privacy protection, how much of this additional utility is retained depends strongly on the task and privacy budget. None of the mechanisms we tested are uniformly dominant, and aggregate privacy-utility trends need not hold across heterogeneous subpopulations. These results show that conclusions about modality-specific privacy depend materially on the task, the predictive value of the protected modality, privacy budget, and subpopulations, motivating standardized evaluation across these conditions.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.43684v1">Privacy-Preserving Adaptive-Regularized Federated Latent Factorization of Tensors for Large-Scale Dynamic Weighted Directed Networks</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-27T15:18:51Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Yaqian Zhan, Jialan He, Tianzhu Chen</p>
    <p><b>Summary:</b> Large-scale dynamic weighted directed networks (DWDNs) encode time-varying interactions in recommender systems, Web services, and online social networks. Latent factorization of tensors (LFT) represents a DWDN as a high-dimensional incomplete tensor and recovers its latent structure through low-rank factors. Conventional LFT requires distributed interaction data to be collected centrally, which can expose private information. Federated learning (FL) provides an alternative by keeping raw data with their owners and coordinating only model updates. Federated LFT applies this paradigm by retaining local factors at clients while coordinating shared factors through a server. However, its uniform regularization coefficient does not account for differences in the amount of training data supporting individual factors. We therefore propose adaptive-regularized federated latent factorization of tensors (AR-FedLFT). AR-FedLFT retains the basic federated LFT architecture and replaces uniform regularization with bounded, data-density-aware penalties. Factors supported by fewer observations receive stronger regularization, while clipping prevents excessive shrinkage. In reported comparisons on Yelp, CDs, Network6a, and Network7a, AR-FedLFT obtains lower RMSE and MAE values than seven representative federated recommendation baselines on all four datasets. These results indicate that AR-FedLFT is a competitive, low-overhead approach to privacy-oriented representation learning in large-scale DWDNs.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.43669v1">Finite-Key Side-Channel-Secure Quantum Key Distribution with Asymptotically Optimal Privacy Entropy</a></h3>
  
  <p><b>Published on:</b> 2026-12-27T15:08:01Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Cong Jiang, Xiang-Bin Wang</p>
    <p><b>Summary:</b> We propose a unified side-channel-secure quantum key distribution protocol with asymptotically optimal privacy entropy (AOPE-SCS). The protocol supports two encoding methods, intensity coding (IC) and phase coding (PC). A single proof establishes composable finite-key security for both methods against arbitrary coherent attacks. Using a common two-state virtual-source model, we combine complex operator interpolation with continuous binomial spectral filtering to preserve coherence between the error-free and bit-error subspaces. Both methods use all retained rounds for key generation without random test sampling. We compare finite-key rates with Gram benchmarks at matched one-way reconciliation cost. In simulations with $10^{12}$ pulse pairs and $4\%$ misalignment, both methods achieve more than $99\%$ of their respective asymptotic Gram-matrix limits at $100$ km. At this distance, the IC and PC methods achieve $2.05$ and $4.41$ times the key rates of the corresponding earlier protocols, respectively. The maximum distance for a positive key increases by $36$ km for IC and $47$ km for PC. PC gives higher rates at low misalignment, while IC tolerates larger phase errors.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.41523v1">Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-24T20:30:54Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mohammad Shahab Uddin, A M Mahmud Chowdhury</p>
    <p><b>Summary:</b> Shadow-model membership inference attacks (MIAs), such as RMIA and the reference attack, are widely used to audit differentially private (DP) training. An audit should measure what an attacker can learn without knowing the randomness used in training, the same assumption behind the DP-SGD guarantee. If the shadow model is trained with the target's DP noise, it no longer does. We study the effect of shared noise on audits of DP-adapted language models. For last-layer adaptation of Pythia-1B at epsilon = 0.1, the RMIA AUC is 0.73 when target and shadow use the same seed, and drops to 0.51 when only the shadow's seed changes. At epsilon = 8 with default settings the effect is largest for the last layer, smaller for LoRA and smallest for prefix tuning, but with prefix tuning tuned to the validation loss published by a recent benchmark, the inflation on GitHub grows to 0.23. We also observe it on GPT-Neo 125M and OLMo 1B. Re-seeding the shadow's noise alone reproduces the full drop, while re-seeding only the batch order has no measurable effect, and comparing noise tensors confirms that the shadow receives the target's Gaussian draws. At epsilon = 0.1 and 1, the shared-seed AUC exceeds the largest AUC any test on a single epsilon-DP model can reach, a cheap one-sided check for shared randomness that cannot flag anything at epsilon = 8, where the ceiling is close to 1. Shared initialisation is known to inflate attacks on non-private models; we measure shared noise for DP-SGD adaptation of LLMs and recommend an independent noise seed for every shadow model. In the benchmark's released code a shared seed is the default, and its published RMIA AUCs are close to our shared-seed values in several settings, though not in all of them. This does not establish which seeds the published runs used. Our experiments are small, and those on language models use a single code base.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.41413v1">A Privacy-Preserving Framework using Non-Interactive Proofs of Knowledge for End-to-End Secure Authentication in Open Banking</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Networking and Internet Architecture-04E762">
  <p><b>Published on:</b> 2026-12-24T18:46:06Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Dong Bui-Huu, Thang Trinh-Cao, Vinh Pham-An, Tan Le-Nhat, Khuong Nguyen-An</p>
    <p><b>Summary:</b> Open Banking exposes customer-permissioned accounts to licensed third parties through application programming interfaces (APIs), yet customers often authenticate with stored passwords or bearer artifacts that impersonate their holder when stolen. NIPoK-SE is a privacy-preserving framework that removes this class of credential: the customer proves knowledge of a long-term secret with a Schnorr non-interactive proof of knowledge (NIPoK) over edwards25519, and the bank stores only the public key, so, under the discrete-logarithm assumption in the random oracle model, a credential-database leak yields no impersonation capability. By design, the witness stays in a sealed software wallet (authenticated encryption with an off-heap key; client device assumed uncompromised), and the Fiat-Shamir challenge binds every proof to a one-time nonce, the server's Transport Layer Security endpoint, and both identities. A Security Envelope integrates the proof into the OAuth 2.0 flow with pushed authorization requests, proof keys for code exchange, signed responses, and certificate-bound tokens. Formal assurance spans three tiers: the $Σ$-protocol core is machine-checked in EasyCrypt, the composed authentication step is bounded in CryptoVerif, and all seven end-to-end ProVerif queries hold; the models omit the prover identifier. On one workstation, verification takes 67.2 $μ$s, within 5% of an Ed25519 check, in a 96-byte payload ${\approx}35\times$ smaller than a post-quantum baseline. Over six replicate blocks, NIPoK-SE serves 83-87 journeys/s at the testbed limit, like the application-layer signature baselines, and 1.2-4.6 times password login, depending on its Argon2id parameters, with median 99th-percentile latency below 120 ms across the 30-60% operating band, without emulated wide-area delay.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.41260v1">Utility-Guided Knowledge Sharing for Efficient and Privacy-Preserving Edge-Cloud Collaboration</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computer Science and Game Theory-5BC0EB">
  <p><b>Published on:</b> 2026-12-24T17:04:47Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kaixuan Sun, Kangkang Sun, Xiuzhen Chen, Jianhua Li, Feng Sang</p>
    <p><b>Summary:</b> In edge-cloud systems, sharing private edge knowledge with cloud large language models (LLMs) requires balancing utility, privacy, and communication. We propose DUPLEX, a differentially private framework for edge-to-cloud knowledge sharing. Each client distills knowledge from its local small language model (SLM) into a lightweight proxy using a dynamic subspace selection algorithm. The algorithm builds on a second-order analysis showing that updating more parameters may not reduce the loss further when curvature and privacy noise outweigh gains in gradient alignment. Guided by this analysis, the DUPLEX controller predicts loss changes for updates within the cumulative upload budget, tests the top candidates on unlabeled public inputs, and applies the update with the lowest measured loss. After distillation, each client retains only the public inputs on which the proxy and SLM agree. It uploads the corresponding input indices along with the updated proxy weights. Finally, the cloud reconstructs each proxy and its teacher set and uses both to train the LLM. Across three tasks, two cloud models, and two privacy budgets, DUPLEX-Half improves mean cloud ROUGE-L by 5.03 points over FedSVD, the strongest baseline, while reducing total communication by 92.6%. These results show that DUPLEX effectively balances utility, privacy, and communication.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.40942v1">Consequences of information advantage in decision models and the social benefits in privacy</a></h3>
  
  <p><b>Published on:</b> 2026-12-24T13:02:22Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Izat B Baybusinov, Qiao Ke, Hao Liu, Xiaoqi Zhang, Yi-Cheng Zhang</p>
    <p><b>Summary:</b> We examine the information effects on collective decisions between independent interacting agents. We distinguish the information of an agent's own available actions from the information of the other agents' preferences and study an iterative negotiation process under restricted access to the latter. In this models information transmission reduces the social cost if the information about one's preferences is kept private. Access to another agent's preferences allows for strategic advantage. An agent can leverage it to improve its standing at the expenses of society. As comparison we consider the minimal social cost solution, where the sum of all agents' costs is minimized. In this framework we obtain qualitative results on the information effects on social costs and we find that a privacy constrained decentralized system can be effective in terms of the social cost. We believe the results provide a framework to measure the distinct effects of information availability and information asymmetry.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.40465v1">Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-24T07:16:44Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Haotian Chen</p>
    <p><b>Summary:</b> Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memory store and later answers against it. To locate where authorization is lost, we hold the model fixed and vary the write path: explicit decisions, the same decisions replayed through a memory system's API, or the system's default ingestion. Across nine models, three findings emerge. Models follow authorizations they are given but struggle to infer and sustain them, and make divergent default choices without user-specific evidence. Correct decisions do not guarantee compliant states: replay reproduces the explicit decisions almost exactly, yet default ingestion leaves Mem0 stores 37-57 points less privacy-compliant for every model, whatever its adherence, and the gap persists when the simulated-default facts are excluded (27-63 points); privacy instructions and deletion capability narrow it, at a cost in authorized retention. Lifecycle failures cascade: expired memories escape later deletion requests while remaining readable by id. Auth2State extends memory evaluation from what agents can remember to what they are allowed to keep.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.40349v1">Graphs Gossip: Structural Privacy Leakage in Federated Graph Neural Networks</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-24T05:26:25Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Guizhen Yang</p>
    <p><b>Summary:</b> Federated Graph Neural Networks (FedGNNs) have emerged as a promising paradigm for enabling collaborative graph learning across decentralised data sources without directly exposing raw data. While significant efforts have been devoted to improving their utility and incorporating standard privacy-preserving techniques, we argue that a deeper, structural sensitive privacy is emerging induced by the interplay between GNN-specific characteristics (e.g., message passing, structural dependencies, homogeneity, heterogeneity) and the federated scenarios.
  In this paper, we highlight a underexplored dimension of privacy risks in FedGNNs, focusing on how the GNN-specific characteristics can inadvertently leak sensitive structural and semantic information. We first analyse how GNN-specific characteristics manifest in federated graph learning. Then, we discuss the new attack surfaces and privacy issues introduced by the evolution of GNN-specific characteristics in FedGNNs under various federated settings. Finally, we review existing defense strategies on privacy-preserving in FedGNNs and discuss open challenges and future research directions.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.39922v1">Differential Privacy for Antennas (DPA): A Physical Layer Privacy Metric for Secure Communication</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-23T20:13:12Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Omar Ansari, Muhammad Naveed Aman</p>
    <p><b>Summary:</b> Physical layer security (PLS) exploits the characteristics of wireless propagation and antennas to provide security at the waveform level. This work addresses transmitted symbol privacy, namely an eavesdropper's ability to distinguish between transmitted symbols. Existing PLS techniques are assessed via metrics such as bit error rate (BER), secrecy capacity, mutual information leakage, and physical layer randomness (PLR). While these characterize reliability, secrecy, leakage and statistical randomness, they do not quantify symbol distinguishability at an eavesdropper. Differential privacy (DP) provides measurable privacy guarantees by limiting how much an observer can infer about an input from its output, and has been successfully used in statistical data release and machine learning. We therefore introduce DP as a novel privacy metric for directional modulation (DM) based PLS systems. Modeling the eavesdropper channel as a binary symmetric channel (BSC), we derive a closed-form relationship between the privacy budget and eavesdropper BER and study its analytical properties. Perfect differential privacy is achieved if and only if BER equals 0.5, challenging the common practice of reading a high eavesdropper BER as strong security without considering its proximity to 0.5. To bridge theoretical privacy with practical cryptographic security, physical layer randomness is further employed to derive DP bounds. Results based on NIST statistical randomness testing (STS) show that only BER values in the interval [0.49, 0.51] satisfy all randomness requirements, yielding an equivalent DP budget, i.e., an eavesdropper advantage of 1% over random guessing, or a normalized worst-case distinguishability of 2% from Eve's perspective. Finally, simulation and experimental results suggest that several high BER DM techniques reported in the literature correspond to weaker privacy guarantees.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.39364v2">With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-23T15:38:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Mattia Tamiazzo, Tommaso Danieli, Simone Milani</p>
    <p><b>Summary:</b> Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accuracy unless replay is used. This paper proposes a task-specific adapt-and-modulate strategy for continual gait identification: after the first task the backbone is frozen, each task trains only a Low-Rank Adaptation (LoRA) adapter pair, and a CDML layer modulates the embedding with a per-task secret; Wavelet Generative Replay (WGR) can further replace stored samples with synthetic ones. We evaluate the proposed configurations against replay, regularization, and MIA-defense baselines on three IMU gait datasets (whuGAIT, UCI-HAR, WISDM) with a convolutional and a selective state-space backbone (FB-Mamba), under six inference attacks. With the correct task configuration, adding adapters to CDML improves final mean identification accuracy by 20.5 to 51.5 percentage points across the six dataset--backbone combinations. Moreover, under four different adversarial scenarios with increasing levels of access, membership inference performance remains close to chance when the attacker lacks the task-specific components or possesses those of another task. In contrast, conventional CL adapters and replay-based strategies mitigate forgetting but, without CDML, exhibit greater information leakage.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.39085v1">Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Machine Learning-662E9B">
  <p><b>Published on:</b> 2026-12-23T13:28:24Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Igor Santos-Grueiro</p>
    <p><b>Summary:</b> Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping the memory, because it also resets the randomness that kept the agent's choices consistent. We define this price of forgetting, the extra leakage of exact deletion, in bits. We prove that, when sessions repeat the same task, a tool storing only a secret seed independent of the user avoids it, and that a memory that only copies past choices never makes deletion worse than having no memory; Lean checks the main steps. Across nine models, three environments built on published agent benchmarks and memories written with the prompts of two deployed memory systems, deleting the memory halfway through fifteen sessions lets the service see 0.35 (95% interval 0.32-0.38) more of the user's three to five acceptable options than keeping it, when the user asks for a repeat purchase and result lists are reordered between sessions. Memory systems should therefore delete the user's data and keep the seed.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.38528v1">The VoicePrivacy 2026 Challenge: Advancing Privacy and Utility in Multilingual Voice Anonymization</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Sound-D91E36">
  <p><b>Published on:</b> 2026-12-23T08:02:36Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xiaoxiao Miao, Natalia Tomashenko, Xin Wang, Michele Panariello, Ridwan Arefeen, Sarina Meyer, Emmanuel Vincent, Nicholas Evans, Junichi Yamagishi, Massimiliano Todisco</p>
    <p><b>Summary:</b> The 2026 edition of the VoicePrivacy Challenge evaluates voice anonymization while preserving linguistic content and emotion. The challenge comprises an English track and a new multilingual track covering English, French, German, and Spanish. We describe the tasks, evaluation protocol, baselines, and 23 systems submitted by 13 teams, and report the organizers' reproduced results under stronger, domain-aware speaker-verification attackers. Privacy and utility are evaluated through speaker verification, speech recognition, and speech emotion recognition. In both tracks, the submitted systems that cascade automatic speech recognition (ASR) and text-to-speech (TTS) modules achieve high privacy-protection performance in general, while their emotion-preservation performance varies substantially. A cross-language analysis of Track 2 demonstrated that English yields lower speaker-verification error rates than the others for most multilingual ASR+TTS systems, even though the result is confounded by differences in attacker training and evaluation data. A cross-emotion analysis showed that, for several submitted systems, the sad emotion is the most challenging to preserve in the anonymized utterances. Additional results also expose limitations of assessing privacy and emotion using separate corpora. These findings motivate future joint privacy-utility assessment with the same utterances and better-balanced attacker training resources across languages.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.38402v1">The Tell in the Ring: Rethinking Monero's Ring Privacy via Mining Rewards</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-23T06:02:34Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Qishuang Fu, Hang Zheng, Yuexin Xiang, Ying-Teng Chen, Joseph K. Liu, Shirui Pan, Qin Wang, Weiqing Wang, Tsz Hon Yuen</p>
    <p><b>Summary:</b> Monero hides the true spend of each input among ring members (16 by default). Yet mining rewards expose extra public information: (i) Coinbase reward amounts are public, and (ii) P2Pool payout records reveal the recipient addresses of reward outputs. We empirically track those reward outputs in regular transaction rings using Monero main-chain data and public P2Pool records from Aug. 2022 to Jun. 2026, covering 36.9M transactions and 78.2M input rings. Surprisingly, P2Pool outputs account for only 4.65% of ring members but appear in 55.92% of regular transactions. We further identify two privacy leakages from this public reward metadata. First, public reward amounts deterministically exclude 730,753 candidates across 608,458 single-input transactions, shrinking four 16-member rings to eight candidates each (half!). Second, public payout addresses reveal cross-ring linkage: in 52.09% of eligible multi-input transactions, same-address candidates exactly match that address's latest mature reward batch, compared with 1.89% expected under random selection. Our results show that mining rewards leave a persistent tell in Monero rings, greatly weakening claimed ring privacy.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.37647v1">About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-22T18:20:12Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Dimitri Staufer, Meira Gilbert, Mareike Lisker, Hadi Asghari, Bettina Berendt, Kirsten Morehouse</p>
    <p><b>Summary:</b> Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why CTPs are referenced in messages to CAs, we introduce DRIP, a taxonomy that categorises CTP-related messages along four dimensions: Domain (the social context of the request, e.g., legal or financial), Referent (the kind of CTP discussed, e.g., named other), Identifiability (how readily the CTP can be identified, e.g., directly identifiable), and Purpose (what the CA is asked to do, e.g., edit or transform material). We develop a pipeline that screens messages for CTPs and annotates them along these dimensions. Applied to WildChat-4.8M, the pipeline classified 65% of screened messages (200,829 of 308,962) as involving CTPs and found more than 370,000 directly identifiable CTP referent annotations. DRIP subcategories co-varied: how and why CTPs are discussed often depends on the referent type (e.g., fictional character vs. named other). This co-variation points to cross-sections of DRIP that may pose a greater risk of privacy violations and other harms. To illustrate, we examine real WildChat messages from these cross-sections and show how targeted harm assessments could be conducted. Ultimately, we argue that evaluating and governing CAs requires looking beyond the user to the people who are discussed but absent, and that risk is concentrated in particular kinds of CTP references rather than spread evenly across them. DRIP offers a shared vocabulary for identifying those cases and directing safeguards toward them.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.37600v1">Inference Privacy Norms for Multi-Agent Coordination</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Multiagent Systems-662E9B">
  <p><b>Published on:</b> 2026-12-22T17:58:14Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Puspanjali Ghoshal, Rajdeep Niyogi</p>
    <p><b>Summary:</b> Multi-agent coordination requires information sharing that may expose private attributes beyond the intended purpose. Existing approaches either regulate disclosure through privacy mechanisms or specify purpose-based access policies, but generally do not integrate purpose-dependent disclosure norms with quantitative, channel-level inference control during coordination. We propose an inference-privacy framework that unifies these aspects by treating the coordination purpose as an explicit constraint on the message-release channel. The framework distinguishes three release norms: permitted, conditionally permitted, and forbidden; and realizes them through norm-specific mechanisms: truthful release, minimum-distortion leakage-constrained release, and uniform release, respectively. We establish theoretical guarantees for history level privacy leakage accumulation, sequential norm compliance and minimum distortion based enforcement of the norms. Further, experiments on synthetic and real-world electricity-consumption datasets have been conducted to evaluate leakage, adversarial attack accuracy, and coordination utility. Comparisons with representative baselines demonstrate enhanced coordination utility with comparable privacy protection while preserving the distinctions in disclosure across the norms.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.36899v1">WorkX: A Privacy-first and Cost-efficient AI Assistant</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Computation and Language-04E762"> <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B">
  <p><b>Published on:</b> 2026-12-22T12:15:49Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b>  DreamX Team, Yong Wang, Xiangxiang Chu, Ziyu Ma, Bin He, Xuecai Hu, Renda Li, Yiming Hu, Hailang Huang, Fei Wei, Guangchao Guo, Zhihao Chen, Yongjia Yu, Tongwen Huang</p>
    <p><b>Summary:</b> As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device and cloud inference. At each turn, WorkX selects a model based on reasoning complexity and anticipated tool use. WorkX maintains model-specific working contexts over a shared execution history, enabling incremental context updates across model switches under different token budgets. Building on this shared history, the desktop client provides a unified view of tool calls and generated artifacts, allowing users to steer ongoing tasks in real time. To sustain efficient inference within the computational and thermal limits of consumer devices, WorkX combines mixed-precision quantization, speculative decoding, hierarchical state caching, and adaptive thermal control. We compare hybrid and cloud-only inference across nine simulated multi-turn conversations. Hybrid inference reduces cloud token consumption by 42.61% and estimated API charges by 38.05%, while the mean composite score decreases from 95.53 to 86.44. In separate on-device tests, our optimizations yield decoding speedups of 2.83x on LFM3-1.7B and 3.40x on MiniCPM-V-4.7-35B-A3B over their respective BF16 baselines. These results suggest that local-cloud collaboration can help desktop agents balance task performance and inference efficiency.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.36328v1">hierPSI: Privacy-Preserving Threat Intelligence Sharing via Hierarchical Private Set Intersection</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-22T05:41:05Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Muhamad Felemban</p>
    <p><b>Summary:</b> Coordinated cyber-attack campaigns routinely reuse network infrastructure across victims in multiple sectors, making the cross-organizational comparison of IP blacklists a powerful mechanism for collective defense. However, direct disclosure of blacklists is inhibited by privacy, competitive, and regulatory constraints, as each list encodes sensitive information about an organization's monitoring topology and incident history. We formalize the \emph{collaborative detection problem} as a multi-party intersection over private blacklists $\mathcal{I} = \bigcap_{i=1}^{m} \mathcal{B}_i$ and introduce \hierPSI{}, a hierarchical Private Set Intersection (PSI) framework that exploits the two-level structure of IPv4 addresses under CIDR. \hierPSI{} operates in two phases: a subnet-level PSI over /24 network prefixes identifies the set $S^{*}$ of commonly observed subnets, followed by a host-level PSI executed only within each $s^{*}\!\in S^{*}$ to recover exact intersecting addresses. The resulting communication complexity is $O\!\bigl(\frac{n}ρ\cdotκ+ |S^{*}|\cdotρ\cdotκ\bigr)$, where $ρ$ is the average hosts-per-subnet ratio, and $κ$ the cryptographic element size, yielding reductions of up to $97\%$ relative to flat PSI when malicious activity is concentrated in a small fraction of the address space. We prove simulation-based security against semi-honest adversaries in the $\PSI$-hybrid model, characterize the leakage profile of the hierarchical decomposition, and present a detailed worked example involving three cooperating Security Operations Centers.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.35929v1">A Privacy Washing Evaluation Framework</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36">
  <p><b>Published on:</b> 2026-12-21T22:06:40Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Ana-Maria Cretu, Patricia Guerra-Balboa, Thorsten Strufe, Carmela Troncoso, Frederik Armknecht, Aurélien Bellet, Robin Berjon, Asia Biega, Sébastien Gambs, Georgi Ganev, Johanna Gunawan, Seda Gürses, Bailey Kacsmar, Yves-Alexandre de Montjoye, Felix Morsbach, Lucy Qin, Kris Shrishak, Hinako Sugiyama, Vanessa Teague, Michael Veale, Rui-Jie Yew</p>
    <p><b>Summary:</b> Privacy washing happens when an organization claims to implement measures to protect privacy while omitting potential harms that remain in spite of the measures, or are introduced by them. We propose a methodology to help data protection officers, regulators, researchers, and journalists recognize privacy washing, illustrated with real-world examples.</p>
  </details>
</div>


<div class="arxiv-entry">
  <h3><a href="http://arxiv.org/abs/2612.35786v1">Understanding Interdependent Privacy in LLM Use</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/HumanComputer Interaction-D91E36">
  <p><b>Published on:</b> 2026-12-21T20:14:07Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Xiao Zhan, Hana Kopecka, Guangzhi Sun, Jose Such</p>
    <p><b>Summary:</b> Everyday use of large language models (LLMs) often involves information about people beyond the user, raising interdependent privacy concerns. We investigate how users disclose others' information and understand its privacy implications through a mixed-methods survey of 527 LLM users, grounded in specific disclosure incidents using the Critical Incident Technique. We show how others' information enters LLM interactions across interpersonal, medical, and occupational domains, and how participants commonly framed these disclosures around urgent practical, caregiving, and emotional goals, with privacy considerations often less pronounced in their retrospective accounts. We identify a gap between responsibility and control: users see themselves as responsible for protecting others' privacy yet effective control lies largely with platforms. We position interdependent privacy as a top-level concern for LLM design and governance, calling for context-sensitive consent approaches, accountability aligned with control, and technical and conceptual work to protect affected people throughout the data lifecycle.</p>
  </details>
</div>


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
  <h3><a href="http://arxiv.org/abs/2612.16509v2">Observation-Rooted Digital Twins: A Formal Theory of Privacy and Decoupling</a></h3>
  <img alt="Category Badge" src="https://img.shields.io/badge/Artificial Intelligence-662E9B"> <img alt="Category Badge" src="https://img.shields.io/badge/Cryptography and Security-D91E36"> <img alt="Category Badge" src="https://img.shields.io/badge/Computers and Society-5BC0EB"> <img alt="Category Badge" src="https://img.shields.io/badge/Databases-5BC0EB">
  <p><b>Published on:</b> 2026-12-10T10:33:48Z</p>
  <details>
    <summary>More Details</summary>
    <p><b>Authors:</b> Kudakwashe Dube</p>
    <p><b>Summary:</b> Digital Twins (DTs), continuously updated software models of physical assets, devices, and people, guide control and decisions across non-human and human domains, where varying data sensitivities impose competing security, privacy, and autonomy demands. The challenge is unifying non-human and human DTs in one formal model stopping sensitive raw traces from leaking into reasoning while governing actuation versus human agency. Existing DT work anchors on closed-loop asset designs coupling sensing to actuation and treats privacy as external access control rather than a structural invariant. We formulate an observation-rooted theory for the Eidolon Digital Twin Service (DTS), lifting voluntary Raw Observation Sources (ROS) into domain-relative, non-invertible observations (Obs) across Privacy (zero to full personally identifiable information (PII)) and Coupling-Decoupling continua. This yields the Digital Twin Brain (DTBrain), whose five DT brain hemispheres (H0-H4), defined by data security and privacy sensitivities, span custody (H0), private cognition (H1), public cognition (H2), derived faculties (H3), and blind-to-ROS governance (H4) blocking peer dialogue: Mode 1 (ROS-Enclave Custody) keeps H0 and H1 active in an encrypted Glass-Wall enclave for sensitive twins, while Mode 2 (Zero-Raw-Retention Custody) keeps H1 dormant at zero bytes (0 B) at zero PII. We prove all seven invariants in Lean 4 (41 theorems) and test live DTS and Eidolon Domain Intelligence (EDInt) on industrial (AI4I 2020), smart-home (Appliances Energy 2017), and human (Twin-2K-500) cohorts. All proofs verify; runs emit 254,344 Obs with 0 B PII egress, cut linkage 180-fold (8.75% to 0.05%), and make zero faculty calls on refused peer queries, preserving utility. This paper contributes a unified observation-rooted DT theory, a verified five-hemisphere privacy-and-decoupling architecture, and cross-domain evidence.</p>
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

