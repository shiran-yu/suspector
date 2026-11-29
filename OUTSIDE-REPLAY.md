# Replayed on a change history we did not write: MONAI's lung nodule CT detector (2026-11-28)

Suspector's change rule, replayed on the real history of an open-source medical-imaging model. Repository data used
under Apache-2.0; not affiliated with or endorsed by MONAI or NVIDIA.

## Source
- Project-MONAI/model-zoo, `models/lung_nodule_ct_detection`, Apache-2.0 (repository licence): 32 merged pull requests
  that touch the bundle, 2022-09-13 (#83, 0.1.0) to 2026-09-28 (#790, 0.6.11).
  https://github.com/Project-MONAI/model-zoo/tree/dev/models/lung_nodule_ct_detection
- Used: pull-request numbers, titles and merge dates, the files each changed, version fields, the README's metric
  values, and our reading of each diff for the labels below. Nothing of the repository is redistributed.

## Method (the trace and the rules are ours; the changes are the repository's)
- What each merged change touched, from its diff: `weights` (the md5 in large_files.yml changed), `soup` (the
  metadata's `monai_version` changed), `pipeline` (configs other than metadata.json, or scripts/), `results` (a
  validation metric in the README changed: the FROC row up to 0.4.3, COCO mAP/mAR/AP/AR from 0.4.4).
- Trace: one requirement (the published validation performance), one test (validation on LUNA16 fold 0), the weights
  (an AI model linked to the test), MONAI (SOUP linked to the test), the pipeline (implementation linked to the
  requirement).
- A script feeds each merged change, in date order, to Suspector's engine (the same rule code the app runs) as
  pull-request evidence on each item it touched, timed at its merge. In the app the time would come from Teamwork
  Graph, which has no merge time, so Suspector would use the time it first read the pull request. A `results` change
  records a passing validation on the current weights. After each change the script records whether the engine names
  it as a reason to re-run the validation.
- Not used: Jira, Teamwork Graph, Rovo. The repository is not connected to our site, so this tests the engine's rule,
  not the app.
- Ground truth: two labellings of each diff, both by AI agents, answering "if the validation were re-run after this
  change, could the numbers change?": ours, by the agent that wrote the replay, after seeing its output (not blind),
  and a blind one by a separate agent that saw only the diffs. They agree on 30 of 32 and differ on #122 (a
  torchvision pin added) and #167 (a raw-image inference option, off by default).

