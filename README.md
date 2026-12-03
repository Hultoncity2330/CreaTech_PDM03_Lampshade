# PDM03 — Lampshade | Subtractive Prototyping

**Product Design and Manufacturing — CreaTech**  
**30 November – 4 December 2026**

<p align="center">
  <img src="design/20261202_175234_3th_iteration_final_step.jpg" alt="Third lampshade iteration suspended and illuminated during the workshop" width="440">
</p>
<p align="center"><em>Third iteration — suspended lighting test, 2 December 2026.</em></p>

## 1. Project brief and design intention

The aim of this week-long project was to design and fabricate a three-dimensional lampshade from two-dimensional components using subtractive manufacturing. The brief required a lightweight shade that could surround a bare bulb, be suspended by the lamp cord and be installed and removed easily for presentation. It also required experimentation with both the vinyl cutter and the laser cutter, and documentation of the design development on GitHub.

I wanted to explore how simple flat parts could produce a more expressive three-dimensional object without complex machining. My initial inspiration was a minimalist capsule-shaped table lamp with repeated wooden ribs and a warm central light. I explored different proportions, rounded and angular silhouettes, and a twisted arrangement of ribs before moving towards a structure made of flexible cardboard strips and slotted circular rings.

Although I initially imagined a table lamp, the requirement for suspension and easy access to the shared incandescent bulb led me to separate the shade from the electrical system. The project gradually shifted from a regular cylindrical cage to a more sculptural, rounded structure with a wider middle section.

The main skills I wanted to develop were vector drawing, digital fabrication, material experimentation, precise slot design, reversible assembly, and iterative prototyping. Light and shadow were treated as part of the design rather than as an effect added at the end.

## 2. First iteration — cardboard exploration (30 November)

### From flat strips to a three-dimensional structure

I started with a simple experiment in Cricut Design Space: cutting rectangular strips of cardboard with different widths to explore their flexibility and stiffness. I then standardised the strips at **280 × 15 mm** and designed circular supports with slots into which the strips could be inserted.

<p align="center"><img src="design/20261130_163000_first_steps.jpg" alt="Initial cardboard strips and slotted ring" width="440"></p>
<p align="center"><em>First flat components: strips and a circular support.</em></p>

To reduce waste, I designed a 280 × 120 mm rectangle with seven internal horizontal cutting lines, producing eight strips without gaps between them. This common-line cutting approach avoids duplicated boundaries. In Design Space, I attached the paths to preserve their relative positions on the mat, rather than relying on automatic placement. I also explored nesting smaller rings inside larger ones.

### Slot geometry and first material failure

The first ring concept had a diameter of 150 mm, a radial width of 16 mm and twelve 15.5 mm slots. This left only 0.25 mm of material at each end of a radial slot. I increased the width to 17 mm, but the cardboard still tore at the slot ends. Increasing the ring width to **20 mm** increased the nominal radial end margin to 2.25 mm.

I also explored a larger, 200 mm ring with tangential slots. Changing the slot direction from radial to tangential changes the orientation of the broad face of each inserted strip, opening up different ways of bending and twisting the material.

| Early geometry | Design file |
| --- | --- |
| Ø150 mm, 17 mm ring, 12 radial slots | [SVG](svg/Couronne_D150_L17_12_fentes_radiales.svg) |
| Ø150 mm, 20 mm ring, 12 radial slots | [SVG](svg/Couronne_D150_L20_12_fentes_radiales.svg) |
| Ø200 mm, 20 mm ring, 12 tangential slots | [SVG](svg/Couronne_D200_L20_12_fentes_tangentielles.svg) |

### First assembled prototype and lighting test

<p align="center"><img src="design/20261130_171548_1st_iteration.jpg" alt="First tall cardboard prototype with crossing strips between circular rings" width="420"></p>
<p align="center"><em>First iteration — a tall, open structure with bending and crossing strips.</em></p>

The first assembly demonstrated that flexible strips could create a curved and twisted appearance even though all the components were cut flat. It also exposed the weakness of thin cardboard rings and the difficulty of keeping the geometry consistent when the strips exert forces on their supports.

I tested the light in a dark environment. The video shows warm light passing through the gaps and a pattern of elongated, radiating shadows on the table. The shade is therefore not only a physical volume: it extends visually into the surrounding space through projected light and shadow.

**Video:** [First lighting test (MP4)](design/20261130_172741_1st_lights.mp4).

## 3. Second iteration — stronger supports and alternating slots (1 December)

