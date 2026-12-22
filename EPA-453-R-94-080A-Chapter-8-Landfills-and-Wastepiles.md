# 8.0 Landfills and wastepiles

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=297) · [Transcription issues](TRANSCRIPTION-ISSUES.md#chapter-8)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

## 8.1 INTRODUCTION

The main facilities in this category that constitute the model plants are waste fixation units, open landfills, closed landfills, and wastepiles.

All wastes that contain free liquids and that are destined for disposal in a landfill must be treated to eliminate the free liquids. This is often accomplished by adding a "fixative" to the waste, such as portland cement, cement kiln dust, or lime flue dust. These materials react with water in the waste and set up to form a dry material that encapsulates or binds the organic constituents of the waste. This fixation process is most often conducted in lined open pits or open tanks into which the liquid waste is poured. The fixative then is added and the materials are thoroughly mixed, most often with a backhoe. Alternatively, mechanical mixers such as pugmills can be used to blend the waste and fixative. Emis-sions are generated for as long as the waste remains in the pit. Emissions from this process may be estimated by using the open dump model.

A landfill is a facility, usually an excavated, lined pit, into which wastes are placed for permanent disposal. Emissions from open landfills, those still receiving wastes, can be estimated by applying the Research Triangle Institute (RTI) land treatment model. [1] Emissions from closed landfills, those filled to design capacity and with a cap (final cover) installed, can be estimated with the RTI closed landfill model.

Wastepiles are temporary accumulations of waste. They serve a storage function and have a limited life span. Emissions from wastepiles can be estimated by applying the RTI 2 land treatment model.

## 8.2 CLOSED LANDFILLS

### 8.2.1 Emission Model Equations

The RTI closed landfill model is used to estimate the time-dependent behavior of emissions from waste placed in a closed (capped) landfill that is vented to the atmosphere and (as a special case) open-landfill waste covered with daily earth covers. This model accounts for escape of the constituent of interest via two primary, independent mechanisms: diffusion through the cap and convective loss from barometric pumping through the vent(s). It is the purpose of this section to describe the model and its evolution in a general way and to present all model equations and major assumptions.

The model is based primarily upon the work of Farmer et al., [3] who applied Fick's first law for steady-state diffusion to closed landfills. Farmer's equation utilizes an effective diffusion coefficient for the soil cap based on the work of Millington and Quirk. [4] A previous EPA study [5] was dedicated to the evaluation of available models for estimating emissions from hazardous waste treatment, storage, and disposal facilities (TSDF), including closed landfills. This study endorsed the models of Farmer et al. [6] and Thibodeaux [7] for closed landfills, apparently because of their treatment of soil-pore diffusion. Of the two, the Farmer et al. [8] model alone has received experimental verification (although to a limited degree) via a laboratory experiment using hexachlorobenzene-containing waste in a simulated landfill.

The diffusion model of Farmer et al. [9] was subsequently modified by RTI to allow for convective losses of the constituent of interest from the landfill, which can occur from barometric pumping. Furthermore, the decline in the emission rate from closed landfills over the long term was accounted for via the incorporation of a time-dependent decay function.

The barometric pumping emission mechanism results from changes in atmospheric pressure--as the pressure is lowered, gas flows out of the landfill through the vent(s) to equalize internal pressure. The contribution to total emissions resulting from barometric pumping equals the concentration of the constituent of interest in the gas within the landfill multiplied by the total flow of gas from the landfill. It is recognized that under certain conditions (e.g., the presence of significant biomass) biogas could be generated in a landfill. Biogas consists of methane and carbon dioxide, which is produced from the action of bacteria on organic material. Because of the convective or purging action of biogas in remov-ing the constituent of interest in vapor form, biological decay (if it occurs) results in a net increase in the emission rate. However, it should be noted that there is no evidence that there is significant biomass (necessary for biogas generation) in any chemical waste landfill. Therefore, in this analysis it is assumed, as suggested in the literature, that the toxic property of the waste will inhibit biological processes and thus prevent biogas generation. [10] Hence, closed landfill model equations presented in this document account for diffusion through the cap and barometric pumping only.

The equations inherent in the RTI closed landfill model are as follows: Fick's first law for steady-state diffusion, based on the work of Farmer et al., [11] for a landfill is given as:

$$
J_{i} = -D_{ei} (C_{2i} - C_{si} )/l\tag{8-1}
$$

[Verify equation (8-1)](TRANSCRIPTION-ISSUES.md#eq-8-1-p299)

where, J = vapor flux of the constituent through the soil i surface, g/cm² ·s;

$$
D_{ei} = effective diffusion coefficient, \mathrm{cm}^{2} /s;
$$

C = concentration of constituent in the air above the 2i cap, g/cm³ air;

C = concentration of the constituent in the vapor space si beneath the cap, g/cm³ ; and

$$
l = cap thickness, \mathrm{cm}.
$$

(Because the concentration of the constituent at the surface is negligible, C = 0.)

2i Emissions associated with diffusion alone (E , g/s) are 1i obtained from the above equation by multiplying by the landfill surface area (A) in cm² :

$$
E_{1i} = J_{i} x A.\tag{8-2}
$$

[Verify equation (8-2)](TRANSCRIPTION-ISSUES.md#eq-8-2-p300)

The effective diffusion coefficient of the constituent in soil, D , is computed (using the expression developed by ei Millington and Quirk [12] and applied by Farmer et al. [13] ) from the diffusion coefficient of the constituent in air, D , as:

ai

$$
D_{ei} = D_{ai} (\epsilon ^{3.33}_{a} /\epsilon ^{2}_{T} )\tag{8-3}
$$

[Verify equation (8-3)](TRANSCRIPTION-ISSUES.md#eq-8-3-p300)

where, D = vapor diffusion coefficient in air, cm² /s; ai ε = soil cap air-filled porosity, cm³ /cm³ (the actual a air-filled porosity of the moist soil); and ε = total porosity of the soil cap. T The concentration of the constituent of interest in the vapor space beneath the cap is computed using the ideal gas law as follows:

$$
C_{si}=\frac{P_iMW_i}{RT^\prime}=\frac{P_iMW_i}{R(T+273)}\tag{8-4}
$$

where,

$$
P_{i} = equilibrium partial pressure of constituent, \mathrm{atm};
$$

![EPA source expression](figures/math-p301-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p301-03)

![EPA source expression](figures/math-p301-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p301-06)

T' = absolute temperature in the landfill, K; and T = temperature in the landfill, °C. Calculation of the equilibrium partial pressure, P , depends on i the type of waste liquid as follows: a. For dilute aqueous solutions (where Henry's law applies), the equilibrium partial pressure of constituent within the landfill (P , atm) is computed as:

i

$$
P_i=\frac{H_{ci}D_{\mathrm{liquid}}X_i}{MW_{\mathrm{liquid}}}\times10^6\frac{\mathrm{cm}^3}{\mathrm{m}^3}\tag{8-5}
$$

where,

$$
H_{ci} = Henry's law constant, m^{3} \cdot \mathrm{atm}/\mathrm{mol};
$$

$$
\rho  = density of waste liquid, g/\mathrm{cm}^{3}
$$

(1 g/cm³ is generally a good estimate for this parameter);

X = mole fraction of constituent i in waste liquid; i where,

![EPA source expression](figures/math-p301-31.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p301-31)

where, C = weight fraction of constituent i in the i original waste liquid;

C = weight fraction of water in the H O 2 original waste liquid; and

$$
MW_{liquid} = av_{of}era_{waste}ge mol_{liquid,}ecular weig_{g/\mathrm{mol}}ht
$$

b. For two-phase (water + organic liquid) or organic liquid waste, the equilibrium partial pressure of the constituent of interest within the landfill (P , atm) is computed using i Raoult's law:

$$
P_i=X_iP_i^*\tag{8-6}
$$

where, X = mole fraction of constituent in the i organic liquid phase;

where,

$$
X_{i} = (C_{i} /MW_{i} )/[C_{i} /MW_{i} + C_{oil} /MW_{oil} ];
$$

where, C = weight fraction of constituent i the original waste liquid;

C = weight fraction of oil carrier-oil liquid in the original waste liquid;

MW = molecular weight of oil carrier-oil liquid, g/g mol; and * P = pure component vapor pressure of the constituent i of interest, atm. Emissions from barometric pumping are computed as:

$$
E_{2i}=Q C_{si} A\tag{8-7}
$$

where, E = emissions from barometric pumping, g/s; 2i Q = flow rate of gas through the vent, expressed as a flux, cm³ /cm² landfill area·s;

C = concentration of constituent in the gas within the si landfill, g/cm³ gas (see Equation 8-4; and A = surface area of the landfill, cm² . The gas flow rate, Q, is estimated using the following procedure. a. Compute volume of gas available for barometric pumping, assuming the entire void-volume of the waste is available:

$$
V_{c} = D x A x \epsilon _{fw}\tag{8-8}
$$

[Verify equation (8-8)](TRANSCRIPTION-ISSUES.md#eq-8-8-p303)

where,

$$
V_{c} = volume of void space, \mathrm{cm}^{3} ;
$$

$$
D = thickness of waste bed within landfill, \mathrm{cm}; and
$$

A = surface area of the landfill, cm² . ε = air porosity fraction of fixed waste fw (dimensionless). b. Compute the total volume of gas (cm³ ) exiting the vent of the landfill due to changes in barometric pressure and/or temperature within the landfill:

+ P T + 273$_{*}$ ,

$$
V_B=V_C\left[\frac{P_{\mathrm{ref}}}{P_1}\frac{T_1+273}{T_{\mathrm{ref}}+273}-1\right]\tag{8-9}
$$

* P *T + 273$^{*}$* * . 1$^{*}$ ref -where,

$$
V_{B} = total volume of gas exiting landfill, \mathrm{cm}^{3} ;
$$

$$
P_{ref} = initial (reference) barometric pressure, \mathrm{mm} Hg;
$$

$$
P_{1} = final barometric pressure, \mathrm{mm} Hg;
$$

$$
T_{1} = final landfill temperature, {}^{\circ}C; and
$$

$$
T_{ref} = initial (reference) landfill temperature, {}^{\circ}C.
$$

For cases in which P > P and/or T V may be negative 1 ref 1 B (indicating a condition of gas flow into the landfill and because this condition results in no emissions associated with barometric pumping}, V should be set equal to zero to B avoid calculational errors in the following steps. c. Compute the average flow rate of gas from the landfill over the time interval of interest:

$$
Q=\frac{V_B}{\Delta t\, A}\tag{8-10}
$$

where, Q = average flow rate of gas from the vent due to barometric pumping, cm³ /cm² landfill area·s; Δt = time interval over which the change in pres-sure and/or temperature occurred, s; and

$$
A = landfill area, \mathrm{cm}^{2} .
$$

In an average day, barometric pressure drops 4 mbar from a typical value of 1,013 mbar. Landfill temperature is assumed to remain constant. Hence, under these conditions, P = 1,013 ref mbar, P = 1,009 mbar, T = T = 15 °C, and Δt = 8.64 x 10⁴ s.

1 ref 1

Having computed the instantaneous emissions associated with diffusion through the cap and barometric pumping, the total initial emission rate at the time of landfill closure, * E (g/s), is computed as the sum: i

$$
E_i^\ast=E_{1i}+E_{2i}\tag{8-11}
$$

The total instantaneous emission rate at any time then is computed via an exponential decay function:

(3,600 s/h)(24 h/d)(365.25 d/yr)E* i

![EPA source expression](figures/math-p304-26.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p304-26)

$$
E_i(t)=31.56E_i^\ast\exp(-\lambda t)\tag{8-12}
$$

where,

$$
E_{i} (t_{*}) = total time-dependent emission rate, Mg/\mathrm{yr};
$$

E = initial emission rate, at time of landfill i closure, g/s;

$$
t = time since landfill closure, months; and
$$

-

$\lambda$ is the “decay” constant in months⁻¹.

The "decay" constant, λ, is computed as follows:

(3,600 s/h) x (24 h/d) x 365.25 d/yr) x E* i

![EPA source expression](figures/math-p305-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p305-03)

$$
\lambda=2.63\times10^6 E_i^\ast/M_{oi}\tag{8-13}
$$

where M is the total mass of the constituent of interest in oi the landfill (g). This parameter can be computed from the weight fraction of the constituent in the original waste liquid (C ), the mass of original waste liquid in a unit volume of i fixed waste (W), the landfill surface area (A), and the thickness of the waste layer within the landfill (D):

$$
M_{oi} = C_{i} W A D .\tag{8-14}
$$

[Verify equation (8-14)](TRANSCRIPTION-ISSUES.md#eq-8-14-p305)

The average emission rate from a closed, vented landfill over the time since landfill closure is equal to the integral of the emission rate equation over the time period divided by the time period, which yields the following expression:

(3,600 s/h)(24 h/d)(365.25 d/yr) E* i - t

![EPA source expression](figures/math-p305-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p305-24)

$$
E_{Ai}(t)=\frac{31.56E_i^\ast}{\lambda t}\left(1-e^{-\lambda t}\right)\tag{8-15}
$$

where E (t) = average emission rate over the time since landfill Ai closure, Mg/yr

$$
t = time since landfill closure, mo.
$$

Table 8-1 summarizes the equations necessary to apply the RTI closed landfill model.

The model is highly sensitive to the air porosity of the clay cap (ε ), which largely determines the diffusion rate a through the cap. The model is sensitive to the properties of the constituent of interest, particularly the vapor pressure * (P ), Henry's law constant (H ), and mole fraction in the i ci

**TABLE 8-1. RTI CLOSED LANDFILL MODEL**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-1-p306)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| E (t) = 31.56 E* exp (-λt) |  |  |
| i [*] 31.56 E* | i |  |
|  | [*] i - t$_{*}$* |  |
| E (t) = | [λ] 1 - e |  |
| Ai | λt |  |
| λ = 2.63 x 10⁶ E*/M |  |  |
|  | i oi |  |
| M = C oi i | W A D |  |
| E* = E | + E |  |
| i 1i | 2i |  |
| E = J 1i i | x A |  |
| J | = -D (C - C | )/l |
| i | ei 2i | si |
|  | .33 |  |
| D | = D [3] (ε | [2] /ε ) |
| ei | ai a | T |
| C 2i | = 0 |  |
| C | = P MW /R (T + 273) |  |
| si | i i |  |
|  | H ρ | X |
|  | ci liquid | i cm³ |
| P | = | x 10⁶ (dilute aqueous waste |
| i | MW |  |
|  | liquid | [3] m liquids) |
|  | X = (C /MW )/(C | /18 + C /MW ) (dilute aqueous |
|  | i i i | H O i i |
|  |  | 2 waste liquids) |
|  | * |  |
|  | P = X P | (two-phase liquid or organic |
|  | i i i |  |
|  |  | liquid waste) |
|  | X = (C /MW )/(C /MW | + C /MW ) (two-phase |
|  | i i i | i i oil oil |
|  |  | liquid or organic liquid waste) |
| E = Q C | A |  |
| 2i | si |  |
|  | Q = V /(Δt A) |  |
|  | B |  |
|  | + | P T + 273 , |
|  | * | ref$_{*}$ * * 1 * |
|  | V = V * * | * - 1 * |
|  | B C * | p * * T + 273$^{*}$ * |
|  | . | 1 ref - |
|  | V = D A ε |  |
|  | C fw |  |

(continued)

**TABLE 8-1 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-1-p307)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| Variable | Definition | Data source |
|  |  | a |
| A | Landfill surface area, cm² | Westat survey |
| C si | Concentration of constituent i | Calculated |
|  | in the gas within the landfill, |  |
|  | g/cm³ gas |  |
| C 2i | Concentration of constituent i | Assumed |
|  | in air above the cap, g/cm³ |  |
| C i | Weight fraction of constituent i | Definition |
|  | in the original waste liquid |  |
|  | (dimensionless) |  |
| C H O | Weight fraction of water in the | Definition |
| 2 | original waste liquid (dimension- |  |
|  | less) |  |
| C oil | Weight fraction of oil carrier- | Definition |
|  | liquid in the original waste |  |
|  | liquid (dimensionless) |  |
|  |  | b |
| D | Thickness of waste bed within | Westat survey |
|  | landfill, cm |  |
| D ai | Diffusivity of constituent i in | Literature |
|  | air, cm² /s |  |
| D ei | Effective diffusion coefficient | Calculated |
|  | of constituent i in clay cap, |  |
|  | cm² /s |  |
| E (t) Ai | Average emission rate of con- | Calculated |
|  | stituent i over time t since |  |
|  | landfill closure, Mg/yr |  |
| E (t) i | Total instantaneous emission rate | Calculated |
|  | of constituent i at time t since |  |
| * | landfill closure, Mg/yr |  |
| E i | Total initial emission rate of | Calculated |
|  | constituent i at time of landfill |  |
|  | closure, g/s |  |
| E 1i | Initial emission rate of constit- | Calculated |
|  | uent i at landfill closure due to |  |
|  | diffusion alone, g/s |  |

a b Reference 14. Reference 15. (continued)

**TABLE 8-1 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-1-p308)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| Variable | Definition | Data source |
| E 2i | Initial emission rate of constit- | Calculated |
|  | uent i at landfill closure due to |  |
|  | barometric pumping alone, g/s |  |
| H ci | Henry's law constant for constit- | Literature |
|  | uent i, m³ ·atm/mol |  |
| J i | Initial diffusion flux of con- | Calculated |
|  | stituent i, g/cm² ·s |  |
| l | Landfill cap thickness, cm | Literature |
| M oi | Initial mass of constituent i | Definition or |
|  | in the landfill, g | calculated |
| MW i | Molecular weight of constituent i, | Literature |
|  | g/g mol |  |
| MW liquid | Average molecular weight of the | Estimated |
|  | dilute aqueous waste liquid, |  |
|  | g/g mol (assumed to be 18 g/g mol) |  |
| MW oil | Molecular weight of the oil | Definition |
| * | carrier-liquid, g/g mol | or estimated |
| P i | Pure component vapor pressure of | Literature |
|  | constituent i, atm |  |
| P i | Equilibrium partial pressure of | Calculated |
|  | constituent i in the vapor space, |  |
|  | atm |  |
| P ref | Initial (reference) barometric | Meteorological |
|  | pressure, mm Hg | information |
| P 1 | Final barometric pressure after | Meteorological |
|  | Δt, mm Hg | information |
| Q | Average flow rate of gas from | Calculated |
|  | landfill vent(s) due to baro- |  |
|  | metric pumping, cm³ /cm² landfill |  |
|  | area·s |  |
| R | Ideal gas constant, 82.05 cm³ ·atm/ | Literature |
|  | g mol·K |  |
| t | Time since landfill closure, mo | Definition |

(continued)

**TABLE 8-1 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-1-p309)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| Variable | Definition | Data source |
| Δt | Time interval used to determine | Definition |
|  | average barometric pumping rate, s |  |
| T | Temperature within landfill, °C | Estimated from |
|  |  | literature data |
| T ref | Initial (reference) landfill | Estimated from |
|  | temperature, °C | literature data |
| T 1 | Final landfill temperature after | Estimated |
|  | Δt, °C |  |
| V B | Total volume of gas exiting land- | Calculated |
|  | fill in Δt, cm³ |  |
| V C | Total volume of void space within | Calculated |
|  | waste, cm³ |  |
| W | Mass of original waste liquid in | Definition or |
|  | a unit volume of fixed waste, | estimated |
|  | g/cm³ |  |
| X i | Mole fraction of constituent i in | Definition |
|  | the aqueous liquid (for dilute |  |
|  | aqueous waste) or in the organic |  |
|  | phase (for two-phase or organic |  |
|  | liquid waste) (dimensionless) |  |
| ε a | Air porosity of the clay cap | Estimated from |
|  | (dimensionless) | clay property |
|  |  | data |
| ε T | Total porosity of the clay cap | Estimated from |
|  | (dimensionless) | clay property |
|  |  | data |
| ε fw | Air porosity of the fixed waste | Estimated from |
|  | (dimensionless) | fixed waste |
|  |  | property data |
| ρ | Density of dilute aqueous waste | Definition or |
|  | liquid (generally equals 1 g/cm³ ) | liquid, g/cm³ |
|  | - |  |
| λ | [1] Exponential decay constant, mo | Calculated |

waste liquid (X ). Because temperature affects volatility, the i model is sensitive to temperature. Other parameters to which the model is sensitive include the depth of the fixed waste (D), the air porosity of the fixed waste (ε ), the landfill surface area fw (A), and the barometric pressure change (P - P ). This latter ref 1 group of parameters is significant in that it impacts the barometric pumping rate or the volume of gas available for pumping. In contrast to these parameters, the model exhibits relatively low sensitivity to the diffusivity of the constituent in air (D ), the cap thickness (l), and the total mass of the ai constituent in the landfill (M ).

oi The major assumptions associated with the RTI closed landfill model are as follows:

- The liquid waste containing the constituent of interest is assumed to be bound in the fixed waste within the landfill.

- The constituent of interest in the gas within the landfill is assumed to be in equilibrium with the liquid in the waste.

- Adsorption of the constituent of interest onto the soil of the cap is assumed to be negligible.

- The fraction of air-filled space in the landfill cap (air porosity) is assumed to remain relatively constant over the long term.

- The effective diffusion coefficient of the cap is assumed not to vary with either the concentration of the constituent of interest or time.

- The concentration of the constituent of interest in air at the top of the landfill cap is assumed to be effectively 0.

- No biodegradation (with concurrent production of biogas) is assumed to occur due to the suppression of biological processes by the toxic waste.

- The landfill is assumed to be vented to the atmosphere.

The volume of gas available for barometric pumping is assumed to consist of the total void-volume of the waste bed.

- No transport of the constituent of interest in moving water is assumed to occur.

### 8.2.2 Model Plant Parameters for Closed Landfills

The characteristics of a model closed landfill facility are discussed here. This model facility is used as the basis for an example calculation in Section 8.2.3.

The model facility for closed landfills has an area of 1.417 x 10⁸ cm² (3.5 acres). This value represents an approximately midrange value from the Westat survey. [16] A reasonable value of landfill depth, also selected from the Westat survey, [17] is 458 cm (15 ft). The landfill cap is assumed to be composed of compacted clay. The cap thickness value of 107 cm (3.5 ft) represents the average of extremes in thickness of clay caps reported in site studies (2 ft to 6 ft). [18] The value used for air porosity of the clay cap is 0.08 (8 percent), while the total porosity is 0.41 (41 percent). These values were computed based on reasonable physical properties and level of compaction for compacted clay. [19] The landfill is assumed to be vented to the atmosphere. The temperature beneath the landfill cap is estimated at 15 °C, which represents the temperature of shallow ground water at a midlatitude U.S. location. [20] This temperature is assumed to remain constant. The landfill is assumed to be exposed to a nominal barometric pressure of 1,013 mbar, which represents an estimate of the annual average atmospheric pressure in the United States. [21] Barometric pumping is estimated for the landfill using a daily pressure drop from the nominal value of 4 mbar. The 4 mbar value represents an estimate of the annual average diurnal pressure drop. [22]

The model closed landfill facility is assumed to contain fixed waste. The waste liquid (before fixation) selected for the facility is assumed to be a two-phase aqueous/organic containing 20 percent chloroform, 20 percent low-volatility organic, {for modeling purposes, this component of the waste liquid represents the oil carrier-liquid} and 60 percent water (by weight). This liquid has an average density of 1.16 g/cm³ . The fixation industry indicates that waste liquid, when combined with fixative, may in actuality increase in volume by as much as 50 ,24 percent. [23] The volume change, which is a function of the specific waste being fixed and the specific formulation of the fixative, can only be determined experimentally. In view of the inherent variability in the fixation process and the lack of real data, for the purpose of this calculation the assumption is made that the fixation process does not change the waste volume. This assumption is environmentally conservative and may result in an overestimation of the landfill emissions. Actual volume changes that may take place as a result of fixation can easily be accounted for because the change in the calculated emissions is inversely proportional to the change in waste volume. One industry contact indicated that, for the purposes of estimating emissions, the assumption of no volume change during fixation was reasonable. [25] Based on the waste liquid density and the assumption of no volume increase from fixation, the mass of waste liquid in a unit volume of fixed waste is 1.16 g/cm³ . The air porosity of the fixed waste (used to estimate the total volume of gas available for barometric pumping) is taken to be 0.25 (25 percent). This value was inferred from measurements of total porosity and moisture content of various fixed wastes, [26] and, for the purposes of this analysis, is assumed to pertain to waste within the landfill as opposed to waste immediately following fixation. As discussed previously, there is no evidence for significant biomass in any chemical waste landfill. Therefore, in this analysis it is assumed, as suggested in the literature, that the toxic property of the waste will inhibit biological processes and thus prevent biogas generation. [27] Hence, the waste biomass concentration is taken to be 0 g/cm³ .

The properties of chloroform that are pertinent to this analysis include the molecular weight (119.4 g/g mol), pure component vapor pressure at 15 °C (0.162 atm), diffusivity in air at 15 °C (0.10 cm² /s) and density (1.49 g/cm³ ). The low-volatility organic liquid present in the waste has a molecular weight of 147 g/g mol and a density of 1.31 g/cm³ .

Table 8-2 smmarizes the model facility parameters for closed landfills used in the example calculation in Section 8.2.3. For facilities that accept more than one type of waste, the weighted average constituent concentrations may be used.

### 8.2.3 Example Calculation for Closed Landfill

This section presents a step-by-step calculation of emissions from a closed landfill that is vented to the atmosphere. The equations discussed in Section 8.2.1 and summarized in Table 8-1 are used with the model unit parameters in Section 8.2.2 to estimate emissions from a fixed, two-phase aqueous/organic waste containing chloroform:

- Waste liquid 20 percent chloroform, 20 (before fixation): percent low volatility organic liquid, 60 percent water (by weight)

- Liquid/fixative: 1 unit volume liquid + dry

![EPA source expression](figures/math-p313-20.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p313-20)

- Waste biomass concentration: 0 g/cm³

- Landfill area: 1.417 x 10⁸ cm² (3.5 acres)

- Waste bed thickness: 457 cm (15 ft)

- Cap thickness: 107 cm (3.5 ft)

- Type landfill: vented

- Temperature beneath cap: 15 °C

- Time period for emission calculation: 1 yr.

**TABLE 8-2. INPUT PARAMETERS--CLOSED LANDFILL**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-2-p314)

