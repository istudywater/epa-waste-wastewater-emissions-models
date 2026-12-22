# 2.0 Description of pathways

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=17) · [Transcription issues](TRANSCRIPTION-ISSUES.md#chapter-2)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

## 2.1 GENERAL

A pathway is considered here to be any process that removes volatile organics from a site. The removal may be physical (as in volatilization of a solvent from a surface impoundment) or chemical (as in oxidation of an alcohol in a wastewater treatment plant).

Pathways may be considered as rate processes, with rate often strongly dependent on concentration of the disappearing species and temperature of the system. Rates vary in order from zero to mixed, with first order predominating at low concentrations, that is:

$$
\mathrm{rate}=-\frac{dc}{dt}=k_vc\tag{2-1}
$$

where,

$$
c = concentration of disappearing substance, g/L;
$$

$$
t = time, s; and
$$

$$
kv = volatilization constant, s^{-1} .
$$

Half-life, the time required for one-half of the substance to disappear, is a useful concept. It provides an easily visualized measure of the time required for disappearance. For a first-order rate process:

$$
t_{1/2}=(\ln 2)k_v^{-1}=0.693\,k_v^{-1}\tag{2-2}
$$

where, t1/ = half-life, in seconds.

2 The half-life of a second-order equation is as follows:

$$
t_{1/2}=k_s^{-1}C_0^{-1}\tag{2-3}
$$

where,

$$
ks = second-order volatilization constant, L/(g\cdot s); and
$$

$$
Co = initial concentration, g/L.
$$

Note that first-order half-lives are independent of initial concentration while second order half-lives are not.

Much of the following material is taken from ICF. [1] The pathways described are physical (volatilization, adsorption, migration, and runoff) and chemical (biological decomposition, photochemical decomposition, hydrolysis, oxidation/reduction, and hydroxyl radical reaction).

## 2.2 VOLATILIZATION

Volatilization occurs when molecules of a dissolved substance escape to an adjacent gas phase. The driving force for this process in nonturbulent liquids is molecular diffusion. Equation (2-1) shows the rate of volatilization of an organic chemical from water. For this case, the rate constant can be estimated: [2]

$$
k_v=\frac1L\left[\frac{1}{k_l^o(D_l^c/D_l^o)^m}+\frac{RT}{10^6Hk_g^w(D_g^c/D_g^w)^n}\right]^{-1}\tag{2-4}
$$

where,

$$
L = mixing depth of water, \mathrm{cm};
$$

k$^{0}$ l = mass transfer coefficient of oxygen in water, cm/s;

Dl = diffusion coefficient of the chemical (c) or oxygen (o) in water, cm² /s;

![EPA source expression](figures/math-p019-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p019-03)

$$
R = ideal gas constant, \mathrm{atm} \mathrm{cm}^{3} /(\mathrm{mol}\cdot K);
$$

$$
T = temperature, K;
$$

$$
H = Henry's law constant, \mathrm{atm} m^{3} /\mathrm{mol};
$$

k$^{w}$ g = mass transfer coefficient for water vapor in air,cm/s;

Dg = diffusion coefficient of the chemical (c) or water (w) in air, cm² /s; and

![EPA source expression](figures/math-p019-11.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p019-11)

Equation (2-4) requires values of diffusion coefficients and Henry's law constants. If tabulated values are not available, the following estimations can be used. For the diffusion of a chemical in air: [3]

$$
D_g=0.0067T^{1.5}(0.034+M^{-1})^{0.5}M^{-0.17}\left[(M/2.5d)^{0.33}+1.81\right]^{-2}\tag{2-5}
$$

where,

$$
T = temperature, degrees Kelvin;
$$

$$
M = molecular weight of chemical, g/g \mathrm{mol};
$$

$$
d = density of liquid chemical, g/\mathrm{cm}^{3} .
$$

For diffusion coefficients in water:

$$
D_l=1.518\times10^{-4}V_{\mathrm{cm}}^{-0.6}\tag{2-6}
$$

where Vcm = molar volume of chemical, cm³ /g mol.

This equation assumes the system temperature to be 300 deg. K. For other temperatures, a more rigorous form of the equation should be used, as in Perry. [4] Molar volume is estimated as the ratio of molecular weight to liquid density at room temperature.

**Table 2-1. Values of constants for use in Equation (2-4) [5]**

| Constant | Rivers | Lakes |
| --- | --- | --- |
| $L$ (cm) | 200 | 200 |
| $k_l^o$ (cm/s) | 0.0022 | 0.0005 |
| $m$ | 0.7 | 1.0 |
| $T$ (K) | 293 | 293 |
| $RT$ (m³·atm/mol) | $2.40\times10^{-2}$ | $2.40\times10^{-2}$ |
| $k_g^w$ (cm/s) | 0.58 | 0.58 |
| $n$ | 0.7 | 0.7 |

If ideal gases and solutions are assumed, Henry's law constant can be estimated from:

$$
H=\frac{P}{14.7s}\tag{2-7}
$$

where,

$$
P = pure component vapor pressure, psia; and
$$

s = solubility of chemical in water, g mol/m³ .

Values for other terms in Equation 2-4 have been tabulated by ICF and are given in TABLE 2-1.

In general, equations are available to estimate volatilization from wastewater treatment systems and surface 7 impoundments.$^{6,}$ In the case of land treatment and landfills, the models for volatilization are much less well developed and the supporting data are more limited than those of the aqueous systems. The rate of volatilization at a soil-air interface is a function of the concentration and properties of the escaping chemical, soil properties (moisture, temperature, clay, and organic content), and properties of the air at soil level (temperature, relative humidity, and wind speed). [8]

## 2.3 ADSORPTION

Adsorption takes place when molecules of a dissolved chemical (in a liquid-solid system) become physically attached to elements of the solid phase. Chemical bonding may also occur (chemisorption). An example of adsorption is molecules of solvent being sorbed by particles of silt in a surface impoundment. If the adsorptive capacity of the solid material is reached, no further net sorption will occur. With reductions in concentration in the bulk liquid of the chemical being sorbed (adsorbate), desorption may take place. The amount of material adsorbed depends on (1) the concentration of adsorbate, (2) the amount of solid phase (adsorbent), and (3) the temperature. For systems with constant adsorbent properties, primarily surface area per unit mass, the amount of material adsorbed at a particular concentration and temperature is proportional to the mass of adsorbent. For example, the Freundlich adsorption isotherm equation allows prediction of amount adsorbed as follows:

$$
\frac{x}{m}=K_fC^{1/n}\tag{2-8}
$$

where,

$$
x = mass of chemical adsorbed, g;
$$

$$
m = mass of adsorbent, g;
$$

![EPA source expression](figures/math-p022-12.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p022-12)

C = concentration of chemical in solution at equilibrium, g sorbate/g solution; and n = empirical constant, ranging from 0.7 to 1.1, typically 1.0 for soils, dimensionless.

A Langmuir adsorption isotherm can be derived from a kinetic rate theory describing the adsorption and desorption rates. The rate of adsorption is proportional to the rate of collisions between adsorbate molecules and free adsorbent surface. The rate decreases with lowering adsorbate concentration and with decreasing surface sites available for adsorbing molecules. The following rate equation applies:

$$
\text{Rate of adsorption}=k_1C(1-f)\tag{2-9}
$$

where,

$$
k1 = rate constant for adsorption, g/s;
$$

$$
f = f_{and}raction of adsorption sites occupied, dimensionless;
$$

C = concentration of chemical in solution at equilibrium, g sorbate/g solution.

For desorption:

$$
\text{Rate of desorption}=k_2f\tag{2-10}
$$

where,

$$
f = fraction of adsorption sites occupied; and
$$

$$
k2 = rate constant for desorption, g/s.
$$

At equilibrium the two rates are equal, and

$$
f=\frac{k_1C}{k_1C+k_2}\tag{2-11}
$$

Adsorption rates are usually rapid compared to the other processes discussed here. However, mass transfer limitations may reduce effective rates, especially for poorly mixed systems. Lack of sorbent and its saturation may also reduce the effectiveness of adsorption.

For estimating adsorption partitioning, a linear relationship is assumed (n = 1 or k1C << k2). The equilibrium relationship for biomass is estimated from an equation of Matter- Muller, [9] based on the logarithm of the octanol-water partition coefficient, LOW. For land treatment and land-fills, the only partitioning of importance to fate predictions is gas-liquid partitioning.

## 2.4 MIGRATION

Migration occurs when chemicals applied to soils are transported through the soils to groundwater. Leaching and percolation are the mechanisms that physically remove chemical molecules from a point of deposit and carry them toward a water table. Capillary flow is a resisting mechanism that moves the molecules upward through the soil. The leachability of a chemical is a function of soil texture and cation exchange capacity, amount of soil organic content, amount and intensity of rainfall, and mechanical placement and adsorptive properties of the chemical. [10]

## 2.5 RUNOFF

Chemicals at or near the soil may be washed away by rain. The rate depends on soil and chemical characteristics and on rainfall rates and frequency. Clark, Viessman, and Hammer [11] state that runoff in any drainage area is a function of climate and the physical characteristics of the area. Significant factors include precipitation type; rainfall intensity, duration, and distribution; storm direction; antecedent precipitation; initial soil moisture conditions; soil type; evaporation; transpiration; and, for a given drainage area, its size, shape, slope, elevation, directional orientation, and land use characteristics. If rainfall is heavy shortly after application of a chemical, runoff and erosion can physically remove it. The chemical may be dissolved in runoff water, carried along by it, or adsorbed on eroding soil particles that move with runoff. For pesticide applications, about 3 to 10 percent of the applied material appears in runoff water. Below a certain intensity, rainfall will promote leaching of nonadsorbed chemical into the ground rather than result in runoff.

## 2.6 BIOLOGICAL DECOMPOSITION

Biological decomposition takes place when microbes break down organic compounds for metabolic processes. The rate of decomposition depends on the structure of the compound and on the needs of the microbes. If the compound is present in excess, the rate of population increase is as follows:

$$
\frac{dx}{dt}=Rx\tag{2-12}
$$

where,

$$
t = time, \mathrm{sec};
$$

$$
x = concentration of biomass, g/L; and
$$

$$
R = specific growth rate coefficient, s^{-1} .
$$

If the compound is present in limited amount, the rate becomes a hyperbolic saturation function of the compound (substrate) concentration: [12]

$$
\frac{dx/dt}{x}=\frac{R_{\max}S}{K_s+S}\tag{2-13}
$$

where,

Rma = maximum specific growth rate coefficient (where x substrate is in excess) s$^{-1}$ ;

S = concentration of substrate, g/L; and

Ks = substrate concentration at which the rate of substrate utilization is one-half of the maximum rate, g/L.

Because the microbial population increases at the expense of the compound, the growth rate is proportional to the compound's rate of disappearance. The rate process may be of zero, first, or mixed order depending on concentration of the substrate. In the presence of multiple substrates, kinetics become complex.

For the case of S much greater than Ks, the equation approaches zero order, and Equation (2-13) becomes:

$$
\frac{dx/dt}{x}=R_{\max}\tag{2-14}
$$

For cases where S is much less than Ks, the equation approaches first order:

$$
\frac{dx/dt}{x}=\frac{SR_{\max}}{K_s}\tag{2-15}
$$

with Rma /Ks being the first-order rate constant.

x For intermediate values of S, the equation is mixed order, with the order dependent on values of the constants Rma and Ks.

x

## 2.7 PHOTOCHEMICAL DECOMPOSITION

Photochemical decomposition may occur in two ways. A chemical may absorb light and react (direct photolysis), or the chemical may react because of light absorption by surrounding elements (indirect photolysis).

For direct photolysis, the rate of reaction of a dilute solution of chemical in pure water is as follows:

$$
k_p=bN\sum_\lambda\epsilon_\lambda I_\lambda[C]\tag{2-16}
$$

where, kp = rate of direct photolysis, g/(L s);

1

![EPA source expression](figures/math-p026-13.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p026-13)

$$
\phi  = reaction quantum yield, dimensionless;
$$

ελ = light absorption coefficient at wavelength interval λ, L/(g molπcm);

Iλ = light flux at wavelength interval λ, photons/(cm³ πs); and C = concentration of the chemical in water g/L.

Lyman [13] refers to Zeep and Cline; [14] Zepp; [15] and Mabey, Mill, and Hendry [16] for details of rate calculations in aquatic systems. In these systems, the rate constant Kp varies with the distribution of sunlight and its intensity. Time of day, season, cloud cover, and latitude all affect kp so that a reference condition must be stated; e.g., a light flux of photons per second corresponding to a cloudless yearly average at a latitude of 40°N.

Reactions may be photocatalyzed. For example, a Ti02 catalyst can be photoexcited by light at wavelengths less than 360 mm. Ollis [17] examined the degradation of halogenated hydrocarbons with this catalyst and found a rate equation of the form:

$$
\frac{1}{dC/dt}=\frac{1}{k_p}+\frac{1}{k_pK_bC}\tag{2-17}
$$

where,

![EPA source expression](figures/math-p027-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p027-08)

Kb = apparent binding constant of a reaction intermediate adsorbed on the illuminated catalyst surface, L/g chemical.

For 11 halocarbons, values of k ranged from 5.8 x 10⁻⁸ to 2.3 x 10⁻⁶ g/Lπsπg of catalyst, with most about 2.8 x 10⁻⁷ to 1.7 x 10⁻⁶ . A twelfth halocarbon had a k value of 2.3 x 10⁻⁴ . Values of kb for the 12 compounds ranged from 2 to 20 L/g.

## 2.8 HYDROLYSIS

Hydrolysis occurs when a chemical reacts with water. For organic compounds, the reaction usually replaces a functional group (X) with a hydroxyl: [18]

$$
\mathrm{RX}+\mathrm{H_2O}=\mathrm{ROH}+\mathrm{HX}\tag{2-18}
$$

Reaction rate constants may be pH-dependent; for a specific pH:

$$
k_H=k_a[\mathrm{H}^+]+k_n+k_b[\mathrm{OH}^-]\tag{2-19}
$$

where,

$$
kH = first-order hydrolysis rate constant, s^{-1} ;
$$

ka = second-order rate constant for acid-promoted hydrolysis, L/(g molπs);

$$
[H^{+} ] = hydrogen ion concentration, g \mathrm{mol}/L;
$$

kn = first-order rate constant for pH-independent neutral hydrolysis, s$^{-1}$ ;

kb = second-order rate constant for base-promoted hydrolysis, L/(g molπs); and

$$
[OH^{-} ] = hydroxyl ion concentration, g \mathrm{mol}/L.
$$

Equation (2-19) can be transformed to:

$$
k_w=[\mathrm{H}^+][\mathrm{OH}^-]\tag{2-20}
$$

4 where kw = ionization constant for water ≤ 10⁻¹ g mol [2] /L [2] .

The rate constant kH depends on system pH and on the relative values of ka, kb, and kn.

$$
k_H=k_a[\mathrm{H}^+]+k_n+\frac{k_bk_w}{[\mathrm{H}^+]}\tag{2-21}
$$

## 2.9 OXIDATION/REDUCTION

Organic compounds in aquatic systems may be oxidized by [l] oxygen (particularly as singlet oxygen, O2) or other oxidants such as hydroxyl radicals (OH) and peroxy radicals (RO2). The OH radicals tend to be very reactive, but present only in low concentrations. The RO2 radicals are less reactive than the OH radicals, but are present in greater concentrations. Singlet oxygen is highly reactive, but also selective. It has an affinity for electron-rich structures such as dienes and substituted olefins.

The oxidation rate can be calculated as:$^{l9}$

$$
\frac{\delta C}{\delta t}=C\left(k_{\mathrm{RO_2}}[\mathrm{RO_2}]+k_{\mathrm{SO}}[{}^1\mathrm{O_2}]+k_X[X]\right)\tag{2-22}
$$

where, k[R = rate constant for peroxy radicals, L/(g mol-s); O2]

$$
[RO2] = concentration of peroxy radicals, g \mathrm{mol}/L;
$$

kSO = rate constant for singlet oxygen, L/(g mol-s);

$$
[^{1} O2] = concentration of singlet oxygen, g \mathrm{mol}/L;
$$

k = rate constant for "other" oxidants, L/(g mol-s); and In anaerobic environments, reduction reactions may take place. Organochlorines are particularly affected. The reduction rate can be calculated as: [20]

δC

$$
\frac{\delta C}{\delta t}=C\sum_i k_i[R_i]\tag{2-23}
$$

ji δt

where, ki = rate constant for reductant i, L/g mol.s; and

$$
[Ri] = concentration of reductant i, g \mathrm{mol}/L.
$$

## 2.10 HYDROXYL RADICAL REACTIONS

Hydroxyl radical reactions may occur through addition of a hydroxyl radical, abstraction of a hydrogen atom, or both. In the addition, reaction molecules with high electron density portions attract electrophilic hydroxyl radicals. Hydrogen abstraction takes place when a carbon-hydrogen bond in an organic molecule is easily broken; it is controlled by electronic configuration and number of hydrogen reactions in the molecule. The rate constant for the reaction is often in the range of 6 to 60 x 108 L/(g mol-s).

A hydroxyl radical reaction rate can be calculated as:$^{2l}$

$$
\frac{\delta C}{\delta t}=Ck_{\mathrm{OH}}[\mathrm{OH}^-]\tag{2-24}
$$

where kOH = rate constant for hydrogen abstraction or hydroxyl addition, L/(g mol-s).

## 2.11 REFERENCES

1. ICF, Inc. The RCRA Risk-Cost Analysis Model Phase III Report, Appendix E. Chemical and Physical Processes Affecting Decay Rates of Chemicals in Aquatic Environments. Draft. Economic Analysis Branch, U.S. Environmental Protection Agency Office of Solid Waste. Washington, DC. 1984.

2. Reference 1, p. E-18, Equation (14).

3. Spivey, J. J., C. C. Allen, D. A. Green; J. P. Wood, and R.

L. Stallings. Preliminary Assessment of Hazardous Waste Pretreatment as an Air Pollution Control Technique. Research Triangle Institute. Research Triangle Park, NC. EPA Contract No. 68-03-3149, Task 12-5. 1984.

4. Perry, R. H., and C. H. Chilton. Chemical Engineers' Handbook, Fifth Edition. New York, McGraw-Hill. 1973.

5. Reference 1, p. E-18 - E-19.

6. Allen, C. C., D. A. Green, and J. B. White. Preliminary Assessment of Aerated Waste Treatment Systems at TSDFs--Phase I. Draft. Research Triangle Institute. Research Triangle Park, NC. EPA Contract No. 68- 03-3149, Task 54-OlF. 1985.

7. Farino, W., P. Spawn, M. Jasinski, and B. Murphy. Evaluation and Selection of Models for Estimating Air Emissions from Hazardous Waste Treatment, Storage, and Disposal Facilities. GCA/Technology. EPA 450/3-84-020. 1984.

8. Hornick, S. B. In: Land Treatment of Hazardous Waste, Parr, J. F. (ed). Noyes Data Company. Park Ridge, NJ. 1982.

9. Matter-Muller, C., W. Gujer, W. Geiger, and W. Stumm. The Prog. Wat. Tech. (Toronto) 12:299-314. IAWPR/Pergamon Press, Ltd., Great Britain. 1980.

10. Reference 8.

11. Clark, J. W., W. Viessman, Jr., and M. J. Hammer. Water Supply and Pollution Control. Scranton, PA, International Textbook Company. 1971.

12. Reference 1, p. E-16, Equation (11).

13. Lyman, W. J., et al. Research and Development of Methods for Estimating Physicochemical Properties of Organic Compounds of Environmental Concern. Phase II, Part I. NTIS AD 11875A. 1981.

14. Zepp, R. G., and D. M. Cline. Rate of Direct Photolysis in Aquatic Environment. Environ. Sci. Technol. 11(4):359-366. 1977.

15. Zepp, R. G. Quantum Yields for Reaction of Pollutants in Dilute Aqueous Solution. Environ. Sci. Technol. 12(3):327-329. 1979.

16. Mabey, W. R., T. Mill, and D. G. Hendry. Photolysis in Water. In: Laboratory Protocols for Evaluating the Fate of Organic Chemicals in Air and Water. Draft. U.S. Environmental Protection Agency. EPA Contract 68-03-2227. 1980.

17. Ollis, D. F. Contaminant Degradation in Water. ES&T.

19(6):480-484. 1985.

18. Reference 13.

19. Reference 1, p. E-12, Equation (2).

20. Reference 1, p. E-12, Equation (3).

21. Reference 1.