### Digital fabrication and assembly refinement

The next iteration focused on making the supports more stable while retaining the flexibility of the cardboard strips. I moved towards laser-cut rings in a more rigid sheet material, while continuing to use the Cricut for thin cardboard components.

**Video:** [Cricut Maker 3 cutting cardboard (MP4)](design/20261201_114307_cricut_machine.mp4).

<p align="center"><img src="svg/Cricut_projects.png" alt="Cricut Design Space project library showing strip and ring layouts" width="700"></p>
<p align="center"><em>Digital preparation of the cutting layouts in Cricut Design Space.</em></p>

Instead of using a single slot orientation on each ring, I introduced alternating radial and tangential slots, initially six of each at 30° intervals. This allowed neighbouring strips to present different faces and encouraged a more varied spatial rhythm. The alternating slots also retained the principle of flat, repeatable components rather than requiring individually modelled three-dimensional ribs.

| Small ring | Large ring |
| --- | --- |
| <img src="svg/Couronne_D150_L20_12_fentes_alternees.svg" alt="Small ring with alternating slots" width="180"> | <img src="svg/Couronne_D200_L20_12_fentes_alternees.svg" alt="Large ring with alternating slots" width="180"> |
| [Ø150 mm SVG](svg/Couronne_D150_L20_12_fentes_alternees.svg) | [Ø200 mm SVG](svg/Couronne_D200_L20_12_fentes_alternees.svg) |

<p align="center"><img src="design/20261201_143502_2nd_iteration.jpg" alt="Second tall prototype with alternating strip directions and more rigid circular supports" width="440"></p>
<p align="center"><em>Second iteration — alternating strip orientations and improved ring rigidity.</em></p>

The second prototype retained the open cylindrical character of the first, but the changes in strip orientation produced a more dynamic structure. The folded ends visible above the upper ring show the insertion-based assembly principle. The remaining challenge was to make the silhouette more controlled and to integrate a support for the bulb.

### Exploring a wider silhouette and a bulb support

I developed a family of ring geometries rather than a single fixed shape:

- Increased the standard ring width from 20 to 25 mm to leave more material around the slots (4.75 mm at each end of a centred radial slot).
- Explored a larger middle diameter of 350 mm, later reduced to 295 mm to obtain a more compact design.
- Increased the number of slots from 12 to 16, changing the angular spacing from 30° to 22.5°.
- Developed supports with smaller central openings while retaining the peripheral slot positions, so they could align with the strip assembly.

The nominal ring slots remained 15.5 × 0.5 mm for the 15 mm wide strips. The extra 0.5 mm in length provides nominal insertion clearance; the slot width must still be checked against the actual cardboard thickness and cutting process.

## 4. Third iteration — layered, rounded structure (2 December)

The third iteration developed the lampshade into a wider, more rounded form with smaller end supports and a larger intermediate ring. The intermediate structure guides the strips outward, creating a more defined silhouette and making the relationship between the flat parts and the final volume more visible.

### Step 1 — preparing the ring assembly

<p align="center">
<img src="design/20261202_155106_3th_iteration_step_1.jpg" alt="Ring assembly with small connecting pieces" width="330">
<img src="design/20261202_155407_3th_iteration_step_1_zoom.jpg" alt="Close-up of connecting tabs between two flat components" width="330">
</p>
<p align="center"><em>Ring preparation and close-up of the mechanical connections.</em></p>

I designed small 25 × 20 mm connectors with two open-ended slots, each 15 mm long and spaced 10 mm centre to centre. The slot width was increased from 0.25 to 0.5 mm during development to facilitate fabrication and insertion. These small components explore how flat pieces can hold neighbouring ring layers apart without a complex fastening system.

[Connector SVG](svg/Rectangle_25x20_2_fentes_15.svg)

I also encountered a tool-selection problem in Cricut: some imported or added lines were interpreted as scoring rather than cutting. The solution was to set the relevant operations to Basic Cut so the machine could use the fine-point blade instead of requesting the scoring wheel.

### Step 2 — inserting the strips

<p align="center"><img src="design/20261202_155523_3th_iteration_step_2.jpg" alt="Cardboard strips inserted vertically into the lower circular support" width="440"></p>
<p align="center"><em>Strips inserted into the lower support before shaping the volume.</em></p>

The flat strips are initially arranged around the perimeter of the lower support. Their flexibility allows the shape to develop during assembly rather than requiring a curved cut or a mould.

### Step 3 — positioning the intermediate ring