| Parameter | Value |
| --- | --- |
| Area | 1.417 x 10⁸ cm² (3.5 acres) |
| Waste bed thickness | 457 cm (15 ft) |
| Cap thickness | 107 cm (3.5 ft) |
| Cap air porosity | 0.08 (8%) |
| Cap total porosity | 0.41 (41%) |
| Type landfill | Vented |
| Temperature beneath cap | 15 °C |
| Typical barometric pressure | 1,013 mbar |
| Daily barometric pressure drop | 4 mbar |
| Waste liquid (before fixation) | Two-phase aqueous/organic |
| Liquid composition | 20% chloroform, 20% low- |
|  | volatility organic (oil), 60% |
|  | water (by weight) |
| Liquid/fixative | 1 unit volume liquid + dry |
|  | fixative = 1 unit volume fixed |
|  | waste |
| Liquid in fixed waste | 1.16 g/cm³ |
| Air porosity fixed waste | 0.25 (25%) |
| Biomass concentration Chloroform properties | 0 g/cm³ |
| Molecular weight | 119.4 g/g mol |
| Vapor pressure (15 °C) | 0.162 atm (123 mm Hg) |
| Diffusivity in air (15 °C) | 0.10 cm² /s |
| Density | 1.49 g/cm³ |
| Low-volatility organic [a] properties |  |
| Molecular weight | 147 g/g mol |
| Density | 1.31 g/cm³ |

