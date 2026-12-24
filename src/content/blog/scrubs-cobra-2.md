---
title: 'COBRA Diaries: Entry 2'
description: 'Seting up the Cone-Beam CT Reconstruction for Radiation Therapy challenge.'
pubDate: 'Dec 11 2026'
heroImage: '../../assets/blog-placeholder-2.jpg'
series: 'Scrubs'
seriesOrder: 6
cardImage: 'health.svg'
---

As I am just starting out, I wanted to figure out if I could do this project realisticaly without me having to pay for cloud serivces, at least in the beginning. If I make significant progress I will for sure ask for help with resources.

## Quick Intro

> Projections

A CT scanner works by taking many X-ray images from different angles, and these images are called projections.

> Reconstruction

Software works backwards from projections to reconstruct what 3D shape would produce that set of shadows.

> FDK

The classic reconstruction algorithms used in CB-CT scans. It is the reference/baseline for this challenge. 

[I'll get into a read of the original FDK Paper in the next blog post, but for now this is the link](https://opg.optica.org/josaa/fulltext.cfm?uri=josaa-1-6-612)

FDK is useful, but it has limitations. Its output can have:
- Noise (graininess).
- Shading and brightness inconsistencies.
- Inaccurate intensity values.
- Other reconstruction artefacts.

**The goal of COBRA is to produce a 3D image that is closer to the actual planning CT than the baseline image.**

There are a couple of ways I could go about this, but I'm choosing the first one to start with:

| Route | Approach | Advantages | Disadvantages |
|---|---|---|---|
| **1. Image domain** | Run FDK, then use a 3D U-Net to improve the reconstructed volume. | Easiest to implement; readily available training pairs (FDK → CT); fast inference; well-established approach. | Cannot recover information FDK lost; risk of hallucinating anatomy; requires more memory and training time. |
| **2. Projection domain** | Correct noise and scatter in the original 2D X-ray projections before FDK. | Corrects scatter at its source; potentially reduces reconstruction artefacts. | Large datasets and storage requirements; no readily available clean projection targets; errors may propagate; requires knowledge of imaging physics and geometry. |
| **3. Iterative reconstruction** | Replace FDK with an algorithm such as SART or total variation (TV). | No deep learning or training data required; mathematically grounded; available in RTK and TIGRE. | Computationally expensive; potentially smaller improvements in HU accuracy. |
| **4. Dual domain** | Correct projections, reconstruct, then improve the resulting 3D image. | Highest improvement potential | Most complex; requires multiple stages/models; difficult to fit within 20 minutes per case and 16 GB GPU constraints; greater development effort. |

> Volume

As in DatPark images, the reconstructed 3D image is  called a volume. So quick recap:

A picture as we know it, is a 2D grid of pixels (fun fact, pixels comes from "picture element"), with each pixel storing one (e.g grayscale brightness 255) or more (e.g color images rgb) numerical values that represent a portion of an image. 

On the other hand, a voxel is a representation of a value on a 3D grid (The word voxel came from combining vo from "volume" (instead of pixel's "picture") and el representing "element") There are alse hypervoxels for higher dimensional space. A lot of games e.g Roblox and Minecraft use voxel-based graphics. Where a pixel is a flat 2D square, a voxel has height, width, and depth. In medical scans, a voxel represents a real chunk of physical space (for example, 0.5 mm × 0.5 mm × 1.0 mm of human tissue), whereas a screen pixel has no fixed physical size. Each voxel sits at a position (x, y, z)—or (row, col, slice)—inside a 3D stack of data, making the dataset a 3D array of shape slices × height × width.

A CT (computed tomography) scan takes X-ray measurements from many angles around the body and reconstructs them into cross-sectional slices. Stacking those slices together creates a 3D volume made of voxels. Just as a pixel stores a brightness or color number, a CT voxel stores a number measuring how strongly X-rays are attenuated inside that tiny block of tissue.In CT scans, this value is expressed in Hounsfield units (HU), which compare tissue density to water. each voxel cell itself only stores one number: the Hounsfield unit (HU).

thinking of a volume as a stack of slices, where each slice is made of voxels (or 2D pixels given a slice thickness), is a great mental model. Each slice is a 2D cross-sectional image (like a single page in a book) taken at a specific position along the body. Each slice is a grid of cells. When combined with slice thickness, each cell represents a small 3D block—a voxel—and holds a Hounsfield unit (HU) density number. Stacking all the slices in order forms the full 3D volume. Information such as slice thickness, pixel width/height, slice spacing, and patient or scan details sits in a header or tag structure attached to the image/series, telling software how to assemble the slices into a true 3D volume.

A CBCT scanner doesn't directly produce that neat 3D volume. It acquires a series of 2D X-ray projections from different angles around the patient.

The reconstruction algorithm takes those projections and estimates the 3D volume that produced them.

> RTK

The [Reconstruction Toolkit (RTK)](https://iopscience.iop.org/article/10.1088/1742-6596/489/1/012079) is an open-source software for fast circular cone-beam CT reconstruction based on the Insight Toolkit (ITK). ITK is an open-source library that provides developers with an extensive suite of software tools for image analysis. The rules don't rewire RTK use, they only say your method must be fully automatic: projections and geometry go in, a 3D volume comes out, within 20 minutes per case on a 16 GB GPU. But, allegedly (according to Claude AI), the dataset's geometry.xml is in RTK format, among other things. I could switch to other libraries but I would have to convert RTK's geometry into that library's conventions exactly.

Fun connection: Simon Rit, the first author of the original RTK paper (Université de Lyon, CREATIS), is one of the COBRA organisers.

## On Running the Project

As with DatPark, I found myself wondering how the heck I would run these large volumes. The full training set is roughly 750 GB.

And, importantly, the particular implementation of FDK (RTK with CUDA) that I'll start off using requires an NVIDIA GPU. FDK in and of itself needs a lot of parallelism (a lot of math calculations happening simultaneously). A GPU has thousands of smaller processing units designed to handle many operations in parallel. A CPU is designed to handle a relatively small number of complex tasks efficiently, often one after another or across a limited number of cores. CUDA is NVIDIA's platform for running general computations on its graphics cards (GPUs), not just graphics. CUDA doesn't work on AMD or Intel graphics, or on Apple Silicon Macs. This is why cloud GPU machines and Kaggle all use NVIDIA cards. My mac doesn't have NVIDIA drivers. A Mac with an M4 Pro chip has Apple's own GPU built into the chip, and macOS hasn't supported NVIDIA GPUs or CUDA for years. Apple used NVIDIA graphics in many Macs from the early 2000s until about 2014. Aaround 2008, a batch of NVIDIA laptop chips (including ones in MacBook Pros) had a high failure rate. from about 2015, Apple used AMD graphics in its Intel Macs. since 2020, Apple Silicon Macs (M1 to M4) use GPUs that Apple designs itself.

So, my best bet is this setup:
On the Mac: write code,  and run small CPU tests.
On a cloud NVIDIA GPU: download the data, run the FDK baseline, train, evaluate, and build the Docker container.

However, cloud GPUs cost some amounts of money, and I'm going to be doing quite a lot of experiments so for now, I just want to start with a cost-free setup. So I thought of using either Kaggle or Colab. 

Kaggle gives me a free GPU, the T4 (an NVIDIA GPU that supports CUDA) with 16GB of GDDR6 memory (Graphics Double Data Rate 6 SDRAM). So that's what I'm starting with.

## The COBRA pipeline

The COBRA challenge has [3 repos on Github](https://github.com/cobra-challenge-2026):

1. [**`preprocessing`**](https://github.com/cobra-challenge-2026/preprocessing)

how the dataset was made, plus the download script
the organisers ran this on the hospitals' raw scans to build the dataset.
I will only use one file from it `download_cobra_train.py` which downloads training cases.

2. [**`gc-tools`**](https://github.com/cobra-challenge-2026/gc-tools)

I run two scripts, in this order:

i. `generate_gc_data.py` converts each downloaded case into the exact files my algorithm will receive.

I will download the raw materials, but the challenge gives my algorithm prepared materials. The conversion script prepares my downloaded data so that it looks like what my algorithm will receive during the actual competition.

the organisers have collected CBCT scans from hospitals using two different scanner brands: Elekta and Varian.

The original downloaded dataset contains almost everything associated with those scans:
- Original X-ray projections.
- Scanner-specific files and calibration information.
- Planning CT scans.
- Masks and patient information.
- Scanner geometry and other metadata.

But when I submit my algorithm to Grand Challenge, it won't receive all these files.

It receives just five prepared inputs:

| File | What it contains | What it is used for |
| --- | --- | --- |
| projections | Actual X-ray images captured by the scanner. | The main input for reconstruction. |
| simulated projections | X-ray images mathematically generated from the planning CT. | Additional information for learning and comparison. |
| geometry | Information about the scanner and X-ray acquisition setup. | Tells the reconstruction algorithm where each projection was taken. |
| FOV mask | A mask showing the region covered by the scanner. | Identifies the area where image data is available. |
| metadata | General information about the scan. | Provides additional details needed to process the case. |

The conversion script takes my original downloaded data (7 files) and produces these five files in the same format as the challenge inputs.

The other two are **references** my algorithm never sees during judging: the planning CT
(the target I am being compared against) and the organisers' own reconstruction.

What the conversion does:
- Standarsisation: Converts Elekta and Varian files into a consistent format.
- Corrections: Applies scanner-specific corrections, such as air-scan normalisation and scatter correction where needed.
- And other things like log transformations, format conversion, and reference preparation. 

ii. `sample_reconstruction.py` runs the FDK baseline and saves the 3D image as recon.mha.

.mha stands for MetaImage. It's a simple medical image format that comes from ITK, the toolkit RTK is built on. For DatPark, we used .nii (NIfTI files) files instead. I could use both potentially.

There's also an improtant util file `reconstruction.py` which has FDK code, so it would be important for me to read on that.  


3. [**`evaluation`**](https://github.com/cobra-challenge-2026/evaluation)

how submissions are scored
`evaluate.py` is the main scoring script. It compares my reconstructions with the reference images and computes the metrics: MAE, PSNR, LC2 and NMI, plus two neural-network similarity scores.

It runs inside Docker on an NVIDIA GPU, driven by the do_*.sh scripts. I'll get into this a bit more when I actually launch the project and stuff

**How they connect for my chosen Route:**

preprocessing downloads the data -> gc-tools converts it using FDK and makes a baseline image -> my method improves that image, and evaluation scores it.

## On my first reconstruction
- Walk through downloading, converting and reconstructing one case.
- introduce Hounsfield Units and the case id's
- Explain your sanity checks and what they tell you.
- How you created a Python 3.11 environment using uv.
- The difference between CUDA runtime (libcudart) and driver (libcuda).
- The issues i encountered (simple and concisely) and how we fixed them

The data comes from six hospitals, labelled A, B, C, D, F and G. Case IDs look like `A002`, and
the first character is the hospital. A–D are Elekta scanners, F and G are Varian, and Varian scans need different corrections. The folders follow the same pattern: `A002` lives in `A/A002/`.


6. What it actually costs
- Kaggle's storage and session limitations.
- Actual download speed and projected transfer time for the validation set.
- Estimated GPU hours for all 52 cases.
- The trade-off between free compute and convenience.
- Whether you'll eventually need paid infrastructure.

8. What's next?
- Test simulated versus real projections.
- Try a Varian case and investigate centre-specific differences.
- Work out persistent storage and submission uploads.
- Establish a reliable baseline across more cases before developing your own method.
