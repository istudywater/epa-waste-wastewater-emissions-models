# Air Emissions Models for Waste and Wastewater

## 7.0 Land treatment

Markdown edition of Chapter 7 of the U.S. Environmental Protection Agency's *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994. Section, equation, table, and reference numbers follow the EPA report. Bracketed numerals refer to Section 7.3. Equations use LaTeX math delimiters supported by GitHub and Obsidian. See the transcription notes at the end for source discrepancies and notation changes.

[Original EPA report, starting at Chapter 7](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=240)

This chapter presents the approach used to estimate air emissions from land treatment operations. A mathematical model for diffusion in porous media with simultaneous sorption and biodegradation is presented for estimating emissions from land treatment operations. This model is also applicable to spills, excavations of contaminated soils, solid waste transfer operations, and other situations involving the diffusion of volatile organics in porous media. Analytical models to estimate the air emissions, representative values of land treatment model input parameters, and example calculations are included.

## 7.1 Narrative description of land treatment air emissions

Land treatment is one of several land disposal methods used for final disposition of hazardous wastes. At land treatment facilities, wastes are either spread onto or injected into the soil, after which they are normally tilled into the soil. Other activities likely to occur at land treatment facilities include storage of wastes in tanks or surface impoundments, loading and unloading of wastes in vacuum trucks or dump trucks, and dewatering of wastes using filtration devices. All of these activities have emission points associated with them. The following paragraphs describe analytical models used to estimate emissions from the application, tilling, and final disposition of hazardous waste at a land treatment disposal site. Emissions from other land treatment activities, such as truck loading, storage tanks, and fugitive emissions from transfer and handling operations, are estimated using procedures described in Chapter 9 of this report.

Estimating emissions from land treatment may involve one to three independent steps depending on operating practices at a land treatment site. If waste is applied from a vacuum truck to the soil surface, allowed to remain on the surface for a period of time, and then tilled into the soil, emissions are estimated in three steps: (1) during application of waste onto the soil from a vacuum truck, (2) after waste application and before tilling, and (3) after tilling the waste into the soil. If waste is applied to the soil surface and immediately tilled into the soil, emissions are estimated in only two steps: (1) during waste application, and (2) after tilling. If waste is applied by subsurface injection and immediately tilled, only one step is required to estimate emissions.

This section presents three separate analytical models that can be used to estimate air emissions from separate land treatment activities. Primary emphasis is given to the RTI land treatment model that is used to calculate emissions from waste that is mixed with the soil. This condition may exist when waste has been applied to the soil surface and has seeped into the soil or when waste has been injected beneath the soil surface or has been tilled into the soil. The RTI land treatment model is described below in Subsection 7.2.1, which includes separate discussions of the following topics:

| Subsection | Topic |
| --- | --- |
| 7.2.1.2 | Biodegradation |
| 7.2.1.4 | Effective diffusivity |
| 7.2.1.5 | Waste partitioning |
| 7.2.1.10 | Model selection rationale |

After waste is applied to the surface of the soil by spray application, it seeps into the soil. While the waste is on the surface, the concentrations at the surface can be approximated by the concentration in the waste. During this short period that the waste covers the surface of the soil, the maximum short-term emission rate is expected. For this special case, emissions are estimated as the product of an overall mass transfer coefficient, constituent concentration, and surface area of the land treatment site. The model for estimating the mass transfer coefficient from the surface to the wind was developed by McKay and Matsuga and is briefly discussed in Subsection 7.2.3.

Emissions from a waste stream as it is applied onto the soil surface from a vacuum truck, regardless of waste type, are also calculated as the product of an overall mass transfer coefficient, the surface area of the waste stream, and the concentration of a specific constituent. Preliminary calculations indicate that emissions from the spraying waste application are relatively small and can be ignored in most situations. Even so, a brief discussion of a model for estimating these emissions is presented in Subsection 7.2.2, and the model can be used if desired. Also included in this section are Subsection 7.2.4, which discusses representative values of input parameters for the analytical models, and Subsection 7.2.6, which presents example calculations using each of the three models presented.

At many existing land treatment sites, waste is applied onto the soil from a vacuum truck and is allowed to remain for about 24 hours before being tilled into the soil. Under these conditions, three separate calculations may be needed to estimate air emissions. Emissions during waste application could be estimated using the waste application model described in Subsection 7.2.2; emissions after application but before tilling would be estimated using the RTI land treatment model as described in Subsection 7.2.1 (or, if a visible oil film exists on the soil surface, the oil film surface model as presented in Subsection 7.2.3); and emissions after tilling would be estimated using the RTI land treatment model. At other existing sites, waste is injected into the soil using subsurface injection and is immediately tilled. At these sites, only one calculation is needed to estimate emissions. In this situation, the RTI land treatment model would be used.

## 7.2 Land treatment

### 7.2.1 Land treatment emission model descriptions

#### 7.2.1.1 Analytical correlations

Emissions from land treatment after waste is applied to the soil are estimated using a model developed by Clark Allen of Research Triangle Institute (the RTI model). This model assumes that emissions from the surface of the soil/waste mixture are limited by the diffusion of vapors through the pore spaces in the soil/waste mixture and further assumes that an equilibrium concentration of organic vapors exists at all times within the pore spaces. The model is based on Fick's second law of diffusion applied to a flat slab as described by Crank [1] and includes a term to estimate biological decay assuming a decay rate that is first-order with respect to waste loading in the soil.

The solution to the diffusion equation developed by Crank is for diffusion out of a slab that initially has a uniform concentration of diffusing material throughout and that has equal concentrations of diffusing material at each surface.

The general solution to the diffusion equation for those conditions, as presented by Crank, is:

$$
F=\frac{M_t}{M_0}=1-\sum_{n=0}^{\infty}\frac{8}{(2n+1)^2\pi^2}\exp\left[-\frac{D(2n+1)^2\pi^2t}{4l^2}\right]\tag{7-1}
$$

where

- $F$ is the fraction of initially applied material that has diffused out of the slab at time $t$.
- $M_t$ is the mass of material that has diffused out of the slab at time $t$.
- $M_0$ is the initial mass of material present.
- $D$ is the diffusion coefficient.
- $l$ is the distance from the center to the surface of the slab.
- $t$ is the time after initial distribution of diffusing material into the slab.

This series solution converges slowly for short times, when $Dt/l^2$ is small, as immediately after waste application or tilling. Crank presented an alternative solution for this interval. For $Dt/l^2<0.213$, the chapter uses

$$
F=\frac{M_t}{M_0}=\frac{2}{\sqrt{\pi}}\sqrt{\frac{Dt}{l^2}}\tag{7-2}
$$

Equation (7-2) approximates the Crank solution but excludes a small error function correction used by Crank.

To verify the validity of Crank's solution for short times and test the accuracy of an approximation for longer times, the short-time solution and the first term of the series solution, Equation (7-3), are compared to the first three terms of the series solution. Table 7-1 presents the results over a range of the dimensionless parameter $Dt/l^2$.

$$
F=\frac{M_t}{M_0}=1-\frac{8}{\pi^2}\exp\left(-\frac{Dt\pi^2}{4l^2}\right)\tag{7-3}
$$

Table 7-1 shows that, for values of the dimensionless parameter greater than 0.213, the first term of the series solution, Equation (7-3), can be used to estimate total emissions. The table also shows that the solution for short times, Equation (7-2), is valid for values of the dimensionless parameter below 0.213. Equations (7-2) and (7-3) give identical results for a parameter value of 0.213. This comparison indicates that sufficient accuracy can be attained under all conditions if the equation for short times is used for values of the dimensionless parameter below 0.213 and the first term of the general solution is used for values above 0.213. It is observed that the fraction of material that diffuses out of the slab is linear with respect to the square root of time up to the point where approximately 50 percent of the diffusing material is lost. [2]

**Table 7-1. Estimated fraction emitted using three equations (integrated flux from soil)**

| $Dt/l^2$ | Short-time solution, Eq. (7-2) | First series term, Eq. (7-3) | First three terms of Eq. (7-1) |
| --- | --- | --- | --- |
| 0.000 | 0.000 | 0.189 | 0.067 |
| 0.025 | 0.178 | 0.238 | 0.179 |
| 0.050 | 0.252 | 0.284 | 0.252 |
| 0.075 | 0.309 | 0.326 | 0.309 |
| 0.100 | 0.357 | 0.367 | 0.357 |
| 0.125 | 0.399 | 0.405 | 0.399 |
| 0.150 | 0.437 | 0.440 | 0.437 |
| 0.175 | 0.472 | 0.474 | 0.472 |
| 0.200 | 0.505 | 0.505 | 0.504 |
| 0.213 | 0.521 | 0.521 | 0.520 |
| 0.250 | 0.564 | 0.562 | 0.562 |
| 0.275 | 0.592 | 0.589 | 0.589 |
| 0.300 | 0.618 | 0.613 | 0.613 |
| 0.325 | 0.643 | 0.636 | 0.636 |
| 0.350 | 0.668 | 0.658 | 0.658 |
| 0.375 | 0.691 | 0.679 | 0.679 |
| 0.400 | 0.714 | 0.698 | 0.698 |
| 0.425 | 0.736 | 0.716 | 0.716 |
| 0.450 | 0.757 | 0.733 | 0.733 |
| 0.475 | 0.778 | 0.749 | 0.749 |
| 0.500 | 0.798 | 0.764 | 0.764 |
| 0.525 | 0.818 | 0.778 | 0.778 |
| 0.550 | 0.837 | 0.791 | 0.791 |
| 0.575 | 0.856 | 0.804 | 0.803 |
| 0.600 | 0.874 | 0.816 | 0.816 |
| 0.625 | 0.892 | 0.827 | 0.827 |
| 0.650 | 0.910 | 0.837 | 0.837 |
| 0.675 | 0.927 | 0.847 | 0.847 |
| 0.700 | 0.944 | 0.856 | 0.856 |
| 0.725 | 0.961 | 0.864 | 0.865 |
| 0.750 | 0.977 | 0.873 | 0.873 |
| 0.775 | 0.993 | 0.880 | 0.880 |
| 0.800 | 1.009 | 0.887 | 0.887 |
| 0.825 | 1.025 | 0.894 | 0.894 |
| 0.850 | 1.040 | 0.900 | 0.900 |
| 0.875 | 1.056 | 0.906 | 0.906 |
| 0.900 | 1.070 | 0.912 | 0.912 |
| 0.925 | 1.085 | 0.917 | 0.917 |
| 0.950 | 1.100 | 0.922 | 0.922 |
| 0.975 | 1.114 | 0.927 | 0.927 |

The conditions defined for the above solutions by Crank are analogous to diffusion of volatile organics out of a surface layer of a soil/waste mixture as happens in land treatment operations. Because of the symmetry of conditions on which the above solutions are based, an impenetrable plane could, in theory, be inserted at the midpoint of the slab without changing the solution. One-half of the slab with an impenetrable boundary layer on the bottom would represent the surface layer of soil into which waste is mixed during land treatment.

In a land treatment operation, the applied material partitions into several phases including evaporation into a vapor phase, adsorption onto soil particles, and absorption into oil and water in the soil/waste mixture. Only the vapor phase is available for diffusion out of the soil/waste mixture. Therefore, to apply the above equations to land treatment, the amount of material in the vapor phase must be known. The amount of material that partitions into the vapor phase can be estimated by calculating equilibrium conditions within the soil/waste mixture. This equilibrium is estimated by defining $K_{eq}$, the ratio of the amount of organics in the vapor phase to the total amount of organics in the soil/waste mixture. The instantaneous emission rate $E$ at time $t$ can be estimated by the following Equations (7-4) and (7-5), which are obtained by differentiating Equations (7-2) and (7-3) and adding the equilibrium coefficient $K_{eq}$ and a biodegradation factor $e^{-t/t_b}$.