a Also referred to as oil "carrier-liquid." a. Compute the effective diffusion coefficient, D (cm² /s) ei (Equation (8-3)):

.33

![EPA source expression](figures/math-p315-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p315-05)

.33

$$
D_{ei} = (0.10 \mathrm{cm}^{2} /s) (0.08)^{3.33} /(0.41)^{2}
$$

-

$$
D_{ei} = 1.32 x 10^{-4} \mathrm{cm}^{2} /s .
$$

b. Compute the equilibrium partial pressure of chloroform in the vapor space, P$^{i}$ (atm):

The waste before fixation was a two-phase liquid. Hence, Raoult's law applies. The mole fraction for this case is computed as:

$$
X_{i} = (C_{i} /MW_{i} )/(C_{i} /MW_{i} + C_{oil} /MW_{oil} )
$$

$$
Xi = (0.20/119.4 g/g \mathrm{mol}) \div
$$

[0.20/119.4 g/g mol + 0.20/147 g/g mol]

$$
Xi = 0.55 .
$$

From Raoult's law (Equation (8-6)):

*

![EPA source expression](figures/math-p315-25.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p315-25)

$$
P_{i} = (0.55)(0._{-}162 \mathrm{atm})
$$

![EPA source expression](figures/math-p315-30.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p315-30)

