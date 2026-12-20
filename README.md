# PRFD reproduction package

This release collects the datasets used for measurement at the level of public benchmark indices, the verified run records, and the analysis and implementation code for 21 experiment and audit items. It uses archived run results. The public benchmark images and pretrained weights are obtained separately. The package contains public-benchmark evaluation outputs and iteration summaries. Images, weight checkpoints, private feature packets, raw gradients, and DP noise seeds stay in their source environments.

## Quick start

Use Python 3.9 or later in an isolated environment. From the extracted PRFD-reproduction directory:

    python -m pip install -r requirements-analysis.txt
    python code/replay.py --out regenerated
    python code/replay.py --full

The first command with replay regenerates the complete Family M and Family I tables. The full check validates file hashes, each of the 480 archived main and teacher prediction files, the ERA target pairs and the table shapes. All accuracy and macro-F1 columns without a percent suffix are fractions. Paired accuracy differences with the pp suffix are percentage points. NLL uses natural logarithms. The archived probabilities are float32, while the original evaluator worked in float64 before writing them. NLL recomputed from the stored vectors can therefore differ slightly at the last displayed decimals.

For verification before unpacking:

    python code/verify_zip.py /path/to/PRFD-reproduction.zip

This command reads the archive as a stream. It verifies all payload hashes, replays the statistics, and checks the predictions without extracting the full archive.

## What is archived

| No. | Path | Contents and reproduction notes |
|---|---|---|
| 1 | 01_main | Three benchmarks, 96001–96010, PRFD plus seven fusion baselines. The 240 prediction archives each carry public test IDs, labels, top-1 predictions and class probabilities. Per-seed target manifests contain feedback, selection, role and input records. |
| 2 | 02_teachers | 240 prediction files and metric rows for four teachers and four corresponding single-teacher students per seed. The 60 best-model reference rows link to the existing prediction files. Choose the highest test accuracy per seed within each four-model pool. Ties retain the first client in the original order. This is an evaluation reference. |
| 3 | 03_main_statistics | 210 seed-level differences and 21 comparisons. Two-sided paired t intervals, all sign flips enumerated for the exact two-sided p value, monotone Holm over the 21 fusion comparisons. The historical main configuration retains its original 27-test analysis label. The replay script implements the specified 21-test family. |
| 4 | 04_followup | Seeds 97621–97632. PRFD versus ClassRisk for CIFAR-10 and versus calibrated ERA for the other two datasets. Three-test Holm family, full paired differences, accuracy, macro-F1, test NLL, source splits and fit records. |
| 5 | 05_output_adaptations | Three matched seeds. Fed-ET, ReT-FHD and FedGO output-component adaptations, four reference methods, configuration snapshots and pairwise differences. Fed-ET per-run manifests and hyperparameters are in shared_paired, with its implementation in code/snapshots/supplements/feedback.py. Each adaptation uses the fixed-teacher student budget. |
| 6 | 06_ablation | Ten seeds with feedback ablation, uniform step, probability-mean initialization, fixed distillation temperature, and 20 feedback updates with zero residual in both the training loss and selection loss. All residual numbers are from the archived experiment. Per-seed top-1 residual predictions, hashes, macro-F1, NLL and summary are included. The original probabilities for the main reference are in 01_main. |
| 7 | 07_mechanisms | Three seeds and six methods. Direct label propagation sums K-transpose times one-hot labels and normalizes by the support vector, using the entropy-fusion target for unsupported rows. Oracle targets use the true labels of the public training-reference pictures. The direction-permutation seed is 770000 + run seed. All 21 candidate tuning losses and selected state are included for the permutation arm. PRFD trajectories are in 14_feedback. |
| 8 | 08_teacher_architecture | Same-pool, depth-pool and mixed-pool results and within-pool gains. Between-pool contrasts subtract the same-pool gain within each seed. Mixed CIFAR uses ResNet-18, ResNet-34, MobileNetV3-Small and EfficientNet-B0. Tiny-ImageNet uses same and depth pools with frozen backbones and trained linear heads. |
| 9 | 09_non_iid | Dirichlet alpha 0.1, 0.5 and 1.0. Metrics include the best local teacher. The 0.5 indices and teacher fits are the matching main cases in 01_main. Other partitions and teacher fit records are included here. |
| 10 | 10_reference_size | 20%, 50% and 100% nested prefixes of the same main reference indices. The new conditions retain the private split and refit the neighborhood using the subset. Original public indices and full-reference metrics can also be checked in 01_main. |
| 11 | 11_reference_source | CIFAR-10 same domain vs 5,000 indexed CIFAR-100 train images. Tiny-ImageNet 10,000 stratified vs uniform reference samples, including the complementary private split and retrained teacher metadata for the latter. |
| 12 | 12_client_scale | Four or ten clients and 100% or 50% participation. Initial membership and clients used for each update are explicit. The four-client full-participation reference chose step 20 on all three seeds and its recorded metrics equal the supplementary last-iterate arm. |
| 13 | 13_sensitivity | CIFAR-100 k = 8, 16, 32, 64. Temperature beta = 0.75, 1.5, 2.25 and the Q-entropy variant. For 20% reference, fused original and flip embeddings use one search vs separate searches with an averaged kernel. Exact case records and configuration live here and in shared_paired. |
| 14 | 14_feedback | Student metrics at budgets 0, 5, 10, 20, 40. The 630 main trace rows are the three datasets × ten seeds × 21 states. The archived objective is mean private training NLL in the unregularized main run. |
| 15 | 15_proximal | Original 20 and 40 updates vs 40 with a proximal term. Actual sum-objective lambda and selected step per seed. Supplementary trajectory manifests are in shared_paired. |
| 16 | 16_kernel_reweight | CIFAR-100 alpha 0.1. Fixed, initial-score refresh, step-five refresh. Original train and reliability CSR indptr and neighbor indices are included, with source row order in 09_non_iid. At step five multiply the original weights by the squared clipped Bhattacharyya coefficient, normalize per row, then recompute training and reliability residuals and support. The implementation is in geometry_check.py and inputs.py. |
| 17 | 17_central_cost | 30 paired runs, exact train index arrays, B/C accuracy, logical uplink/downlink, timing records and computation scripts. PRFD construction uses the largest end-to-end local pipeline time plus sequential server work. The centralized optimizer time was measured. Tiny's extra feature times are allocated from measured wall-time rates and actual image counts. |
| 18 | 18_compression | Tiny 20-step duplex vs full precision, CIFAR 10-step packed results, formula-only CIFAR 20-step bidirectional costs, Tiny byte components and centralized summaries over 3 and 10 seeds. The compressed payload excludes the separate diagnostic audit and transport headers. |
| 19 | 19_label_dp | All 12 records, including the negative accuracy results. Same clipping reference and eps = 2, 4, 8, with clip, sensitivity, multiplier, coordinate standard deviation, delta and ten queries. Independent noise draws use OS randomness. The retained release contains aggregate evaluation records and implementation, without noise seeds or an unnoised transcript. The guarantee concerns replacement of a held-out feedback label conditional on fixed auxiliary inputs. |
| 20 | 20_independent_audit | 120 client rows and 30 seed rows. The tune and audit indices are in 01_main/records/*/*/targets_manifest.json. Their common reliability role is in split.npz. The archive contains the checked sample-weighted means, selected steps and extra audit bytes. |
| 21 | 21_era | 200 client/candidate records, ten choices and two saved targets per seed. Protocol and target SHA-256 and elementwise verification. ERA target-sharpening temperature is separate from student distillation temperature. |