<p align="center"><img src="design/20261202_165944_3th_iteration_step_3.jpg" alt="Wider intermediate ring guiding the strips outward" width="440"></p>
<p align="center"><em>The wider middle ring begins to define the rounded silhouette.</em></p>

Adding the intermediate ring changes the radius of the structure along its height. The strips bend between supports, transforming a collection of flat pieces into a spatial framework.

### Step 4 — completing the volume

<p align="center"><img src="design/20261202_173803_3th_iteration_step_4.jpg" alt="Completed rounded lampshade resting on a workshop table" width="490"></p>
<p align="center"><em>Assembled third iteration, before the suspended lighting test.</em></p>

The upper support completes the silhouette. The broad middle section and narrower ends create a more sculptural appearance than the earlier tall prototypes. The repeated strips remain visually independent while contributing to one overall shape.

### Step 5 — suspension and illumination

<p align="center"><img src="design/20261202_175234_3th_iteration_final_step.jpg" alt="Completed third iteration suspended and illuminated in the workshop" width="470"></p>
<p align="center"><em>Final documented workshop test — suspended and illuminated.</em></p>

This test shows the shade in its suspended configuration, as requested in the brief. The bulb illuminates the surrounding strips and the open framework allows light to escape between them. The photograph demonstrates a workshop presentation, not a certified electrical or thermal safety test. The original brief also requires easy installation and removal; the removable shade and central support were designed with this in mind, although a complete removal sequence is not documented in the available media.

## 5. Geometry and fabrication files

All dimensions below are nominal SVG dimensions in millimetres. `D` denotes the outside diameter and `L` the radial width of the ring. The central opening is calculated as `D − 2L`. One historical filename is an exception: the D150 L80 support actually has a 40 mm opening, corresponding to a radial width of 55 mm.

| Component | Outside Ø | Inside Ø | Radial width | Slots | File |
| --- | ---: | ---: | ---: | ---: | --- |
| Early bulb support | 150 | 40 | 55 | 12 | [SVG](svg/Couronne_D150_L80_12_fentes_alternees.svg) |
| Wide bulb support study | 200 | 40 | 80 | 12 | [SVG](svg/Couronne_D200_L80_12_fentes_alternees.svg) |
| Standard ring study | 200 | 150 | 25 | 12 | [SVG](svg/Couronne_D200_L25_12_fentes_alternees.svg) |
| Large ring study | 350 | 300 | 25 | 12 | [SVG](svg/Couronne_D350_L25_12_fentes_alternees.svg) |
| Standard ring | 200 | 150 | 25 | 16 | [SVG](svg/Couronne_D200_L25_16_fentes_alternees.svg) |
| Large ring study | 350 | 300 | 25 | 16 | [SVG](svg/Couronne_D350_L25_16_fentes_alternees.svg) |
| Compact middle ring | 295 | 245 | 25 | 16 | [SVG](svg/Couronne_D295_L25_16_fentes_alternees.svg) |
| Small-opening support | 200 | 40 | 80 | 16 | [SVG](svg/Couronne_D200_L80_16_fentes_alternees.svg) |
| Enlarged-opening support | 200 | 100 | 50 | 16 | [SVG](svg/Couronne_D200_L50_16_fentes_alternees.svg) |

<p align="center">
<img src="svg/Couronne_D200_L25_16_fentes_alternees.svg" alt="200 mm standard ring" width="150">
<img src="svg/Couronne_D295_L25_16_fentes_alternees.svg" alt="295 mm middle ring" width="220">
<img src="svg/Couronne_D200_L50_16_fentes_alternees.svg" alt="200 mm support with 100 mm opening" width="150">
</p>
<p align="center"><em>Late-stage geometry studies: standard ring, larger intermediate ring and enlarged central opening.</em></p>

The 16-slot D200 L25, L80 and L50 files share the same peripheral slot geometry, enabling changes to the central opening without moving the strips. The archive documents the design alternatives; it does not identify every specific SVG used in the photographed final assembly.

### Fabrication considerations

- **Vinyl cutter:** Cricut Maker 3, Design Space, cardboard strips, cutting layouts and slot tests.
- **Laser cutter:** more rigid ring components and connector geometry; the project uses laser-cutting as the second subtractive process. Exact laser settings and the precise rigid sheet material specification were not recorded in this archive.
- **Tolerances:** the SVG dimensions are nominal, without a documented kerf compensation. A test fit is needed before repeating a narrow slot in a different material or machine.
- **Material efficiency:** common-line cutting for adjacent strips and nested rings reduce unnecessary offcuts.
- **Safety:** an incandescent bulb was provided. The shade is an experimental prototype; combustible materials must remain clear of the bulb, ventilation must be maintained, and thermal and suspension safety require validation before prolonged use. Disconnect power and allow cooling before removal.