c. Compute the concentration of chloroform in the vapor space beneath the cap, C (g/cm³ void space) (Equation (8-4)):

si

$$
C_{si} = P_{i} MW_{i} /R(T + 273)
$$

- [2] (8.91 x 10 atm)(119.4 g/g mol)

![EPA source expression](figures/math-p315-39.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p315-39)

(82.05 cm³ ·atm/g mol·K) (15 + 273) -

$$
C_{si} = 4.50 x 10^{-4} g/\mathrm{cm}^{3} .
$$

d. Compute initial chloroform emission flux resulting from diffusion through the cap only, J (g/cm² ·s)(Equation 8-1):

$$
J_{i} = -D_{ei} (C_{2i} - C_{si} )/l
$$

- -

$$
J_{i} = -(1.3_{/107}2 x 1_{\mathrm{cm}}0^{-4} \mathrm{cm}^{2} /s)(0 g/\mathrm{cm}^{3} - 4.50 x 10^{-4} g/\mathrm{cm}^{3} )
$$

- 0

$$
J_{i} = 5.55 x 10^{-10} g/\mathrm{cm}^{2} \cdot s .
$$

e. Compute initial chloroform emissions resulting from diffusion through the cap only, E (g/s) (Equation (8-2)):

1i

$$
E_{1i} = J_{i} x A
$$

