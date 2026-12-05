# Awesome Continual Self-Supervised Learning [![Awesome](https://jaywcjlove.github.io/sb/ico/awesome.svg)](https://github.com/sindresorhus/awesome)
> A curated list of papers on continual self-supervised learning, and on continual learning that uses self-supervision.

## What is continual self-supervised learning?

Continual learning trains a model on a sequence of tasks, domains, or a changing data stream, without forgetting what it learned before. Self-supervised learning learns representations from the data itself, without human labels. This list collects papers where the two meet, in one of two ways:

- **Continual self-supervised (or unsupervised) learning** (`Continual SSL`). The model learns from an unlabeled stream using only self-supervised or unsupervised objectives, and may build on an existing pretrained model. Labels are used only for evaluation, for example with a linear probe, a kNN classifier, or downstream fine-tuning.
- **Continual learning with self-supervision** (`CL + SSL`). Supervised, semi-supervised, or few-shot continual learning that uses self-supervision to learn better representations or to forget less, for example through an auxiliary self-supervised loss or self-supervised pre-training.

The Type column in the tables below uses these two tags. Analysis papers are tagged by the setting they study, and surveys are listed separately.

## Surveys

| Title | Venue |
|---|---|
| [Lifelong Representations: A Survey on Continual Self-Supervised Learning for Vision Models](https://ieeexplore.ieee.org/document/11759761) | EAIS 2026 |
| [Unsupervised Continual Learning: A Review of Challenges, Techniques, and Evaluation Metrics](https://ieeexplore.ieee.org/document/11458775) | IEEE Access 2026 |
| [Towards Label-Efficient Incremental Learning: A Survey](https://arxiv.org/abs/2302.00353) | arXiv 2023 |
| [Beyond Supervised Continual Learning: a Review](https://arxiv.org/abs/2208.14307) | ESANN 2022 |

## Papers

### 2026

| Title | Venue | Type | Code |
|---|---|---|---|
| [InvCoSS: Inversion-driven Continual Self-supervised Learning in Medical Multi-modal Image Pre-training](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_InvCoSS_Inversion-driven_Continual_Self-supervised_Learning_in_Medical_Multi-modal_Image_Pre-training_CVPR_2026_paper.html) | CVPR 2026 | `Continual SSL` | [code](https://github.com/Zihaoluoh/InvCoSS) |
| [SAOT: Self-Supervised Continual Graph Learning with Structure-Aware Optimal Transport](https://proceedings.mlr.press/v306/zhang26ds.html) | ICML 2026 | `Continual SSL` | – |
| [I Have a Stream: Making Self-Supervised Learning Work on Continuous Video](https://arxiv.org/abs/2609.40333) | NeurIPS 2026 | `Continual SSL` | [code](https://github.com/martinovicivan/StreamMAE) |
| [CLIMB: Centroid-Based Hierarchical Memory for Online Continual Self-Supervised Learning](https://arxiv.org/abs/2606.31275) | CoLLAs 2026 | `Continual SSL` | – |
| [Unsupervised Continual Clustering via Forward-Backward Knowledge Distillation](https://link.springer.com/chapter/10.1007/978-3-032-37657-2_4) | ECML PKDD 2026 | `Continual SSL` | – |
| [SONAR: Self-Distilled Continual Pre-training for Domain Adaptive Audio Representation](https://ieeexplore.ieee.org/document/11465067) | ICASSP 2026 | `Continual SSL` | – |
| [MiLorE-SSL: Scaling Multilingual Capabilities in Self-Supervised Models without Forgetting](https://ieeexplore.ieee.org/document/11461310) | ICASSP 2026 | `Continual SSL` | – |
| [Lamer-SSL: Layer-aware Mixture of LoRA Experts for Continual Multilingual Expansion of Self-supervised Models without Forgetting](https://ieeexplore.ieee.org/document/11460741) | ICASSP 2026 | `Continual SSL` | – |
| [Content–Speaker Trade-offs in Continued Self-Supervised Pre-Training Across SSL Paradigms for Multilingual Speech](https://www.isca-archive.org/interspeech_2026/schlotterbeck26_interspeech.html) | Interspeech 2026 | `Continual SSL` | – |
| [General Continual Unsupervised Learning with Augmented Vector Quantization](https://www.esann.org/sites/default/files/proceedings/2026/ES2026-179.pdf) | ESANN 2026 | `Continual SSL` | – |
| [No Label? No Problem: Unsupervised Continual Learning for Adaptive Medical ASR](https://aclanthology.org/2026.eacl-industry.24/) | EACL 2026 | `Continual SSL` | – |
| [AgriField-40K: Adapting Vision Models to Agriculture With Efficient Continual Pretraining](https://arxiv.org/abs/2608.07984) | ECCVW 2026 | `Continual SSL` | [code](https://github.com/DTU-PAS/agrifield40k) |
| [Real-Time Unsupervised Learning Based ECG Classification Platform for Continual Learning](https://ieeexplore.ieee.org/document/11694836) | I2MTC 2026 | `Continual SSL` | – |
| [Enhancing Semantic Segmentation with Continual Self-Supervised Pre-training](https://openreview.net/forum?id=Ax9Y4W0g7s) | TMLR 2026 | `Continual SSL` | – |
| [Dual-Phase Continual Learning: Supervised Adaptation Meets Unsupervised Retention](https://openreview.net/forum?id=GFrHdXzZwo) | TMLR 2026 | `CL + SSL` | – |
| [Confusion distillation for Continual Self-Supervised Learning](https://www.sciencedirect.com/science/article/pii/S0031320326010368) | Pattern Recognition 2026 | `Continual SSL` | – |
| [Overcoming replay in Online Continual Self-Supervised Learning via multi-patch representations](https://www.sciencedirect.com/science/article/pii/S0262885626004002) | Image and Vision Computing 2026 | `Continual SSL` | – |
| [Robust emotion recognition via bi-level self-supervised continual learning](https://www.sciencedirect.com/science/article/pii/S0925231226015602) | Neurocomputing 2026 | `Continual SSL` | – |
| [Nested Continual Self-Supervised Representation Learning for Cross-Mission SAR Domain Shifts: Sentinel-1 to Early NISAR Observations](https://ieeexplore.ieee.org/document/11592461) | GRSL 2026 | `Continual SSL` | – |
| [PIECED: Part-Aware Inter-Joint Exemplar-free Continual Self-Supervised Encoding and Distillation for Skeleton-Based Action Recognition](https://ieeexplore.ieee.org/document/11820693) | IEEE Access 2026 | `Continual SSL` | – |
| [Self-Supervised Online Robot-Agnostic Traversability Estimation for Open-World Environments](https://ieeexplore.ieee.org/document/11794419) | RA-L 2026 | `Continual SSL` | – |
| [A Continual Self-Supervised Learning Framework Using a Decoder and a Clustering-Based Data Selection Method](https://www.fujipress.jp/jaciii/jc/jacii003000061846) | JACIII 2026 | `Continual SSL` | [code](https://github.com/Masuyama-lab/LUMP_SidAE_Clustering) |
| [A Human Sleep-Inspired Unsupervised Spiking Continual Learning Method for Fault Diagnosis of High-Speed Train Integrated Motor-Transmission Systems](https://ieeexplore.ieee.org/document/11816461) | TTE 2026 | `Continual SSL` | – |
| [Preventing Latent Rehearsal Decay in Online Continual SSL with SOLAR](https://arxiv.org/abs/2604.10586) | arXiv 2026 | `Continual SSL` | – |
| [UCLIR: Unsupervised Continual Learning using Independent Representations](https://arxiv.org/abs/2611.24093) | arXiv 2026 | `Continual SSL` | [code](https://github.com/adjkamel/UCLIR) |
| [PatchAdaNet: Unsupervised class incremental learning using local patches and global adapters](https://arxiv.org/abs/2611.24137) | arXiv 2026 | `Continual SSL` | [code](https://github.com/adjkamel/PatchAdaNet) |
| [Unsupervised Continual Learning with Growing Self-Organizing Maps and Synthetic Replay](https://arxiv.org/abs/2608.27662) | arXiv 2026 | `Continual SSL` | – |
| [Unsupervised Video Class-Incremental Learning via Deep Embedded Clustering Management](https://arxiv.org/abs/2601.14069) | arXiv 2026 | `Continual SSL` | – |
| [LDTC: Lifelong deep temporal clustering for multivariate time series](https://arxiv.org/abs/2601.06221) | arXiv 2026 | `Continual SSL` | – |
| [Continual Visual and Verbal Learning Through a Child's Egocentric Input](https://arxiv.org/abs/2606.05115) | arXiv 2026 | `Continual SSL` | – |
| [Forgetting, plasticity, and co-observation: a third facet of continual learning](https://arxiv.org/abs/2608.18803) | arXiv 2026 | `Continual SSL` | – |
| [Leveraging Complementary Embeddings for Replay Selection in Continual Learning with Small Buffers](https://arxiv.org/abs/2604.08336) | arXiv 2026 | `CL + SSL` | – |
| [Remembering by Reconstructing: Domain Incremental Learning With Test-Time Training on Video Streams](https://arxiv.org/abs/2605.31108) | arXiv 2026 | `CL + SSL` | – |
| [DRDN: Decoupled Representation Dynamic Network for From-Scratch ViT Class-Incremental Learning](https://arxiv.org/abs/2607.01630) | arXiv 2026 | `CL + SSL` | – |
| [Adaptive Data Compression and Reconstruction for Memory-Bounded EEG Continual Learning](https://arxiv.org/abs/2605.03085) | arXiv 2026 | `CL + SSL` | – |
| [Unsupervised Continual Learning for Amortized Bayesian Inference](https://arxiv.org/abs/2602.22884) | arXiv 2026 | `CL + SSL` | – |

### 2025

| Title | Venue | Type | Code |
|---|---|---|---|
| [Memory Storyboard: Leveraging Temporal Segmentation for Streaming Self-Supervised Learning from Egocentric Videos](https://proceedings.mlr.press/v330/yang26a.html) | CoLLAs 2025 | `Continual SSL` | [code](https://github.com/agentic-learning-ai-lab/memory-storyboard) |
| [Continual Self-supervised Learning Considering Medical Domain Knowledge in Chest CT Images](https://ieeexplore.ieee.org/document/10889714) | ICASSP 2025 | `Continual SSL` | – |
| [Branch-Tuning: Balancing Stability and Plasticity for Continual Self-Supervised Learning](https://ieeexplore.ieee.org/document/11073174) | TNNLS 2025 | `Continual SSL` | – |
| [Efficient Self-supervised Continual Learning with Progressive Task-correlated Layer Freezing](https://ieeexplore.ieee.org/document/11014440) | ISQED 2025 | `Continual SSL` | – |
| [Learning from Streaming Video with Orthogonal Gradients](https://openaccess.thecvf.com/content/CVPR2025/html/Han_Learning_from_Streaming_Video_with_Orthogonal_Gradients_CVPR_2025_paper.html) | CVPR 2025 | `Continual SSL` | – |
| [ProtoDepth: Unsupervised Continual Depth Completion with Prototypes](https://openaccess.thecvf.com/content/CVPR2025/html/Rim_ProtoDepth_Unsupervised_Continual_Depth_Completion_with_Prototypes_CVPR_2025_paper.html) | CVPR 2025 | `Continual SSL` | [code](https://github.com/patrickqrim/ProtoDepth) |
| [CoSMIC: Continual Self-Supervised Learning for Multi-Domain Medical Imaging via Conditional Mutual Information Maximization](https://ieeexplore.ieee.org/document/11445020) | ICCV 2025 | `Continual SSL` | – |
| [Continual Multimodal Contrastive Learning](https://arxiv.org/abs/2503.14963) | NeurIPS 2025 | `Continual SSL` | [code](https://github.com/Xiaohao-Liu/CMCL) |
| [Contrastive Consolidation of Top-Down Modulations Achieves Sparsely Supervised Continual Learning](https://arxiv.org/abs/2505.14125) | NeurIPS 2025 | `CL + SSL` | [code](https://github.com/Dendritic-Learning-Group/tmcl) |
| [SPICED: A Synaptic Homeostasis-Inspired Framework for Unsupervised Continual EEG Decoding](https://arxiv.org/abs/2509.17439) | NeurIPS 2025 | `CL + SSL` | [code](https://github.com/xiaobaben/SPICED) |
| [BrainUICL: An Unsupervised Individual Continual Learning Framework for EEG Applications](https://proceedings.iclr.cc/paper_files/paper/2025/hash/deb06c4a6d757b51166fef8ab6c607ec-Abstract-Conference.html) | ICLR 2025 | `CL + SSL` | [code](https://github.com/xiaobaben/BrainUICL) |
| [CLA: Latent Alignment for Online Continual Self-Supervised Learning](https://proceedings.mlr.press/v330/cignoni26a.html) | CoLLAs 2025 | `Continual SSL` | [code](https://github.com/giacomo-cgn/cla) |
| [Self-Supervised Continual Graph Learning via Adaptive Spaced Replay on Node Proxies](https://dl.acm.org/doi/10.1145/3711896.3737121) | KDD 2025 | `Continual SSL` | [code](https://github.com/HXFlowerSea/TRACE) |
| [Continual Unsupervised Generative Modelling via Online Optimal Transport](https://ojs.aaai.org/index.php/AAAI/article/view/34362) | AAAI 2025 | `Continual SSL` | – |
| [UCIL: An Unsupervised Class Incremental Learning Approach for Sound Event Detection](https://ieeexplore.ieee.org/document/10887631) | ICASSP 2025 | `CL + SSL` | – |
| [Unsupervised Video Continual Learning via Non-Parametric Deep Embedded Clustering](https://arxiv.org/abs/2508.21773) | BMVC 2025 | `Continual SSL` | – |
| [Replay to Remember (R2R): An Efficient Uncertainty-driven Unsupervised Continual Learning Framework Using Generative Replay](https://ebooks.iospress.nl/doi/10.3233/FAIA250808) | ECAI 2025 | `Continual SSL` | [code](https://github.com/srirammandalika/R2R) |
| [Replay-free Online Continual Learning with Self-Supervised MultiPatches](https://www.esann.org/sites/default/files/proceedings/2025/ES2025-180.pdf) | ESANN 2025 | `Continual SSL` | [code](https://github.com/giacomo-cgn/cmp) |
| [A Clustering-based Sample Selection Method for Improving Replay Buffer Quality in Continual Self-Supervised Learning](https://ieeexplore.ieee.org/document/11227370) | IJCNN 2025 | `Continual SSL` | [code](https://github.com/Masuyama-lab/LUMP_CAplus) |
| [IMOST: Incremental Memory Mechanism with Online Self-Supervision for Continual Traversability Learning](https://ieeexplore.ieee.org/document/11127949) | ICRA 2025 | `Continual SSL` | [code](https://github.com/SJTU-MKH/OCLTrav) |
| [Personalized Re-identification through Unsupervised Continual Learning and Parallel Training](https://ieeexplore.ieee.org/document/11246179) | IROS 2025 | `Continual SSL` | – |
| [Knowledge Refinement for Unsupervised Lifelong Person Re-Identification](https://ieeexplore.ieee.org/document/11084498) | ICIP 2025 | `Continual SSL` | – |
| [VIBE: Enhancing Unsupervised Continual Learning with Autonomous Novelty Detection](https://ieeexplore.ieee.org/document/11065777) | NICE 2025 | `Continual SSL` | [code](https://github.com/bala-git9/VIBE-NICE) |
| [Information Supplementary Distillation based on Separate Reconstruction for Continual Self-Supervised Learning](https://ieeexplore.ieee.org/document/11692760) | ICSSIP 2025 | `Continual SSL` | – |
| [Before Forgetting, There's Learning: Representation Learning Challenges in Online Unsupervised Continual Learning](https://openreview.net/forum?id=hZwInyuYDw) | TMLR 2025 | `Continual SSL` | [code](https://github.com/CameronTaylorFL/oucl) |
| [PASS++: A Dual Bias Reduction Framework for Non-Exemplar Class-Incremental Learning](https://ieeexplore.ieee.org/document/10999068) | TPAMI 2025 | `CL + SSL` | [code](https://github.com/Impression2805/PASS-plus) |
| [Continual Unsupervised Generative Modeling](https://ieeexplore.ieee.org/document/10977656) | TPAMI 2025 | `Continual SSL` | [code](https://github.com/dtuzi123/CUGM) |
| [Bridging Inter-Task Gap of Continual Self-Supervised Learning With External Data](https://ieeexplore.ieee.org/document/11219200) | TCSVT 2025 | `Continual SSL` | – |
| [Continual Self-Supervised Learning with Masked Autoencoders in Remote Sensing](https://ieeexplore.ieee.org/document/11036167) | GRSL 2025 | `Continual SSL` | [code](https://git.tu-berlin.de/rsim/CoSMAE) |
| [Continual learning of conjugated visual representations through higher-order motion flows](https://www.sciencedirect.com/science/article/pii/S0893608025001753) | Neural Networks 2025 | `Continual SSL` | – |
| [Self-Supervised Continual Learning for SAR-ATR: A Local Feature Adaptation Framework](https://ieeexplore.ieee.org/document/11231088) | TAES 2025 | `CL + SSL` | – |
| [HiProIBM: unsupervised continual learning through hierarchical prototypical cross-level discrimination along with information bottleneck subnetwork masking](https://link.springer.com/article/10.1007/s10489-025-06362-z) | Applied Intelligence 2025 | `Continual SSL` | – |
| [Unsupervised continual learning by cross-level, instance-group and pseudo-group discrimination with hard attention](https://www.sciencedirect.com/science/article/pii/S1877750325000122) | Journal of Computational Science 2025 | `Continual SSL` | – |
| [Privacy-Aware Continual Self-Supervised Learning on Multi-Window Chest Computed Tomography for Domain-Shift Robustness](https://www.mdpi.com/2306-5354/13/1/32) | Bioengineering 2025 | `Continual SSL` | – |
| [MoTiC: Momentum Tightness and Contrast for Few-Shot Class-Incremental Learning](https://www.sciencedirect.com/science/article/pii/S0031320325014165) | Pattern Recognition 2025 | `CL + SSL` | – |
| [Innovative Specific Emitter Identification With Self-Supervised and Incremental Learning](https://ieeexplore.ieee.org/document/11050930) | TCCN 2025 | `CL + SSL` | – |
| [Self-Supervised Incremental Learning for Insect Segmentation and Counting on Resource-Constrained Devices](https://ieeexplore.ieee.org/document/11230824) | IoT-J 2025 | `Continual SSL` | – |
| [Prototype-Based Continual Learning with Label-free Replay Buffer and Cluster Preservation Loss](https://arxiv.org/abs/2504.07240) | arXiv 2025 | `CL + SSL` | [code](https://github.com/lira-centre/Continual-Learning-with-Label-free-Replay-Buffer-and-Cluster-Preservation) |
| [Multi-Level Knowledge Distillation and Dynamic Self-Supervised Learning for Continual Learning](https://arxiv.org/abs/2508.12692) | arXiv 2025 | `CL + SSL` | – |
| [Unsupervised Incremental Learning Using Confidence-Based Pseudo-Labels](https://arxiv.org/abs/2508.21424) | arXiv 2025 | `CL + SSL` | [code](https://github.com/lrakotoarivony/icpl) |
| [CLAD-Net: Continual Activity Recognition in Multi-Sensor Wearable Systems](https://arxiv.org/abs/2509.23077) | arXiv 2025 | `CL + SSL` | – |
| [Annotation-Free Class-Incremental Learning](https://arxiv.org/abs/2511.19344) | arXiv 2025 | `CL + SSL` | – |

### 2024

| Title | Venue | Type | Code |
|---|---|---|---|
| [Effective Data Selection and Replay for Unsupervised Continual Learning](https://ieeexplore.ieee.org/document/10598102) | ICDE 2024 | `Continual SSL` | [code](https://github.com/liuhanmo321/EntropyUCL) |
| [Must Unsupervised Continual Learning Relies on Previous Information?](https://openaccess.thecvf.com/content/CVPR2024W/JRDB/html/Cheng_Must_Unsupervised_Continual_Learning_Relies_on_Previous_Information_CVPRW_2024_paper.html) | CVPRW 2024 | `Continual SSL` | – |
| [Plasticity-Optimized Complementary Networks for Unsupervised Continual Learning](https://arxiv.org/abs/2309.06086) | WACV 2024 | `Continual SSL` | [code](https://github.com/alviur/pocon_wacv2024) |
| [Evolve: Enhancing Unsupervised Continual Learning With Multiple Experts](https://openaccess.thecvf.com/content/WACV2024/html/Yu_Evolve_Enhancing_Unsupervised_Continual_Learning_With_Multiple_Experts_WACV_2024_paper.html) | WACV 2024 | `Continual SSL` | [code](https://github.com/Orienfish/Evolve) |
| [InfoUCL: Learning Informative Representations for Unsupervised Continual Learning](https://ieeexplore.ieee.org/document/10553275) | TMM 2024 | `Continual SSL` | [code](https://github.com/learninginvision/InfoUCL) |
| [Integrating Present and Past in Unsupervised Continual Learning](https://arxiv.org/abs/2404.19132) | CoLLAs 2024 | `Continual SSL` | [code](https://github.com/SkrighYZ/Osiris) |
| [CroMo-Mixup: Augmenting Cross-Model Representations for Continual Self-Supervised Learning](https://arxiv.org/abs/2407.12188) | ECCV 2024 | `Continual SSL` | [code](https://github.com/ErumMushtaq/CroMo-Mixup) |
| [Regularizing with Pseudo-Negatives for Continual Self-Supervised Learning](https://arxiv.org/abs/2306.05101) | ICML 2024 | `Continual SSL` | [code](https://github.com/csm9493/PNR) |
| [Continual Self-supervised Learning: Towards Universal Multi-modal Medical Data Representation Learning](https://arxiv.org/abs/2311.17597) | CVPR 2024 | `Continual SSL` | [code](https://github.com/yeerwen/MedCoSS) |
| [Kaizen: Practical self-supervised continual learning with continual fine-tuning](https://openaccess.thecvf.com/content/WACV2024/html/Tang_Kaizen_Practical_Self-Supervised_Continual_Learning_With_Continual_Fine-Tuning_WACV_2024_paper.html) | WACV 2024 | `CL + SSL` | [code](https://github.com/dr-bell/kaizen) |
| [Masked Autoencoders are Efficient Continual Federated Learners](https://proceedings.mlr.press/v274/paul25a.html) | CoLLAs 2024 | `Continual SSL` | [code](https://github.com/paulsubarna/CONFEDMADE) |
| [Patch-Based Contrastive Learning and Memory Consolidation for Online Unsupervised Continual Learning](https://proceedings.mlr.press/v274/taylor25a.html) | CoLLAs 2024 | `Continual SSL` | [code](https://github.com/CameronTaylorFL/upl-benchmark) |

### 2023

| Title | Venue | Type | Code |
|---|---|---|---|
| [Continual Self-Supervised Learning in Earth Observation with Embedding Regularization](https://ieeexplore.ieee.org/document/10283121) | IGARSS 2023 | `Continual SSL` | [code](https://github.com/hamna-moieez/cbt-embed-reg) |
| [CUCL: Codebook for Unsupervised Continual Learning](https://arxiv.org/abs/2311.14911) | ACM MM 2023 | `Continual SSL` | [code](https://github.com/zackschen/CUCL) |
| [Contrastive Continuity on Augmentation Stability Rehearsal for Continual Self-Supervised Learning](https://ieeexplore.ieee.org/document/10377817) | ICCV 2023 | `Continual SSL` | [code](https://github.com/haoyango/CCASR) |
| [CoRaL: Continual Representation Learning for Overcoming Catastrophic Forgetting](https://dl.acm.org/doi/abs/10.5555/3545946.3598866) | AAMAS 2023 | `CL + SSL` | – |
| [CSSL-MHTR: Continual Self-Supervised Learning for Scalable Multi-script Handwritten Text Recognition](https://arxiv.org/abs/2303.09347) | arXiv 2023 | `Continual SSL` | – |
| [Are Labels Needed for Incremental Instance Learning?](https://arxiv.org/abs/2301.11417) | CVPRW 2023 | `Continual SSL` | – |
| [Continual Barlow Twins: continual self-supervised learning for remote sensing semantic segmentation](https://arxiv.org/abs/2205.11319) | JSTARS 2023 | `Continual SSL` | [code](https://github.com/VMarsocci/CBT) |
| [SCALE: Online Self-Supervised Lifelong Learning without Prior Knowledge](https://arxiv.org/abs/2208.11266) | CVPRW 2023 | `Continual SSL` | [code](https://github.com/Orienfish/SCALE) |

### 2022

| Title | Venue | Type | Code |
|---|---|---|---|
| [Learning Representations for New Sound Classes With Continual Self-Supervised Learning](https://arxiv.org/abs/2205.07390) | Signal Processing Letters 2022 | `Continual SSL` | [code](https://github.com/zhepeiw/cssl_sound) |
| [Grow and Merge: A Unified Framework for Continuous Categories Discovery](https://arxiv.org/abs/2210.04174) | NeurIPS 2022 | `CL + SSL` | [code](https://github.com/zhangxwww/air) |
| [How Well Does Self-Supervised Pre-Training Perform with Streaming Data?](https://arxiv.org/abs/2104.12081) | ICLR 2022 | `Continual SSL` | – |
| [Continual Contrastive Learning for Image Classification](https://arxiv.org/abs/2107.01776) | ICME 2022 | `Continual SSL` | [code](https://github.com/VDIGPKU/ContinualContrastiveLearning) |
| [Task Agnostic Representation Consolidation: a Self-supervised based Continual Learning Approach](https://arxiv.org/abs/2207.06267) | CoLLAs 2022 | `CL + SSL` | [code](https://github.com/NeurAI-Lab/TARC) |
| [Continually Learning Self-Supervised Representations with Projected Functional Regularization](https://arxiv.org/abs/2112.15022) | CVPRW 2022 | `Continual SSL` | [code](https://github.com/alviur/CVPR_PFR) |
| [Representational Continuity for Unsupervised Continual Learning](https://arxiv.org/abs/2110.06976) | ICLR 2022 | `Continual SSL` | [code](https://github.com/divyam3897/UCL) |
| [Self-Supervised Models are Continual Learners](https://arxiv.org/abs/2112.04215) | CVPR 2022 | `Continual SSL` | [code](https://github.com/DonkeyShot21/cassle) |
| [The Challenges of Continuous Self-Supervised Learning](https://arxiv.org/abs/2203.12710) | ECCV 2022 | `Continual SSL` | [code](https://github.com/senthilps8/continuous_ssl_problem) |
| [MUSCLE: Multi-task Self-supervised Continual Learning to Pre-train Deep Models for X-Ray Images of Multiple Body Parts](https://link.springer.com/chapter/10.1007/978-3-031-16452-1_15) | MICCAI 2022 | `CL + SSL` | – |
| [Probing Representation Forgetting in Supervised and Unsupervised Continual Learning](https://openaccess.thecvf.com/content/CVPR2022/html/Davari_Probing_Representation_Forgetting_in_Supervised_and_Unsupervised_Continual_Learning_CVPR_2022_paper.html) | CVPR 2022 | `CL + SSL` | [code](https://github.com/naderAsadi/Probing-Continual-Learning) |

### 2021

| Title | Venue | Type | Code |
|---|---|---|---|
| [Self-Supervised Class Incremental Learning](https://arxiv.org/abs/2111.11208) | arXiv 2021 | `Continual SSL` | – |
| [DualNet: Continual Learning, Fast and Slow](https://arxiv.org/abs/2110.00175) | NeurIPS 2021 | `CL + SSL` | [code](https://github.com/phquang/DualNet) |
| [Co<sup>2</sup>L: Contrastive Continual Learning](https://arxiv.org/abs/2106.14413) | ICCV 2021 | `CL + SSL` | [code](https://github.com/chaht01/Co2L) |
| [SPeCiaL: Self-Supervised Pretraining for Continual Learning](https://arxiv.org/abs/2106.09065) | IJCAI-W 2021 | `CL + SSL` | – |
| [Prototype Augmentation and Self-Supervision for Incremental Learning](https://openaccess.thecvf.com/content/CVPR2021/papers/Zhu_Prototype_Augmentation_and_Self-Supervision_for_Incremental_Learning_CVPR_2021_paper.pdf) | CVPR 2021 | `CL + SSL` | [code](https://github.com/Impression2805/CVPR21_PASS) |
| [Self-Supervised Training Enhances Online Continual Learning](https://arxiv.org/abs/2103.14010) | BMVC 2021 | `CL + SSL` | – |
| [Reduce the Difficulty of Incremental Learning With Self-Supervised Learning](https://ieeexplore.ieee.org/document/9537773) | IEEE Access 2021 | `CL + SSL` | – |

### 2020

| Title | Venue | Type | Code |
|---|---|---|---|
| [Self-Supervised Learning Aided Class-Incremental Lifelong Learning](https://arxiv.org/abs/2006.05882) | arXiv 2020 | `CL + SSL` | – |

### 2019

| Title | Venue | Type | Code |
|---|---|---|---|
| [Continual Unsupervised Representation Learning](https://arxiv.org/abs/1910.14481) | NeurIPS 2019 | `Continual SSL` | [code](https://github.com/google-deepmind/deepmind-research/tree/master/curl) |
