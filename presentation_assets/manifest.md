# Pill defect detection · presentation assets

The folder contains 21 figures grouped by slide topic. Each PNG has a white background and 300 dpi metadata. The charts use slate gray for the whole-image autoencoder, blue for the patch autoencoder and teal for frozen ResNet-18. Keep figure proportions when resizing in PowerPoint.

## Dataset and audience exercise

The source is the local MVTec AD pill category under `data/pill/`. Images and original masks are 800 × 800. The shared `split.csv` assigns 214 normal images to training and 53 to validation. The official test set contains 26 normal and 141 defective images. All mask areas use the fraction of pixels in the original image, including its background.

| Figure | Source and interpretation |
|---|---|
| [category_gallery.png](dataset/category_gallery.png) | One official test image per label. The chosen defect image has the closest area to its category median, with filename order breaking ties. The normal example is the first by filename. `test/good/000.png`, `test/color/020.png`, `test/combined/004.png`, `test/contamination/002.png`, `test/crack/022.png`, `test/faulty_imprint/013.png`, `test/pill_type/003.png`, `test/scratch/010.png`. |
| [exercise.png](dataset/exercise.png) | Audience version. Ask “Which of A, B and C contains a defect, and where is it?” Two normal images and a scratch with a mask covering 0.1% to under 1.5% of its image were matched by minimizing pairwise squared RGB differences between 48 × 48 thumbnails. The slide shows the original photos. |
| [exercise_answer.png](dataset/exercise_answer.png) | Presenter reveal. A and C are normal. B contains a scratch, outlined in gold from its ground truth. A through C are `test/good/004.png`, `test/scratch/005.png`, `test/good/012.png`. |
| [test_distribution.png](dataset/test_distribution.png) | Counts of original PNGs under `test/<category>/`, cross-checked against the final predictions. Categories range from 9 pill-type defects to 26 cracks. The normal bar contains 26 images. |
| [area_distribution.png](dataset/area_distribution.png) | Histogram of mask coverage for all 141 defective images. The horizontal axis shows distinct intervals of unequal width and each bar counts images. The first 68 images by area fall below 1%, the next 57 fall from 1% to under 5%, and 16 have areas of at least 5%. |
| [image_and_mask.png](dataset/image_and_mask.png) | Original crack photo, binary mask and registered contour from `test/crack/022.png`. White mask pixels and the gold outline identify the annotation. |

## Model development

Architecture rows were generated from the PyTorch classes in `notebooks/02_whole_image.ipynb` and `notebooks/03_patch_model.ipynb`. Input and output tensors are listed in height × width × channels order in the figures. Each row includes the convolution and its following activation.

| Figure | Source and interpretation |
|---|---|
| [whole_architecture.png](models/whole_architecture.png) | Notebook 02, `ConvAutoencoder`. Four stride-two encoder stages reach 16 × 16 × 256. Four decoder stages reconstruct a 256 × 256 RGB image. The model has 1,078,307 trainable parameters. |
| [patch_architecture.png](models/patch_architecture.png) | Notebook 03, `PatchAutoencoder`. Three stride-two encoder stages reach 16 × 16 × 128. Three decoder stages reconstruct a 128 × 128 RGB crop. The model has 258,723 trainable parameters. |
| [nine_patches.png](models/nine_patches.png) | Unaugmented input `train/good/001.png`. Actual crops follow notebook 03 and the geometry checked by notebook 04. The crop matrix mirrors the source positions. Adjacent crops overlap by 64 pixels and the center crop is outlined on both sides. |
| [reconstructions.png](models/reconstructions.png) | Seed-42 weights for both AEs on fixed normal validation examples `train/good/001.png`, `train/good/107.png`, `train/good/262.png`. Original inputs appear at left. The patch reconstruction averages overlapping RGB outputs at their source coordinates. The whole-image examples preserve the outline but soften the imprint. |
| [whole_losses.png](models/whole_losses.png) | Notebook 02 saved training-cell stdout. Dashed curves show training MSE and solid curves show validation MSE. The best saved epoch was 50 for all three seeds. |
| [patch_losses.png](models/patch_losses.png) | Notebook 03 saved training-cell stdout. The lowest validation MSE occurred at epochs 47, 49 and 49 for seeds 42, 123 and 2026. Both loss figures use identical log-axis limits. The logged values have six decimal places. |

