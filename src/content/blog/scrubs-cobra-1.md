---
title: 'COBRA Diaries: Entry 1'
description: 'Starting the Cone-Beam CT Reconstruction for Radiation Therapy challenge, from Röntgen’s X-rays to why the daily scan on the treatment machine isn’t good enough.'
pubDate: 'Dec 08 2026'
heroImage: '../../assets/blog-placeholder-2.jpg'
series: 'Scrubs'
seriesOrder: 5
cardImage: 'health.svg'
---

I’ve decided to take on a different medical imaging challenge. I know, I didn’t keep up the updates on DaT Park. But, here's my attempt at personal redemption: the Cone-Beam CT Reconstruction for Radiation Therapy Challenge (COBRA).

We shall begin with a science-history lesson.

## On Radiotherapy

**Radiotherapy**, or **radiation therapy**, is a type of medical treatment that uses ionising radiation to destroy cells<sup class="ref"><a href="#ref-2">2</a></sup>. Subatomic particles or electromagnetic waves with enough energy are used to knock electroms off of atoms or molecules<sup class="ref"><a href="#ref-3">3</a></sup>. Humans have used radiation to treat diseases like cancer for more than 100 years, all the way from Wilhelm Röntgen’s discovery of X-rays<sup class="ref"><a href="#ref-2">2</a></sup>.

![Three cross-sectional head scans of a patient with a brainstem tumour, overlaid with colour-coded radiation dose regions](../../assets/radiotherapy-dose-glioma.png)
*Figure 1. Radiation therapy for a patient with a diffuse intrinsic pontine glioma, with the radiation dose colour-coded. Image: Wikimedia Commons, via<sup class="ref"><a href="#ref-2">2</a></sup>.*

---

<aside class="story-card">
<div class="story-plaque">
<div class="story-plaque-inner">
<span class="plaque-no">History</span>
<span class="plaque-figure">Wilhelm Conrad<br />R&ouml;ntgen</span>
<span class="plaque-rule">&#9671; &#9671; &#9671;</span>
<span class="plaque-portrait"><img src="/rontgen-portrait.jpg" width="250" height="375" alt="Portrait photograph of Wilhelm R&ouml;ntgen in profile" /></span>
<span class="plaque-rule">&#9671; &#9671; &#9671;</span>
<span class="plaque-badge">the x-ray</span>
<span class="plaque-place">lennep, prussia</span>
<span class="plaque-sub">nobel prize in physics, 1901</span>
</div>
</div>
<div class="story-text">
<p><span class="story-lead">Born in Prussia</span>, in 1845, R&ouml;ntgen moved to the Netherlands with his parents when he was three, and became stateless for the next 40 years<sup class="ref"><a href="#ref-4">4</a></sup>. He later moved to Zurich, where he studied mechanical engineering and later earned a doctorate in physics and went on to become a professor<sup class="ref"><a href="#ref-4">4</a>, <a href="#ref-5">5</a></sup>.</p>
<p>His greatest discovery happened in 1895 as he was experimenting with a Crookes tube. Even though the tube was covered in thick black cardboard, he noticed that a fluorescent screen across the room was glowing<sup class="ref"><a href="#ref-4">4</a></sup>. Something invisible was travelling through. Unable to identify it, he called it <strong>X-rays</strong> (X for the unknown, as in maths). As he experimented further, he found that the rays passed through soft tissue but were partly blocked by bone. He then took an X-ray photograph of his wife Anna&rsquo;s hand, revealing her bones. Her reaction was famously: <strong>&ldquo;I have seen my death!&rdquo;</strong><sup class="ref"><a href="#ref-4">4</a></sup></p>
<p>The discovery transformed medicine, letting doctors see inside the human body without surgery. In 1901 he became the first-ever recipient of the Nobel Prize in Physics. He refused to patent his discovery, believing that X-rays should benefit all<sup class="ref"><a href="#ref-4">4</a></sup>. In German and several other languages, X-rays are still called <em>R&ouml;ntgen rays</em> in his honour<sup class="ref"><a href="#ref-4">4</a></sup>.</p>
</div>
</aside>