## 6. Reflection on the design prompts

### How have you chosen to work with/against the material's properties?

I exploited the flexibility of thin cardboard strips to create curved forms from flat cuts, while using more rigid rings to constrain and stabilise their positions. I initially worked against the limitations of cardboard by making narrow rings with long slots; the tearing revealed that the remaining material was insufficient. Wider rings and revised slot orientations were direct responses to this failure.

### What does your lampshade do, and what does it not do?

It surrounds the bulb, partially filters direct light and creates a decorative spatial pattern. Its open structure allows light to escape and makes the construction visible. It does not completely conceal the bulb, provide uniform diffusion, or act as a sealed enclosure. It is not intended as a task light or as a certified commercial luminaire.

### What kind of transformation takes place once the lamp is turned on?

When switched off, the object is primarily a physical framework defined by material, curves and openings. When switched on, the illuminated strips and the light escaping between them create a second visual layer. The object appears warmer and its influence extends beyond its physical boundaries.

### Is there a contrast between the shadows cast and the lampshade form itself?

Yes. The shade has a curved, three-dimensional silhouette, whereas its projections are elongated bands and gaps on nearby surfaces. The first lighting video demonstrates this particularly clearly on the table. The pattern depends on the bulb position, the angle of the strips and the distance to the receiving surface; the final photograph does not establish a precise shadow pattern for every direction.

### How are your components joined together and what is their relationship to the lamp as a whole?

The strips are inserted into slots around the rings, with folded ends visible in the prototypes. Small slotted connectors help organise adjacent ring layers. Each strip contributes a small portion of the external form; the rings determine the position and orientation of the strips and guide their curvature. The intended assembly is modular and reversible rather than dependent on a single solid body.

### How do the components organize together in space and at different scales?

At the smallest scale, slot width and insertion clearance control the fit. At the intermediate scale, alternating radial and tangential slots create repetition and variation around each ring. At the overall scale, rings of different diameters positioned along the height create the wider middle and narrower ends. Local geometry therefore determines the global silhouette.

### How does your project engage with solid/void, light/dark and other binaries?

The solid strips alternate with open spaces, which become illuminated gaps and darker shadow bands. Rigid rings contrast with flexible strips, and two-dimensional fabrication contrasts with the assembled three-dimensional form. The design also explores regular repetition versus organic curvature and the visual differences between the unlit and lit object.

### What kind of senses does your lamp elicit in the user/viewer?

The design aims to evoke warmth, visual curiosity and a sense of movement through its repeated, bending strips. The cardboard texture makes the construction tangible, while the lit structure invites the viewer to look at both the object and its surrounding projections. These are intended sensory qualities rather than results from formal user testing.

### What/when/where/why is a lampshade and what/when/where/why is your lampshade?

A lampshade is an object placed around a light source to modify how its light is perceived and distributed. Mine is conceived as an ambient, decorative shade that becomes most expressive when illuminated in a darker environment. It began as a table-lamp concept and evolved into a suspended prototype for the workshop brief. Its purpose is to demonstrate how simple, digitally cut components can generate a spatial form and an associated lighting experience.

## 7. Conclusion and next steps

The main outcome of the week was not a fixed shape designed in advance, but a sequence of improvements driven by physical tests. The first prototype revealed the fragility of narrow cardboard rings; the second introduced stronger supports and alternating slots; the third used a wider intermediate structure and additional connection details to achieve a rounded, suspended form.

I learned that successful digital fabrication depends as much on material behaviour, tolerances, cutting paths and assembly as on the initial drawing. The project also demonstrated how the same flat component can create different visual effects depending on its orientation and the way it is constrained.

Future improvements would include measuring material thickness and kerf, recording repeatable machine settings, checking the ease of installation and removal, testing suspension stability and thermal clearances, and comparing shadow patterns under controlled lighting conditions.

## Repository contents

- [`design/`](design/) — photographs of the three iterations, assembly steps, lighting-test video and Cricut fabrication video.
- [`svg/`](svg/) — vector cutting files, geometry variations, connector design and Cricut project overview.

*Documentation of the Product Design and Manufacturing subtractive prototyping assignment, 30 November – 4 December 2026.*
