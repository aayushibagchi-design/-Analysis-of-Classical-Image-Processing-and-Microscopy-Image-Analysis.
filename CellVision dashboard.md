# CellVision

Blood cell detection and segmentation · classical image processing vs a small U-Net · 72 held-out BCCD test images

Classical Deep learning (CellNet) Research prototype, not for diagnosis

White cell F1

0.98

better classical 0.89

Platelet F1

0.84

better classical 0.09

Red cell F1

0.77

better classical 0.58

Mean count error

1.22

better classical 2.78 · cells per image, avg of 3 types

Mask overlap (Dice)

0.77

better classical 0.63 · against box ovals

Speed

76 ms

better classical 83 ms · per image, CPU

## Detection quality by cell type

A detection counts when it overlaps an annotated cell with IoU of at least 0.5.

Show as table

| Method | Cell type | Precision | Recall | F1 | Count error |
| --- | --- | --- | --- | --- | --- |
| Classical | Red cells | 0.55 | 0.63 | 0.58 | 4.88 |
| Classical | White cells | 0.82 | 0.97 | 0.89 | 0.18 |
| Classical | Platelets | 0.05 | 0.22 | 0.09 | 3.28 |
| Deep learning | Red cells | 0.83 | 0.72 | 0.77 | 3.35 |
| Deep learning | White cells | 0.97 | 0.99 | 0.98 | 0.04 |
| Deep learning | Platelets | 0.76 | 0.94 | 0.84 | 0.26 |

## Cell counts per image

White cells: average miscount per image is 0.18 (classical) and 0.04 (CellNet). Points on the dashed line are exact.

## Where the errors go

Rows are annotated cells, columns are predictions. Shading is the share of each row.

RBC

WBC

Platelets

Missed

RBC

576

0

0

229

WBC

0

70

0

1

Platelets

0

1

65

3

Spurious

118

1

21

–

Predicted

229 of 805 annotated red cells were missed (28%), and 118 red-cell detections matched no annotation.

## CellNet training

Best validation loss 1.74 at epoch 64 (marked)

## Sample browser

Pick a test image to compare the annotation with both methods

![Annotation for image BloodImage_00007](img/BloodImage_00007_truth.jpg)

Annotation 18 cells

![Classical for image BloodImage_00007](img/BloodImage_00007_classical.jpg)

Classical 22 cells

![Deep learning for image BloodImage_00007](img/BloodImage_00007_dl.jpg)

Deep learning 9 cells

Red cell White cell Platelet

| Cell type | Annotated | Classical | Deep learning |
| --- | --- | --- | --- |
| Red cells | 17 | 15 -2 | 7 -10 |
| White cells | 1 | 1 exact | 1 exact |
| Platelets | 0 | 6 +6 | 1 +1 |

## Read these results with care

**Masks are approximate** BCCD only has boxes. The model learns from ovals fitted to those boxes, and the overlap score uses the same ovals, so it is a proxy for true segmentation accuracy.

**Red cell recall is limited** CellNet misses a quarter of annotated red cells, mostly where they overlap. Some red cells are also unannotated, which lowers measured precision.

**One dataset** Tested on one stain and imaging setup, with an image-level split. Other microscopes, stains or magnifications are untested.

Deep learning: Red cells F1 0.77