---

Radiation therapy grew in the early 1900s, largely thanks to the work of Marie Curie, who discovered the radioactive elements polonium and radium, which were believed to have curative powers at the time<sup class="ref"><a href="#ref-8">8</a></sup>. Before the Second World War, the practical sources of radiation for radiotherapy were largely limited to radium, radon gas and the X-ray tube. The nuclear reactors built for the Manhattan Project made it possible to produce artificial radioisotopes for treatment. Godfrey Hounsfield’s invention of computed tomography (CT) in 1971 made three-dimensional treatment planning possible, shifting radiation delivery from 2D to 3D. Later imaging technologies, magnetic resonance imaging (MRI) and positron emission tomography (PET), helped move the field from 3D conformal radiotherapy to intensity-modulated radiation therapy (IMRT), image-guided radiation therapy (IGRT) and tomotherapy<sup class="ref"><a href="#ref-2">2</a></sup>. These advances let radiation oncologists see and target tumours better, leading to more organ preservation and fewer side effects<sup class="ref"><a href="#ref-2">2</a></sup>.

### The planning CT scan

A **computed tomography (CT) scan**, known in an earlier, rudimentary form as a computed axial tomography (CAT) scan, is a medical imaging technique for getting detailed images of the inside of the body<sup class="ref"><a href="#ref-10">10</a></sup>. **Tomography** is a way of imaging the inside of an object by looking at it in thin slices (cross-sections), rather than just looking at its outer surface. Today, *CT scan* is the more common term, because modern scanners can produce images in multiple directions and reconstruct 3D images, not just axial slices along the body's axis.<sup class="ref"><a href="#ref-10">10</a></sup>.

![A modern CT scanner in a hospital room, with a ring-shaped gantry and a patient bed](../../assets/ct-scanner.jpg)
*Figure 2. A modern CT scanner.*

A CT scanner has an X-ray tube and detectors inside a large ring-shaped structure. As the X-ray source rotates around the patient, X-rays pass through the body and the detectors measure how much gets through<sup class="ref"><a href="#ref-11">11</a></sup>. Different tissues absorb or block different amounts of X-rays, and a computer turns the measurements taken from all those angles into detailed cross-sectional images, or **slices**, of the inside of the body<sup class="ref"><a href="#ref-11">11</a></sup>, which can also be reconstructed into a 3D image.

Before radiotherapy begins, the patient has a special scan called a **planning CT scan**<sup class="ref"><a href="#ref-9">9</a></sup>. It is sometimes also called a *CT simulation*. The patient is positioned exactly as they will be during their actual radiation treatment, and special supports, moulds may be used to help them stay in the correct position<sup class="ref"><a href="#ref-14">14</a>, <a href="#ref-15">15</a></sup>. The scan serves three main purposes:

1. **Mapping the body:** showing exactly where the tumour is and which sensitive organs are nearby<sup class="ref"><a href="#ref-9">9</a></sup>.
2. **Calculating radiation doses:** the planning computer uses the scan to work out how to give a high dose to the cancer while avoiding as much healthy tissue as possible<sup class="ref"><a href="#ref-15">15</a></sup>.
3. **Ensuring consistent positioning:** the position used for the scan is recreated at every treatment session<sup class="ref"><a href="#ref-14">14</a></sup>.

<aside class="fact-card">
<p><span class="fact-label">Fun fact:</span> <strong>Sir Godfrey Newbold Hounsfield</strong> (1919 to 2004) <img class="fact-chip chip-right" src="/ct-scanner.jpg" width="250" height="250" alt="A modern CT scanner" /> was an English engineer who shared the 1979 Nobel Prize in Physiology or Medicine with Allan MacLeod Cormack <img class="fact-chip chip-left" src="/radiotherapy-dose-glioma.png" width="250" height="160" alt="A CT slice with radiation dose shaded over it" /> for developing computer-assisted tomography<sup class="ref"><a href="#ref-12">12</a>, <a href="#ref-13">13</a></sup>. His name lives on in the <strong>Hounsfield scale</strong>, <img class="fact-chip chip-round chip-right" src="/rontgen-hand-xray.png" width="250" height="250" alt="The 1895 X-ray of a hand" /> a quantitative measure of radiodensity used to read CT scans<sup class="ref"><a href="#ref-10">10</a></sup>.</p>
</aside>