## Results
- New published metrics: 0.1.0 (#83), 0.4.4 (#241, COCO metrics added), 0.5.5 (#368, retrained weights).
- Of the 29 changes that published no new metrics, the engine named 21 as a reason to re-run the validation and did
  not name 8 (docs, licence, metadata text, a README note and its revert, a dependency list). The validation was
  already due when 6 of those 8 landed.
- Ours: 11 of the 21 could change the result, 10 could not (false alarms); 0 missed; 8 correctly not named.
- Blind: 12 could, 9 could not; 1 missed (#122, because our trace tracks MONAI as the only SOUP, not torchvision).
- False alarms in both: renames (#116, #272), a training-only edit (#141), style and type annotations (#310, #533,
  #790), an import path (#675), config refactors with the same behaviour (#565, #571). In the app a reviewer clears
  each with "No re-test needed" and a rationale, which an audit comment records; this replay clears none.
- Since the last published metrics (0.5.5, 2023-04-19), both labellings mark the same 6 changes as able to alter
  them: #386 (TensorRT path, inference config, MONAI 1.2.0rc5), #413 (rc6), #446 (MONAI 1.2.0), #509 (MONAI 1.3.0,
  image metadata handling), #576 (MONAI 1.3.1, PyTorch 2.2.2), #646 (MONAI 1.4.0, PyTorch 2.4.0). At 0.6.11 the engine
  lists the validation as due with 13 reasons naming 11 pull requests: those 6 and five false alarms (#533, #565,
  #571, #675, #790).

## What this does not show
- Not that the model got worse, nor that MONAI skipped testing: we read only the metrics published in the README, and
  their CI may run inference. A research model zoo is not a regulated device and owes no IEC 62304 re-verification.
- The replay decides what a change touched from the files its diff changed. The app instead attaches a pull request
  to the Jira work item it names, so the replay's precision holds only for a team whose pull requests name the item
  they change; a docs-only pull request that names the model's work item would re-open the test in the app.
- The trace and the change rules are ours; a finer mapping (inference apart from training files, every pinned package
  as SOUP) would cut the false alarms and the #122 miss. The labels are judgement calls by two AI agents.
- One model, one test.

## Every merged change
<!-- table:start -->
| Version | Merged (UTC) | PR | What the diff touched (our rule) | Suspector | Could change the result? ours / blind | Note (ours) |
|---|---|---|---|---|---|---|
| 0.1.0 | 2022-09-13 | [#83](https://github.com/Project-MONAI/model-zoo/pull/83) | weights, soup, pipeline, results | published new metrics | yes / yes | initial bundle: weights, configs, MONAI 0.9.1 |
| 0.1.1 | 2022-09-14 | [#122](https://github.com/Project-MONAI/model-zoo/pull/122) | — | not named | no / yes | LIDC reference in README; torchvision listed in metadata |
| 0.2.0 | 2022-09-19 | [#116](https://github.com/Project-MONAI/model-zoo/pull/116) | pipeline | named as a reason to re-run | no / no | train.json: num_interval_per_valid renamed val_interval |
| 0.3.0 | 2022-10-08 | [#141](https://github.com/Project-MONAI/model-zoo/pull/141) | pipeline | named as a reason to re-run | no / no | licence files; warmup_scheduler type() -> isinstance(), same behaviour, training only |
| 0.4.0 | 2022-10-24 | [#167](https://github.com/Project-MONAI/model-zoo/pull/167) | pipeline | named as a reason to re-run | no / yes | new raw-image inference option, off by default; data list folder renamed |
| 0.4.1 | 2022-10-31 | [#173](https://github.com/Project-MONAI/model-zoo/pull/173) | — | not named (still due) | no / no | licence text |
| 0.4.2 | 2022-11-08 | [#187](https://github.com/Project-MONAI/model-zoo/pull/187) | soup | named as a reason to re-run | yes / yes | MONAI 0.9.1 -> 1.0.1, PyTorch 1.12 -> 1.13 |
| 0.4.3 | 2022-11-19 | [#235](https://github.com/Project-MONAI/model-zoo/pull/235) | pipeline | named as a reason to re-run | yes / yes | inference patch size 208 -> 192 |
| 0.4.4 | 2022-11-23 | [#241](https://github.com/Project-MONAI/model-zoo/pull/241) | pipeline, results | published new metrics | yes / yes | COCO metric added to evaluate.json; new metrics published |
| 0.4.5 | 2022-11-24 | [#251](https://github.com/Project-MONAI/model-zoo/pull/251) | — | not named | no / no | README style |
| 0.5.0 | 2022-12-05 | [#267](https://github.com/Project-MONAI/model-zoo/pull/267) | pipeline | named as a reason to re-run | yes / yes | new RetinaNet inferer replaces the sliding-window settings |
| 0.5.1 | 2022-12-08 | [#272](https://github.com/Project-MONAI/model-zoo/pull/272) | pipeline | named as a reason to re-run | no / no | config key data_file_base_dir renamed dataset_dir |
| 0.5.2 | 2023-02-13 | [#310](https://github.com/Project-MONAI/model-zoo/pull/310) | pipeline | named as a reason to re-run | no / no | black: one blank line; metadata name |
| 0.5.3 | 2023-04-04 | [#339](https://github.com/Project-MONAI/model-zoo/pull/339) | soup, pipeline | named as a reason to re-run | yes / yes | BundleWorkflow interface; MONAI 1.0.1 -> 1.2.0rc3, PyTorch 1.13.1 |
| 0.5.4 | 2023-04-17 | [#363](https://github.com/Project-MONAI/model-zoo/pull/363) | soup | named as a reason to re-run | yes / yes | MONAI 1.2.0rc3 -> rc4 |
| 0.5.5 | 2023-04-19 | [#368](https://github.com/Project-MONAI/model-zoo/pull/368) | weights, pipeline, results | published new metrics | yes / yes | retrained weights, new metrics published |
| 0.5.6 | 2023-04-28 | [#386](https://github.com/Project-MONAI/model-zoo/pull/386) | soup, pipeline | named as a reason to re-run | yes / yes | TensorRT path; inference.json restructured (force_sliding_window, use_list_output); MONAI rc5 |
| 0.5.7 | 2023-05-12 | [#413](https://github.com/Project-MONAI/model-zoo/pull/413) | soup | named as a reason to re-run | yes / yes | MONAI 1.2.0rc5 -> rc6 |
| 0.5.8 | 2023-05-15 | [#421](https://github.com/Project-MONAI/model-zoo/pull/421) | — | not named (still due) | no / no | README: TensorRT memory note |
| 0.5.9 | 2023-06-09 | [#446](https://github.com/Project-MONAI/model-zoo/pull/446) | soup | named as a reason to re-run | yes / yes | MONAI 1.2.0rc6 -> 1.2.0 |
| 0.6.0 | 2023-10-13 | [#509](https://github.com/Project-MONAI/model-zoo/pull/509) | soup, pipeline | named as a reason to re-run | yes / yes | MONAI 1.3.0; image metadata handling replaced (EnsureChannelFirst, .meta) |
| 0.6.1 | 2023-12-01 | [#533](https://github.com/Project-MONAI/model-zoo/pull/533) | pipeline | named as a reason to re-run | no / no | argument order in a call, same behaviour |
| 0.6.2 | 2024-02-27 | [#565](https://github.com/Project-MONAI/model-zoo/pull/565) | pipeline | named as a reason to re-run | no / no | inference.json refactor to @image_key; output file name |
| 0.6.3 | 2024-03-22 | [#571](https://github.com/Project-MONAI/model-zoo/pull/571) | pipeline | named as a reason to re-run | no / no | load_pretrain flag, default true (unchanged behaviour) |
| 0.6.4 | 2024-04-11 | [#579](https://github.com/Project-MONAI/model-zoo/pull/579) | — | not named (still due) | no / no | README note |
| 0.6.5 | 2024-04-17 | [#581](https://github.com/Project-MONAI/model-zoo/pull/581) | — | not named (still due) | no / no | revert of the README note |
| 0.6.6 | 2024-05-21 | [#576](https://github.com/Project-MONAI/model-zoo/pull/576) | soup | named as a reason to re-run | yes / yes | MONAI 1.3.1, PyTorch 1.13.1 -> 2.2.2, numpy 1.24, nibabel 5 |
| 0.6.7 | 2024-09-11 | [#646](https://github.com/Project-MONAI/model-zoo/pull/646) | soup | named as a reason to re-run | yes / yes | MONAI 1.4.0, PyTorch 2.4.0; weights moved host, same md5 |
| 0.6.8 | 2024-09-27 | [#675](https://github.com/Project-MONAI/model-zoo/pull/675) | pipeline | named as a reason to re-run | no / no | IgniteInfo import path |
| 0.6.9 | 2025-03-26 | [#740](https://github.com/Project-MONAI/model-zoo/pull/740) | — | not named (still due) | no / no | metadata schema; tensorboard listed as required |
| 0.6.10 | 2025-06-30 | [#752](https://github.com/Project-MONAI/model-zoo/pull/752) | — | not named (still due) | no / no | metadata name, task, description |
| 0.6.11 | 2026-09-28 | [#790](https://github.com/Project-MONAI/model-zoo/pull/790) | pipeline | named as a reason to re-run | no / no | type annotations modernised, 'without changing behavior' |
<!-- table:end -->

The replay, labelling files and table generator are kept with the app's source (not public); the table is their output.
