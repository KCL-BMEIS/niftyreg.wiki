# Table of Content
* [Conventions used on this page](#conventions-used-on-this-page)
* [Rigid and affine registration: reg_aladin](#rigid-and-affine-registration-reg_aladin)
* [Non-rigid registration: reg_f3d](#non-rigid-registration-reg_f3d)
* [Symmetric diffeomorphic registration: reg_f3d -vel](#symmetric-diffeomorphic-registration-reg_f3d--vel)
* [Applying a transformation: reg_resample](#applying-a-transformation-reg_resample)
* [Manipulating transformations: reg_transform](#manipulating-transformations-reg_transform)
* [Local volume change: reg_jacobian](#local-volume-change-reg_jacobian)
* [Comparing images: reg_measure](#comparing-images-reg_measure)
* [Average images and templates: reg_average](#average-images-and-templates-reg_average)
* [Image utilities: reg_tools](#image-utilities-reg_tools)
* [Running on the GPU](#running-on-the-gpu)
* [A complete pipeline](#a-complete-pipeline)

# Conventions used on this page

* `-ref` is the **reference** image (also called fixed or target); `-flo` is the **floating** image
  (moving, source). Registration finds the transformation that maps every reference voxel to the
  matching position in the floating image, and the resampled output (`-res`) is the floating image
  brought into the reference grid.
* All transformations therefore go **from reference space to floating space**. An affine matrix
  `A` satisfies `A * x_reference = x_floating`. This matters when propagating labels: to bring
  *floating* labels into reference space use the transformation as is; to bring *reference* labels
  into floating space invert it first (see [reg_transform](#manipulating-transformations-reg_transform)).
* Affine transformations are 4x4 text matrices; non-rigid ones are NIfTI images (control point grids,
  deformation fields, displacement fields, velocity fields). Every tool that takes `-trans` accepts
  any of them. The formats are described on the [Transformation formats](transformations) page.
* File names below are placeholders and follow the mapping direction: `ref2flo_aff.txt` maps
  reference coordinates to floating coordinates, which is exactly the transformation that brings the
  floating image into the reference space. `.nii` and `.nii.gz` are interchangeable everywhere.
* Every tool prints its full option list with `-h`. `-voff` silences the progress output, `-omp N`
  sets the number of CPU threads, and `--version` prints the version.

# Rigid and affine registration: reg_aladin

Block-matching global registration. The default is a symmetric rigid step followed by an affine
step, on a three-level pyramid.

```bash
reg_aladin -ref ref.nii.gz -flo flo.nii.gz \
           -aff ref2flo_aff.txt -res flo_in_ref_aff.nii.gz
```

Useful variations:

| Goal | Add |
|------|-----|
| Rigid only (e.g. intra-subject, same modality) | `-rigOnly` |
| Restrict the matching to a region | `-rmask ref_mask.nii.gz` (and `-fmask flo_mask.nii.gz`; the floating mask is used by the symmetric scheme) |
| Images far apart initially | `-comi` (initialise from the centres of mass) or `-inaff start_aff.txt` from a previous run |
| Partial fields of view, lesions, other outliers | `-pi 30` keeps fewer blocks as inliers in the trimmed least squares (default 50); `-pv` sets the percentage of blocks used at all |
| Speed over accuracy | `-speeeeed`, or fewer levels with `-lp 2` |
| One-directional (classic) algorithm | `-noSym` |
| Run on the GPU | `-platf 1` (see [below](#running-on-the-gpu)) |

The affine can be inspected in a text editor and reused: as `-aff` input to `reg_f3d`, with
`reg_resample -trans`, or to update an image header with `reg_transform -updSform`.

# Non-rigid registration: reg_f3d

Fast Free-Form Deformation with a cubic B-spline control point grid. Start from the affine
result so that the non-rigid step only has to recover local differences:

```bash
reg_f3d -ref ref.nii.gz -flo flo.nii.gz -aff ref2flo_aff.txt \
        -cpp ref2flo_cpp.nii.gz -res flo_in_ref_nrr.nii.gz
```

The output control point grid `ref2flo_cpp.nii.gz` *includes* the affine (it is stored in the NIfTI
header extension), so it can be applied on its own with `reg_resample`.

Defaults worth knowing: normalised mutual information with 64 bins, a final grid spacing of 5 voxels,
bending-energy weight 0.001, linear-elasticity weight 0.01, 3 pyramid levels, 150 iterations at the
final level.

| Goal | Add |
|------|-----|
| Same modality, possible intensity bias (e.g. MRI of the same sequence) | `--lncc 5` (local normalised cross-correlation, kernel s.d. in mm) |
| Same modality, calibrated intensities (e.g. CT) | `--ssd` |
| Multi-modal | keep the default NMI, or set the bins with `--rbn 32 --fbn 32` |
| Smoother, more global deformation | coarser grid `-sx -10` (10 voxels) or `-sx 10` (10 mm) |
| Finer local deformation | `-sx 2.5`, usually with more regularisation, e.g. `-be 0.005` |
| Discourage folding explicitly | `-jl 0.01` (log-Jacobian penalty) |
| Register only inside a region | `-rmask ref_mask.nii.gz` |
| Longer optimisation | `-maxit 300`, or a fourth level `-ln 4` |
| Guide with corresponding points | `-land 0.5 landmarks.txt`, one `refX refY refZ floX floY floZ` line per landmark, in mm |
| Continue a previous registration | `-incpp previous_cpp.nii.gz` instead of `-aff` |

Two typical brain-MRI settings:

```bash
# T1 to T1, inter-subject: LNCC, moderately coarse grid
reg_f3d -ref subj1_t1.nii.gz -flo subj2_t1.nii.gz -aff subj1_to_subj2_aff.txt \
        --lncc 4 -sx -8 -be 0.005 -cpp subj1_to_subj2_cpp.nii.gz -res subj2_in_subj1.nii.gz

# T2 to T1 of the same subject: NMI, rigid start only
reg_aladin -ref t1.nii.gz -flo t2.nii.gz -rigOnly -aff t1_to_t2_rig.txt
reg_f3d -ref t1.nii.gz -flo t2.nii.gz -aff t1_to_t2_rig.txt -sx -10 -be 0.01 \
        -cpp t1_to_t2_cpp.nii.gz -res t2_in_t1.nii.gz
```

# Symmetric diffeomorphic registration: reg_f3d -vel

With `-vel` the transformation is parametrised as a stationary velocity field and the registration
is symmetric: forward and backward transformations are estimated together, are exact inverses of
each other, and are free of folding (positive Jacobian everywhere).

```bash
reg_f3d -ref ref.nii.gz -flo flo.nii.gz -aff ref2flo_aff.txt -vel \
        -rmask ref_mask.nii.gz -fmask flo_mask.nii.gz \
        -cpp ref2flo_vel.nii.gz -res flo_in_ref.nii.gz
```

This writes two grids: `ref2flo_vel.nii.gz` (reference to floating) and, automatically,
`ref2flo_vel_backward.nii.gz` (floating to reference). Both are ordinary transformations for
`reg_resample`, `reg_transform` and `reg_jacobian`, so label propagation in either direction needs
no numerical inversion:

```bash
# floating labels into the reference space
reg_resample -ref ref.nii.gz -flo flo_labels.nii.gz -trans ref2flo_vel.nii.gz -inter 0 -res flo_labels_in_ref.nii.gz
# reference labels into the floating space
reg_resample -ref flo.nii.gz -flo ref_labels.nii.gz -trans ref2flo_vel_backward.nii.gz -inter 0 -res ref_labels_in_flo.nii.gz
```

Use `-vel` whenever inverse consistency or a guaranteed one-to-one mapping matters (atlas building,
longitudinal analysis, Jacobian-based morphometry).

# Applying a transformation: reg_resample

`reg_resample` warps a floating image into the reference grid with any transformation. The reference
image only provides the output geometry; it need not be the image used for the registration, as
long as it lives in the same space.

```bash
# another channel of the same subject, with the registration computed on the first channel
reg_resample -ref ref.nii.gz -flo flo_t2.nii.gz -trans ref2flo_cpp.nii.gz -res flo_t2_in_ref.nii.gz

# a label image: nearest neighbour, so labels are not blended
reg_resample -ref ref.nii.gz -flo flo_labels.nii.gz -trans ref2flo_cpp.nii.gz -inter 0 -res flo_labels_in_ref.nii.gz

# a probability map: linear interpolation, zero padding outside the floating field of view
reg_resample -ref ref.nii.gz -flo flo_prob.nii.gz -trans ref2flo_cpp.nii.gz -inter 1 -pad 0 -res flo_prob_in_ref.nii.gz

# visualise the deformation as a warped grid
reg_resample -ref ref.nii.gz -flo flo.nii.gz -trans ref2flo_cpp.nii.gz -blank grid_in_ref.nii.gz
```

Interpolation orders: `0` nearest neighbour, `1` linear, `3` cubic B-spline (default), `4` sinc.
Without `-trans`, the floating image is simply resampled into the reference grid using the headers.

# Manipulating transformations: reg_transform

Whenever a control point grid is involved, the reference image of that registration must be given
with `-ref` (it defines the grid geometry).

```bash
# control point grid -> dense deformation field (one x,y,z position per reference voxel)
reg_transform -ref ref.nii.gz -def ref2flo_cpp.nii.gz ref2flo_def.nii.gz
# ... or a displacement field (deformation minus identity)
reg_transform -ref ref.nii.gz -disp ref2flo_cpp.nii.gz ref2flo_disp.nii.gz

# invert an affine
reg_transform -invAff ref2flo_aff.txt flo2ref_aff.txt

# invert a non-rigid transformation; the result is a deformation field defined in the floating space
reg_transform -ref ref.nii.gz -invNrr ref2flo_cpp.nii.gz flo.nii.gz flo2ref_def.nii.gz
reg_resample -ref flo.nii.gz -flo ref_labels.nii.gz -trans flo2ref_def.nii.gz -inter 0 -res ref_labels_in_flo.nii.gz

# map landmarks (mm, one "x y z" per line, given in the reference space) into the floating space
reg_transform -ref ref.nii.gz -land ref2flo_cpp.nii.gz points_in_ref.txt points_in_flo.txt

# rigid/affine alignment without resampling: rewrite the header instead
reg_transform -updSform flo.nii.gz ref2flo_aff.txt flo_aligned_header.nii.gz

# keep only the rigid part of an affine, or halve a transformation (mid-point space)
reg_transform -aff2rig ref2flo_aff.txt ref2flo_rig.txt
reg_transform -ref ref.nii.gz -half ref2flo_vel.nii.gz ref2flo_vel_half.nii.gz

# import an FSL FLIRT matrix (needs the two images FLIRT was run with)
reg_transform -flirtAff2NR flirt.mat flirt_ref.nii.gz flirt_in.nii.gz ref2flo_aff.txt
```

**Composition.** `-comp T1 T2 out` computes `out(x) = T2(T1(x))` for `x` in the reference space of
`T1`. Example: subjects were registered to a study template, and the template to an atlas. To bring
a subject into the atlas space in a single resampling:

```bash
# registrations already run:
#   reg_f3d -ref atlas.nii.gz    -flo template.nii.gz -cpp atlas2template_cpp.nii.gz   (atlas -> template)
#   reg_f3d -ref template.nii.gz -flo subject.nii.gz  -cpp template2subject_cpp.nii.gz (template -> subject)
reg_transform -ref atlas.nii.gz -ref2 template.nii.gz \
              -comp atlas2template_cpp.nii.gz template2subject_cpp.nii.gz atlas2subject_def.nii.gz
reg_resample -ref atlas.nii.gz -flo subject.nii.gz -trans atlas2subject_def.nii.gz -res subject_in_atlas.nii.gz
```

Inverting a cubic B-spline grid is approximate (the inverse is not a B-spline); inverting a velocity
field is exact. Prefer `-vel` registrations when both directions are needed.

# Local volume change: reg_jacobian

```bash
reg_jacobian -ref ref.nii.gz -trans ref2flo_cpp.nii.gz -jac jacobian.nii.gz -jacL log_jacobian.nii.gz
```

The map is in the reference space. A determinant above 1 means the corresponding floating region is
larger than the reference region; below 1, smaller; at or below 0, folding. Velocity-field
registrations never fold. The log-Jacobian is the usual quantity for voxel-wise statistics
(tensor-based morphometry) because expansion and contraction are symmetric around zero.
`-jacM` writes the full 3x3 matrix per voxel.

# Comparing images: reg_measure

Quick check of how well two images agree after registration, computed in the reference space:

```bash
reg_measure -ref ref.nii.gz -flo flo_in_ref_nrr.nii.gz -nmi -lncc -ssd
reg_measure -ref ref.nii.gz -flo flo_in_ref_aff.nii.gz -nmi -lncc -ssd -out measures_aff.txt
```

Compare the same measure before and after; absolute values are not comparable across measures.

# Average images and templates: reg_average

```bash
# mean of several images already in the same space
reg_average mean.nii.gz -avg img1.nii.gz img2.nii.gz img3.nii.gz

# mean of affine matrices (in the log-Euclidean sense), e.g. to define an unbiased target
reg_average mean_aff.txt -avg s1_aff.txt s2_aff.txt s3_aff.txt

# resample each image with its transformation into the reference space and average
reg_average template.nii.gz -avg_tran ref.nii.gz \
            s1_cpp.nii.gz s1.nii.gz  s2_cpp.nii.gz s2.nii.gz  s3_cpp.nii.gz s3.nii.gz

# same, but remove the mean transformation first so the template is not biased towards ref
reg_average template.nii.gz -demean ref.nii.gz \
            s1_cpp.nii.gz s1.nii.gz  s2_cpp.nii.gz s2.nii.gz  s3_cpp.nii.gz s3.nii.gz
```

A minimal groupwise template: pick one subject as the initial reference; register every subject
to it with `reg_aladin` and build the affine average with `-demean` (affines only); then iterate a
few rounds of `reg_f3d -vel` to the current template followed by `-demean` with the velocity grids.
Long argument lists can be put in a text file and passed with `--cmd_file`.

# Image utilities: reg_tools

```bash
reg_tools -in img.nii.gz -out img_smooth.nii.gz -smoG 2 2 2      # Gaussian smoothing, sigma in mm
reg_tools -in mask.nii.gz -out mask_bin.nii.gz -bin               # any non-zero -> 1
reg_tools -in img.nii.gz -out img_thr.nii.gz -thr 100             # below 100 -> 0, else 1
reg_tools -in a.nii.gz -out diff.nii.gz -sub b.nii.gz             # also -add, -mul, -div; a value works too
reg_tools -in img.nii.gz -out img_1mm.nii.gz -chgres 1 1 1        # resample to 1 mm isotropic
reg_tools -in img.nii.gz -out img_iso.nii.gz -iso                 # make voxels isotropic
reg_tools -in img.nii.gz -out img_half.nii.gz -down               # downsample by two
reg_tools -in img.nii.gz -out img_masked.nii.gz -nan mask.nii.gz  # outside mask -> NaN (ignored by registration)
reg_tools -in a.nii.gz -rms b.nii.gz                               # root-mean-square difference, printed
```

Setting voxels to NaN with `-nan` is a convenient way to exclude a region without a mask argument:
NaN voxels are ignored by the similarity measures.

# Running on the GPU

`reg_aladin`, `reg_f3d` and `reg_resample` accept `-platf 1` to run on CUDA. `reg_gpuinfo` lists
the devices and confirms that CUDA is usable:

```bash
reg_gpuinfo
reg_f3d -ref ref.nii.gz -flo flo.nii.gz -aff ref2flo_aff.txt -platf 1 -cpp ref2flo_cpp.nii.gz -res flo_in_ref.nii.gz
reg_aladin -ref ref.nii.gz -flo flo.nii.gz -platf 1 -gpuid 1 -aff ref2flo_aff.txt     # second GPU
```

* Results on the GPU match the CPU to the last bit when NiftyReg was built with `USE_CUDA_FMA=OFF`
  (the default for test builds); with the faster default of release builds they differ in the last
  bits only.
* If CUDA was built as a plugin (`USE_CUDA_PLUGIN`, see the [install](install) page) and the plugin,
  the NVIDIA driver or a supported GPU is missing, `-platf 1` stops with a message saying which;
  it does not silently fall back to the CPU. `-platf 0` always works.
* On the CPU, `-omp N` controls the number of threads.

# A complete pipeline

Two subjects, `A` and `B`, with a label image for `A`. Goal: align `B` to `A`, bring `A`'s labels
onto `B`, and measure local volume differences.

```bash
# 1. global alignment
reg_aladin -ref A.nii.gz -flo B.nii.gz -aff A2B_aff.txt -res B_in_A_aff.nii.gz

# 2. symmetric non-rigid refinement (also produces A2B_vel_backward.nii.gz)
reg_f3d -ref A.nii.gz -flo B.nii.gz -aff A2B_aff.txt -vel --lncc 4 -sx -8 -be 0.005 \
        -cpp A2B_vel.nii.gz -res B_in_A.nii.gz

# 3. how much did the non-rigid step help?
reg_measure -ref A.nii.gz -flo B_in_A_aff.nii.gz -lncc
reg_measure -ref A.nii.gz -flo B_in_A.nii.gz     -lncc

# 4. A's labels onto B, using the backward transformation (no inversion needed)
reg_resample -ref B.nii.gz -flo A_labels.nii.gz -trans A2B_vel_backward.nii.gz -inter 0 -res A_labels_in_B.nii.gz

# 5. local volume change of B relative to A, in A's space
reg_jacobian -ref A.nii.gz -trans A2B_vel.nii.gz -jacL A2B_logjac.nii.gz

# 6. optional: a dense deformation field for other software
reg_transform -ref A.nii.gz -def A2B_vel.nii.gz A2B_def.nii.gz
```

Everything above runs unchanged on the GPU by adding `-platf 1` to steps 1, 2 and 4.