### The treatment plan

A **linac**, short for *linear accelerator*, is a specialised machine that delivers high-energy X-rays or electrons to destroy cancer cells<sup class="ref"><a href="#ref-2">2</a></sup>. Modern radiotherapy machines often have imaging / linac technology built into them<sup class="ref"><a href="#ref-16">16</a></sup>.

Radiotherapy usually isn’t delivered all at once. Instead, the total radiation dose is divided into smaller doses given over multiple treatment sessions, called **fractions**<sup class="ref"><a href="#ref-2">2</a></sup>. The treatment plan is a set of instructions for the linac<sup class="ref"><a href="#ref-15">15</a></sup>. It tells the machine:

- Where the tumour is located.
- Which areas need to receive radiation.
- Which nearby healthy organs need to be protected.
- How much radiation to deliver.
- From which angles, and in what pattern, to deliver it.

The original treatment plan is created from the planning CT taken before treatment began. But a patient’s body doesn’t necessarily stay the same over those weeks. Several things can change<sup class="ref"><a href="#ref-1">1</a></sup>:

- **Tumour size:** the tumour may shrink as cancer cells are destroyed.
- **Weight:** the patient may lose (or gain) weight.
- **Organs:** nearby organs can shift position or change shape.
- **Bladder and bowel:** these fill and empty differently from day to day.

This creates a problem: **how can doctors make sure the treatment still matches the patient’s current anatomy?**

### Cone-Beam CT

You could technically send the patient back to the regular CT scanner every day, but there are problems:

- The patient would have to leave the treatment room and move to a different machine.
- They would need to be positioned again, which introduces the possibility of small differences in positioning.
- It takes extra time and makes daily treatment less convenient.

Doctors want to check the patient’s position **immediately** before delivering radiation. Fortunately, the linac has its own imaging system, so the treatment team can image the patient right before treatment. One commonly used technique  to this is **cone-beam computed tomography (CBCT)**<sup class="ref"><a href="#ref-16">16</a></sup>. Regular CT scanners and CBCT systems use different imaging set-ups:

- **Regular CT (fan-beam CT):** uses a rotating X-ray tube and detector arrangement designed to produce high-quality diagnostic images.
- **Cone-beam CT:** uses a cone-shaped X-ray beam and a flat detector that rotate around the patient to capture a 3D image.

With CBCT, everything happens in the same room, with the same treatment setup<sup class="ref"><a href="#ref-16">16</a></sup>.

![Infographic comparing fan-beam CT and cone-beam CT in radiotherapy across beam shape, detector, image quality, dose, scan time, Hounsfield unit accuracy, primary use and artefacts](../../assets/fbct-vs-cbct.png)
*Figure 3. FBCT vs CBCT in radiotherapy at a glance. Infographic: 1Gy Dose of Hope<sup class="ref"><a href="#ref-17">17</a></sup>.*

CBCT is particularly convenient to build into the linac’s design. However, CBCT images have image-quality problems such as<sup class="ref"><a href="#ref-1">1</a></sup>:

- **Noise:** random variations that make the image look grainy and make it harder to tell different tissues apart.
- **Scatter:** X-rays that change direction after interacting with the body. These interfere with the image and reduce its clarity.
- **Motion:** movement from the patient, from breathing or from internal organs can blur parts of the image.

![Six labelled head CBCT images showing beam hardening, undersampling, inhomogeneity, cone-beam effect, patient motion and metal artefacts](../../assets/cbct-artefacts.png)
*Figure 4. Common CBCT image artefacts: (1) beam hardening, streaks caused by dense bone such as the skull; (2) undersampling, fine stripes radiating from the edges of dense structures; (3) inhomogeneity, one side of the brain darker than the other; (4) cone-beam effect, dark bands at the top and/or bottom of the image; (5) patient motion, blurring, shading or streaking; (6) metal artefacts, severe streaks radiating from metal objects such as dental fillings, surgical clips or stents. Source:<sup class="ref"><a href="#ref-18">18</a></sup>.*