$$
E=\frac{M_0}{l}\sqrt{\frac{K_{eq}D_e}{\pi t}}\,e^{-t/t_b}\qquad\text{(short times)}\tag{7-4}
$$

$$
E=M_0\frac{2K_{eq}D_e}{l^2}\exp\left(-\frac{K_{eq}D_e\pi^2t}{4l^2}\right)e^{-t/t_b}\qquad\text{(longer times)}\tag{7-5}
$$

Here $t_b$ is the biological degradation time constant and $D_e$ is the effective diffusivity, denoted by $D$ in the printed Equations (7-4) and (7-5).

The above equations account for the removal of organic material from the soil/waste mixture by both biological degradation and air emissions. In a land treatment operation, the primary objective is to dispose of organic materials by biodegradation; thus, significant quantities of waste would be expected to be depleted from the soil by biological degradation. Other mechanisms of removal such as leaching and photolysis also are possible but are not accounted for in this model because of the estimated small amount of materials lost by these processes.

#### 7.2.1.2 Biodegradation

Biodegradation at land treatment sites is generally considered to be a first-order process with respect to waste concentration in the soil up to the point where saturation is achieved. In addition to literature sources [3] that make such statements, comments on a draft of this document provided by Chevron Research Company offer further evidence of the first-order nature of biodegradation at land treatment sites [4]. A first-order decay process is defined in the literature [5] as follows.

$$
\frac{dM}{dt}=-K_bM
$$

Here $M$ is the mass of organic material in the soil and $K_b$ is the biological decay constant.

Integrating with the initial condition $M=M_0$ at $t=0$ gives

$$
\frac{dM}{M}=-K_b\,dt,\qquad \ln M=-K_bt+C_1,\qquad M=C_2e^{-K_bt}.
$$

Here $C_1$ and $C_2$ are constants of integration. Applying the initial condition gives

$$
M=M_0e^{-K_bt}.
$$

$K_b$ has units of $\mathrm{s^{-1}}$ and is the reciprocal of the biological decay time constant, $1/t_b$. The exponential in Equations (7-4) and (7-5) reduces the mass available for air emissions by the amount removed by biooxidation.

#### 7.2.1.3 Estimation of the equilibrium coefficient

Volatile constituents can partition among the vapor space, adsorbent solids, and absorbent liquids in the soil/waste mixture. On a basis of $1\,\mathrm{cm^3}$ of mixture, its gas volume is given by air porosity $\epsilon_a$. The ideal gas law gives $P\epsilon_a/(RT)$ moles of a constituent in that volume. The constituent partial pressure $P$ is usually $XP^*$, where $X$ is the constituent liquid-phase mole fraction and $P^*$ is its pure-component vapor pressure. The gas-phase amount per cubic centimeter of mixture is therefore $XP^*\epsilon_a/(RT)$.

Oil loading $L$ is the grams of oil per cubic centimeter of mixture. The total constituent moles per cubic centimeter of mixture are $XL/MW_{\mathrm{oil}}$. The equilibrium coefficient $K_{eq}$ is the ratio of gas-phase constituent moles to total constituent moles on that volume basis.

For oily waste, the resulting equation is

$$
K_{eq}=\frac{XP^*\epsilon_a/(RT)}{XL/MW_{\mathrm{oil}}}=\frac{P^*MW_{\mathrm{oil}}\epsilon_a}{RTL}.
$$

The factor $\epsilon_a$ accounts for the limited air space in the soil/waste mixture. Mole and mass ratios are interchangeable for the same constituent. Where available, concentrations measured in the pore space and in the soil/waste mixture can be used to calculate $K_{eq}$.

For aqueous wastes, estimate $K_{eq}$ using Henry's law constant $H_c$.

$$
K_{eq}=\frac{H_c\,10^6\epsilon_a}{RT\epsilon_{\mathrm{waste}}}.
$$

$\epsilon_{\mathrm{waste}}$ is the volume fraction of the soil/waste mixture occupied by waste. See the transcription note on the Henry coefficient units.

In the above equations, it is assumed that equilibrium is controlled by Raoult's law for oily wastes and by Henry's law for aqueous wastes. An aqueous waste is assumed to contain water and organic constituents that are dissolved in water. An example of an aqueous waste is a sludge containing 10 percent solids, 5 percent acetone, 1 percent methanol, 500 ppmw benzene, and the remainder water. If the waste contains oil mixed with the water, or the waste contains volatile constituents at concentrations greater than the solubility in water, it is modeled as an oily waste. It is important to specify the molecular weight of this separate organic phase for this Raoult's law calculation of $K_{eq}$.

#### 7.2.1.4 Estimation of effective diffusivity

The diffusivity of specific compounds, as reported in the literature, assumes that the diffusion occurs in free air. In a land treatment operation, diffusion of vapors out of the soil must take place within the confines of the air-filled voids within the soil. This characteristic of soil is referred to as the air porosity. The ratio of effective diffusivity of a constituent in the soil to its diffusivity in air can be described by the following equation: [6]

$$
\frac{D_e}{D_a}=\frac{\epsilon_a^{10/3}}{\epsilon_T^2}.
$$

Here $D_e$ is the effective constituent diffusivity in soil, $D_a$ is the constituent diffusivity in free air, $\epsilon_a$ is the soil air porosity, and $\epsilon_T$ is the soil total porosity.

When air porosity equals total porosity, as in dry soil, the equation reduces to

$$
\frac{D_e}{D_a}=\epsilon_a^{4/3}.
$$

Total porosity refers to the fraction of the land treatment medium that is made up of nonsoil (or nonsolid) materials, i.e., the sum of the void space, water-filled space, and space occupied by the oil in the applied waste.

Soil air porosity undergoes substantial changes over time as soil dries out and when moisture is added by rainfall or by watering. As a result, accurately accounting for soil porosity in an analytical model is difficult. The use of average or typical values of soil porosity may be the most practical approach.

#### 7.2.1.5 Waste partitioning

A large percentage of wastes that are disposed of by land treatment are refinery sludges. These wastes are mostly sludge emulsions and consist of varying fractions of water, oil, and inorganic solids, where oil represents the total organic portion of the waste including volatile compounds. A much smaller amount of land-treated wastes are dilute aqueous solutions of water and organic compounds. When wastes are applied to a land treatment area, volatile materials in the soil have the potential for partitioning into four different phases--a vapor phase, an oil phase where volatile material is dissolved in the oil, a water phase where volatile material is absorbed in the soil moisture, and a soil phase where volatile material is adsorbed by organic carbon within the soil. For oily wastes, VO compounds will preferentially dissolve in oil rather than water so that the fraction of volatile materials in the water phase is estimated to be very small. Partitioning of volatile materials into the soil phase by adsorption is a function of the amount of organic carbon in the soil. It is also estimated to account for only a small fraction of the applied organics because the surfaces in the soil are expected to contain oil from the application and tilling of waste materials that contain oil. This oil in the soil is expected to both absorb the volatile constituents and to interfere with the relatively lower adsorption rates on soil surfaces. For high molecular weight constituents present in aqueous wastes, adsorption may be more important. An equilibrium equation can be written that takes all four phases into account in the estimation of equilibrium vapor concentration in the soil. However, as presented here, the equilibrium equation in the RTI model includes only two phases. Calculations by one researcher looked at the difference in estimated emissions using two-phase partitioning of waste into an oil phase and vapor phase and using four-phase partitioning. The results of these comparisons are given in Table 7-2 and show for the conditions considered that, for soils having an organic carbon content of up to 10 percent, the estimated fraction of applied organics emitted using four-phase partitioning is only about 10 percent less than the estimated fraction emitted using two-phase partitioning. In a given situation, the amount of material adsorbed by organic carbon in the soil is relatively constant; thus, in soils with high organic carbon content, adsorption of materials in the soil may become more significant if low loading rates of oil or aqueous wastes are used. One of the products of biodegradation is organic carbon; thus, land treatment sites that have been active for an extended time may have elevated concentrations of organic carbon. Even so, with the normal oil loading used in land treatment, it is likely that a large fraction of the available adsorption sites would be occupied by the oil itself, thus limiting the effects of adsorption on emissions of the lighter constituents.

For oily sludges, $K_{eq}$ is calculated using vapor pressure and waste loading is calculated exclusive of water content. For dilute aqueous waste, partitioning is estimated to be in a water phase and a vapor phase, and the parameter $K_{eq}$ is calculated using Henry's law constant; waste loading is calculated using the total waste applied. $K_{eq}$ may be calculated from site-specific land treatment soil, vapor, and solids analyses if available. Table 7-3 summarizes the equations that make up the RTI land treatment model.

**Table 7-2. Emission estimates using two vapor–soil partition equations [7]**

| Organic carbon fraction in soil | Estimated emitted fraction, two phases | Estimated emitted fraction, four phases |
| --- | --- | --- |
| 0 | 0.622 | 0.622 |
| 0.001 | 0.622 | 0.621 |
| 0.010 | 0.622 | 0.614 |
| 0.100 | 0.622 | 0.559 |

**Table 7-3. RTI model for land treatment emissions**

| Quantity | Range or condition | Formula |
| --- | --- | --- |
| Short-time emission rate | $K_vt<0.22$ | Eq. (7-6), including gas-side resistance |
| Longer-time emission rate | $K_vt\ge0.22$ | Eq. (7-5), or its equivalent Eq. (7-8) |
| Short-time emitted fraction | $K_vt<0.22$ | Eq. (7-7), with the square root restored |
| Longer-time emitted fraction | $K_vt\ge0.22$ | Eq. (7-9) |
| Longer-time emitted fraction, small ultimate release | $F_a<0.33$ and $K_vt_b<0.22$ | Eq. (7-10) |
| Ultimate emitted fraction, higher transport-to-decay ratio | $t\to\infty$, $K_dt_b\ge0.62$ | Eq. (7-11), with the numerator coefficient rounded to $0.811$ in the table |
| Ultimate emitted fraction, lower transport-to-decay ratio | $t\to\infty$, $K_dt_b<0.62$ | Eq. (7-12) |

**Partitioning, transport, loading, and biological constants**

$$
\begin{aligned}
K_{eq,\mathrm{oily}}&=\frac{P^*MW_{\mathrm{oil}}\epsilon_a}{RTL},&
K_{eq,\mathrm{aq}}&=\frac{H_c\,10^6\epsilon_a}{RT\epsilon_{\mathrm{waste}}},\\
k_G&=4.82\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11},&
Sc_G&=\frac{\mu_a}{\rho_aD_a},\\
M_0&=LlC,&
K_v&=\frac{K_{eq}D_e}{l^2},\qquad K_d=\frac{\pi^2}{4}K_v,\\
D_e&=D_a\frac{\epsilon_a^{10/3}}{\epsilon_T^2}
\quad\text{(both porosities known)},&
d_e&=\sqrt{4A/\pi},\\
D_e&=D_a\epsilon_a^{4/3}
\quad\text{(air porosity only)},&
t_b&=\frac{4.83\times10^7}{B},\\
L_{\mathrm{oily}}&=\frac{Wf_{\mathrm{oil}}}{Al},&
L_{\mathrm{aq}}&=\frac{W}{Al}.
\end{aligned}
$$

The equilibrium equations account for the volume fractions of air and waste in the soil. The gas-side correlation returns $k_G$ in m/s when $U$ is in m/s and $d_e$ is in m. Convert $k_G$ to cm/s for Equation (7-6), as in Section 7.2.6.1.