- 0

$$
E_{1i} = (5.55 x 10^{-10} g/\mathrm{cm}^{2} \cdot s)(1.417 x 10^{8} \mathrm{cm}^{2} )
$$

-

$$
E_{1i} = 7.86 x 10^{-2} g/s .
$$

f. Estimate the barometric pumping-induced gas flow rate through the vent(s):

1. Compute the volume of gas available for barometric pumping, V (cm³ ) (Equation (8-8)):

c V = D x A x ε c fw

$$
V_{c} = (457 \mathrm{cm})(1.417 x 10^{8} \mathrm{cm}^{2} )(0.25)
$$

$$
V_{c} = 1.62 x 10^{10} \mathrm{cm}^{3} .
$$

2. Compute volume of gas exiting the vent due to barometric pressure change, V (cm³ ) (Equation 8-9):

B + P T + 273$_{*}$ , * * ref$_{*}$* * 1 *

![EPA source expression](figures/math-p317-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p317-03)

* P *T + 273$^{*}$* * . 1$^{*}$ ref - For this case, T = T = 15 °C, and barometric 1 ref pressure drops by 4 mbar from the nominal value of 1,013 mbar:

10 3 1,013 mbar 15 °C + 273 K

![EPA source expression](figures/math-p317-12.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p317-12)

B 9 1,009 mbar 15 °C + 273 K A

$$
V_{B} = 6.42 x 10^{7} \mathrm{cm}^{3} .
$$

3. Compute the average flow rate of gas over the time interval, Q, (cm³ /cm² landfill area · s) (Equation 8- 10):