## Final three-seed evaluation

Each autoencoder was trained using seeds 42, 123 and 2026. An autoencoder bar or subgroup point summarizes the arithmetic mean of three runs. The frozen ResNet-18 1-nearest-neighbor baseline contributes one run. Sample SD in the CSVs uses a denominator of two. All summary charts come from `outputs/evaluation/three_seed/`. The autoencoder image score averages the top 656 channel-averaged absolute residuals on the 256 × 256 grid. ResNet-18 scores the Euclidean distance to the nearest of 214 normal training embeddings. Each checkpoint has its own linear 95th-percentile threshold from 53 normal validation images. An image is flagged when its score strictly exceeds that threshold. ROC-AUC uses continuous scores.

| Figure | Source and interpretation |
|---|---|
| [overall_performance.png](evaluation/overall_performance.png) | Image metrics from `overall_by_seed.csv` and `baseline/overall.csv`. Mean F1 is 0.550 for patches and 0.368 for whole images. Frozen ResNet-18 reaches 0.457. Precision exceeds 0.96 for all three methods at the calibrated operating points. |
| [roc_auc_seeds.png](evaluation/roc_auc_seeds.png) | Same overall tables. Paired vertical lines connect the two AEs at each seed. The baseline runs once and appears as a horizontal reference at 0.749. Patches lead whole images by 0.067 to 0.104 at every seed. |
| [detection_by_type.png](evaluation/detection_by_type.png) | From `defect_type_by_seed.csv` and `baseline/per_defect_type.csv`. The denominator beside each label is the number of distinct test images in that category. Neither AE detected any of 24 scratches. Frozen ResNet detected seven. Patches gained most on color and reached all nine pill-type defects at every seed. |
| [detection_by_area.png](evaluation/detection_by_area.png) | From `defect_area_by_seed.csv` and `baseline/per_defect_area.csv`. Groups use original mask coverage. Among 68 images below 1%, mean detection was 35.3% for patches, 17.2% for whole images and 20.6% for the frozen baseline. |
| [pixel_average_precision.png](evaluation/pixel_average_precision.png) | From the AE pixel AP values in `overall_by_seed.csv`. AP ranks pixels pooled across all 167 test images against nearest-neighbor resized masks. The means were 0.280 for patches and 0.191 for whole images. The frozen baseline has no pixel output. |
| [inference_time.png](evaluation/inference_time.png) | From `overall_by_seed.csv` and `baseline/inference_time.csv`. Each dot is one run’s median across 167 batch-one CPU calls. Bars give the mean of those medians for each AE and the single baseline median. Whole image averaged 18.3 ms, patches 37.0 ms, and the baseline took 36.7 ms. Timing begins with a shared preprocessed tensor and excludes image I/O and feature-bank construction. |
| [localization.png](evaluation/localization.png) | Both AEs detected the two shown defects at every seed. Seed-42 reconstructions produce the displayed error maps. Top to bottom `test/color/019.png`, `test/combined/004.png`. White areas in the mask mark the annotated defect. |
| [scratch_imprint_misses.png](evaluation/scratch_imprint_misses.png) | Scratch and faulty-imprint examples passed as normal by both AEs at all three seeds. Top to bottom `test/scratch/010.png`, `test/faulty_imprint/018.png`. A visible residual can still yield an image score below the calibrated threshold. |
| [patch_only_detections.png](evaluation/patch_only_detections.png) | Patches flagged both images while the whole-image model missed them at all three seeds. Top to bottom `test/color/014.png`, `test/combined/010.png`. Each model was judged against its own threshold. |

### How to read the localization panels

Each row aligns the 256 × 256 RGB input, binary ground truth, whole-image residual and patch residual. Brighter colors indicate larger errors. Patch errors are averaged where tiles overlap. The three figures use the same color scale, capped at 0.08925, the pooled 99.5th percentile of displayed map pixels. The cap affects only the colors. Ground-truth masks use nearest-neighbor resizing. Scores were recomputed from the full maps with notebook 04’s inference functions and checked against the archived seed-42 predictions.

Examples were chosen after evaluation to illustrate outcomes that agreed across seeds. Within each requested category and outcome the image nearest the group’s median mask area was used. Subgroup charts cover the full test set. Variation across seeds describes training variability on these same test images.