| Variable | Definition and units | Data source |
| --- | --- | --- |
| $K_{eq}$ | Equilibrium coefficient of constituent in the soil, dimensionless | Calculated |
| $k_G$ | Gas-phase mass transfer coefficient, cm/s in the soil emission-rate equation | Calculated |
| $C$ | Constituent mass fraction in oil or, for dilute aqueous waste, in water | Definition |
| $D_a$ | Constituent diffusivity in air, cm²/s | Database |
| $D_e$ | Effective constituent diffusivity in soil, cm²/s | Calculated |
| $E$ | Constituent emission flux, g/(cm²·s) | Calculated |
| $H_c$ | Henry's law constant for the constituent. The table lists atm·cm³/mol. See the unit note. | Database |
| $l$ | Depth to which waste is mixed into soil, cm | Facility operation |
| $L$ | Oil or aqueous waste loading in soil, g/cm³ | Calculated from annual throughput |
| $M_t$ | Cumulative air emissions per soil surface area, g/cm² | Calculated |
| $M_0$ | Initial constituent loading per surface area, g/cm² | Calculated |
| $MW_{\mathrm{oil}}$ | Average molecular weight of oil, g/mol | Estimated |
| $MW$ | Constituent molecular weight, g/mol | Database |
| $P^*$ | Pure-component vapor pressure, atm | Database |
| $R$ | Ideal gas constant, 82.1 atm·cm³/(mol·K) | Literature |
| $t_b$ | Biological decay time constant, s. The printed table defines the time constant by approximately 63.2% biodegradation. | Literature or site-specific |
| $t$ | Time since waste application, s | Facility operation |
| $T$ | Temperature of vapor in soil, K | Assumed |
| $\epsilon_a$ | Fraction of soil volume occupied by air-filled voids | Estimated from literature |
| $\epsilon_T$ | Total soil porosity, dimensionless. See the transcription note on the density relationship. | Estimated |
| $\epsilon_{\mathrm{waste}}$ | Waste volume fraction in soil | Calculated |
| $B$ | Aqueous constituent biorate, mg volatile organics/(g biomass·h) | Database |
| $K_v$ | Volatilization constant, s⁻¹ | Calculated |
| $K_d$ | Modified volatilization constant, s⁻¹ | Calculated |
| $K_b$ | Biodegradation constant, s⁻¹ | Calculated |
| $F_a$ | Fraction emitted to air after a long time | Calculated |
| $F_{at}$ | Fraction emitted to air at time $t$ | Calculated |
| $f_{\mathrm{oil}}$ | Oil (organic) mass fraction of applied waste | Definition |
| $U$ | Wind speed, m/s | Estimated |
| $W$ | Total waste applied to the land treatment site, g | Definition |
| $A$ | Land treatment area to which waste is applied, cm² for loading and m² for $d_e$ | Definition |
| $Sc_G$ | Gas-phase Schmidt number | Calculated |
| $d_e$ | Effective land treatment diameter, m | Calculated |
| $\mu_a$ | Air viscosity, g/(cm·s) | Literature |
| $\rho_a$ | Air density, g/cm³ | Literature |

#### 7.2.1.6 Emissions at short times

When a sludge containing volatile organics is applied onto or tilled into the soil at a land treatment site, the maximum rate of air emissions will occur immediately after application or tilling. Volatile organics will leave the surface and enter the environment through wind currents. Although the RTI model is based on the premise that emissions from land treatment are limited by vapor diffusion through the soil, the maximum rate of air emissions immediately after application or tilling will be limited by the gas-phase mass transfer coefficient $k_G$. Within a few hours after application or tilling, the rate of air emissions from the volatile components will be substantially less than the maximum rate because the volatiles at the surface have been removed by the wind and the remaining volatiles must diffuse up through a layer of porous solids, a relatively slow process.

The land treatment model can be used for short-term emissions. The emissions from the short-term use of the land treatment model will be somewhat less than the oil-film model, although the initial rate from both of these models is equivalent. The oil film model is used to estimate maximum emission rates and the land treatment model is used to account for surface drying during short-term emission estimations. The equation for the emission rate immediately after application or tilling is:

$$
E=\frac{M_0}{l}\,\frac{e^{-t/t_b}}{\dfrac{\epsilon_a}{k_GK_{eq}}+\sqrt{\dfrac{\pi t}{D_eK_{eq}}}}\tag{7-6}
$$

The equation uses resistances in series. The soil mass transfer coefficient in Equation (7-4) is $[K_{eq}D_e/(\pi t)]^{1/2}$, giving soil resistance $[K_{eq}D_e/(\pi t)]^{-1/2}$. The resistance at the air-soil interface is $1/(K_{eq}k_G)$ before adjustment for air porosity. Because $K_{eq}$ already includes the soil air porosity factor, the consistent interface resistance is $\epsilon_a/(K_{eq}k_G)$. Summing the two resistances and substituting into Equation (7-4) gives Equation (7-6). The gas-phase mass transfer coefficient $k_G$ is calculated as described in Table 4-1 for a surface impoundment.

#### 7.2.1.7 Estimating the fraction emitted at short times

The fraction of a constituent emitted to the air after some time, t, can be estimated by integrating the equation for air emissions from time 0 to time t:

$$
F_{at}=\sqrt{\frac{K_{eq}D_e}{\pi l^2}}\int_0^t \tau^{-1/2}e^{-\tau/t_b}\,d\tau.
$$

The exponential term can be replaced by a series.

$$
e^{-t/t_b}=1-\frac{t}{t_b}+\frac12\left(\frac{t}{t_b}\right)^2-\frac16\left(\frac{t}{t_b}\right)^3+\frac1{24}\left(\frac{t}{t_b}\right)^4-\cdots.
$$

which can be substituted into the above integral, and each of the individual terms integrated. The results of these integrations are:

$$
F_{at}=2\sqrt{\frac{K_{eq}D_et}{\pi l^2}}\left[1-\frac13\frac{t}{t_b}+\frac1{10}\left(\frac{t}{t_b}\right)^2-\frac1{42}\left(\frac{t}{t_b}\right)^3+\cdots\right].
$$

This series solution converges with only a few terms for values of $t/t_b$ less than 1. The following simplification estimates the fraction emitted, or integrated emissions, at short times.

$$
F_{at}=2\sqrt{\frac{K_{eq}D_et}{\pi l^2}}\left(1-\frac{t}{3t_b}\right)\tag{7-7}
$$

The resistance to emissions presented by gas-phase mass transfer at the soil surface is only considered important for the estimation of the emission rates immediately after application or tilling. This resistance is omitted in the above equation with little loss in accuracy.

The above equation is used to predict the fraction of a constituent emitted to the air when $K_vt$ is less than 0.22.

#### 7.2.1.8 Estimating the fraction emitted for longer times

For longer times, when most of the constituent is not present in the soil, the short-term solution (Equations (7-4) and (7-7)) will overestimate air emissions. Under these conditions, Equation (7-5) can be integrated to estimate the fraction removed by volatilization. Define $K_d=K_{eq}D_e\pi^2/(4l^2)$ to simplify Equation (7-5).

$$
E=\frac{8M_0K_d}{\pi^2}\exp\left(-K_dt-t/t_b\right)\tag{7-8}
$$

Integrating from time 0 to $t$ gives

$$
F_{at}=\frac{8}{\pi^2}\left(1+\frac1{K_dt_b}\right)^{-1}\left[1-\exp\left(-K_dt-t/t_b\right)\right]+0.1878\tag{7-9}
$$

In the above equation, terms after the first ($n>0$) in the series solution are replaced by the constant 0.1878. This equation is used for estimating air emissions when $K_vt$ is greater than or equal to 0.22.

When $K_vt$ is less than 0.22, the following simplification can be used to estimate air emissions at longer times. An exponential decay factor relates the fraction emitted at time $t$ to the fraction emitted at very long times ($t\to\infty$), estimated using Equation (7-12).

$$
F_{at}=F_a\left[1-\exp\left(-K_dt-t/t_b\right)\right]\tag{7-10}
$$

Here $F_a$ is the fraction of constituent emitted at very long times ($t\to\infty$).

For very long times ($t\to\infty$), the fraction emitted can be estimated from the integrated general solution without dropping terms.

$$
F_{at}=\frac8{\pi^2}\sum_{n=0}^{\infty}\frac{1-\exp[-(2n+1)^2K_dt-t/t_b]}{(2n+1)^2+1/(t_bK_d)}.
$$

For large $t$, the exponential terms are negligibly small. For large $n$, $1/(t_bK_d)$ becomes negligibly small compared to $(2n+1)^2$. If these conditions hold for all $n>0$, the simplified equation is

$$
F_a=\frac8{\pi^2}\left(\frac{K_dt_b}{K_dt_b+1}+0.2317\right).
$$

The value 0.2317 was obtained by evaluating the first 125 terms for $n>0$ with negligibly small $1/(t_bK_d)$.

$$
\sum_{n=1}^{125}\frac1{(2n+1)^2}\approx0.2317.
$$

Combining terms and simplifying gives

$$
F_a=\frac{0.81057K_dt_b}{K_dt_b+1}+0.1878\tag{7-11}
$$

The assumptions behind Equation (7-11) do not hold for small $K_dt_b$ (below 0.62 in Table 7-3). Use the following approximation in that range.

$$
F_a=\sqrt{\frac{K_{eq}D_et_b}{l^2}}\tag{7-12}
$$

This relationship was established by evaluating multiple terms of the general solution for $F_a$ over a range of $K_v=K_{eq}D_e/l^2$ and $t_b$, then fitting Equation (7-12) for the small-$K_dt_b$ regime.

Table 7-4 presents the results of calculations of the long-term fraction emitted (i.e., $t\to\infty$) using 100 terms of the general solution and inputting several values of the dimensionless ratio $K_vt_b$, designated as $T$. This ratio is an indicator of the relative rates of volatilization and degradation. Table 7-4 also shows the results if the above approximating equations are used to calculate the long-term fraction emitted, and it shows good agreement between these results and the results obtained by the general solution.

Table 7-5 shows a comparison of the estimated emission fractions for a range of values of $K_vt$ and $t/t_b$ using the first 100 terms of the general solution and using the approximations given in Equations (7-7) and (7-9). This table shows good agreement between the approximating equations and the rigorous solution.

To calculate the amount of waste remaining in the soil at any time, it is necessary to know both the amount emitted to the air and the amount biodegraded. At very long times (i.e., $t\to\infty$), all waste is assumed to disappear from the soil. Thus, the fraction of waste emitted plus the fraction biodegraded must be equal to 1 if other mechanisms of removal are ignored. Therefore, at very long times:

$$
F_b=1-F_a\tag{7-13}
$$

Here $F_b$ is the fraction biodegraded after a long time ($t\to\infty$).

**Table 7-4. Estimated air-emission fraction at long times**