The average diurnal pressure drop of 4 mbar occurs within a 24-h period. For convenience, the gas flow from this pressure change is averaged over 24 h (equals

## 8.64 x 10⁴ s).

V

$$
Q = \frac{V_{B}}{\Delta tA}
$$

6.42 x 10⁷ cm³ Q = (8.64 x 10⁴ s)(1.417 x 10⁸ cm² ) -

$$
Q = 5.25 x 10^{-6} \mathrm{cm}^{3} /\mathrm{cm}^{2} \cdot s .
$$

4. Compute the barometric pumping-induced emission rate,

E (g/s) (Equation (8-7)): 2i

E = Q x C x A 2i si

- -4 E [6] = (5.25 x 10 cm³ /cm² ·s)(4.50 x 10 g/cm³ )(1.417 x 10⁸ cm²) 2i

$$
E_{2i} = 0.335 g/s .
$$

* g. Compute the total initial emission rate, E (g/s) i (Equation 8-11):

$$
E_{i}* = E_{1i} + E_{2i}
$$

-

$$
E_{i}* = 7.86 x 10^{-2} + 0.335
$$

$$
E_{i}* = 0.413 g/s .
$$

h. Compute the time-dependent instantaneous emission rate:

1. Compute total mass of constituent i in landfill, M :

oi First compute W, the mass of original waste liquid in a unit volume of fixed waste. Assuming one unit volume of waste liquid results in one unit volume of fixed waste, this parameter can be computed using the densities of the waste liquid components and their weight fractions as follows:

$$
W = [(1.49 g/\mathrm{cm}^{3} )(0.2)+(1.31 g/\mathrm{cm}^{3} )(0.2)+(1 g/\mathrm{cm} )^{3}(0.6)]
$$

x 1 cm³ liquid/cm³ fixed waste

$$
= 1.16 g/\mathrm{cm}^{3} .
$$

M is then computed as: oi M = C W A D oi i

20 g chloroform 1.16 g liquid 8 2

$$
M_{oi} = \frac{20 g chloroform}{100 g liquid} x \frac{1.16 g liquid}{\mathrm{cm}^{3} fixed was}_{te} x 1.417 x 10^{8} \mathrm{cm}^{2}
$$

$$
x 457 \mathrm{cm} = 1.50 x 10^{10} g chloroform .
$$

-

2. [1] Compute the decay constant, λ (mo ) (Equation (8-13)):

$$
\lambda  = 2.63 x 10^{6} E_{i}*/M_{oi}
$$

$$
\lambda  = (2.63 x 10^{6} )(0.413 g/s)/1.50 x 10^{10} g
$$

- -

$$
\lambda  = 7.25 x 10^{-5} mo^{-1} .
$$

3. Compute the instantaneous emission rate, E , in Mg/yr, i after 1 yr (Equation (8-12)):

$$
E_{i} (t) = 31.56 E_{i}* \exp (-\lambda t)
$$

-5 -1

![EPA source expression](figures/math-p319-09.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p319-09)

$$
E_{i} = 13.0 Mg/\mathrm{yr} .
$$

i. Compute the average emission rate in the first year, E , Ai in Mg/yr (Equation (8-15)):

* 31.56 E [*] i + - t$_{*}$,

![EPA source expression](figures/math-p319-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p319-19)

(31.56)(0.413 g/s) + -5 -1 , E = *1-exp*-12 mo x 7.25 x 10 mo **** Ai - - - [5] [1] (7.25 x 10 mo ) (12 mo)$^{.}$

$$
E_{Ai} = 13.0 Mg/\mathrm{yr} .
$$

## 8.3 FIXATION PITS

This section is currently under review. (pages 25-34 not shown)

## 8.4 OPEN LANDFILLS AND WASTEPILES

### 8.4.1 Emission Model Equations

The RTI land treatment model [34] (discussed in Section 5.2) is used to estimate the air emission rate of the constituent of interest from open (active) landfills and wastepiles. This model is based on the theory of diffusion out of an infinite flat slab and was intended originally for use in estimating emissions from land treatment operations. The intent of this section is to discuss use of the model with regard to the estimation of emissions from open landfills and wastepiles; a detailed description of the model relevant to land treatment operations and the theoretical basis for the model are presented in Section 5.0 of this report and will not be repeated here.

A land-treatment-type model was selected for estimating emissions from open landfills and wastepiles because (1) no adequate models exist for these sources, and (2) there are a number of similarities in physical characteristics of open landfills, wastepiles, and land treatment operations. A previous EPA study [35] dedicated to the evaluation of models for estimating emissions from hazardous waste TSDF identified only one model for open waste dumps such as landfills and wastepiles--the open dump model. A serious limitation of the model for this application, however, is that it does not account for depletion of the volatilizing chemical from the waste surface. Hence, the open dump model is judged unsuitable for the estimation of emissions from landfills and wastepiles over the time period of interest (months or longer).

The similarity in physical characteristics among open landfills, wastepiles, and land treatment operations is apparent upon close examination--in all three, the waste liquid is ultimately mixed homogeneously with a "carrier" matrix (soil in the case of land treatment; dry fixative in the case of active landfills; and soil, fixative, or some other solid matrix in the case of wastepiles). In all cases, the matrix is porous and permeable, allowing the diffusion of the constituent of interest through the matrix and into the air. Hence, in all cases, diffusion theory can be used to model the emission rate. The notable difference between land treatment operations and open landfills/wastepiles is the presence of an additional mechanism affecting emissions in the case of land treatment--biological decay of the constituent. Because biodegradation is not thought to occur. There is no evidence that there is significant biomass (necessary for biological decay) in any chemical waste landfill. It is assumed that the toxic property of the waste will inhibit biological processes. [36] In open landfills/wastepiles, however, its effect is not accounted for in the modeling of air emissions.

The RTI land treatment model, which was selected for estimating emissions from open landfills and wastepiles, has the following characteristics: a sound basis in scientific theory, limited validation against measured emissions from land treatment operations, and reasonably available input data. [37] The model considers effects such as evaporation of the constituent of interest from interstitial surfaces of the carrier matrix and diffusion of material through air-filled pore spaces.

The equations necessary to apply the land treatment model to open landfills and wastepiles are summarized in Table 7-3. These equations, explained in Chapter 7.0, can be used to estimate the fraction of the constituent emitted (F ) and the instantaneous t emission rate (E). It should be noted that the absence of biodegradation represents a special case that allows some simplification of several of the Chapter 7.0 equations, e.g., Equations (7-4) and (7-5). (The absence of biomass implies that biomass concentration equals 0. Hence, t , the time constant for b biological decay, equals infinity. Consequently, the exponential -t/t term e b becomes unity.) Also, the absence of biodegradation implies that the fraction of the constituent emitted after a long time, F , would equal unity.

a Because the land treatment model was derived originally for land treatment operations, model input parameters are not necessarily in the most convenient units and terminology for open landfills and wastepiles. Hence, several points should be noted:

- Fixed waste is analogous (for modeling purposes) to the waste-laden soil in land treatment.

- M , the area-loading of the constituent in g/cm² , is o geared toward land treatment operations. For open landfills and wastepiles, the landfill equivalent should be computed.

- No "tilling" (as discussed in Chapter 7.0) is performed in open landfills or wastepiles.

- Waste liquid is "applied" or mixed with fixative only once. Hence, waste "reapplication" (used in the sense discussed in Chapter 7.0) does not occur in open landfills and wastepiles.

- The waste bed depth in open landfills and wastepiles is analogous to the "depth to which waste is mixed" in land treatment, as discussed in Chapter 7.0.

The approach required to estimate emissions from open landfills or wastepiles is as follows, based on equations in Table 7-3:

1. Compute the loading of waste liquid (L) in the fixative or soil, using the known waste composition. (For two-phase aqueous organics or organic liquid wastes, L should be computed as grams organic phase per cubic centimeter solid material. For dilute aqueous waste liquids, L equals grams aqueous liquid per cubic centimeter solid material.)

2. Compute the effective diffusion coefficient (D ).

e

3. Compute the partition coefficient (Keq).

4. Use the appropriate emission equation to compute the fraction of constituent emitted (F ) and/or the t instantaneous emission rate (E). For wastepile calculations, the time input to these equations should be no greater than the life of the wastepile (retention time).

The sensitivity of the land treatment model to some parameters differs in its application to open landfills and wastepiles from that in land treatment operations because of the difference (in some cases) in the expected range of the parameters. In general, it can be stated that, for application to open landfills and wastepiles, the model is sensitive to the air porosity of the solid waste, the liquid loading in the solid waste, the waste depth, the concentration of the constituent in the waste, and the volatility of the constituent under consideration. In contrast, the model exhibits a relatively low sensitivity to the diffusion coefficient of the constituent in air.

The following major assumptions are associated with the RTI land treatment model and its application to open landfills and wastepiles:

- The waste liquid is mixed uniformly with the carrier matrix (either fixative, soil, or some other granular solid material) before placement in an open landfill or wastepile.

- The liquid waste containing the constituent of interest is assumed to be bound in the waste after fixation and placement in the open landfill or wastepile.

- The waste liquid does not flow within the carrier matrix.

- The adsorption isotherm of the constituent of interest is linear within the depth of the waste and does not change with time.

- No bulk flow of gas is induced within the waste matrix.

- The diffusion coefficient does not vary with either concentration or time.

- The concentration of the constituent of interest in the gas phase at the surface of the open landfill/wastepile is much lower than the concentration of the constituent of interest in the gas phase within the waste matrix.

- No diffusion of the waste liquid into depths below the waste layer is assumed.

- Liquid-vapor equilibrium is established at all times within the waste matrix.

- For the case of fixed waste in the landfill or wastepile, the fixed waste mixture behaves as a soil with regard to diffusion of the constituent of interest.

- No biodegradation of the constituent of interest occurs in open landfills or wastepiles.

### 8.4.2 Model Plant Parameters for Open Landfills and Wastepiles

The characteristics of model facilities for open landfills and wastepiles are discussed here. The model open landfill facility is used as the basis for an example calculation using the model.

#### 8.4.2.1 Parameters for open landfills. The model facility

for open landfills has a surface area of 1.42 x 10⁸ cm² (3.5 acres). This value represents an approximately midrange value from the Westat survey. [38] A reasonable value of landfill depth from the Westat survey [39] was 458 cm (15 ft). The model open landfill is assumed to be half full, and hence has a waste depth of 229 cm (7.5 ft). The landfill is assumed to contain fixed waste. A standard temperature of 25 °C is assumed to apply.

The waste liquid (before fixation) selected for this model facility is assumed to be a two-phase aqueous/organic containing 20 percent chloroform, 20 percent low-volatility organic, and 60 percent water (by weight). This liquid has an average density of 1.16 g/cm³ . The fixation industry indicates that waste liquid, when combined with fixative, may increase in volume by up to 50 percent, [40] depending on the specific combination of waste and fixative. In view of the inherent variability in the fixation process and the lack of real data on volume changes, for purposes of this report, the assumption is made that the waste volume does not change during fixation. Measurements [41] performed on various types of fixed waste yielded a broad range of total porosities.

Fifty percent, as used in this study, is a reasonable estimate of this parameter. These porosity values are assumed to be representative of waste in an open landfill, rather than waste that has recently undergone fixation. A 25-percent air porosity appears to be a reasonable value; this value was inferred from measurements of total porosity and moisture content. [42] As discussed previously, there is no evidence of significant biomass in any chemical waste landfill. Therefore, in this analysis it is assumed, as suggested in the literature, that the toxic property of the waste will inhibit biological processes and thus prevent biogas generation. [43] Hence, the waste biomass concentration is taken to be 0 g/cm³ .

The properties of chloroform that are pertinent to this analysis include the molecular weight (119.4 g/g mol), pure component vapor pressure (208 mm Hg), and diffusivity in air (0.104 cm² /s). The low-volatility organic liquid present in the waste has a molecular weight of 147 g/g mol.

Table 8-7 summarizes the model facility parameters for open landfills used in the example calculation in Section 8.4.3.

#### 8.4.2.2 Parameters for wastepiles. A review of information

in the Westat survey [44] led to the selection of an approximately midrange value for basal area of 4.65 x 10⁶ cm² . For modeling purposes, the pile is assumed to be flat. A uniform height of 100 cm was inferred, using the Westat information and engineering judgment. All waste ultimately disposed of in the landfill is assumed to be stored initially in the wastepile. The open landfill described previously (Section 8.4.2.1) is assumed to be filled to capacity in 1 yr. Based on the filled landfill volume (1.42 x 10⁸ cm² x 458 cm depth = 6.50 x 10¹⁰ cm³ ), the wastepile volume (4.65 x 10⁶ cm² x 100 cm = 4.65 x 10⁸ cm³ ), and the filling time of 1 yr, it can be concluded that the wastepile undergoes a turnover rate of 140 turnovers/yr. Hence, the wastepile retention time is 2.6 d/turnover.

**TABLE 8-7. INPUT PARAMETERS OPEN LANDFILL**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-7-p327)

