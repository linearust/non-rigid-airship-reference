# Non-Rigid Airship Baseline: Configuration and Motion-Control Actuators

## 1. Purpose and scope

| Item | Scope statement |
| --- | --- |
| **Purpose** | Define an evidence-qualified baseline for documenting a **non-rigid airship** configuration and its **motion-control actuators**. |
| **In scope** | Vehicle-level physical elements and mechanisms that directly generate or redirect forces and moments: main propulsors, aft fins/control surfaces, thrust vectoring, differential thrust, and auxiliary yaw thrust. |
| **Out of scope** | Firmware, mixer or control-allocation equations, controller design, simulation implementation, buoyancy-management hardware, and other non-motion-control subsystems. |
| **Interpretation** | The baseline is a documentation and modeling reference. It is not a universal definition of all conventional airships. |

---

## 2. Evidence sources and limits

Use the source IDs in later tables. Direct quotations are avoided unless exact wording and source location have been verified.

| ID | Source | Evidence quality basis | Supported use in this page | Limit |
| --- | --- | --- | --- | --- |
| D1 | [14 CFR §1.1 — General definitions](https://www.ecfr.gov/current/title-14/part-1/section-1.1) | U.S. regulation | Airship definition-level support for steerability. | Use only for definition-level steerability; it does not define actuator layout. |
| FAA-AC | [FAA AC 21.17-1A — *Type Certification—Airships*](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_21_17-1A.pdf) | FAA advisory circular | Certification-context support for nonrigid, near-equilibrium, conventional airships. | Advisory material only; not mandatory, not regulatory, and not a motion-control-layout source. |
| LNS11 | [Li, Nahon & Sharf 2011 — *Airship dynamics modeling: A literature review*](https://doi.org/10.1016/j.paerosci.2010.10.001) | SCIE / peer-reviewed review | Primary generic-model source for a typical airship with a light-gas hull, controllable low-aspect-ratio tail fins, gondola-mounted thrusters, optional thrust vectoring, and auxiliary yaw control. | Supports aft fins/control surfaces and propulsion/steering functions. It does not explicitly use the term **cruciform tail** for the typical-airship figure. |
| JDL83 | [Jones & DeLaurier 1983 — *Aerodynamic Estimation Techniques for Aerostats and Airships*](https://doi.org/10.2514/3.44840) | SCIE / peer-reviewed journal article | Semi-empirical hull-plus-fins aerodynamic model for finned axisymmetric bodies. Explicitly discusses vehicles with conventional cruciform tails in the fin-area-ratio treatment. | The same discussion includes a University of Washington aerostat with a vee tail. Do not state that all configurations in the paper are cruciform-tailed. |
| AUR06 | [de Paiva et al. 2006 — *Project AURORA: Infrastructure and flight control experiments for a robotic airship*](https://doi.org/10.1002/rob.20111) | SCIE / peer-reviewed journal article | Direct robotic-airship example: 10.5 m length, 34 m³ helium envelope, two vectored-thrust engines on the gondola sides, and X-arranged tail fins. | Vehicle-level evidence only. Use it as an X-tail example, not as evidence for a cruciform-tail baseline. |
| AT12 | [*Airship Technology*, 2nd ed.](https://www.cambridge.org/us/universitypress/subjects/engineering/aerospace-engineering/airship-technology-2nd-edition?format=HB&isbn=9781107019706) | Editorially reviewed book | Broad airship-design background. | Use as background unless a specific passage is quoted and cited. |
| SE26 | [*Servo-Elastic Control of a Flexible Airship with Multiple Vectored Propellers*](https://doi.org/10.3390/aerospace13030275) | SCIE / peer-reviewed journal article | Example of a distributed, multiple-vectored-propeller architecture. | Scaling reference only; not direct evidence for the selected small non-rigid baseline. |

---

## 3. Baseline configuration

The selected baseline is defined by the tables in Sections 5–7. The diagram groups the vehicle body, baseline propulsion/aerodynamic-control elements, and optional or vehicle-specific control-authority extensions.

```mermaid
flowchart LR
    subgraph BODY["Vehicle body"]
        E["Non-rigid airship<br/>pressure-maintained envelope"]
        G["Gondola or attached<br/>equipment structure"]
        E --> G
    end

    subgraph BASE["Baseline propulsion and aerodynamic control"]
        P["Paired main propulsors<br/>single thrust-magnitude command"]
        F["Aft fins / control surfaces"]
    end

    subgraph EXT["Optional extensions and vehicle-specific variants"]
        TV["Thrust vectoring"]
        DT["Differential thrust"]
        YT["Auxiliary yaw thruster"]
        TG["Alternative tail geometry<br/>e.g., X-tail or vee tail"]
        DP["Distributed propulsors"]
    end

    G --> P
    E --> F
    P -. optional .-> TV
    P -. requires independent thrust commands .-> DT
    F -. low-speed yaw supplement .-> YT
    F -. vehicle-specific .-> TG
    P -. vehicle-specific architecture .-> DP
```

---

## 4. Terminology

Use the preferred term after first definition. Use alternatives only when quoting a source or discussing a vehicle that uses different source terminology.

| Preferred term | Alternatives / related terms | Use in this page | Evidence / qualification |
| --- | --- | --- | --- |
| **Non-rigid airship** | Blimp | Selected airship construction type for this baseline. | D1 supports steerability at the airship-definition level. FAA-AC supports the nonrigid conventional-airship certification context. |
| **Envelope** | Hull | Use **envelope** for the pressure-maintained lifting-gas body of a non-rigid airship. Use **hull** when matching aerodynamic literature or source wording. | LNS11 supports generic light-gas airship configuration. JDL83 supports hull-plus-fins aerodynamic modeling. |
| **Gondola** | Car; control car | Underslung or attached structure associated with payload, avionics, propulsion hardware, and actuator mechanisms. | LNS11 supports gondola-mounted thrusters. AUR06 provides a gondola-side propulsion example. |
| **Propulsor** | Propeller; thruster; engine-propeller unit | General term for a physical thrust-producing unit. Use **propeller**, **thruster**, or source-specific wording for a specific vehicle when appropriate. | LNS11 and AUR06 use source-specific propulsion terminology; this page uses **propulsor** as the general engineering term. |
| **Fixed-direction main propulsor** | Non-vectoring main propulsor | Main propulsor whose thrust direction is not actively changed. | Baseline modeling assumption. LNS11 supports treating thrust vectoring as optional rather than baseline-required. |
| **Thrust vectoring** | Vectored thrust; vectorable thruster | Active change of thrust direction. | Optional extension supported by LNS11 and by the AUR06 vehicle example. |
| **Differential thrust** | Differential propulsion | Control mode that commands unequal thrust between separated propulsors. | Requires independent thrust commands and suitable geometry. Not part of the selected baseline unless vehicle-specific authority is documented. |
| **Aft fins / control surfaces** | Tail fins; aerodynamic control surfaces | Aft aerodynamic surfaces used for stability and control. | LNS11 supports controllable aft fins. JDL83 supports hull-plus-fins aerodynamic modeling. |
| **Cruciform tail** | “+” tail | Baseline tail layout when a specific generic tail geometry must be assumed. | JDL83 explicitly discusses conventional cruciform tails. Use with the stated source limits in Section 2. |
| **X-tail** | Inclined four-surface tail | Vehicle-specific alternative tail layout using inclined tail surfaces. | AUR06 is an X-tail robotic-airship example. |
| **Auxiliary yaw thruster** | Stern thruster; tail yaw thruster | Dedicated thrust unit used to supplement yaw authority, especially at low airspeed or hover. | Optional extension supported by LNS11. |

---

## 5. Baseline elements and assumptions

| Component axis | Status | Element | Evidence / qualification |
| --- | --- | --- | --- |
| Vehicle category | Baseline element | Non-rigid airship / blimp. | D1 supports steerability at definition level. FAA-AC supports the nonrigid, near-equilibrium, conventional-airship certification context. |
| Vehicle body | Baseline element | Pressure-maintained envelope with gondola or attached equipment structure. | LNS11 supports generic light-gas airship configuration and gondola-mounted-thruster convention. AUR06 provides a directly applicable robotic-airship example. |
| Propulsion and steering functions | Baseline function | Main propulsion plus active steering. | Supported at definition / generic-function level by D1 and LNS11. This does not prescribe a unique actuator layout. |
| Main propulsion layout | Baseline modeling assumption | Paired main propulsors commanded by a single thrust-magnitude command. | AUR06 supports a two-main-propulsor robotic-airship example. This is a selected modeling assumption, not a claim that all conventional airships use paired propulsors. |
| Main thrust direction | Baseline modeling assumption | Fixed-direction main propulsors. | LNS11 supports vectoring as optional; fixed-direction propulsion is used here as a conservative baseline assumption. |
| Aerodynamic stability and steering | Baseline element | Aft fins / control surfaces. | LNS11 supports controllable aft fins. JDL83 supports hull-plus-fins aerodynamic modeling. |
| Tail geometry | Baseline modeling assumption when a specific tail layout is required | Conventional cruciform tail. | JDL83 explicitly discusses conventional cruciform tails. LNS11 supports aft fins/control surfaces but does not explicitly use the term **cruciform tail**. Vehicle-specific models should verify tail geometry directly. |

---

## 6. Optional control-authority extensions

| Component axis | Status | Extension or mode | Evidence / qualification |
| --- | --- | --- | --- |
| Main thrust direction | Optional extension | Shared thrust vectoring of the main propulsion group. | Supported generically by LNS11 and at vehicle level by AUR06. Vehicle-specific control authority should be checked before treating it as a primary actuator. |
| Yaw-assist control | Secondary control mode | Differential thrust. | Requires independent thrust commands and documented moment authority. Do not infer it from propulsor count alone. |
| Low-speed yaw control | Optional extension | Auxiliary yaw thruster. | Supported by LNS11 as additional yaw control. Use vehicle-specific evidence for location, sizing, and authority. |

---

## 7. Vehicle-specific variants

| Component axis | Status | Variant | Evidence / qualification |
| --- | --- | --- | --- |
| Tail geometry | Vehicle-specific alternative | X-tail. | AUR06 supports X-arranged tail fins as a vehicle-level example. Use X-tail only with direct vehicle evidence. |
| Tail geometry | Vehicle-specific alternative | Vee tail. | JDL83 identifies a University of Washington aerostat with a vee tail. Use vee tail only with direct vehicle evidence. |
| Main thrust direction | Vehicle-specific variant | Independent thrust vectoring. | Requires direct vehicle-specific evidence. Do not infer it from generic vectorable-thruster wording or from shared vectoring. |
| Main propulsion layout | Vehicle-specific variant | Distributed propulsors. | SE26 supports a distributed, multiple-vectored-propeller architecture, but it is a high-altitude scaling reference and not direct evidence for the selected small non-rigid baseline. |