| $T=K_vt_b$ | Rigorous equation | Approximation (a) | Approximation (b) |
| --- | --- | --- | --- |
| 0.050 | 0.222 | 0.224 | 0.277 |
| 0.100 | 0.313 | 0.316 | 0.348 |
| 0.150 | 0.381 | 0.387 | 0.407 |
| 0.200 | 0.435 | 0.447 | 0.456 |
| 0.250 | 0.480 | 0.500 | 0.497 |
| 0.300 | 0.518 | 0.548 | 0.533 |
| 0.350 | 0.551 | 0.592 | 0.563 |
| 0.400 | 0.579 | 0.632 | 0.590 |
| 0.450 | 0.604 | 0.671 | 0.614 |
| 0.500 | 0.626 | 0.707 | 0.635 |
| 0.550 | 0.646 | 0.742 | 0.654 |
| 0.600 | 0.664 | 0.775 | 0.672 |
| 0.650 | 0.680 | 0.806 | 0.687 |
| 0.700 | 0.694 | 0.837 | 0.701 |
| 0.750 | 0.708 | 0.866 | 0.714 |
| 0.800 | 0.720 | 0.894 | 0.725 |
| 0.850 | 0.731 | 0.922 | 0.737 |
| 0.900 | 0.741 | 0.949 | 0.747 |
| 0.950 | 0.751 | 0.975 | 0.750 |
| 1.000 | 0.760 | 1.000 | 0.765 |
| 1.050 | 0.768 | 1.025 | 0.773 |
| 1.100 | 0.776 | 1.049 | 0.780 |
| 1.150 | 0.783 | 1.072 | 0.787 |
| 1.200 | 0.789 | 1.095 | 0.794 |
| 1.250 | 0.796 | 1.118 | 0.800 |
| 1.300 | 0.802 | 1.140 | 0.805 |
| 1.350 | 0.807 | 1.162 | 0.811 |
| 1.400 | 0.813 | 1.183 | 0.816 |
| 1.450 | 0.818 | 1.204 | 0.821 |
| 1.500 | 0.822 | 1.225 | 0.826 |
| 1.550 | 0.827 | 1.245 | 0.830 |
| 1.600 | 0.831 | 1.265 | 0.834 |
| 1.650 | 0.835 | 1.285 | 0.839 |
| 1.700 | 0.839 | 1.304 | 0.842 |
| 1.750 | 0.843 | 1.323 | 0.846 |
| 1.800 | 0.846 | 1.342 | 0.849 |
| 1.850 | 0.850 | 1.360 | 0.853 |
| 1.900 | 0.853 | 1.378 | 0.856 |
| 1.950 | 0.856 | 1.396 | 0.859 |
| 2.000 | 0.859 | 1.414 | 0.862 |

$$
\text{(a)}\quad F_a=T^{1/2},\qquad \text{(b)}\quad F_a=\frac{0.81057K_dt_b}{K_dt_b+1}+0.1878.
$$

**Table 7-5. Rigorous versus approximate estimates of emission fractions**

| $t/t_b$ | $K_vt$ | $K_vt_b$ | Rigorous fraction | Approximation (a) | Approximation (b) |
| --- | --- | --- | --- | --- | --- |
| 0.01 | 0.05 | 5.00 | 0.25 | 0.25 | 0.28 |
| 0.01 | 0.10 | 10.00 | 0.35 | 0.36 | 0.36 |
| 0.01 | 0.15 | 15.00 | 0.43 | 0.44 | 0.44 |
| 0.01 | 0.20 | 20.00 | 0.50 | 0.50 | 0.50 |
| 0.01 | 0.25 | 25.00 | 0.56 | 0.56 | 0.56 |
| 0.01 | 0.30 | 30.00 | 0.61 | 0.62 | 0.61 |
| 0.01 | 0.35 | 35.00 | 0.65 | 0.67 | 0.65 |
| 0.01 | 0.40 | 40.00 | 0.69 | 0.71 | 0.69 |
| 0.01 | 0.45 | 45.00 | 0.73 | 0.75 | 0.73 |
| 0.01 | 0.50 | 50.00 | 0.76 | 0.79 | 0.76 |
| 0.01 | 0.55 | 55.00 | 0.79 |  | 0.79 |
| 0.01 | 0.60 | 60.00 | 0.81 |  | 0.81 |
| 0.01 | 0.65 | 65.00 | 0.83 |  | 0.83 |
| 0.01 | 0.70 | 70.00 | 0.85 |  | 0.85 |
| 0.01 | 0.75 | 75.00 | 0.87 |  | 0.87 |
| 0.01 | 0.80 | 80.00 | 0.88 |  | 0.88 |
| 0.01 | 0.85 | 85.00 | 0.90 |  | 0.90 |
| 0.01 | 0.90 | 90.00 | 0.91 |  | 0.91 |
| 0.01 | 0.95 | 95.00 | 0.92 |  | 0.92 |
| 0.01 | 1.00 | 100.00 | 0.93 |  | 0.93 |
| 0.10 | 0.05 | 0.50 | 0.24 | 0.24 | 0.28 |
| 0.10 | 0.10 | 1.00 | 0.34 | 0.34 | 0.36 |
| 0.10 | 0.15 | 1.50 | 0.42 | 0.42 | 0.43 |
| 0.10 | 0.20 | 2.00 | 0.49 | 0.49 | 0.49 |
| 0.10 | 0.25 | 2.50 | 0.54 | 0.55 | 0.54 |
| 0.10 | 0.30 | 3.00 | 0.59 | 0.60 | 0.59 |
| 0.10 | 0.35 | 3.50 | 0.64 | 0.65 | 0.64 |
| 0.10 | 0.40 | 4.00 | 0.67 | 0.69 | 0.68 |
| 0.10 | 0.45 | 4.50 | 0.71 | 0.73 | 0.71 |
| 0.10 | 0.50 | 5.00 | 0.74 | 0.77 | 0.74 |
| 0.10 | 0.55 | 5.50 | 0.77 |  | 0.77 |
| 0.10 | 0.60 | 6.00 | 0.79 |  | 0.79 |
| 0.10 | 0.65 | 6.50 | 0.81 |  | 0.81 |
| 0.10 | 0.70 | 7.00 | 0.83 |  | 0.83 |
| 0.10 | 0.75 | 7.50 | 0.85 |  | 0.85 |
| 0.10 | 0.80 | 8.00 | 0.86 |  | 0.86 |
| 0.10 | 0.85 | 8.50 | 0.87 |  | 0.88 |
| 0.10 | 0.90 | 9.00 | 0.89 |  | 0.89 |
| 0.10 | 0.95 | 9.50 | 0.90 |  | 0.90 |
| 0.10 | 1.00 | 10.00 | 0.91 |  | 0.91 |
| 0.30 | 0.05 | 0.17 | 0.23 | 0.23 | 0.27 |
| 0.30 | 0.10 | 0.33 | 0.32 | 0.32 | 0.34 |
| 0.30 | 0.15 | 0.50 | 0.39 | 0.39 | 0.41 |
| 0.30 | 0.20 | 0.67 | 0.46 | 0.45 | 0.46 |
| 0.30 | 0.25 | 0.83 | 0.51 | 0.51 | 0.52 |
| 0.30 | 0.30 | 1.00 | 0.56 | 0.56 | 0.56 |
| 0.30 | 0.35 | 1.17 | 0.60 | 0.60 | 0.60 |
| 0.30 | 0.40 | 1.33 | 0.63 | 0.64 | 0.64 |
| 0.30 | 0.45 | 1.50 | 0.67 | 0.68 | 0.67 |
| 0.30 | 0.50 | 1.67 | 0.70 | 0.72 | 0.70 |
| 0.30 | 0.55 | 1.83 | 0.72 |  | 0.73 |
| 0.30 | 0.60 | 2.00 | 0.75 |  | 0.75 |
| 0.30 | 0.65 | 2.17 | 0.77 |  | 0.77 |
| 0.30 | 0.70 | 2.33 | 0.79 |  | 0.79 |
| 0.30 | 0.75 | 2.50 | 0.80 |  | 0.80 |
| 0.30 | 0.80 | 2.67 | 0.82 |  | 0.82 |
| 0.30 | 0.85 | 2.83 | 0.83 |  | 0.83 |
| 0.30 | 0.90 | 3.00 | 0.84 |  | 0.84 |
| 0.30 | 0.95 | 3.17 | 0.85 |  | 0.86 |
| 0.30 | 1.00 | 3.33 | 0.86 |  | 0.87 |
| 1.00 | 0.05 | 0.05 | 0.19 | 0.17 | 0.25 |
| 1.00 | 0.10 | 0.10 | 0.26 | 0.24 | 0.30 |
| 1.00 | 0.15 | 0.15 | 0.32 | 0.29 | 0.35 |
| 1.00 | 0.20 | 0.20 | 0.37 | 0.34 | 0.40 |
| 1.00 | 0.25 | 0.25 | 0.42 | 0.38 | 0.44 |
| 1.00 | 0.30 | 0.30 | 0.46 | 0.41 | 0.47 |
| 1.00 | 0.35 | 0.35 | 0.49 | 0.44 | 0.51 |
| 1.00 | 0.40 | 0.40 | 0.52 | 0.48 | 0.54 |
| 1.00 | 0.45 | 0.45 | 0.55 | 0.50 | 0.56 |
| 1.00 | 0.50 | 0.50 | 0.58 | 0.53 | 0.59 |
| 1.00 | 0.55 | 0.55 | 0.60 |  | 0.61 |
| 1.00 | 0.60 | 0.60 | 0.62 |  | 0.63 |
| 1.00 | 0.65 | 0.65 | 0.64 |  | 0.65 |
| 1.00 | 0.70 | 0.70 | 0.66 |  | 0.67 |
| 1.00 | 0.75 | 0.75 | 0.68 |  | 0.68 |
| 1.00 | 0.80 | 0.80 | 0.69 |  | 0.70 |
| 1.00 | 0.85 | 0.85 | 0.71 |  | 0.71 |
| 1.00 | 0.90 | 0.90 | 0.72 |  | 0.72 |
| 1.00 | 0.95 | 0.95 | 0.73 |  | 0.74 |
| 1.00 | 1.00 | 1.00 | 0.74 |  | 0.75 |

$$
\begin{aligned}
\text{(a)}\quad F_{at}&=1.128\sqrt{K_vt}\left(1-\frac{t}{3t_b}\right),\\
\text{(b)}\quad F_{at}&=\frac8{\pi^2}\left(1+\frac1{K_dt_b}\right)^{-1}\left[1-\exp(-K_dt-t/t_b)\right]+0.1878.
\end{aligned}
$$

#### 7.2.1.9 Tilling

To apply the model to a situation where the land treatment plot is retilled after the initial waste application and tilling, estimates of the amount of waste emitted to the air and the amount biodegraded are required. When retilling occurs, the amount of material remaining in the soil at the time of retilling is estimated using the following equation:

$$
F_S=(1-F^{\prime}_{at})e^{-t/t_b}\tag{7-14}
$$

Here $F_S$ is the fraction of constituent remaining in the soil and $F^{\prime}_{at}$ is the fraction emitted at time $t$ assuming no biodegradation. Estimate $F^{\prime}_{at}$ by setting $t/t_b=0$ in Equation (7-7) or (7-9), as appropriate.

After retilling, set the new $M_0$ to $F_SM_0$ and reset $t$ to zero. When waste is reapplied, total loading is the sum of the waste remaining in the soil and the newly applied waste.

$$
M_{0,\mathrm{new}}=F_SM_{0,\mathrm{prior}}+M_n\tag{7-15}
$$

Here $M_n$ is the amount of constituent newly applied per unit area. After reapplication and tilling, reset $t$ to zero.

#### 7.2.1.10 Model selection

The RTI model was selected for use in this regulatory effort after a review of three models of land treatment emissions. The models reviewed were the RTI model, the Thibodeaux-Hwang model, and a model developed by EPA's Office of Research and Development located in Ada, Oklahoma (the Ada model). The review considered three selection criteria: technical basis, representativeness, and availability of inputs. The Ada model is the most ambitious of the three in attempting to account for mechanisms of pollutant removal other than air emissions and biodegradation. However, that model requires detailed site-specific model inputs that may not be available or reasonably estimated. Because of these characteristics of the Ada model, it was not considered appropriate for use in the current effort. Both the Thibodeaux-Hwang and the RTI models have input requirements that are reasonably available, both have been compared with available measured data, and both have shown reasonable agreement with the measurements [8]. Apparently, either of these two models is satisfactory as a means of estimating emission rates at specific times for some organic compounds. However, if the Thibodeaux-Hwang model is used to estimate long-term, steady-state emissions, it would predict that all of the applied volatile organics are emitted because it does not account for biodegradation. Such a prediction would contradict data obtained from laboratory and field studies that indicate biodegradation of some organic compounds in land treatment applications [9]. The RTI model, in contrast, estimates biodegradation of individual compounds based on constituent-specific biodegradation rates. The RTI and the Thibodeaux-Hwang models predict similar emission rates for initial volatile losses in the absence of biodegradation. Thus, the results of the RTI model show varying levels of biodegradation when used to evaluate the fate of different organic compounds.

