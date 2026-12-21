# Sources to watch

Prioritize the next decision in [nextSteps.md](../nextSteps.md). The current baseline is a stationary Thor-derived sorting arm; physical hardware, fabrication and actuator capacity remain unqualified.

## Useful now

- **Exception routing:** [Amazon FAR, Scan Anything 1.0](https://far.amazon/blog/far-1-manipulation/#scan-anything-10-pushing-toward-deployable-capabilities) (December 16, 2026 company research report). A separate tote keeps difficult items moving out of the work area; verified exception routing is not intended-bin completion.

- **Loaded-path geometry:** [Ma et al., WorldRUA](https://arxiv.org/html/2612.29099v1) (December 17, 2026 preprint). Include the carried object and its attachment pose when checking a modeled transfer; missing geometry is not clearance.

- **Contact quality versus placement:** [Wang et al., Sound2Place](https://arxiv.org/abs/2612.18391v1) (December 11, 2026 preprint). Acoustic cues can describe impact and settling; they do not independently establish bin identity.

- **Stopping with incomplete observations:** [Ye et al., RoboRookie](https://arxiv.org/html/2612.26252v1) (December 16, 2026 preprint). Score the stop decision with an evaluator independent of the robot’s view; report target-free and target-present cases separately.

- **Paired depth-bias checks:** [Wu et al., Bayesian-RUA](https://arxiv.org/html/2612.22791v1) (December 14, 2026 preprint). Compare methods on matching perturbations and separate signed bias from dropout; the simulation values are not ARM-01 limits.

- **Genuinely new pickup positions:** [Shen et al., grasp transfer](https://arxiv.org/html/2612.21161v1) (December 13, 2026 preprint). Separate moved targets at familiar spots from entirely new spots, and isolate a grasp from the preceding approach when interpreting transfer.

- **Placement versus nearby-object disturbance:** [RoboClutter v1](https://arxiv.org/html/2612.20880v1) (December 13, 2026 preprint). Separate completion from observed disturbance and retain uncertainty when a phase is not observed. Its simulated thresholds are not ARM-01 limits.

- **Camera calibration evidence:** [OpenCV calibration guide](https://legacy-docs.opencv.org/4.x/d4/d94/tutorial_camera_calibration.html). Keep image-space reprojection and independently measured held-out bench error separate; a planar fit does not cover raised features.

- **Bounding-box method and tolerance:** [Open CASCADE BRepBndLib](https://occt3d.com/dev/doc/refman/html/class_b_rep_bnd_lib.html). Retain method flags and metric-sensitive pairs; numerical bounds are not measured clearance.

- **Numerical IK seeds:** [Modern Robotics §6.2](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-1-of-2/). Compare previous-solution and fixed-seed runs on an ordered nominal target set, preserving residuals, failures and joint changes separately.

- **Keep unsuccessful trials:** [ArmnetBench rollout release](https://arxiv.org/html/2611.03168v2) (November 19, 2026 revision). Keep attempt IDs, observations and outcome labels together, including failures; its SO-101 rates are not ARM-01 results.

- **Dimensional repeatability:** [2026 quadruped-limb printing study](https://doi.org/10.1017/pds.2026.10545). Use repeated specimens and interface-level measurements to separate repeatability from deviation from nominal. Study tolerances and results are not ARM-01 acceptance limits.

- **Thor mechanics and source model:** [pinned native CAD](https://github.com/AngelLM/Thor/tree/286b081fe6f056d87c379b884781ef77ff6a0159) and [pinned ROS controller](https://github.com/AngelLM/Thor-ROS/blob/e11a56b5aa0d89f0b68a3ea7bd084eab4a050952/ws_thor/src/thor_controller/src/thor_interface.cpp). Follow actual part membership, wrist coupling, belt paths and datum frames. Read our [geometry](../arm-01/docs/thor-geometry.md) and [transmission](../arm-01/docs/thor-transmission-study.md) evidence first; a controller convention is not physical calibration.
- **Statics and dynamics:** [Modern Robotics 5.2](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-2-statics-of-open-chains/), an undated primary teaching resource. Use it to understand joint-load calculations before comparing actuator specifications.
- **Exact actuator data:** [StepperOnline 17HS13-0404S-PG5](https://www.omc-stepperonline.com/nema-17-stepper-motor-bipolar-l-33mm-w-gear-ratio-5-1-planetary-gearbox-17hs13-0404s-pg5) and the other upstream-linked models in [our load study](../arm-01/docs/thor-load-analysis.md). Track drawings, masses, torque-speed test conditions and gearbox limits; keep supplier claims distinct from measured performance.
- **Printer and slicer:** [Anycubic Kobra 3 Max specifications](https://us.anycubic3d.com/products/kobra-3-max), [official manual](https://wiki.anycubic.com/k3-max/anycubic_kobra_3_max_combo_user_manual-en-v1.1_compressed.pdf), and [our fabrication record](../arm-01/hardware/fabrication.md). Track exact profile/nozzle, usable print area, part orientation and sliced mass. Do not infer the user's installed configuration from stock specifications.
- **Filament-specific technical sheets:** [Prusament PLA v1.1](https://prusament.com/wp-content/uploads/2022/10/PLA_Prusament_TDS_2021_10_EN.pdf), [PETG v1.1](https://prusament.com/wp-content/uploads/2022/10/PETG_Prusament_TDS_2021_10_EN.pdf), and the exact ABS edition referenced in [our material study](../arm-01/docs/thor-load-analysis.md). Substitute the actual filament vendor's data when known. Watch print direction, stiffness, creep, thermal test conditions and density—not family labels alone.
- **FreeCAD and workbench compatibility:** use the pinned sources in [our compatibility record](../arm-01/docs/thor-dependency-compatibility.md). Watch schema/kernel changes affecting saved models; latest-version imports do not prove legacy feature rebuilds.

## Later-stage learning and simulation

- **Hugging Face / LeRobot:** [documentation](https://huggingface.co/docs/lerobot/index), [repository](https://github.com/huggingface/lerobot), and the [November 5 v0.7.0 release](https://huggingface.co/blog/lerobot/lerobot-release-v070). Prioritize recording, calibration, evaluation and verified selected-hardware support when those gates are reached. Stock SO-101 is a reference, not the chosen six-axis baseline.
- **NVIDIA robotics:** [November 9 CoRL announcement](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/), [Isaac Lab](https://github.com/isaac-sim/IsaacLab) and [GR00T](https://github.com/NVIDIA/Isaac-GR00T). Require a traceable model and deployment/support checks before recommending adoption. Keep vendor demonstrations separate from repeatable RAFTEL results.

## Evaluation and recent research

- **PRISM / University of Michigan:** [November 10 CoRL coverage](https://news.engin.umich.edu/2026/11/prism-a-neural-network-component-for-better-robotic-motor-control/), [paper history](https://arxiv.org/abs/2607.23473) and [author protocols/results](https://lsh3163.github.io/prism/). Watch explicit success definitions, denominators, shared recovery states and physical-versus-simulated evidence. The paper was submitted July 26 and revised October 16; November coverage is not a new paper release. Policy adoption belongs after the current mechanical/sensing gates.
- **Google DeepMind robotics:** [Gemini Robotics 2.5 announcement, November 10](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/). Kitting is a relevant task comparison; require trial denominators, actual access/hardware support and comparable conditions before drawing performance conclusions. Company-reported demonstrations do not validate ARM-01.

- **NTT physical AI:** [November 11 candidate-action world-model announcement](https://group.ntt/en/newsrelease/2026/11/11/261111b.html). Watch predicted-versus-observed outcomes and explicit task conditions. Small-robot shelf-loading results are company-reported; planned airport trials and a ready-to-integrate Thor implementation are not established by the release.

- **Cerulion replay:** [November 12 v2.0.0 release](https://github.com/cerulion-inc/cerulion/releases/tag/v2.0.0) and [versioned ROS replay contract](https://github.com/cerulion-inc/cerulion/blob/v2.0.0/docs/ros2_replay.md). Compare consumed-input preservation, explicit refusal and output-divergence reporting. Replay can publish live outputs; it is not inherently isolated from hardware. This is architecture reading, not an ARM-01 adoption decision.
- **MERL manipulation evaluation:** [TacSushi, TR2026-173, November 13](https://www.merl.com/publications/docs/TR2026-173.pdf). Watch trial denominators, held-out conditions and evaluator uncertainty. Its visual-quality success rule and food-handling embodiment do not transfer directly to BenchSort.

- **ASUS Gallop:** [November 13 workstation-development post](https://press.asus.com/blog/factory-proven-physical-ai-asus-gallop-humanoid-robot). Watch whole-job acceptance criteria and fixed subsystem interfaces. Its 99.5%/20-second figure is a target, not a measured reliability result; factory setting and humanoid branding do not establish household suitability.

- **NVIDIA SimReady task walkthrough:** [November 13 pick-and-place tutorial](https://huggingface.co/blog/nvidia/simready-assets-robot-pick-and-place), verified November 17. Compare asset-profile checks with assembled-scene and whole-task evidence. This is later-stage reference reading, not an ARM-01 stack or hardware selection.

- **Genesis AI / Eno:** [November 17 funding and systems-strategy release](https://www.prnewswire.com/news-releases/genesis-ai-raises-500m-series-a-at-3-5b-valuation-to-master-human-level-dexterity-in-general-purpose-robots-and-deploy-at-scale-302941249.html), verified November 18. Watch the demonstration-to-deployment feedback loop and industrial-first scope. Funding, human-level capability language and deployment plans are company statements, not comparable household reliability measurements.

- **TACTILIA / SCHUNK:** [November 18 company announcement](https://www.tactilia-robotics.com/tactilia-robotics-schunk-spin-off-robot-hand/), verified November 19. Watch embodiment-independent integration and task-specific hand validation. This announcement does not establish BenchSort suitability, pricing or measured continuous-use reliability.

- **NVIDIA agent-built simulation examples:** [November 19 roundup](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/), verified November 20. Watch simulator-only observations versus physically available sensing, contact assumptions and uncalibrated parameters. The cable-routing example explicitly leaves sensor-realistic inputs and a friction-held grasp to future work; company demonstrations do not establish ARM-01 capability.

- **OpenAMRobot packaging:** [Pinned rc.1 build record](https://github.com/openAMRobot/openamrobot-release/blob/a8f60f6961555244991a9e13437504ed79bdc808/RC1_RELEASE.md), verified November 21. Watch pinned input bytes, portable archives and explicit acceptance boundaries. November 20 was the scheduled pre-release date; a candidate builder is not proof of a published release or hardware acceptance. The mobile platform is outside ARM-01 scope.

- **Mind2Act World:** [arXiv v1](https://arxiv.org/abs/2611.26444v1), submitted November 19 and checked November 22. Watch stage-specific and full-episode metrics, explicit evaluator-only state, and failure attribution. The paper reports simulated outcomes, not hardware reliability or an ARM-01 model comparison.

- **RoboPRO:** [arXiv v1](https://arxiv.org/abs/2611.26971v1) and [obstacle protocol](https://robopro-bench.github.io/RoboPRO/#collision), submitted November 20 and checked November 23. Watch obstacles placed in the reference sweep and unwanted contacts scored separately from successful placement. Bimanual simulator results are not ARM-01 clearance or physical safety evidence.

- **ASRock Industrial RBK-100:** [November 24 company announcement](https://www.asrockind.com/en-gb/article/326), checked November 24. Watch how demonstration capture, review and execution are separated in packaged robotics tools. The announcement is not independent performance evidence or a recommendation to change RAFTEL's hardware or software.

- **Ai2 RoboTrack:** [November 23 release and evaluation](https://allenai.org/blog/robotrack), checked November 25. Watch visibility scoring and performance on cluttered manipulation video; tracking scores are not placement evidence.

- **Dynamic task scoring:** [RoboDyna v1](https://arxiv.org/html/2611.26969v1), submitted November 20, and [Zheng et al. v1](https://arxiv.org/html/2609.31606v1), submitted September 25; both checked November 26. Watch separate partial-progress and completion scores, and distinguish offline verification from a training objective. Neither paper establishes ARM-01 dynamics or hardware performance.

- **Pose-solver reporting:** [PolicyIK v1](https://arxiv.org/html/2611.05372v1#A3), submitted November 3 and checked November 27. Watch first-attempt versus retry-budget success and failure breakdowns near joint limits. This is an evaluation reference, not a learned-controller recommendation.
- **XPENG IRON:** [November 25 AI Day announcement](https://www.xpeng.com/pressroom/news/01a212b0d830a1e838d68a02a2110174), checked November 27. Track evidence from the planned store-assistant use case separately from launch targets and household claims.

- **ManipScope:** [preprint v1](https://arxiv.org/html/2611.27305v1#A7.SS2), submitted November 20 and checked November 28. Watch same-state target reassignment as a check against fixed preferences. Simulation results do not establish RAFTEL capability.
- **Kawasaki / Beckhoff controls:** [November 26 memorandum announcement](https://www.beckhoff.com/en-gb/company/news/open-control-technologies-for-next-generation-robot-systems.html), checked November 28. Watch actual integration availability separately from a commitment to explore it; no ARM-01 stack decision.

- **Same-frame visual feedback:** [Active Observation for Robust Visual Servoing](https://arxiv.org/html/2611.30658v1), IEEE CASE author manuscript posted November 23 and checked November 29. Watch shared translation cancellation, residual rotation error, and detection quality; the dual-arm setup is not a RAFTEL hardware choice.
- **Prensilia NH1 Era:** [manufacturer product page](https://www.prensilia.com/nh1era/), undated, checked November 29. Watch test conditions for grip force and retention, separate from vendor specifications and ARM-01 compatibility.

## Editorial checks

Record publication/event dates separately from verification dates. Identify whether a source is news, a living reference, a pinned code revision or older background. Link each item to an actual project decision. Check licensing, requirements and repeatability before adoption; publish fewer items when no relevant news changes the next action.

Watchlist updated: November 26, 2026. RoboDyna and Zheng et al. were verified today; Ai2's RoboTrack release was verified November 25; the ASRock Industrial announcement was verified November 24; RoboPRO v1 was verified November 23; Mind2Act World v1 was verified November 22; OpenAMRobot's pinned build record was verified November 21; NVIDIA's November 19 simulation roundup was verified November 20; TACTILIA's November 18 announcement was verified November 19; Genesis's November 17 announcement was verified November 18; NVIDIA's November 13 tutorial was verified November 17; ASUS's November 13 post was verified November 15; Cerulion release/documentation and the TacSushi report were verified November 14; NTT was verified November 13, and PRISM/Gemini Robotics 2.5 on November 12. Earlier reference entries retain their previous verification scope. Some manufacturer pages are undated living references. Access failures are limits on verification, not proof that a product or document is unavailable.