## Editable data

Import a chart CSV into the PowerPoint chart datasheet or Excel. For overall scores and pixel AP, columns contain fractions from 0 to 1. Detection-chart columns are percentages from 0 to 100, and detection sample SD is expressed in percentage points. Empty seed or SD fields for the baseline denote a single deterministic run. Input file and mask paths in the CSVs are relative to `data/pill/`.

| CSV | Contents and source |
|---|---|
| [test_images_and_areas.csv](csv/test_images_and_areas.csv) | One row per official test image. Includes original masked-pixel count, percent area, category and evaluation area group. Source is the test manifest checked against all original masks. |
| [test_distribution.csv](csv/test_distribution.csv) | The eight original test-folder counts used in the distribution chart. |
| [dataset_partitions.csv](csv/dataset_partitions.csv) | Counts for normal training, normal validation, normal test and defective test, from the shared split and original files. |
| [area_distribution.csv](csv/area_distribution.csv) | Left-inclusive and right-exclusive mask-area intervals in percent, with image counts for the histogram. |
| [image_sources.csv](csv/image_sources.csv) | Figure, position, source image, applicable mask and image-selection rule for every photo-based figure. Positions read left to right or top to bottom. |
| [architecture.csv](csv/architecture.csv) | Exact input and output dimensions, operators, activations, channels, kernel, stride, padding, dilation, groups, bias, output padding and parameter count from each training model class. Output padding applies to decoder layers. |
| [patch_coordinates.csv](csv/patch_coordinates.csv) | Pixel origin, width, height and stride of each crop in the illustrated 256 × 256 input. |
| [training_losses.csv](csv/training_losses.csv) | 300 logged epoch records from notebooks 02 and 03. Includes each training and validation MSE and the saved-epoch indicator. |
| [overall_by_run.csv](csv/overall_by_run.csv) | Six AE runs and the single frozen run from the final overall and timing tables. Includes confusion counts, thresholds, image metrics, pixel AP and mean, median and p95 latency in milliseconds. |
| [overall_chart.csv](csv/overall_chart.csv) | Four image metrics with one chart-ready value per method and AE sample SD. |
| [roc_auc_by_seed.csv](csv/roc_auc_by_seed.csv) | Image ROC-AUC at each training seed with the single baseline value repeated as a reference line. |
| [detection_by_type_runs.csv](csv/detection_by_type_runs.csv) | Final per-category sample counts, detected and missed counts, and recall fractions by run. |
| [detection_by_type_chart_percent.csv](csv/detection_by_type_chart_percent.csv) | Category means, baseline percentage, unique sample counts and AE sample SD for editable detection charts. |
| [detection_by_area_runs.csv](csv/detection_by_area_runs.csv) | Final per-area sample counts, detected and missed counts, and recall fractions by run. |
| [detection_by_area_chart_percent.csv](csv/detection_by_area_chart_percent.csv) | Area-group means, baseline percentage, unique sample counts and AE sample SD. |
| [pixel_average_precision_chart.csv](csv/pixel_average_precision_chart.csv) | The three AE localization scores, mean and sample SD from the final pooled pixel AP results. |
| [inference_time_chart.csv](csv/inference_time_chart.csv) | Per-seed median milliseconds, AE mean and sample SD, and one baseline median. Use displayed_value for bar lengths. |
| [paired_differences.csv](csv/paired_differences.csv) | Final overall patch-minus-whole differences computed for each matched training seed. |
| [localization_examples.csv](csv/localization_examples.csv) | The image ID, original defect area, saved score, threshold and predicted label for each illustrated case, method and seed. Baseline rows have an empty seed. |

## Checkpoint provenance

Only the seed-42 pair was loaded for the reconstruction and localization illustrations. All performance and timing values come from the completed evaluation. SHA-256 digests were checked against `outputs/evaluation/three_seed/seed_42/run_metadata.json`.

- `whole_image_seed_42.pth` — `c194cfc5dfe202274edd93b3424646777fb80c07bb5bfc44a8b4a66ff9e4bd01`
- `patch_autoencoder_seed_42.pth` — `721432189cfa34444faf369335da3bff1cf0d2273200898e5c4d9034d04de665`