In summary, the Ada model has had limited public review, accounts for multiple waste removal mechanisms, requires numerous detailed model inputs, and has no published comparisons of estimated and measured emissions. The Thibodeaux-Hwang model has been publicly reviewed, accounts for one major waste removal mechanism (volatilization), requires reasonably available model inputs, and there are published comparisons of measured and estimated emissions. The RTI model has had limited public review, accounts for the two major waste removal mechanisms (volatilization and biodegradation), requires reasonably available model inputs, and there are published comparisons of measured and estimated emissions. The peer review, emission comparisons, and data availability are compelling reasons for using the Thibodeaux-Hwang model. However, the absence of biodegradation in that model is considered a major shortcoming because of the importance attached to this removal mechanism by industry personnel and many independent researchers. Emission comparisons and data availability for the RTI model are roughly equivalent to those of the Thibodeaux-Hwang model, and the RTI model includes terms that account for biodegradation. The RTI and the Thibodeaux models predict similar emission rates for initial volatile losses in the absence of biodegradation. Thus, the RTI model was selected for use in the standards development process.

### 7.2.2 Waste application model

At land treatment facilities that do not use subsurface injection with immediate tilling, emissions may occur during the time that waste is being applied to the soil surface and while the waste lies on the soil before it is tilled into the soil. No existing models were identified that predict emissions during application of an oily sludge to the soil surface. The approach selected for this case was to calculate an overall mass transfer coefficient of volatile material from the surface of the stream of sludge as it falls from the end of a hose to the soil surface. The mass transfer coefficients were calculated using an equation presented in Section 5.0 (Table 5-1). The constant in the equation for gas-phase resistance was increased by a factor of two in an attempt to account for an increase in mass transfer caused by the motion of the waste stream through the air. The equations for making this calculation are presented in Table 7-6 along with the definitions of the variables used and the sources of input data.

**Table 7-6. Waste application emission model**

$$
\begin{aligned}
E&=KCA,& A&=2\pi rl,\\
K&=K_{eq}k_G\quad\text{(oily sludge)},&
\frac1K&=\frac1{k_L}+\frac1{K_{eq}k_G}\quad\text{(dilute aqueous waste)},\\
K_{eq,\mathrm{aq}}&=\frac{H}{RT},&
K_{eq,\mathrm{oily}}&=\frac{P^*\rho_aMW_{\mathrm{oil}}}{P_0\rho_LMW_{\mathrm{air}}},\\
k_G&=9.64\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11},&
Sc_G&=\frac{\mu_a}{\rho_aD_a},\\
k_L&=10^{-6}+144\times10^{-4}U_*^{2.2}Sc_L^{-0.5},&
Sc_L&=\frac{\mu_L}{\rho_wD_w},\\
d_e&=\sqrt{4A/\pi},& U_*&=0.01U\sqrt{6.1+0.63U}.
\end{aligned}
$$

| Variable | Definition and units | Data source |
| --- | --- | --- |
| $E$ | Constituent emission rate, g/s | Calculated |
| $K$ | Overall mass transfer coefficient, m/s | Calculated |
| $K_{eq}$ | Equilibrium coefficient, dimensionless | Calculated |
| $H$ | Henry's law constant, atm·cm³/mol | Literature |
| $R$ | Universal gas constant, atm·cm³/(mol·K) | Literature |
| $T$ | Temperature, K | Measured |
| $k_G$ | Gas-phase mass transfer coefficient, m/s | Calculated |
| $P^*$ | Constituent vapor pressure, mm Hg | Literature |
| $P_0$ | System (atmospheric) pressure, mm Hg | Definition |
| $U$ | Wind speed, m/s | Definition |
| $Sc_G$ | Gas-side Schmidt number | Calculated |
| $Sc_L$ | Liquid-side Schmidt number | Calculated |
| $\mu_a$ | Air viscosity, g/(cm·s) | Literature |
| $\rho_w$ | Water density, g/cm³ | Literature |
| $\rho_a$ | Air density, g/cm³ | Literature |
| $\rho_L$ | Oil density, g/cm³ | Estimated |
| $D_a$ | Constituent diffusivity in air, cm²/s | Literature |
| $A$ | Surface area of cylindrical waste stream, m² | Calculated |
| $r$ | Radius of cylindrical waste stream, m | Measured |
| $l$ | Length of cylindrical waste stream, m | Measured |
| $C$ | Constituent concentration in waste, g/cm³ in the source data. Convert to g/m³ for $E=KCA$ with meter-based units. | Measured |
| $d_e$ | Effective diameter of waste stream surface area, m | Calculated |
| $MW_{\mathrm{air}}$ | Molecular weight of air, g/mol | Literature |
| $MW_{\mathrm{oil}}$ | Molecular weight of oil, g/mol | Estimated |
| $\mu_L$ | Water viscosity, g/(cm·s) | Literature |
| $D_w$ | Constituent diffusivity in water, cm²/s | Database |
| $U_*$ | Friction velocity, m/s | Calculated |
| $k_L$ | Liquid-phase mass transfer coefficient, m/s | Calculated |

### 7.2.3 Oil film model

Emissions from waste lying on the soil surface are estimated in either of two ways depending on the form of the waste as it lays on the soil surface. In typical situations where the applied waste is spread over the surface of soil, the RTI land treatment model can be used to estimate emissions. The equation for short-term emissions given above as Equations (7-4) and (7-7) would be used for this situation. If the applied waste has a visible oil film on top, emissions immediately after spreading are estimated by calculating an overall mass transfer coefficient as described in Chapter 5.0 for an oil film on a surface impoundment. The mass transfer equation was developed by McKay and Matsuga and is based on data obtained from liquid hydrocarbon spills on land and water [10]. The equations used to calculate

emissions under this situation are given in Table 7-7 along with definitions of the variables used.

**Table 7-7. Oil film surface emission model**

$$
\begin{aligned}
E&=KC_tA,& C_t&=C_0\exp(-Kt/d),\\
K&=k_GK_{eq}\quad\text{(oily sludge)},&
k_G&=4.82\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11},\\
Sc_G&=\frac{\mu_a}{\rho_aD_a},&
K_{eq}&=\frac{P^*\rho_aMW_{\mathrm{oil}}}{P_0\rho_LMW_{\mathrm{air}}},\\
d_e&=\sqrt{4A/\pi}.
\end{aligned}
$$

| Variable | Definition and units | Data source |
| --- | --- | --- |
| $E$ | Constituent emission rate, g/s | Calculated |
| $K$ | Overall mass transfer coefficient, m/s | Calculated |
| $C_t$ | Constituent concentration in oil at time $t$ | Calculated |
| $C_0$ | Initial constituent concentration in waste | Definition |
| $d$ | Oil-film thickness, m (printed as $D$ in the table) | Measured |
| $A$ | Land treatment area, m² | Measured |
| $k_G$ | Gas-phase mass transfer coefficient, m/s | Calculated |
| $U$ | Wind speed, m/s | Definition |
| $Sc_G$ | Gas-phase Schmidt number | Calculated |
| $\mu_a$ | Air viscosity, g/(cm·s) | Literature |
| $\rho_a$ | Air density, g/cm³ | Literature |
| $D_a$ | Constituent diffusivity in air, cm²/s | Literature |
| $d_e$ | Effective land treatment diameter, m | Calculated |
| $K_{eq}$ | Constituent equilibrium coefficient | Calculated |
| $P^*$ | Constituent vapor pressure, mm Hg | Literature |
| $P_0$ | Atmospheric pressure, mm Hg | Definition |
| $MW_{\mathrm{oil}}$ | Molecular weight of oil, g/mol | Definition |
| $MW_{\mathrm{air}}$ | Molecular weight of air, g/mol | Literature |
| $\rho_L$ | Oil density, g/cm³ | Estimated |
| $R$ | Universal gas constant, atm·cm³/(mol·K) | Literature |
| $T$ | Temperature, K | Measured |

### 7.2.4 Model inputs

Typical values of input parameters for the RTI model are based primarily on a data base developed by EPA [11] from site visits and contacts with State, regional, and industry sources supplemented by information from recent literature. These values were chosen as reasonably representative of average or typical practices currently used at land treatment operations. Oil loading in the soil is a model input that is calculated from several other parameters that might change independently. Varying the value of the oil loading rate, thus, has the same effect as varying any one or any combination of the other parameters. Oil loading is defined by waste throughput, the percent oil in the waste, area of the land treatment site, and the depth to which the waste is mixed in the soil (tilling depth). Typical values of oil loading are defined from median values for those parameters by which it is defined. The data base shows annual throughput varying from about 2 Mg/yr to about 400,000 Mg/yr with a median value of about 1,800 Mg/yr. The area of land treatment sites ranges from less than 1 hectare (ha) to about 250 ha with a median value of 5 ha. The data base shows tilling depth varying from 15 cm to one case of 65 cm, with most being in the range of 15 to 30 cm. The single most frequently reported tilling depth is 20 cm, which is selected as a typical value. This value is in line with values of 15 to 30 cm reported in another study [12]. The database shows oil content of the waste streams varying from about 2 to 50 percent, with a median value of about 12 percent and a mode value of 10 percent. The 10-percent figure is selected as typical.

Average molecular weight of the oil from which a particular constituent evaporates is one of the determining factors in the rate of evaporation and thus must be specified. Little data are available as guidance for selecting a value for this parameter. The distribution of constituents by molecular weight in land-treated wastes is not well known. In one field measurement study of land treatment emissions [13], a value of 282 g/mol was used as the average molecular weight of the oil. This value was based on distillation of oil from a refinery sludge and identification of the constituent corresponding to the midpoint distillation temperature (i.e., the temperature at which 50 percent of the oil was distilled). The value 282 g/g mol is selected for use. A sensitivity analysis using the RTI model shows that emissions are not highly sensitive to this parameter.

Soil air porosity and total porosity impact the effective diffusivity of a constituent in the soil. Very little soil porosity information has been identified. One study reported measured values of soil porosity in a land treatment plot as ranging from 43.3 to 65.1 percent [14], with an average value of about 50 percent. The literature values are assumed to represent air porosity. Total soil porosity would include the air porosity and the space occupied by oil and water within the soil. One field study reported measured values of both total porosity and air-filled porosity [15]. Measured values of total porosity ranged from 54.7 to 64.8 percent, with an average value of 60.7 percent. Measured values of air-filled porosity ranged from 27.4 to 46.9 percent, with an average of 37.2 percent. The value of 61 percent for total porosity is assumed to be a representative value. A value of 0.5 is used in the model as a default for air porosity.

Biorate data used in the RTI model data base (CHEMDAT8) represent measured rates in aqueous systems. In order to use the aqueous biorate data in a land treatment process, a factor was established for converting aqueous data to land treatment values using measured data for benzene. A recent publication by the American Petroleum Institute (API) reported experimentally determined values of biological decay constants for land treatment studies using two different soil types [16]. Decay constants were measured for six compounds including two compounds, benzene and toluene, that have aqueous biorates in the land treatment model data base (CHEMDAT8). For benzene, the ratio of the API data, measured in day⁻¹, and the aqueous data, measured in mg VO/(g biomass·h), was calculated as 0.00179. This value is also a close approximation of the ratio of the two data points for toluene, the other compound for which data from both sources were available. The other compounds for which data were reported by API did not have referenced aqueous data in the data base. The above calculated relationship was used to calculate equivalent aqueous data values for those compounds. Reported and calculated values of aqueous biorates and land treatment biological decay constants are presented in Table 7-8. The ratio of 0.00179 is used for all compounds to convert from aqueous biorates to decay constants that can be used in the land treatment model. The input parameter for the land treatment model is a biological decay time constant $t_b$, in seconds. The following derivation uses the aqueous biorate.