These limitations make it difficult to clearly distinguish the tumour from the surrounding healthy tissues and organs. As a result, conventional CBCT is mainly used to check patient positioning, and its image quality makes it hard to use directly for accurate treatment replanning<sup class="ref"><a href="#ref-19">19</a>, <a href="#ref-1">1</a></sup>. Encouragingly, newer imaging and reconstruction techniques, including deep learning, can improve CBCT quality and support more advanced treatment adaptation<sup class="ref"><a href="#ref-20">20</a></sup>.

**Adaptive radiotherapy** is an approach where doctors adjust a patient’s treatment plan to account for changes in their body during the course of treatment. The team uses updated information about the patient’s anatomy to assess the plan and, where necessary, create an adapted one<sup class="ref"><a href="#ref-19">19</a></sup>. But adaptive radiotherapy needs reliable, high-quality images of the patient’s current anatomy<sup class="ref"><a href="#ref-19">19</a></sup>, and this is exactly where the limitations of conventional CBCT start to really matter.

## On COBRA

**The task:** we are given the raw X-ray pictures the CBCT machine took (the **projections**), plus a description of exactly where the X-ray source and detector were for each picture (the **geometry**). We have to turn these into a 3D image (a **reconstruction**) that looks as close as possible to a planning CT, with accurate **Hounsfield units (HU)** and correct anatomy<sup class="ref"><a href="#ref-1">1</a></sup>.

**The data:** 867 pelvis cases from 6 European radiotherapy centres, on two machine brands (Elekta and Varian)<sup class="ref"><a href="#ref-21">21</a></sup>. Each case comes in two versions:

- **Real data:** projections recorded from real patients. Realistic, but there is no perfect “answer” image to compare against.
- **Synthetic data:** projections simulated by computer from the planning CT. Less realistic, but the correct answer is known exactly.

## Reflections
 
To be added

*That’s it for this entry. Sayonara.*

---

## References