## Training entry point and environment

The original setting used Python 3.9.23, NumPy 1.26.4, SciPy 1.13.1, scikit-learn 1.6.1, PyTorch 2.8.0, TorchVision 0.23.0 and Pillow 11.3.0 on Apple Silicon with MPS. Client partitions are simulated using the public benchmark training pool. CIFAR evaluation uses the official test split, and Tiny-ImageNet evaluation uses the official validation split.

Install the indicated training dependencies in a separate environment. Supply the public datasets separately and use a writable run directory with sufficient capacity. The original snapshots under code/snapshots retain the experiment logic and configurations. Processor-specific launchers and external-disk guards in those research snapshots are tied to their original study layout. The portable core entry point below prepares a separate working run using the exact archived split and the original teacher, target, student and evaluation modules. Use CPU or MPS. Hardware and library differences can change the exact scores.

    python -m pip install -r requirements-training.txt
    python code/retrain_core.py --dataset cifar10 --seed 96001 --run-dir /path/to/writable/run --download
    python code/retrain_core.py --dataset tinyimagenet --seed 96001 --run-dir /path/to/writable/run --tiny-zip /path/to/tiny-imagenet-200.zip

For offline CIFAR, place the official TorchVision-extracted directory under run/CIFAR-10/data or run/CIFAR-100/data instead of passing --download. TorchVision resolves its ImageNet pretrained backbones, using its cache or fetching the weights. Tiny recomputes globally ordered 96 × 96 features from the official archive using the released index, ResNet-18/34 ImageNet V1 and ResNet-50 ImageNet V2. It trains the linear head for 20 epochs. The bundled core launcher targets the 30 main cases. Supplement-specific work is represented by the archived entry points, per-case input indices, configs and original records.

MANIFEST.csv lists the SHA-256 of every archive payload, its source relative to the research-drive study root where available, and original hashes for copied files. Where a text file contained host paths those paths were replaced with neutral placeholders. No redistribution licence has been assigned here. The author can set a code/data licence and cite dataset and pretrained-weight terms before posting the release.