**Table 7-8. Measured and estimated biorates and decay constants for selected organic constituents**

| Constituent | Aqueous biorate, mg VO/(g biomass·h) | Calculated decay constant, day⁻¹ | Measured in Nunn soil, day⁻¹ | Measured in Kidman soil, day⁻¹ |
| --- | --- | --- | --- | --- |
| Benzene | 19.0 | 0.034 | 0.034 | 0.013 |
| Ethylbenzene | 46.4 (d) | 0.083 | 0.083 | 0.076 |
| o-Xylene | 40.8 (d) | 0.073 | 0.073 | 0.026 |
| Naphthalene | 42.5 (d) | 0.076 | 0.076 | 0.050 |
| Toluene | 73.5 | 0.132 | 0.106 | 0.119 |
| Methyl naphthalene | 24.0 (d) | 0.043 | 0.043 | 0.059 |

Measured values are from reference 17. Nunn is a clay loam. Kidman is a sandy loam. (d) Aqueous biorates calculated from API experimental data.

The biological decay time constant is the reciprocal of the biological decay constant.

$$
t_b=\frac1{K_b}\tag{7-16}
$$

Here $K_b$ is the biological decay constant. The ratio $r$ of the numerical decay constant in inverse days to the aqueous biorate $B$ is

$$
r=\frac{K_b/(\mathrm{day}^{-1})}{B},\qquad K_b=rB\,\mathrm{day}^{-1}.
$$

Substituting into Equation (7-16) gives:

$$
t_b=\frac{1}{rB}\,\mathrm{day}.
$$

To obtain a result in seconds, this equation must be multiplied by 86,400 s/day. Making this conversion and inserting the value $r=0.00179$ gives:

$$
t_b=\frac{86{,}400}{0.00179B}\,\mathrm{s}\approx\frac{4.83\times10^7}{B}\,\mathrm{s}.
$$

For situations in which petroleum wastes are landfarmed and no information is known about the nature of the volatile materials, it is possible to estimate a default biorate from the average decay constant values reported in the API investigation, 0.07 day⁻¹, which corresponds to a biorate $B$ of 40 mg/(g·h).

This value is between the values for benzene and toluene in the data base. The average value of the biological rate constant in the two soils investigated by API was not significantly different.

In summary, parameters and selected typical values for use in the RTI model are as follows:

| Parameter | Typical value |
| --- | --- |
| Annual waste throughput | 1,800 Mg |
| Land treatment area | 5 ha |
| Waste oil content | 10% |
| Average oil molecular weight | 282 g/mol |
| Soil air porosity | 0.5 |
| Soil total porosity | 0.61 |
| Tilling depth | 20 cm |
| Temperature | 25 °C |

### 7.2.5 Estimation of total volatile organic emissions

The preceding discussion has been limited to estimating emissions of a single constituent in a hazardous waste. Using the models presented here to estimate total VO emissions can be accomplished using any of several approaches. The most obvious approach, and the one that should give the most accurate results, would be to obtain a detailed analysis of the constituents in the waste being land treated. The emission equations could be used to calculate emissions of each constituent, and total emissions could be calculated by summing the emissions of individual constituents. In many cases, a detailed analysis of the applied waste may not be available, and other, less accurate methods may be needed to estimate total VO emissions. An alternative to the constituent approach could make use of a boiling curve or steam stripping test of a sample of the waste. Experimental data developed by Chevron Research Company [18] indicate that a large fraction of the constituents that boil at temperatures of 400 °F or lower will be emitted to the atmosphere and that those constituents with higher boiling points will tend to remain in the soil for a sufficient time to undergo biodegradation.

Similar results are obtained by applying the RTI land treatment model to the constituents in the CHEMDAT8 data base. If a sample of waste were subjected to a laboratory boiling test or other equivalent test at a temperature of 400 °F, the fraction of oil evaporated would approximate the fraction that potentially would be emitted to the air in a land treatment operation.

A third approach to estimating total VO emissions would again make use of the experimental results generated by Chevron Research. The test results showed that approximately 25 percent of the applied oil in the land treatment test was emitted to the air. In the absence of a detailed constituent analysis and with no boiling or steam stripping test of the waste, a crude estimate of total VO emissions could be made by assuming that emissions are equal to 25 percent of the applied oil. This approximating alternative would only apply to raw oily refinery wastes that have not undergone any pretreatment to remove VO.

### 7.2.6 Example calculations

#### 7.2.6.1 Emissions from land treatment soil

This RTI example estimates the ultimate emitted fraction, short- and long-term emission fluxes, and fractions emitted over time for benzene. The example uses 2,000 ppm by weight in the oil phase of a waste stream containing 10% oil. Inputs are

| Input | Value |
| --- | --- |
| Active area | 2.5 ha, half of the total 5 ha |
| Annual throughput | 1,800 Mg |
| Oil content | 10% by weight |
| Benzene in oil | 2,000 ppm by weight (2 mg/g oil) |
| Tilling depth | 20 cm |
| Soil air porosity | 0.5 |
| Soil total porosity | 0.61 |
| Average oil molecular weight | 282 g/mol |

**a. Calculate oil loading.** Apply Table 7-3.

$$
L=\frac{(1{,}800\times10^6\,\mathrm{g\ waste})(0.1\,\mathrm{g\ oil/g\ waste})}{(2.5\times10^8\,\mathrm{cm^2})(20\,\mathrm{cm})}=0.036\,\mathrm{g\ oil/cm^3}.
$$

**b. Identify benzene properties.**

$$
B=19.00\,\mathrm{mg\ VO/(g\ biomass\cdot h)},\quad D_a=0.088\,\mathrm{cm^2/s},\quad P^*=95.2\,\mathrm{mm\ Hg}\approx0.125\,\mathrm{atm}.
$$

**c. Calculate the equilibrium coefficient.**

$$
\begin{aligned}
K_{eq}&=\frac{P^*MW_{\mathrm{oil}}\epsilon_a}{RTL}\\
&=\frac{(0.125\,\mathrm{atm})(282\,\mathrm{g/mol})(0.5)}
{(82.05\,\mathrm{atm\,cm^3/(mol\,K)})(298\,\mathrm K)(0.036\,\mathrm{g/cm^3})}
\approx0.02002.
\end{aligned}
$$

**d. Calculate the biological degradation time constant.**

$$
t_b=\frac{4.83\times10^7}{B}=\frac{4.83\times10^7}{19}\,\mathrm{s}\approx2.54\times10^6\,\mathrm{s}.
$$

**e. Calculate effective diffusivity in the soil.**

$$
D_e=D_a\frac{\epsilon_a^{10/3}}{\epsilon_T^2}=(0.088\,\mathrm{cm^2/s})\frac{0.5^{10/3}}{0.61^2}\approx0.0235\,\mathrm{cm^2/s}.
$$

**f. Calculate the modified volatilization constant.**

$$
K_d=\frac{\pi^2K_{eq}D_e}{4l^2}=\frac{(9.87)(0.02002)(0.0235)}{4(400)}\,\mathrm{s^{-1}}\approx2.9\times10^{-6}\,\mathrm{s^{-1}}.
$$

**g. Calculate the ultimate fraction emitted.** Apply Equation (7-11).

$$
F_a\approx\frac{0.81K_dt_b}{K_dt_b+1}+0.1878\approx0.90.
$$

**h. Calculate the long-time flux after 60 h (216,000 s).**

$$
K_vt=\frac{K_{eq}D_et}{l^2}=\frac{(0.02002)(0.0235)(216{,}000)}{400}\approx0.254.
$$

Use Equation (7-5), with $M_0=LlC=(0.72\,\mathrm{g\ oil/cm^2})(2\,\mathrm{mg/g\ oil})$. The source reports the following rounded calculation.

$$
\begin{aligned}
E&=M_0\frac{2K_{eq}D_e}{l^2}\exp\left(-\frac{K_{eq}D_e\pi^2t}{4l^2}\right)\exp(-t/t_b)\\
&\approx\frac{2(0.72)(2)(0.02002)(0.0235)}{400}\,
\exp\left[-\frac{(0.02002)(0.0235)(9.87)(216{,}000)}{1600}\right]\,
\exp\left(-\frac{216{,}000}{2.54\times10^6}\right)\\
&\approx 3.38\times10^{-6}e^{-0.627}e^{-0.085}
\approx (3.38\times10^{-6})(0.491)
\approx1.7\times10^{-6}\,\mathrm{mg/(cm^2\,s)}.
\end{aligned}
$$

**i. Calculate the short-time flux after 15 min (900 s).** Wind speed is $U=4.47\,\mathrm{m/s}$, air viscosity is $\mu_a=1.81\times10^{-4}\,\mathrm{g/(cm\,s)}$, and air density is $\rho_a=1.2\times10^{-3}\,\mathrm{g/cm^3}$.

$$
\begin{aligned}
K_vt&=\frac{(0.02002)(0.0235)(900)}{400}\approx0.0010,\qquad
d_e=\sqrt{4A/\pi}\approx178\,\mathrm m,\\
Sc_G&=\frac{\mu_a}{\rho_aD_a}
=\frac{1.81\times10^{-4}}{(1.2\times10^{-3})(0.088)}\approx1.71,\\
k_G&=4.82\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11}\\
&\approx(4.82\times10^{-3})(4.47)^{0.78}(1.71)^{-0.67}(178)^{-0.11}
\approx0.0061\,\mathrm{m/s}=0.61\,\mathrm{cm/s}.
\end{aligned}
$$

Use Equation (7-6).

$$
\begin{aligned}
E&=\frac{M_0}{l}\frac{e^{-t/t_b}}{\epsilon_a/(k_GK_{eq})+\sqrt{\pi t/(D_eK_{eq})}}\\
&\approx\frac{(0.72)(2)}{20}
\frac{\exp[-900/(2.54\times10^6)]}
{0.5/(0.61\times0.02002)+\sqrt{3.14(900)/(0.0235\times0.02002)}}\\
&\approx(0.072)(0.0004)e^{-0.0004}\approx2.87\times10^{-5}\,\mathrm{mg/(cm^2\,s)}.
\end{aligned}
$$

Table 7-9 shows estimated emission rates and emission fractions for various times up to 40 days (960 hours).

**Table 7-9. Estimated emission rates and fractions emitted in the land treatment soil example**

| Time after application or tilling, h | Flux, $10^{-6}$ mg/(cm²·s) | Flux equation branch | Emitted fraction | Fraction equation branch |
| --- | --- | --- | --- | --- |
| 1 | 14.4 | Short term | 0.073 | Short term |
| 2 | 10.3 | Short term | 0.104 | Short term |
| 4 | 7.30 | Short term | 0.147 | Short term |
| 8 | 5.12 | Short term | 0.207 | Short term |
| 24 | 2.90 | Short term | 0.356 | Short term |
| 48 | 1.98 | Short term | 0.497 | Short term |
| 96 | 1.08 | Long term | 0.674 | Long term |
| 192 | 0.348 | Long term | 0.827 | Long term |
| 480 | 0.011 | Long term | 0.899 | Long term |
| 960 | 0.00004 | Long term | 0.901 | Long term |

#### 7.2.6.2 Emissions from waste application

The following example applies Table 7-6 to benzene in oily waste applied to a land treatment plot.