| Column 1 | Column 2 |
| --- | --- |
| Area | 1.42π10⁸ cm² (3.5 acres) |
| Waste depth (half full) | 229 cm (7.5 ft) |
| Volume | 3.25 10¹⁰ cm³ |
| Temperature | 25 degrees C. |
| Waste liquid (before fixation) | Two-phase awueous/organic |
| Liquid composition | 20 percent chloroform, twenty |
|  | percent low-volatility organic, |
|  | and 60 percent water. |
| Liquid density (average) | 1.16 g/cm³ |
| Liquid/fixative | 1 unit volume liquid + dry |
|  | fixative = 1 unit volume fixed |
|  | waste. |
| Air porosity fixed waste | 0.25 (25 percent) |
| Total porosity fixed waste | 0.50 (50 percent) |
| Biomass concentration Chloroform properties | 0 g/cm³ |
| Molecular weight | 119.4 g/g mol |
| Vapor pressure | 208 mm Hg |
| Diffusivity in air Low-volatility organic properties | 0.104 cm² /s |
| Molecular weight | 147 g/g mol |

The properties of the waste liquid and the resulting fixed waste accommodated by the model wastepile are identical to those for the open landfill (Section 8.4.2.1) and will not be repeated here. Table 8-8 summarizes the model facility parameters used for wastepiles.

### 8.4.3 Example Calculation for Open Landfill

This section presents a step-by-step calculation of emissions from an open landfill. The equations identified in Table 7-3 are used with the model unit parameters in Section 8.4.2 to estimate emissions from a fixed, two-phase aqueous/organic waste containing chloroform; the same equations would be applied to the estimation of emissions from wastepiles:

- Waste liquid (before fixation): 20 percent chloroform, 20 percent low-volatility organic liquid, 60 percent water

$$
\cdot  Liquid/fixative: 1 unit volume liquid + dry fixative =
$$

1 unit volume fixed waste

- Waste biomass concentration: 0 g/cm³

- Landfill area: 1.42 x 10⁸ cm² (3.5 acres)

- Landfill depth: 229 cm (7.5 ft)

- Temperature: 25 °C

- Time period for emission calculation: 3.15 x 10⁷ s (1 yr).

a. Compute waste loading, L:

$$
Liquid density before fixation = 1.16 g/\mathrm{cm}^{3}
$$

$$
1 \mathrm{cm}^{3} liquid waste + fixative = 1 \mathrm{cm}^{3} fixed waste
$$

$$
L = g organic phase/\mathrm{cm}^{3} fixed waste
$$

$$
= (0.20 + 0.20) x 1.16 g/\mathrm{cm}^{3} = 0.46 g/\mathrm{cm}^{3} .
$$

(Note that weight fraction of chloroform in the oil

$$
phase [C] = 0.2/(0.2 + 0.2) = 0.50.)
$$

**TABLE 8-8. INPUT PARAMETERS WASTEPILES**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-8-8-p329)

| Column 1 | Column 2 |
| --- | --- |
| Surface Area | 4.65π10⁶ cm² |
| Average height | 100 cm |
| Turnover rate | 139/yr |
| Retention time | 2.6 days |
| Temperature | 25 degrees C. |
| Windspeed | 4.92 m/s |
| Waste liquid | Fixed waste |
| Liquid composition | 20 percent chloroform, 20 percent |
|  | low-volatility organic, and 60 |
|  | percent water. |
| Liquid density (average) | 1.16 g/cm³ |
| Liquid/fixative | 1 unit volume liquid + dry |
|  | fixative = 1 unit volume fixed |
|  | waste. |
| Air porosity fixed waste | 0.25 (25 percent) |
| Total porosity fixed waste | 0.50 (50 percent) |
| Biomass concentration Chloroform properties | 0 g/cm³ |
| Molecular weight | 119.4 g/g mol |
| Vapor pressure | 208 mm Hg |
| Diffusivity in air Low-volatility organic properties | 0.104 cm² /s |
| Molecular weight | 147 g/g mol |

b. Compute effective diffusion coefficient for fixed waste:

.33 [3] ε a

![EPA source expression](figures/math-p330-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p330-05)

where

$$
\epsilon _{a} = air porosity fixed waste = 0.25
$$

$$
\epsilon _{T} = total porosity fixed waste = 0.50.
$$

Then D = diffusivity of chloroform in air = a

$$
D_{a} = 0.104 \mathrm{cm}^{2} /s
$$

.33 (0.25) [3]

$$
D_{e} = (0.104 \mathrm{cm}^{2} /s) \frac{(0.25)^{3.33}}{(0.50)^{2}}
$$

-

![EPA source expression](figures/math-p330-25.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p330-25)

![EPA source expression](figures/math-p330-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p330-28)

c. Compute "partition" coefficient, Keq (ratio of gas-phase chloroform to total chloroform in the waste):

For oily waste, * P MW ε oil a

$$
Keq = \frac{P^{*} MW_{oil}}{R T} \frac{\epsilon _{a}}{L}
$$

where, *

$$
P^{*} = pure component vapor pressure of chloroform =
$$

$$
(208 \mathrm{mm} Hg)/ (760 \mathrm{mm} Hg/\mathrm{atm}) = 0.274 \mathrm{atm}
$$

![EPA source expression](figures/math-p330-42.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p330-42)

$$
R = ideal gas constant = 82.05 \mathrm{cm}^{3} \cdot \mathrm{atm}/g \mathrm{mol}\cdot K
$$

$$
T = temperature within solid waste, K
$$

$$
T = 273 K + 25 {}^{\circ}C = 298 K
$$

Keq (0.274 atm)(147 g/g mol)(0.25)

$$
Keq_{=} (0.274 \mathrm{atm})(147 g/g \mathrm{mol})(0.25)
$$

(82.05 cm³ ·atm/g mol·K)(298 K)(0.46 g/cm³ ) -

$$
Keq = 8.95 x 10^{-4} .
$$

d. Compute fraction of total chloroform emitted, F , after t 1 year: First, determine which solution applies by computing from the equations in Table 7-3.

Keq D - -i e [4] [3] 8.95 x 10 x 4.11 x 10 cm² /s

