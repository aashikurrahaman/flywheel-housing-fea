# Does a cast-iron flywheel housing bend under its own weight? A finite element check in ANSYS

*M1 International Master in Transportation and Energy, INSA Hauts-de-France · Finite Element Method course (O7M1METE) · December 2025*

A flywheel housing is the heavy cast cover bolted to the back of an engine block. It encloses the flywheel and usually carries the gearbox or the generator. This one belongs to the **Baudouin 12M26**, a 31.8-litre V12 marine diesel engine with 150 mm bore and stroke ([manufacturer datasheet](https://baudouin.com/wp-content/uploads/2022/11/12M26.3-IMO-III-YACHTING-BAUDOUIN-MARINE-ENGINE-2025.pdf)). The course question was simple: held only by its 14 bolts, how much does the housing deform and how stressed does it get under its own weight?

I built and solved the model in ANSYS Mechanical APDL. This page explains the set-up and the results, together with the sanity checks I added afterwards, when I went back over the model for this write-up.

| | |
|---|---|
| **Author** | Ashikur Rahaman (individual homework) |
| **Supervisor** | Prof. Hakim Naceur |
| **Date** | Technical note handed in on 13 December 2025 |
| **Software** | ANSYS Mechanical APDL 2025 R2, Student edition |
| **Geometry** | Supplied with the course as an ANSYS database (not included here) |

## In short

- Under its own weight, with the bolt holes held fixed, the housing moves by **at most 0.96 µm**, at the free edge of its outer rim, the point farthest from the bolted face.
- Almost the whole casting carries **less than 0.14 MPa** of von Mises stress. The highest value, **1.24 MPa**, sits on a single node at a sharp edge next to a fixed bolt hole, where the mesh is coarse. That makes it a numerical hot spot rather than a stress you can trust.
- **Even taken at face value, 1.24 MPa is about 1/220 of the yield strength** of the cast iron (276 MPa). Self-weight alone is nowhere near a problem for this part. The interesting work would be the real service loads (see [what the model leaves out](#what-the-model-leaves-out)).
- When I re-checked the model for this page, I confirmed three things. The units in the saved database are consistent (mm, tonne, second, so stresses are in MPa). The "strain" in my note is simply stress divided by Young's modulus at the hot spot. And the 276 MPa I had called the tensile strength is in fact the grade's minimum yield strength; the tensile strength is 414 MPa.

## Model set-up

| Item | Choice | Note |
|---|---|---|
| Geometry | Supplied 3D model; the screws themselves are not modelled | Simplification set by the brief |
| Material | Malleable cast iron, ASTM A220 grade 40010: E = 186 130 MPa, ν = 0.27, ρ = 7 150 kg/m³ | Homogeneous, isotropic, linear elastic |
| Elements | SOLID187: 10-node tetrahedron with quadratic shape functions | Tetrahedra can fill a complex casting; the mid-side nodes follow curved faces |
| Mesh | 30 943 nodes, 15 494 elements; global element size set through *Meshing → Manual Size → Global → Size* | See Figure 1 |
| Supports | All 14 bolt holes fully fixed (UX = UY = UZ = 0) | Stands in for the tightened screws |
| Load | Gravity, 9.81 m/s² along −Z; self-weight F = ρ·V·g | The only load in this study |
| Analysis | Linear static | |

![Finite element model summary](images/mesh_summary.png)

*Figure 1. Model size as reported by ANSYS: 30 943 nodes and 15 494 elements.*

**A note on units.** ANSYS has no built-in units: every value must be entered in one consistent system, and nothing warns you if you mix them. For this page I looked inside the saved database. The material record reads E = 186130, ν = 0.27 and ρ = 7.15 × 10⁻⁹. That is the millimetre–tonne–second system (7150 kg/m³ = 7.15 × 10⁻⁹ t/mm³), in which forces come out in newtons, stresses in MPa and displacements in mm. The **0.962E-03** printed on the displacement plots is therefore **0.962 µm**.

## Results

### Displacement

![Total displacement, front view](images/displacement_front.jpg)

*Figure 2. Total displacement (USUM), looking along the crankshaft axis (X). Gravity acts along −Z, which points to the left in this view. The bolted inner face (dark blue, minimum "MN") barely moves. The outer rim swings slightly towards −Z, and the most at its left edge ("MX", 0.962 µm). The scale runs from 0 to 0.962 × 10⁻³ mm.*

<p align="center">
  <img src="images/displacement_side.jpg" width="49%" alt="Total displacement, side view">
  <img src="images/displacement_side_zoom.jpg" width="49%" alt="Total displacement, side view, zoomed on the rim">
</p>

*Figure 3. Side view (left) and a closer look at the rim (right). The bolted flange (right, dark blue) is the anchor. The rim reaches away from it like a short cantilever, and the movement grows towards its free corner, where the maximum sits.*

The pattern is what you would expect from a part held on one face. Close to the bolts nothing can move. Further away the casting behaves like a stiff overhang, and the deflection builds up towards the free edge. The magnitude is tiny: less than a micrometre, about a hundredth of the thickness of a human hair.

### Stress

![Von Mises stress, front view](images/stress_front.jpg)

*Figure 4. Von Mises equivalent stress (SEQV) on the same view. Nearly the whole part sits in the lowest band (0 to 0.14 MPa). Light-blue patches (0.14 to 0.28 MPa) appear around four of the bolt holes next to the two large cut-outs. The maximum label "MX" sits at one of those bolt holes.*

![Von Mises stress, isometric view](images/stress_iso.jpg)

*Figure 5. The other side of the casting, with its ribs and openings. Again almost everything is in the lowest band, with slightly higher stress where ribs meet around the openings.*

![Zoom on the stress maximum](images/stress_peak_zoom.jpg)

*Figure 6. Zoom on the maximum of 1.24 MPa. The colour bands run across just one or two large elements: the mesh there is far too coarse to resolve a stress gradient. The peak sits at a sharp edge beside a fully fixed hole. Both a perfectly rigid support and a perfectly sharp corner make linear elasticity predict an infinite stress, so this value would keep climbing as the mesh is refined.*

| Quantity | Value | Where |
|---|---|---|
| Maximum displacement | 0.962 × 10⁻³ mm = 0.96 µm | Free edge of the outer rim, on the −Z side |
| Von Mises stress, most of the part | < 0.14 MPa | Everywhere except a few patches |
| Von Mises stress, patches | 0.14 to 0.28 MPa | Around the bolt holes next to the cut-outs |
| Von Mises stress, maximum | 1.24 MPa | One node at a sharp edge next to a fixed bolt hole |
| Elastic strain at the maximum | 6.65 × 10⁻⁶ | Same node |

## Checking the answer

When an FE model gives a colourful picture, it is worth asking whether the numbers make sense before believing them. These are the checks I did for this page.

| Check | Result |
|---|---|
| **Units** in the saved database | E = 186130, ν = 0.27, ρ = 7.15 × 10⁻⁹: a consistent mm–t–s system, so displacements are in mm and stresses in MPa |
| **Strain** quoted in my note (0.665 × 10⁻⁵) | Equals σ_max / E = 1.23764 / 186130 = 6.65 × 10⁻⁶. It is simply the elastic strain at the stress hot spot |
| **Hand estimate**: treat the rim as a cantilever beam, length L ≈ 200 mm and depth h ≈ 20 mm (my rough guess, not measured) | Beam theory under self-weight gives σ ≈ 3ρgL²/h ≈ 0.4 MPa and δ ≈ 1.5ρgL⁴/(Eh²) ≈ 2 µm. That is the same order as ANSYS (under 0.3 MPa almost everywhere, 0.96 µm). Entering g as 9.81 instead of 9810 mm/s² would have made the results a thousand times smaller, so the load was entered correctly |
| **Margin on yield** (276 MPa) | 276 / 1.24 ≈ 220 at the hot spot, and about 2 000 for the bulk of the part |
| **Margin on tensile strength** (414 MPa) | 414 / 1.24 ≈ 330 |
| **The brief's 0.5 % deformation criterion** | The peak strain of 6.65 × 10⁻⁶ is 0.00067 %, about 750 times below 0.5 % |

**A correction to my note.** It listed 276 MPa as the *tensile* strength. For ASTM A220 grade 40010, the name encodes the minimums: 40 ksi (276 MPa) yield strength and 10 % elongation. The minimum tensile strength is 60 ksi (414 MPa). The conclusion does not change, but the margin I quoted is a margin on yield, which is the right one to use.

## What the model leaves out

The study answers the question it was given, which is self-weight only. A housing on a real marine engine sees much more. If I took it further, I would:

1. **Do a mesh convergence study.** Solve at two or three element sizes. Check that the maximum displacement and the stress at points away from sharp corners settle down, and report the corner peak for what it is, a singularity.
2. **Model the bolts properly.** Fully fixed holes are stiffer than real bolted joints. They also create artificial stress peaks at the hole edges, which is exactly where my maximum landed. Bolt pretension and contact with the engine block would give realistic local stresses.
3. **Add the service loads.** These include the weight of the gearbox or generator hanging off the housing, engine-mount reactions if the mounts attach to it, and accelerations from ship motion and shock.
4. **Run a modal analysis.** A four-stroke V12 fires six times per revolution, so at 1800 rpm the main excitation is 30 × 6 = **180 Hz**. The housing's first natural frequencies should stay clear of it and its harmonics.
5. **Check fatigue.** Cast iron under engine vibration is a fatigue problem long before it is a strength problem.

## What I took away from it

- A contour plot is only as good as the units, supports and mesh behind it. Each of my three headline numbers needed context before it meant anything: the units for the deflection, the mesh for the stress, and the definition for the strain.
- The single highest number in a linear FE model often belongs to the mesh as much as to the part. Look at where it sits before quoting it.
- A five-line hand calculation is the quickest way to catch a unit mistake. In ANSYS it would be a factor of 1000.

## Files

```
├── README.md
└── images/
    ├── mesh_summary.png            model size from ANSYS
    ├── displacement_front.jpg      USUM, front view
    ├── displacement_side.jpg       USUM, side view
    ├── displacement_side_zoom.jpg  USUM, rim close-up
    ├── stress_front.jpg            SEQV, front view
    ├── stress_iso.jpg              SEQV, isometric view of the ribbed side
    └── stress_peak_zoom.jpg        SEQV, zoom on the 1.24 MPa node
```

All images are my own ANSYS screenshots from 13 December 2025. The ANSYS database is not included because the geometry was supplied with the course.

## References

1. Ansys, *Mechanical APDL Element Reference*: SOLID187, 3-D 10-node tetrahedral structural solid.
2. ASTM A220/A220M, *Standard Specification for Pearlitic Malleable Iron*, ASTM International (grade 40010: 414 MPa tensile, 276 MPa yield, 10 % elongation minimum).
3. Moteurs Baudouin, [12M26.3 marine engine datasheet](https://baudouin.com/wp-content/uploads/2022/11/12M26.3-IMO-III-YACHTING-BAUDOUIN-MARINE-ENGINE-2025.pdf) (V12, 150 × 150 mm bore and stroke, 31.8 L).
4. R. D. Cook, D. S. Malkus, M. E. Plesha and R. J. Witt, *Concepts and Applications of Finite Element Analysis*, Wiley: convergence and stress singularities.
5. W. C. Young and R. G. Budynas, *Roark's Formulas for Stress and Strain*, McGraw-Hill: cantilever beam formulas.
6. INSA Hauts-de-France, O7M1METE Finite Element Method, project brief (course material, not reproduced here).

---

*Individual homework by Ashikur Rahaman for Prof. Hakim Naceur's Finite Element Method course. The geometry was supplied with the course. The checks in "Checking the answer" and this write-up were added later, for this portfolio.*