| Input | Value |
| --- | --- |
| Waste stream radius $r$ | 0.038 m |
| Waste stream length $l$ | 0.46 m (0.457 m in the area calculation) |
| Air viscosity $\mu_a$ | $1.81\times10^{-4}\,\mathrm{g/(cm\,s)}$ |
| Air density $\rho_a$ | $1.2\times10^{-3}\,\mathrm{g/cm^3}$ |
| Wind speed $U$ | 4.47 m/s |
| Gas constant $R$ | 82.05 atm·cm³/(K·mol) |
| Temperature $T$ | 298 K |
| Benzene concentration $C$ | 200 ppm = 200 µg/g = 0.0002 g/cm³ = 200 g/m³ at 1 g/cm³ |
| Oil density $\rho_L$ | 1 g/cm³ |
| Air molecular weight $MW_{\mathrm{air}}$ | 29 g/mol |
| Oil molecular weight $MW_{\mathrm{oil}}$ | 282 g/mol |

$$
A=2\pi rl\approx2(3.14)(0.038\,\mathrm m)(0.457\,\mathrm m)\approx0.11\,\mathrm{m^2}.
$$

**a. Calculate the equivalent diameter of the waste stream surface.**

$$
d_e=\sqrt{4A/\pi}\approx0.37\,\mathrm m.
$$

**b. Calculate the gas-phase Schmidt number.**

$$
Sc_G=\frac{\mu_a}{\rho_aD_a}=\frac{1.81\times10^{-4}}{(1.2\times10^{-3})(0.088)}\approx1.71.
$$

**c. Calculate the equilibrium coefficient.**

$$
K_{eq}=\frac{P^*\rho_aMW_{\mathrm{oil}}}{P_0\rho_LMW_{\mathrm{air}}}=\frac{(95.2)(1.2\times10^{-3})(282)}{(760)(1)(29)}\approx0.0015.
$$

**d. Calculate the gas-phase mass transfer coefficient.**

$$
\begin{aligned}
k_G&=9.64\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11}\\
&\approx(9.64\times10^{-3})(4.47)^{0.78}(1.71)^{-0.67}(0.37)^{-0.11}
\approx0.024\,\mathrm{m/s}.
\end{aligned}
$$

**e. Calculate the overall mass transfer coefficient.**

$$
K=k_GK_{eq}\approx(0.024)(0.0015)\,\mathrm{m/s}=3.6\times10^{-5}\,\mathrm{m/s}.
$$

**f. Calculate emissions from a volume of waste.** Apply Table 7-6. The calculated fall time is 0.305 s and is rounded to 0.30 s in the displayed calculation.

$$
\begin{aligned}
E&=KCA\approx(3.6\times10^{-5}\,\mathrm{m/s})(200\,\mathrm{g/m^3})(0.11\,\mathrm{m^2})
=7.92\times10^{-4}\,\mathrm{g/s},\\
m_{\mathrm{emitted}}&\approx(7.92\times10^{-4}\,\mathrm{g/s})(0.30\,\mathrm s)
=2.38\times10^{-4}\,\mathrm g,\\
V&=\pi r^2 l\approx(3.14)(0.038\,\mathrm m)^2(0.46\,\mathrm m)
\approx2{,}073\,\mathrm{cm^3}\approx0.002\,\mathrm{m^3},\\
m_{\mathrm{constituent}}&\approx(0.002\,\mathrm{m^3})(200\,\mathrm{g/m^3})=0.4\,\mathrm g.
\end{aligned}
$$

**g. Calculate the fraction of constituent emitted to air.**

$$
f=\frac{m_{\mathrm{emitted}}}{m_{\mathrm{constituent}}}\approx\frac{2.38\times10^{-4}\,\mathrm g}{0.4\,\mathrm g}\approx0.00059\quad\text{(0.06 percent)}.
$$

#### 7.2.6.3 Emissions from an oil layer on soil prior to tilling

The example applies Table 7-7 to 1-butanol in an oil layer on the soil surface of a land treatment site.

| Input | Value |
| --- | --- |
| Air viscosity $\mu_a$ | $1.81\times10^{-4}\,\mathrm{g/(cm\,s)}$ |
| Air density $\rho_a$ | $1.2\times10^{-3}\,\mathrm{g/cm^3}$ |
| Wind speed $U$ | 4.47 m/s |
| Oil molecular weight $MW_{\mathrm{oil}}$ | 282 g/mol |
| Oil density $\rho_L$ | 1 g/cm³ |
| Air molecular weight $MW_{\mathrm{air}}$ | 29 g/mol |
| Initial constituent concentration $C_0$ | 0.0002 g/cm³ = 200 g/m³ |
| Area $A$ | 25,000 m² |
| Elapsed time $t$ | 24 h = 86,400 s |
| Oil film thickness $d$ | 0.072 m |

**a. Calculate the effective diameter of the soil surface.**

$$
d_e=\sqrt{4A/\pi}=\sqrt{4(25{,}000)/\pi}\,\mathrm m\approx178\,\mathrm m.
$$

**b. Calculate the gas-phase Schmidt number.**

$$
Sc_G=\frac{\mu_a}{\rho_aD_a}=\frac{1.81\times10^{-4}}{(1.2\times10^{-3})(0.080)}\approx1.885.
$$

**c. Calculate the equilibrium coefficient.**

$$
K_{eq}=\frac{P^*\rho_aMW_{\mathrm{oil}}}{P_0\rho_LMW_{\mathrm{air}}}=\frac{(6.5)(1.2\times10^{-3})(282)}{(760)(1)(29)}\approx1.0\times10^{-4}.
$$

**d. Calculate the gas-phase mass transfer coefficient.**

$$
\begin{aligned}
k_G&=4.82\times10^{-3}U^{0.78}Sc_G^{-0.67}d_e^{-0.11}\\
&\approx(4.82\times10^{-3})(4.47)^{0.78}(1.89)^{-0.67}(178)^{-0.11}
\approx5.7\times10^{-3}\,\mathrm{m/s}.
\end{aligned}
$$

**e. Calculate the overall mass transfer coefficient.**

$$
K=k_GK_{eq}\approx(5.7\times10^{-3})(1.0\times10^{-4})\,\mathrm{m/s}=5.70\times10^{-7}\,\mathrm{m/s}.
$$

**f. Calculate the fraction emitted at time $t$.**

$$
f=1-\frac{C_t}{C_0}=1-e^{-Kt/d}\approx1-\exp\left[-\frac{(5.70\times10^{-7})(86{,}400)}{0.072}\right]\approx1-0.50=0.50.
$$

#### 7.2.6.4 Examples of the use of the land treatment model for specific cases

To illustrate how the land treatment model is used to estimate long-term and short-term emissions from various waste management options, the following case studies are presented. Each of these examples represents the land treatment of API separator sludge/DAF float, with the exception of example 5. The waste contains 10 percent organics and is applied at a rate of 2,500 Mg of waste per year. The loading, benzene concentration, and porosity are identical to the example presented in Section 7.2.6.1. The land area is 35,000 square meters.

##### Example 1

Waste is applied monthly for 9 months of the year. No waste is applied during December, January, or February because the soil is frozen or saturated with water during those months. The waste is applied from a vacuum truck by spraying onto the soil surface with a nozzle. The soil is tilled 24 hours after application and is tilled again (no waste application) after 2 weeks.

Two calculations of air emissions are required: after application and after tilling. The first time period is 1 day and the second time period is 14 days. The amount of waste applied is $2{,}520/9=280$ Mg per application. It is assumed that the oil content in the soil is 0.036 grams of oil/cm³. The amount of oil applied each application is $0.036/9=0.004$ g/cm³.

The concentration of benzene in the waste is 2,000 ppmw and the concentration of benzene added to the oil in the soil is $2{,}000/9\approx222$ ppmw each application. The land area is 3,500 square meters. After application, the liquid is assumed to seep into the soil to a depth of 5 cm, and the oil loading in the waste on the soil surface was assumed to be the same as the oil content of the soil.

To estimate the amount of air emissions between application and tilling, the following parameters are used in CHEMDAT8:

- Benzene concentration: 2,000 ppmw
- Tilling depth: 5 cm
- Calculation time: 1 day
- Loading (10% oil): 0.036 g/cm³

The fraction lost during the first day is 98 percent with 0.007 percent lost to biological decay.

The fraction lost after the first tilling is estimated by the use of the following parameters:

- Benzene concentration: 222 ppmw
- Tilling depth: 20 cm
- Calculation time: 14 days
- Loading: 0.036 g oil/cm³

The calculated fraction lost during the first tilling period is 0.89 to air emissions and 0.095 to biodegradation. This fraction is independent of the concentration of benzene and is expected to also apply to the second tilling period.

The reported monthly benzene loss to air consists of 97.8% during spreading and approximately 1.4% during the tilling periods, for a total of 99.2%. The printed tilling calculation is $100(1-0.978-0.0067)(0.89)\approx1.4$ percent.

##### Example 2

Waste is applied weekly except when the ground is saturated with water. Waste is applied from a vacuum truck, and the waste is spread over the surface of the soil. The soil is tilled on the day following the application and weekly between applications. The waste is applied monthly to the land treatment plot throughout the year.

As in example 1, two calculations of emissions are required: after application and after tilling. The first time period is 1 day and the second time period is 7 days. The amount of waste applied is $2{,}520/12=210$ Mg per application. It is assumed that the oil content in the soil is 0.036 grams of oil/cm³. The amount of oil applied each application is $0.036/12=0.003$ g/cm³. The concentration of benzene in the waste is 2,000 ppmw and the concentration of benzene added to the oil in the soil is $2{,}000/12\approx167$ ppmw each application. The land area is 3,500 square meters. After application, the liquid is assumed to seep into the soil to a depth of 5 cm, and the oil loading in the waste on the soil surface was assumed to be the same as the oil content of the soil.

To estimate the amount of air emissions between application and tilling, the following parameters are used in CHEMDAT8:

- Benzene concentration: 2,000 ppmw
- Tilling depth: 5 cm
- Calculation time: 1 day
- Loading (10% oil): 0.036 g/cm³

The fraction lost during the first day is 98 percent with 0.007 percent lost to biological decay.

The fraction lost after the first tilling is estimated by the use of the following parameters:

- Benzene concentration: 167 ppmw
- Tilling depth: 20 cm
- Calculation time: 7 days
- Loading: 0.036 g oil/cm³

The calculated fraction lost during the first tilling period is 0.80 to air emissions and 0.083 to biodegradation. This fraction is independent of the concentration of benzene and is expected to also apply to the second tilling period.

The fraction of benzene lost to air over four tilling periods is approximately

$$
0.805+0.0995(0.805)+0.805(0.0995)^2+0.805(0.0995)^3\approx0.89.
$$

The reported monthly benzene loss to air consists of 97.8% during spreading and approximately 1.4% during the tilling periods, for a total of 99.2%. The printed tilling calculation is $100(1-0.978-0.0067)(0.89)\approx1.4$ percent.

##### Example 3

The waste is dewatered prior to land treatment. The parameters are the same as those used in example 1, except the waste is dewatered and the filter cake is land-treated. The oil content of the filter cake is 20 percent. The waste is applied from a dump truck and is spread by a bulldozer. The waste is tilled into the soil on the day following spreading. It is assumed that the dewatering process removes 60 percent of the oil from the waste.

As in the preceding examples, two calculations of air emissions are required: after spreading and after tilling. The first time period is 1 day and the second time period is 14 days. The amount of waste applied is $2{,}520/9=280$ Mg per application. It is assumed that the oil content in the soil is 0.036 grams of oil/cm³. The amount of oil applied each application is $0.036/9=0.004$ g/cm³. The concentration of benzene in the waste is 2,000 ppmw and the concentration of benzene added to the oil in the soil is $2{,}000/9\approx222$ ppmw each application. The land area is 3,500 square meters. After application, the liquid is assumed to be retained in the waste, and the oil loading in the waste on the soil surface is assumed to be the same as the oil content of the waste.