![EPA source expression](figures/math-p331-12.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p331-12)

- 1 -

$$
= 7.01 x 10^{-11} s^{-1} .
$$

Therefore, Keq D t e - 1 -

![EPA source expression](figures/math-p331-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p331-19)

-

$$
= 2.21 x 1^{-3}0 .
$$

Keq D t e π$^{2}$ -

![EPA source expression](figures/math-p331-25.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p331-25)

Because Keq D t/l [2] is less than 0.25, the first equation of e Table 7-3 applies, and /2

$$
F_{t} = 0.72 (K_{d} t)^{1/2}
$$

- /2

$$
F_{t} = 0.72 (5.45 x 10^{-3} )^{1/2}
$$

$$
F_{t} = 0.053 .
$$

e. Compute instantaneous emission rate, E, after 1 yr:

1. Compute initial mass of chloroform in landfill:

$$
M_{oi} = l L C
$$

where

$$
l = waste depth = 229 \mathrm{cm}
$$

$$
L = g organic/\mathrm{cm}^{3} fixed waste = 0.46 g/\mathrm{cm}^{3}
$$

C = weight fraction chloroform in oil = 0.50. Then

$$
M_{o} = (229 \mathrm{cm})(0.46 g/\mathrm{cm}^{3} )(0.50)
$$

$$
M_{o} = 52.7 g/\mathrm{cm}^{2} .
$$

3. Compute instantaneous emission rate, E . Because Keq i D t/l [2] 0.213, use the following equation to compute the e emission rate:

+ , Mo * 1 *

![EPA source expression](figures/math-p332-15.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p332-15)

* k Keq s Keq D * . G e - -3 0.78 -0.67 -0.11

![EPA source expression](figures/math-p332-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p332-22)

U = windspeed = 4.92 m/s

0.5 A de = effective diameter of landfill area =* [4] * = 134 m π µg Sc = G ρ D a a -where: [4] µg = viscosity of air = 1.8 (10 ) g/cm/s.

-

$$
\rho _{a} = Density of air = 1.2 (10^{-3} ) g/\mathrm{cm}^{3} .
$$

$$
D_{a} = 0.104 \mathrm{cm}^{2} /s.
$$

- [4] 1.81 (10 )

$$
Sc_{G} = \frac{1.81 (10^{-4} )}{1.2 (10^{-3} ) (0.104)} = 1.45
$$

-3 0.78 -0.67 -0.11

$$
k_{G} = 4.82 (10^{-3} ) (4.92)^{0.78} (1.45)^{-0.67} (134)^{-0.11}
$$

$$
= 0.0076 m/s = 0.76 \mathrm{cm}/s
$$

2.7 1 [5] E = 229 0.25 3.14 x 3.15 10⁷ + - E = 4.43 (10.076 [8] x)8g.9/5c1m$^{2-4}$0 /s. 8.95 10⁻⁴ x 4.11 10⁻³

1

![EPA source expression](figures/math-p333-09.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p333-09)

## 8.5 REFERENCES

1. GCA Corporation. Air Emissions from Land Treatment- Emissions Data and Model Review. Draft Technical Note. Prepared for U.S. Environmental Protection Agency. Research Triangle Park, NC. August 1985. 120 pp.

2. Reference 1.

3. Farmer, W. J., M. S. Yang, J. Letey, W. F. Spencer, and M.

H. Roulier. Land Disposal of Hexachlorobenzene Wastes: Controlling Vapor Movement in Soils. Fourth Annual Research Symposium. U.S. Environmental Protection Agency. Publication No. EPA-600/9-78-016. August 1978.

4. Millington, R. J., and J. P. Quirk. Permeability of Porous Solids. Trans. Faraday Society. 57:1200-1207. 1961.

5. U.S. Environmental Protection Agency. Evaluation and Selection of Models for Estimating Emissions from Hazardous Waste Treatment, Storage, and Disposal Facilities. Office of Air Quality Planning and Standards, Research Triangle Park, NC. Publication No. EPA-450/3-84-020. December 1984.

6. Reference 3.

7. Thibodeaux, L. J. Estimating the Air Emissions of Chemicals from Hazardous Waste Landfills. Journal of Hazardous Materials. 4:235-244. 1981.

8. Reference 3.

9. Reference 3.

10. Shen, T. T. Estimating Hazardous Air Emissions from Disposal Sites. Pollution Engineering. 31-34. August 1981.

11. Reference 3.

12. Reference 4.

13. Reference 3.

14. Westat, Inc. National Survey of Hazardous Waste Generators and TSD Facilities Regulated Under RCRA in 1981. Prepared for U.S. Environmental Protection Agency. Contract No. 68- 61-6861. 1981.

15. Reference 14.

16. Reference 14.

17. Reference 14.

18. Ely, R. L., G. L. Kingsbury, M. R. Branscome, L. J. Goldman, C. M. Northeim, J. H. Turner, and F. O. Mixon, Jr. Performance of Clay Caps and Liners for Disposal Facilities. Research Triangle Institute, Research Triangle Park, NC. Prepared for U.S. Environmental Protection Agency, Cincinnati, OH. EPA Contract No. 68-03-3149. March 1983.

19. Telecon. Goldman, Leonard, Research Triangle Institute, with Borden, Roy, Department of Civil Engineering, North Carolina State University, Raleigh, NC. August 13, 1986.

20. Gerachty, J. J., D. W. Miller, F. Vander Leeden, and F. L.

Troise. Water Atlas of the United States. Water Information Center, Inc., Port Washington, NY. 1973. Plate 30.

21. Telecon. Goldman, Leonard, Research Triangle Institute, with Hughes, John, National Climatic Center, Asheville, NC. May 15, 1986.

22. Reference 21.

23. Telecon. Goldman, Leonard, Research Triangle Institute, with Boyenga, Dave, MBI Corporation, Dayton, OH, November 20, 1985.

24. Telecon. Goldman, Leonard, Research Triangle Institute, with Webber, Emlyn, VFL Technology Corporation, Malvern, PA. November 12, 1985.

25. Telecon. Massoglia, Martin, Research Triangle Institute, with Webber, Emlyn, VFL Technology Corporation, Malvern, PA. January 13, 1987.

26. Telecon. Goldman, Leonard, Research Triangle Institute, with Hannak, Peter, Alberta Environmental Center. April 4, 1986.

27. Reference 10.

28. Reference 5.

29. Arnold, J. H. Studies in Diffusion: III. Unsteady-State Vaporization and Absorption. Transactions of the American Institute of Chemical Engineers. 40:361-379. 1944.

30. Reference 29.

31. Reference 29.

32. Letter and attachment from Shen, T., New York State Department of Environmental Conservation, to McDonald, R., EPA/OAQPS. Modification of Arnold's equation. February 16, 1986. (See also Reference 10.)

33. Trip Report. Goldman, Leonard, Research Triangle Institute, with Chemical Waste Management, Sulphur, Louisiana. February 25, 1986.

34. Reference 1.

35. Reference 5.

36. Reference 10.

37. Memorandum and attachment from M. Wright, Research Triangle Institute, to S. Thorneloe, EPA/OAQPS. May 30, 1986. Selection of an emissions model for land treatment.

38. Reference 14.

39. Reference 14.

40. References 23, 24, and 25.

41. Reference 26.

42. Reference 26.

43. Reference 10.

44. Reference 14.