1. <span id="ref-1"></span>COBRA Challenge Organisers, “COBRA: Cone-Beam CT Reconstruction for Radiation Therapy,” grand-challenge.org, 2026. [Online]. Available: https://cobra2026.grand-challenge.org/ (accessed Dec. 8, 2026).
2. <span id="ref-2"></span>Wikipedia contributors, “Radiation therapy,” Wikipedia, The Free Encyclopedia. [Online]. Available: https://en.wikipedia.org/wiki/Radiation_therapy (accessed Dec. 8, 2026).
3. <span id="ref-3"></span>National Cancer Institute, “Ionizing radiation,” NCI Dictionary of Cancer Terms. [Online]. Available: https://www.cancer.gov/publications/dictionaries/cancer-terms/def/ionizing-radiation (accessed Dec. 8, 2026).
4. <span id="ref-4"></span>Wikipedia contributors, “Wilhelm Röntgen,” Wikipedia, The Free Encyclopedia. [Online]. Available: https://en.wikipedia.org/wiki/Wilhelm_R%C3%B6ntgen (accessed Dec. 8, 2026).
5. <span id="ref-5"></span>Nobel Prize Outreach, “Wilhelm Conrad Röntgen: Biographical,” NobelPrize.org. [Online]. Available: https://www.nobelprize.org/prizes/physics/1901/rontgen/biographical/ (accessed Dec. 8, 2026).
6. <span id="ref-6"></span>“File:WilhelmRöntgen.JPG,” Wikimedia Commons, via Wikiquote. [Online]. Available: https://en.wikiquote.org/wiki/File:WilhelmR%C3%B6ntgen.JPG (accessed Dec. 8, 2026).
7. <span id="ref-7"></span>“File:Wilhelm-Roentgen’s-X-ray-photograph-of-his-wife’s-hand.png,” Wikimedia Commons, via Wikiquote. [Online]. Available: https://en.wikiquote.org/wiki/File:Wilhelm-Roentgen's-X-ray-photograph-of-his-wife's-hand.png (accessed Dec. 8, 2026).
8. <span id="ref-8"></span>Nobel Prize Outreach, “Marie Curie,” Women Who Changed Science, NobelPrize.org. [Online]. Available: https://www.nobelprize.org/womenwhochangedscience/stories/marie-curie (accessed Dec. 8, 2026).
9. <span id="ref-9"></span>Cancer Research UK, “Planning external radiotherapy,” 2023. [Online]. Available: https://www.cancerresearchuk.org/about-cancer/cancer-in-general/treatment/radiotherapy/external/planning/about (accessed Dec. 8, 2026).
10. <span id="ref-10"></span>Wikipedia contributors, “CT scan,” Wikipedia, The Free Encyclopedia. [Online]. Available: https://en.wikipedia.org/wiki/CT_scan (accessed Dec. 8, 2026).
11. <span id="ref-11"></span>National Institute of Biomedical Imaging and Bioengineering, “Computed tomography (CT).” [Online]. Available: https://www.nibib.nih.gov/science-education/science-topics/computed-tomography-ct (accessed Dec. 8, 2026).
12. <span id="ref-12"></span>Nobel Prize Outreach, “The Nobel Prize in Physiology or Medicine 1979,” NobelPrize.org. [Online]. Available: https://www.nobelprize.org/prizes/medicine/1979/summary/ (accessed Dec. 8, 2026).
13. <span id="ref-13"></span>Nobel Prize Outreach, “Godfrey N. Hounsfield: Biographical,” NobelPrize.org. [Online]. Available: https://www.nobelprize.org/prizes/medicine/1979/hounsfield/biographical/ (accessed Dec. 8, 2026).
14. <span id="ref-14"></span>Cancer Research UK, “Radiotherapy moulds and masks,” 2023. [Online]. Available: https://www.cancerresearchuk.org/about-cancer/cancer-in-general/treatment/radiotherapy/external/planning/moulds-masks (accessed Dec. 8, 2026).
15. <span id="ref-15"></span>Cancer Research UK, “Creating your radiotherapy plan.” [Online]. Available: https://www.cancerresearchuk.org/about-cancer/cancer-in-general/treatment/radiotherapy/external/planning/producing-plan (accessed Dec. 8, 2026).
16. <span id="ref-16"></span>K. Srinivasan, M. Mohammadi, and J. Shepherd, “Applications of linac-mounted kilovoltage cone-beam computed tomography in modern radiation therapy: A review,” *Pol. J. Radiol.*, vol. 79, pp. 181–193, 2014, doi: 10.12659/PJR.890745.
17. <span id="ref-17"></span>1Gy Dose of Hope, “FBCT vs CBCT in radiotherapy,” Instagram. [Online]. Available: https://www.instagram.com/p/DZ7H_IfCiCu/ (accessed Dec. 8, 2026).
18. <span id="ref-18"></span>“Cone-beam CT (CBCT) image artifact assessment scale,” figure, ResearchGate. [Online]. Available: https://www.researchgate.net/figure/Cone-beam-CT-CBCT-image-artifact-assessment-scale-1-beam-hardening-streaks-caused_fig1_360261973 (accessed Dec. 8, 2026).
19. <span id="ref-19"></span>E. Lavrova et al., “Adaptive radiation therapy: A review of CT-based techniques,” *Radiol. Imaging Cancer*, vol. 5, no. 4, Art. no. e230011, 2023, doi: 10.1148/rycan.230011.
20. <span id="ref-20"></span>B. Rusanov et al., “Deep learning methods for enhancing cone-beam CT image quality toward adaptive radiation therapy: A systematic review,” *Med. Phys.*, vol. 49, no. 9, pp. 6019–6054, 2022, doi: 10.1002/mp.15840.
21. <span id="ref-21"></span>A. Thummerer et al., “COBRA2026: A large-scale multicenter pelvic cone-beam computed tomography projection dataset,” 2026, arXiv:2607.20037.