To estimate the amount of air emissions between application and tilling, the following parameters are used in CHEMDAT8:

- Benzene concentration: 2,000 ppmw
- Tilling depth: 2 cm
- Calculation time: 1 day
- Loading (20% oil): 0.2 g/cm³

The fraction lost during the first day is 98 percent with 0.006 percent lost to biological decay.

The fraction lost after the first tilling is estimated by the use of the following parameters:

- Benzene concentration: 222 ppmw
- Tilling depth: 20 cm
- Calculation time: 14 days
- Loading: 0.036 g oil/cm³

The calculated fraction lost during the first tilling period is 0.89 to air emissions and 0.095 to biodegradation. This fraction is independent of the concentration of benzene and is expected to also apply to the second tilling period.

The reported benzene loss to air is 98.3% during spreading and approximately 1.2% during the tilling periods, for a total of 99.5%. The printed tilling calculation is $100(1-0.983-0.006)(0.89)$ percent. Air emissions on the basis of untreated waste depend on oil recovery in dewatering and on emissions from the dewatering process.

##### Example 4

The waste is tilled as it is applied to the soil. The tilling depth is 20 cm. The period between tillings is 3 days. Waste is applied monthly.

Only one calculation of air emissions is required: after tilling. The amount of waste applied is $2{,}520/12=210$ Mg per application. It is assumed that the oil content in the soil is 0.036 grams of oil/cm³. The amount of oil applied each application is $0.036/12=0.003$ g/cm³. The concentration of benzene in the waste is 2,000 ppmw, and the concentration of benzene added to the oil in the soil is $2{,}000/12\approx167$ ppmw each application. The land area is 3,500 square meters.

The fraction lost after the first tilling is estimated by the use of the following parameters:

- Benzene concentration: 167 ppmw
- Tilling depth: 20 cm
- Calculation time: 3 days
- Loading: 0.036 g oil/cm³

The calculated fraction lost during the first tilling period is 0.60 to air emissions and 0.055 to biodegradation. This fraction is independent of the concentration of benzene and is expected to also apply to the following tilling periods.

Air loss during the first tilling period is 60%, with $100-60-5.5=34.5$ percent remaining. Air loss during the second tilling period is $0.60(34.5)=20.7$ percent of the starting mass, leaving a fraction $(0.345)^2\approx0.119$. remaining. The total loss of benzene for the month is 92 percent.

##### Example 5

Waste is applied monthly for 9 months of the year. No waste is applied during December, January, or February because the soil is frozen or saturated with water during those months. The waste is applied from a vacuum truck by spraying onto the soil surface with a nozzle. The soil is tilled 24 hours after application and is tilled again (no waste application) after 2 weeks. The waste is aqueous containing 10 percent organics and 2,000 ppmw benzene. The waste contains 10 percent solids by weight.

Two calculations of air emissions are required: after application and after tilling. The first time period is 1 day and the second time period is 14 days. The amount of waste applied is $2{,}520/9=280$ Mg per application. It is assumed that the water content in the soil is 0.10 grams/cm³. The concentration of benzene in the waste is 2,000 ppmw and the concentration of benzene added to the water in the soil is 300 ppmw each application. The land area is 3,500 square meters. After application, the liquid is assumed to seep into the soil to a depth of 5 cm, and the water loading in the waste on the soil surface was assumed to be the same as the water content of the soil.

To estimate the amount of air emissions between application and tilling, the following parameters are used in CHEMDAT8:

- Benzene concentration: 300 ppmw
- Tilling depth: 5 cm
- Calculation time: 1 day
- Loading (10% waste): 0.10 g/cm³

The fraction lost to air emissions during the first day is 99.8 percent with less than 0.01 percent lost to biological decay.

### 7.2.7 Assumptions and sensitivity analyses

The RTI model incorporates the following assumptions to simplify development and use of the model:

- Volatilization and biodegradation are the predominant waste removal mechanisms (i.e., other mechanisms can be ignored).
- Waste is mixed uniformly within a surface layer of the soil.
- Waste does not flow as a liquid within the soil.
- The adsorption isotherm of a constituent is linear within the application surface layer and does not change with time.
- No bulk flow of gas is induced within the soil.
- The rate of biological decay/chemical reaction is a first-order process.
- The diffusion coefficient does not vary with either concentration or time.
- The concentration of a constituent in the gas phase at the surface of the soil is much lower than the concentration of that constituent in the gas phase within the soil.
- There is no diffusion of waste into the soil beneath the zone of incorporation.
- Liquid-vapor equilibrium is established at all times within the soil.

The RTI model was evaluated for sensitivity to each of the input parameters. In the analysis, each input parameter was varied over the entire range of reasonable values. The effect on emissions of parameter variations was noted, and the parameters showing the highest sensitivity were identified.

Individual constituent properties were found to have the most significant impact on land treatment emissions. These properties include vapor pressure, diffusivity in air, and biodegradation rate. The more volatile compounds are mostly emitted to the atmosphere unless a volatile compound also has a high biodegradation rate or low diffusivity. Compounds with low vapor pressures tend also to have lower diffusivities; thus, even if such compounds also have moderate or low biorates, they are mostly biodegraded rather than emitted to the air.

Operating and field parameters also have an impact on emissions but to a lesser extent than compound properties. Tilling depth, soil porosity, and waste loading all have an impact on air emissions, with the largest impact on the more volatile compounds. Tilling depth can have a substantial impact on air emissions of volatile compounds, especially if a compound also has a relatively high biorate. As tilling depth increases, materials remain in the soil for a longer time and thus have a greater chance of being biodegraded.

Waste loading can be varied in two ways: by increasing the concentration of a compound in the waste or by increasing the amount of material applied to the soil per unit area. If the concentration of a compound is changed, air emissions change in direct proportion to the change in concentration (i.e., the fraction of the compound that is emitted to the air remains constant). If total waste loading is changed, air emissions change in the same direction as the change in loading but not in direct proportion (i.e., the fraction emitted is lower for higher loading rates). These results assume that a treatment site is not overloaded to the point where biodegradation ceases to be a first-order process.

Average molecular weight of the oil has an effect on air emissions, but the magnitude of the effect is less than that of the other parameters studied. As average molecular weight goes up, the fraction emitted for a specific constituent increases; the fraction emitted decreases if the average molecular weight is reduced.

## 7.3 References

1. Crank, J. The Mathematics of Diffusion. London, Oxford University Press. 1970. p. 45-47.

2. Crank, J. Diffusion in Polymers. New York, Academic Press. 1968. p. 16.

3. Huddleston, R. L., C. A. Bleckman, and J. R. Wolfe. Land Treatment Biological Decay Processes. In: Land Treatment, a Hazardous Waste Management Alternative. Water Resources Symposium Number Thirteen. Austin, The University of Texas at Austin. 1985. p. 44.

4. Letter and attachment from Klett, R. J., Chevron Corporation, to Wyatt, Susan R., U.S. Environmental Protection Agency, July 8, 1987, p. 1-2. Comments on Draft Emission Models Report.

5. Levenspiel, O., Chemical Reaction Engineering. John Wiley and Sons, Inc., New York, New York. May 1967. p. 47.

6. Millington, R. J, and J. P. Quirk. Permeability of Porous Solids. Trans. Faraday Society. 57:1200-1207. 1961.

7. Letter and attachments from Sonenville, G. F., Chevron Research Company, to Thorneloe, S. A., U.S. EPA. May 22, 1986. p. 19. Comments on preliminary draft BID for land treatment.

8. GCA Corporation. Air Emissions from Land Treatment-- Emissions Data and Model Review. Draft Technical Note. Prepared for U.S. Environmental Protection Agency. Research Triangle Park, NC. September 1985. Chapter 4.

9. Radiation Technologies, Inc. Treatability Data in Support of a Treatment Zone Model for Petroleum Refining Land Treatment Facilities. Prepared for American Petroleum Institute. Washington, DC. March 1986. p. 154.

10. McKay, Donald, and Ronald S. Matsuga. Evaporation Rates of Liquid Hydrocarbon Spills on Land and Water. The Canadian Journal of Chemical Engineering. 51:434-439. August 1973.

11. Memorandum from Thorneloe, S., EPA/OAQPS, to Durham, J., EPA/OAQPS, January 31, 1986. Land treatment data base.

12. Environmental Research and Technology. Land Treatment Practices in the Petroleum Industry. Prepared for American Petroleum Institute. Washington, DC. June 1983. p. 1-2.

13. Radian Corporation. Field Assessment of Air Emissions and Their Control at a Refinery Land Treatment Facility. Volume I. Prepared for U.S. Environmental Protection Agency. Cincinnati, OH. September 1986. p. 154 and 179.

14. Reference 13, p. 43.

15. Utah Water Research Laboratory. Evaluation of Volatilization of Hazardous Constituents at Hazardous Waste Land Treatment Sites. For U.S. Environmental Protection Agency, Office of Research and Development, Ada, Oklahoma. Undated, p. 55.

16. American Petroleum Institute. Land Treatability of Appendix VIII Constituents Present in Petroleum Refinery Waste: Laboratory and Modeling Studies. API Publication No. 4455. American Petroleum Institute, Washington, DC. April 1987. P. 3-10 and 3-12.

17. Reference 16.

18. Ricciardelli, A. J., et al. 1986. Landfarm Simulator Program. Summary Report. Chevron Corporation, Richmond, California. July 1987. p. 18-24.

## Transcription notes
- The original layout places Equation (7-2) over the sentence explaining the omitted error-function correction. A second overlap affects the intermediate integrated series in Section 7.2.1.7. Both equations and their surrounding prose have been separated. Equation (7-2) and Table 7-1 establish the short-time parameter as $Dt/l^2$. The preceding source sentence drops its exponent. The clipped transition to Equation (7-12) is completed using Table 7-3's $K_dt_b<0.62$ criterion.
- Table 7-3 omits the square-root exponent in its short-time cumulative fraction. This edition points to the form in Equation (7-7), consistent with Table 7-5. The gas-side transfer formula uses $d_e$ for effective diameter and $D_e$ for diffusivity. Some source formulas use $D$ for porous diffusivity, $D_a$ or $D_g$ for air density, and $D_L$ for oil density. Densities are written with $\rho$ here. The oil film table's thickness $D$ is written as $d$, following its example.
- The $10^6$ factor in the printed soil–aqueous partition equation is appropriate if $H_c$ is in atm·m³/mol and $R$ is in atm·cm³/(mol·K). Table 7-3 labels $H_c$ in atm·cm³/mol, which already includes that conversion. With a Henry pressure-over-molar-concentration coefficient $H_{pc}$ in atm·cm³/mol, use $K_{eq}=H_{pc}\epsilon_a/(RT\epsilon_{\mathrm{waste}})$. Check the dataset's units before applying the factor.
- Table 7-3 equates total porosity to dry bulk density divided by particle density. That ratio is the solids volume fraction. On a consistent dry basis the porosity relation is $\epsilon_T=1-\rho_{\mathrm{bulk,dry}}/\rho_{\mathrm{particle}}$. The text definition in Section 7.2.1.4 describes the nonsolid fraction.
- Numerical tables retain the printed values. Worked examples retain the reported outputs and rounded intermediate values. The original contains numerical inconsistencies. The specific-case introduction gives 2,500 Mg/year and 35,000 m², while the individual examples use 2,520 Mg/year and 3,500 m². Cases 1–3 also report biological losses in percent but use different decimal fractions in their monthly totals. Case 3's printed tilling calculation evaluates to approximately 0.98%, while the text reports 1.2%.
