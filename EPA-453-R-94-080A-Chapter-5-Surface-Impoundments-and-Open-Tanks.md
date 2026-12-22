# 5.0 Surface impoundments and open tanks

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=118) · [Transcription issues](TRANSCRIPTION-ISSUES.md#chapter-5)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

This section discusses the approach used to estimate air emissions from surface impoundments and open top tanks. The emission models are described, model facilities are defined, and example calculations are presented.

## 5.1 NARRATIVE DESCRIPTION OF EMISSIONS AND MODEL UNITS

Emissions from surface impoundments and open tanks originate from the uncovered liquid surface that is exposed to the air. The model used to estimate emissions from the liquid surface is based on an overall mass transfer coefficient that incorporates two resistances to mass transfer in series--the liquid-phase resistance and the gas-phase resistance. Numerous correlations are available to estimate the individual mass transfer coeffi-cients (or resistances), and they depend upon the compound's properties and the system's parameters. The recommended correlations and their applicability are described in subsequent sections. The emission estimating procedure also incorporates a flow model that describes the method of operation. For flowthrough systems, the impoundment's or tank's contents may be completely mixed, plug flow, or somewhere in between with varying degrees of backmixing or axial dispersion. Biologically active impoundments and aeration tanks can be designed for either completely mixed or plug flow, and both types of flow models are discussed for these types of systems. For disposal impoundments, the contents are assumed to be well mixed, and the bulk concentration is expressed as a function of time. An expression for biodegradation is incorporated for those units specifically designed for biodegradation, such as treatment impoundments or wastewater treatment tanks. For these units, the relative rates of air emissions and biodegradation are determined to assess the predicted extent of each mechanism.

The general approach that is used to estimate emissions compares the relative rates of air emissions, biodegradation, and removal with the effluent. Several different types of model units are presented and include mass transfer to the air from quiescent, mechanically aerated, diffused-air, and oil-film liquid surfaces. The other major difference among the types of model units is the type of flow model that is used. For flow-through systems, the degree of mixing can range from complete mixing to plug flow (no mixing), and both cases are presented. For disposal units with no flow out, emissions are a function of time, and average emissions are estimated for some specified time since disposal. The major difference in the emission equations is the liquid-phase concentration that is used for the driving force for mass transfer to the air. The simplest case is represented by well-mixed systems in which the driving force is represented by C , the L liquid-phase concentration in the bulk liquid, which is also equal to the effluent concentration. Relative removal rates can be com-pared for this well-mixed case from a simple material balance.

For plug flow, integration is required because the driving force for mass transfer changes as the liquid flows through the system. This concentration is a function of location or time (which are equivalent in plug flow) and is expressed as C t (denoting a dependence on time). The effluent from a plug flow system is denoted as C . For disposal impoundments, the driving-e force concentration changes with time and is also denoted as C ;

t however, there is no effluent from a disposal impoundment. The integration required for plug flow is from t = 0, when the material first enters the unit, to t = residence time, when the material leaves the unit. For disposal units, the integration is from t = 0, when the material is first placed in the unit, to t = time since disposal, which must be specified to estimate average emissions. The integrated forms of these emission equa-tions are very similar.

The well-mixed flow model is recommended and is the model used in the computer program accompanying this report. This flow model is more generally applicable than plug flow, the calculations are more straightforward, and the two types give similar results. The only exception is a flowthrough impoundment with an oil film surface, which uses the plug flow model because the oil film inhibits mixing. Both models yield an estimate of air emissions, biodegradation, and the quantity leaving with the effluent. It is important to recognize that the quantity leaving with the effluent may also eventually contribute to air emissions, especially for treatment units in series or for discharges to streams or publicly owned treatment works.

Equations are presented for estimating the various removal rates, and example calculations for different types of impoundments are also provided. Example calculations are not presented separately for open tanks because the procedure is analogous to that used for impoundments. In general, open tanks will have different input parameters that will account for differences in emission rates compared to impoundments. For example, the liquid surface area for open tanks will be less, and the fetch-to-depth (F/D) ratio will be much lower for tanks. If the open tank has a wind barrier to reduce the wind velocity, the reduced wind velocity can be used in the mass transfer correlations. In addition, the modeling approach accounts for the shorter retention times in tanks (on the order of hours) compared to impoundments (on the order of days). For open tanks, the mass transfer correlation of Springer is recommended for windspeeds less than 3.25 m/s, and the correlation of MacKay and Yeun is recommended for windspeeds greater than 3.25 m/s. Both are discussed in the following section.

## 5.2 QUIESCENT SURFACES WITH FLOW

### 5.2.1 Emission Model Equations

The primary focus on emissions from impoundments and wastewater treatment tanks is on aqueous solutions contaminated with organics because aqueous waste is the most common waste type handled in these facilities. For aqueous systems, the basic relationship describing mass transfer of a volatile constituent from the open liquid surface to the air is:

$$
E = KAC_{L}\tag{5-1}
$$

[Verify equation (5-1)](TRANSCRIPTION-ISSUES.md#eq-5-1-p121)

where, E = air emissions from the liquid surface, g/s;

$$
K = overall mass transfer coefficient, m/s;
$$

A = liquid surface area, m² ; and C = concentration of constituent in the liquid phase, L g/m³ .

The overall mass transfer coefficient (K) is estimated from a two-phase resistance model that is based on the liquid-phase mass transfer coefficient (k in m/s), the gas-phase mass transfer L coefficient (k in m/s), and Henry's law constant in the form of a G partition coefficient (Keq). The two resistances act in series and the overall resistance is expressed as:

$$
\frac{1}{K} = \frac{1}{k_{L}} + \frac{1}{k_{G} Keq}\tag{5-2}
$$

[Verify equation (5-2)](TRANSCRIPTION-ISSUES.md#eq-5-2-p121)

where,

$$
K = overall mass transfer coefficient, m/s;
$$

$$
k_{L} = liquid-phase mass transfer coefficient, m/s;
$$

$$
k_{G} = gas-phase mass transfer coefficient, m/s; and
$$

$$
Keq = equilibrium constant or partition coefficient,
$$

concentration in gas phase/concentration in liquid phase where both concentrations are in the same units.

Henry's law constant (H in atm·m³ /g mol) is estimated for the constituents of interest by dividing the constituent's vapor pressure (in atmospheres) by its solubility in water (in g mol/m³ ). The equilibrium constant is estimated by:

$$
Keq = H/RT\tag{5-3}
$$

[Verify equation (5-3)](TRANSCRIPTION-ISSUES.md#eq-5-3-p122)

where,

$$
H = Henry's law constant, \mathrm{atm}\cdot m^{3} /g \mathrm{mol};
$$

-

![EPA source expression](figures/math-p122-09.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p122-09)

$$
T = temperature, K.
$$

For a standard temperature of 25 °C, the expression for Keq reduces to:

$$
Keq = 40.9 x H\tag{5-4}
$$

[Verify equation (5-4)](TRANSCRIPTION-ISSUES.md#eq-5-4-p122)

The units associated with Keq in Equation (5-4) are the ratio of gas-phase to liquid-phase concentrations and require that both be expressed in the same units of mass/volume.

Several mathematical models have been developed to estimate the individual liquid- and gas-phase mass transfer coefficients. The models are based on different systems, constituents, and sometimes different theoretical considerations. Many of these models yield similar results. The procedures used in this section to estimate the individual mass transfer coefficients rely primarily on existing mass transfer correlations that are believed to be generally applicable.

The liquid-phase mass transfer coefficient (k ) has been L shown to be a function of the constituent's diffusivity in water, ,2 windspeed, and liquid depth. [1] Work performed at the University of Arkansas by Springer et al. [3] confirmed these effects and resulted in the correlations given in Table 5-1. Springer used simulation studies in a wind tunnel water tank of a constant fetch (2.4 m) and variable depth (4.7 cm to 1.2 m). Fetch is defined as the linear distance across the liquid surface in the direction of the wind flow, and the F/D ratio is defined as the fetch divided by the depth of the impoundment. Ethyl ether was used as the volatile component in the desorption experiments, in which the wind velocity and F/D ratio were varied. Springer's results shown in Table 5-1 yield three different correlations for k that depend L upon the combination of windspeed and F/D ratio of interest. Springer's model implies that k is constant for windspeeds of 0 L to 3.25 m/s. Although Springer examined only the mass transfer of ethyl ether, his results are extrapolated to other compounds by the ratio of the compound's and ether's diffusivities in water to the 2/3 power. The windspeed in Springer's correlation is defined as the windspeed 10 m above the liquid surface. For practical application of his correlation, typically reported values of windspeed are used. Springer's model does not include the case in which the F/D ratio is less than 14 and the windspeed is greater than 3.25 m/s. For this specific case, k was estimated from L ,8 MacKay and Yeun's correlation shown in Table 5-1. [7] MacKay and Yeun [9] did not address the effect of depth; however, their correlation is based on data from 11 organic compounds in a well-mixed system, the compounds represent a broad range of Henry's law constants, and their general correlation is applicable for the case described above that is not covered by Springer's correlation.

The gas-phase coefficient (k ) was estimated from the G correlation of MacKay and Matasugu as shown in Table 5-1. [10] This correlation was developed from experiments on the evaporation of isopropyl benzene, gasoline, and water into air. These researchers verified that previous work, which assumed that the wind velocity profile follows a power law, could be used to quantify the rate of evaporation from a smooth liquid surface. The result was a correlation that expressed k as a function of G windspeed and the fetch or effective diameter of the liquid surface.

The individual mass transfer coefficients estimated from the correlations in Table 5-1 are used in Equation (5-2) to estimate

**TABLE 5-1. EQUATIONS FOR CALCULATING INDIVIDUAL MASS TRANSFER COEFFICIENTS FOR VOLATILIZATION OF ORGANIC SOLUTES FROM QUIESCENT SURFACE IMPOUNDMENTS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-1-p124)

| Entry |
| --- |
| Liquid phase |
| Springer et al. [4] (for all cases except F/D3.25 m/s): |
| 2/3 |
| D |
| - w * |
| k [6] [*] [*] = 2.78 x 10 * * (0 < U10 < 3.25 |
| L D |
| * ether$^{*}$* (All F/D ratios) |
| 2/3 |
| D |
| - - * w * |
| k [9] [7] = [2.605 x 10 (F/D) + 1.277 x 10 ] U [2] * * |
| L [*] 10 *D |
| ether$^{*}$* |
| (U10 >3.25) (m/s) (14 < F/D <51.2) |
| 2/3 |
| D (U >3.25) (m/s) |
| - * w * 10 |
| k [7] = 2.611 x 10 U [2] * * |
| L 10 *D * (F/D>51.2) |
| ether |
| where, |
| U = windspeed at 10 m above the liquid surface, m/s; |
| 10 |
| D = diffusivity of constituent in water, cm² /s; |
| w |
| D = diffusivity of ether in water, cm² /s; and |
| ether |
| F/D = fetch-to-depth ratio (fetch is the linear distance |
| across the impoundment). |
| Gas phase |
| MacKay and Matasugu (in Hwang [5] ): |
| -3 0.78 -0.67 -0.11 |
| k = 4.82 x 10 U Sc d (m/s) |
| G G e |
| where, |
| U = windspeed, m/s; |
| µ |
| G |
| Sc = Schmidt number on gas side = ; |
| G ρ D |
| G a |
| µ = viscosity of air, g/cm·s; |
| G |

(continued)

**TABLE 5-1 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-1-p125)

| Column 1 | Column 2 |
| --- | --- |
| ρ |  |
|  | G = density of air, g/cm³ ; |
| D a | = diffusivity of constituent in air, cm² /s; |
|  | 0.5 |
|  | A |
| d | [*4] [*] [*] [*] = effective diameter of impoundment = * * , m; and |
| e | π |
| Liquid phase | A = area of impoundment, m² . |
| MacKay and Yeun [6] (for F/D 3.25 m/s): |  |
|  | - - * -0.5 * |
| k | [6] [4] = 1.0 x 10 + 34.1 x 10 U Sc (U >0.3) (m/s) |
| L | L |
|  | - - * .2 -0.5 * |
| k | [6] [4] [2] = 1.0 x 10 + 144 x 10 U Sc (U < 0.3) (m/s) |
| L where, | L |
| * | .5 |
| U | = friction velocity (m/s) = 0.01 U (6.1 + 0.63 U )$^{0}$ ; |
|  | 10 10 |
| U 10 | = windspeed at 10 m above the liquid surface, m/s; |
|  | µ |
|  | L |
| Sc | = Schmidt number on liquid side = ; |
| L | ρ Dw |
|  | L |
| µ L | = viscosity of water, g/cm·s; |
| ρ L | = density of water, g/cm³ ; and |
| D w | = diffusivity of constituent in water, cm² /s. |

the overall mass transfer coefficient. The equilibrium constant for a constituent dissolved in water at 25 °C is estimated from Equation (5-4). However, an estimate of the concentration in the liquid phase (C ) is needed in Equation (5-1) to estimate L emissions.

The concentration C in Equation (5-1) is the driving force L for mass transfer. For an impoundment that is instantly filled with waste, the driving force (C ) is the initial concentration L in the waste. However, this concentration will decrease with time as the constituent is lost to the air, which suggests that emissions may also decrease with time (assuming constant K and A). For flowthrough systems, the concentration may be cyclical if the loading of the process is cyclical. Continuous flowthrough systems may attain some equilibrium concentration.

The flow model assumed for quiescent impoundments and tanks with no biodegradation is that the contents of the system are well mixed and that the bulk concentration (driving force) in the system is equal to the effluent concentration, C . A material L balance around this system yields:

$$
QC_{i} = KAC_{L} + QC_{L}\tag{5-5}
$$

[Verify equation (5-5)](TRANSCRIPTION-ISSUES.md#eq-5-5-p126)

or

$$
C_{L} = QC_{i} /(KA+Q)\tag{5-6}
$$

[Verify equation (5-6)](TRANSCRIPTION-ISSUES.md#eq-5-6-p126)

where,

$$
Q = volumetric flow rate, m^{3} /s;
$$

C = initial concentration in the waste, g/m³ ; i = equilibrium or bulk concentration in the C L impoundment, g/m³ ;

$$
K = overall mass transfer coefficient, m/s; and
$$

A = liquid surface area, m² .

The well-mixed assumption is made for the sake of simplicity and assumes that bulk convection and wind-induced eddies combine to mix the basin contents. Axial dispersion in the flow direction is also possible, and some systems may be designed specifically for plug flow (e.g., some biological treatment tanks). An assumption of plug flow instead of well-mixed flow would yield slightly higher estimates of emissions; however, the difference is small. Calculations presented by Thibodeaux for an aerated basin that was well-mixed or had plug flow showed that the plug-flow assumption yielded estimates that were higher by 11 percent for acetaldehyde, 5 percent for acetone, and 0 percent for phenol. [11]

The approach described to estimate emissions from quiescent impoundments with no biodegradation includes the following steps:

1. Estimate the individual mass transfer coefficients from Table 5-1.

2. Estimate the equilibrium constant from Equation (5-3).

3. Estimate the overall mass transfer coefficient from Equation (5-2).

4. Estimate the liquid-phase concentration from Equation (5-6).

5. Estimate emissions from Equation (5-1). The major assumptions associated with this procedure are:

- The two-resistance model and the correlations for the individual mass transfer coefficients are applicable to the system of interest.

- The impoundment's contents are well mixed.

- There is no significant removal by biodegradation, seepage, adsorption, or other forms of degradation.

- The waste material of interest is aqueous waste with no separate organic phase.

- The estimate of Henry's law constant (equilibrium partitioning between the vapor and liquid) is reasonably accurate.

The recommended procedure for quiescent impoundments is to assume that the liquid is well mixed. This assumption is used in the computer model accompanying this report and is illustrated in the example calculations. However, impoundments and tanks with quiescent surfaces can also be designed for plug flow with the use of baffles or other design techniques to reduce the extent of backmixing. In a plug-flow system, the rate of air emissions at any point in the system changes as the material flows through the system. There is no uniform liquid concentration within the plug-flow unit as there was in the well-mixed system, and the lowest concentration occurs in the effluent (i.e., there is no backmixing of the effluent with the influent). For plug flow, the rate of disappearance of a compound by air emissions is given by:

$$
-\frac{\delta(C_tV)}{\delta t}=KAC_t\tag{5-7}
$$

where, C = concentration after the plug has traveled t seconds; t

![EPA source expression](figures/math-p128-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p128-19)

$$
V = volume, m^{3} ;
$$

and with the other symbols as previously defined.

Rearranging Equation (5-7) yields:

$$
\frac{\delta C_t}{C_t}=-\frac{KA}{V}\,\delta t\tag{5-8}
$$

Integrating Equation (5-8) from C = C at t = 0 to C = C at t i t L t = V/Q (one residence time) gives:

$$
\frac{C_L}{C_i}=\exp\left(-\frac{KA}{Q}\right)\tag{5-9}
$$

where C = effluent concentration, g/m³ ,and with the other L symbols as previously defined.

The residence time, τ in seconds, equals V/Q and V = AD (area times depth); consequently, A/Q = τ/D. Substituting into Equation (5-9) yields an equivalent expression:

$$
\frac{C_L}{C_i}=1-\left(-\frac{K\tau}{D}\right)\tag{5-10}
$$

The ratio C /C represents the fraction removed with the L i effluent; therefore, 1 - C /C represents the fraction that is L i emitted (f ) from the plug-flow system:

air

$$
f_{\mathrm{air}}=1-\frac{C_L}{C_i}=1-\exp\left(-\frac{K\tau}{D}\right)\tag{5-11}
$$

The average emission rate is calculated from:

$$
E = f_{air} Q C_{i}\tag{5-12}
$$

[Verify equation (5-12)](TRANSCRIPTION-ISSUES.md#eq-5-12-p129)

where,

$$
E = emissions, g/s;
$$

f = fraction emitted from Equation (5-11); air

$$
Q = flow rate, m^{3} /s; and
$$

$$
C_{i} = influent concentration, g/m^{3} .
$$

### 5.2.2 Model Plant Parameters for Quiescent Impoundments

A model facility was developed for quiescent impoundments to illustrate the emission estimating procedure. A 1981 survey compiled by Westat [12] showed that the median surface area for storage impoundments was approximately 1,500 m² and that the median depth was 1.8 m. Detention times ranged from 1 to 550 days, with over half of the values at 46 days or less. For this example, a detention time of 20 days was chosen. The area and depth yield a total volume of 2,700 m³ , and the detention time of 20 days yields a flow rate of 1.6 L/s (0.0016 m³ /s).

Meteorological conditions are also needed as input parameters for the emission models. For this emission estimate, a standard temperature of 25 °C and a windspeed of 4.47 m/s (10 mi/h) were used. Benzene was chosen as an example constituent at a concentration of 10 g/m³ (10 ppm) to estimate emissions from the model facility. The properties of benzene - [3] that are used include Henry's law constant (5.5 x 10 atm·m³ /g mol), diffusivity in air (0.088 cm² /s), and diffusivity - [6] in water (9.8 x 10 cm² /s). Table 5-2 lists the input parameters for the estimate of emissions given in Section 5.2.3.

### 5.2.3 Example Calculation for Storage Impoundments

This section presents a step-by-step example calculation for emissions from storage impoundments. The equations described in Section 5.2.1 are used with the model unit parameters given in Section 5.2.2 to estimate emissions from an aqueous waste containing 10 g/m³ of benzene. a. Calculate liquid-phase mass transfer coefficient, k . Use L Springer's model (see Table 5-1):

0.5 0.5 Area ,500

![EPA source expression](figures/math-p130-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p130-22)

3.7

$$
F/D = Effective diameter/depth = \frac{43.7}{1.8} = 24.3 .
$$

$$
Windspeed = 4.47 m/s (U_{10} \ge  3.25 m/s)
$$

![EPA source expression](figures/math-p130-29.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p130-29)

- - 2 * w *

![EPA source expression](figures/math-p130-33.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p130-33)

where,

$$
U_{10} = windspee_{-}d = 4.47 m/s
$$

![EPA source expression](figures/math-p130-40.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p130-40)

![EPA source expression](figures/math-p130-43.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p130-43)

$$
F/D = 24.3.
$$

**TABLE 5-2. INPUT PARAMETERS--STORAGE IMPOUNDMENT**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-2-p131)

| Column 1 | Column 2 |
| --- | --- |
| Area | 1,500 m² |
| Depth | 1.8 m |
| Volume | 2,700 m³ |
| Retention time | 20 days |
| Flow | 0.00156 m³ /s |
| Temperature | 25 °C |
| Windspeed | 4.47 m/s |
| Constituent | Benzene in water |
| Influent concentration | 10 g/m³ |
| Henry's law constant | $5.5\times10^{-3}$ atm·m³/mol |
| Diffusivity in air (benzene) | 0.088 cm²/s |
| Diffusivity in water (benzene) | $9.8\times10^{-6}$ cm²/s |
| Diffusivity in water (ether) | $8.5\times10^{-6}$ cm²/s |
| Viscosity of air | $1.81\times10^{-4}$ g/(cm·s) |
| Density of air | $1.2\times10^{-3}$ g/cm³ |

Then,

$$
\begin{aligned}
k_L &= [2.605\times10^{-9}(24.3)+1.277\times10^{-7}](4.47)^2
      \left(\frac{9.8\times10^{-6}}{8.5\times10^{-6}}\right)^{0.67}\\
    &= [2.605\times10^{-9}(24.3)+1.277\times10^{-7}](4.47)^2(1.1)\\
    &=4.2\times10^{-6}\,\mathrm{m/s}.
\end{aligned}
$$

**b. Calculate the gas-phase mass transfer coefficient $k_G$.** Use the Mackay and Matsugu correlation in Table 5-1.

$$
k_G=4.82\times10^{-3} U^{0.78} Sc_G^{-0.67}d_e^{-0.11}\qquad(\mathrm{m/s})
$$

where,

$$
U = windspeed, 4.47 m/s
$$

Schmidt No. viscosity of gas

![EPA source expression](figures/math-p132-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p132-23)

G for gas (gas density)(diffusivity of i in gas)

$$
Gas = air
$$

-

$$
Viscosity (air) = 1.81 x 10^{-4} g/\mathrm{cm}\cdot s
$$

-

$$
Density (air) = 1.2 x 10^{-3} g/\mathrm{cm}^{3}
$$

Diffusivity (benzene in air) = 0.088 cm² /s -4 1.81 x 10 g/cm·s

![EPA source expression](figures/math-p132-33.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p132-33)

[3] (1.2 x 10 g/cm³ ) (0.088 cm² /s)

$$
d_{e} = effective diameter = 43.7 m .
$$

Then, -3 0.78 -0.67 -0.11

![EPA source expression](figures/math-p132-40.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p132-40)

![EPA source expression](figures/math-p132-43.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p132-43)

c. Calculate overall mass transfer coefficient (K) from Equation (5-2):

1 1 1

$$
\frac{1}{K} = \frac{1}{K_{L}} + \frac{1}{K_{eq} k_{G}}
$$

where - H 5.5 x 10³ m³ ·atm/mol

![EPA source expression](figures/math-p132-52.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p132-52)

(8.21 x 10⁵ )( ) (298 K) mol·K Then, 1

![EPA source expression](figures/math-p133-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p133-03)

K [6] 4.2 x 10 [3] (0.225)(7.1 x 10 ) -

$$
K = 4.2 x 10^{-6} m/s .
$$

d. Estimate emissions for a well-mixed system:

QC = KC A + QC (from material balance of Equation (5-5)) i o o QC i

$$
C_{o} = \frac{QC_{i}}{KA + Q}
$$

$$
Retention time = 480 h
$$

$$
Volume = 2,700 m^{3}
$$

Where,

*2,700 m³ * * 1 h * 3

![EPA source expression](figures/math-p133-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p133-19)

$$
C_{i} = 10 g/m^{3} ;_{-} and
$$

![EPA source expression](figures/math-p133-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p133-24)

(0.00156 m³ /s)(10 g/m³ ) 3

![EPA source expression](figures/math-p133-26.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p133-26)

[6] (4.2 x 10 m/s)(1,500 m² ) + (0.00156 m³ /s)

$$
A = 1,500 m^{2} .
$$

Air emissions = KC A (Equation 5-2) o -

$$
= (4.2 x 10^{-6} m^{o}/s)(1.98 g/m^{3} )(1,500 m^{2} ) = 0.012 g/s
$$

$$
= 3.8 Mg/\mathrm{yr} .
$$

e. Estimate emissions for a plug-flow system:

$$
f_{air} = 1 - \exp  (-K\tau /D) (Equation 5-11)
$$

-

$$
K = 4.2 x 10^{-6} m/s (Step c)
$$

$$
\tau  = 480 h = 1.73 x 10^{6} s
$$

$$
D = 1.8 m
$$

-

$$
f_{air} = 1 - \exp  (-4.2 x 10^{-6} m/s\cdot 1.73 x 10^{6} s/1.8 m) = 0.98
$$

$$
E = f_{air} Q C_{o} (Equation 5-12)
$$

$$
f_{air} = 0.98;
$$

$$
Q = 0.00156 m^{3} /s; and
$$

![EPA source expression](figures/math-p134-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p134-06)

$$
E = (0.98)(0.00156 m^{3} /s)(10 g/m^{3} )
$$

$$
E = 0.015 g/s = 0.47 Mg/\mathrm{yr}.
$$

## 5.3 BIODEGRADATION

This section identifies some of the major design features of biological treatment processes, such as activated sludge units and impoundments designed for biodegradation. Mathematical models for biodegradation are also presented and incorporated into predictive fate models.

### 5.3.1 Description of Biological Active Systems

The activated sludge process is an aerobic biological treatment in which the pollutants are degraded by microorganisms suspended uniformly in the reaction tank. Oxygen is introduced by mechanical means, and the microorganisms are maintained by recycling the activated sludge that is formed. In most units, the sludge is removed by settling in a separate unit, a portion of the sludge is recycled, and a small portion is wasted (removed from the system) on a continuous basis. Oxidation or stabiliza-tion impoundments and aerated impoundments are used to treat entire plant wastes as well as to polish the effluent from other treatment processes. Solids usually settle out in the impoundment or are removed in a separate vessel. Generally, the solids are not recycled; however, if the solids are returned, the process is the same as a modified activated sludge process. [13]

Typical design parameters for an activated sludge process are given in Table 5-3. Two of the most commonly used parameters are the food-to-microorganism (F/M) ratio and residence time. The F/M ratio describes the organic loading on the biological system and is calculated as the weight of BOD (biochemical 5 14

**TABLE 5-3. DESIGN PARAMETERS FOR ACTIVATED SLUDGE PROCESSES**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-3-p135)

| Process | kg BOD/kg biomass·day | a F/M, Loading, kg BOD/m³ ·day | b MLSS, g/L | Retention time, h |
| --- | --- | --- | --- | --- |
| c |  |  |  |  |
| Conventional d | 0.2-0.4 | 0.3-0.6 | 1.5-3.0 | 4-8 |
| CSTR | 0.2-0.6 | 0.8-2.0 | 3.0-6.0 | 3-5 |
|  |  |  | e | e |
| Contact | 0.2-0.6 | 1.0-1.2 | 1.0-3.0 | 0.5-1 |
|  |  |  | f | f |
| Stabilization |  |  | 4.0-10 | 3-6 |
| Extended aeration0.05-0.15 |  | 0.1-0.4 | 3.0-6.0 | 18-36 |
| O systems 2 | 0.25-1.0 | 1.6-3.3 | 6.0-8.0 | 1-3 |

a F/M = Food to microorganism ratio. b MLSS = Mixed liquor suspended solids. c Plug flow design. d CSTR = Continuous stirred-tank reactor. e Contact unit. f Solids stabilization unit.

oxygen demand from a 5-day test) that enters the system in a 24-hour period divided by the total weight of biological solids in the system. The biological solids may be roughly estimated from the mixed liquor suspended solids (MLSS) if substantial quantities of inorganics (such as silt) are not present. If inorganic solids are present, the biological solids may be better approximated by the mixed liquor volatile suspended solids (MLVSS). [15] For municipal wastewater systems, the volatile solids comprise about 60 to 80 percent of the total suspended solids in the sludge; consequently, in the absence of a direct measurement of MLVSS, the biological solids in municipal wastewater can be estimated as 60 to 80 percent of the total suspended solids. [16]

Conventional plants, which use an activated sludge process that has long and narrow basins designed to approach plug flow, operate with an F/M ratio of 0.2 to 0.4, but values as low as 0.05 are not unusual. High F/M values indicate a high loading, as from a sudden influx of organics or the loss of biological solids, and will lead to a deterioration in effluent quality. [17]

Aeration tanks are usually constructed of reinforced concrete, are open to the atmosphere, and are usually rectangular in shape. Treatment plants may consist of several tanks, operated in series or parallel. Some of the largest treatment plants may contain 30 to 40 tanks arranged in several groups or batteries. [18]

Typical parameters associated with biologically active impoundments are given in Table 5-4. The loading parameter is expressed in terms of area or volume, and typical retention times in aerated impoundments range from 7 to 20 days. The level of suspended solids in these impoundments is over an order of magnitude less than the level in activated sludge processes. Although the parameters in Table 5-4 are listed as "typical," large variations exist among real facilities, and at a single ,20

**TABLE 5-4. IMPOUNDMENTS DESIGNED FOR BIODEGRADATION [19]**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-4-p137)

| Entry |
| --- |
| Typical daily |
| loading, Retention Typical Suspended |
| Type Application kg BOD /m³ ·day time, day depth,m solids, g/L |
| 5 |
| a |
| Facultative Raw municipal wastewater 0.0011 - 0.0034 25-180 1.2-2.5 0.11-0.40 |
| Effluent from primary |
| treatment, trickling |
| filters, aerated ponds, |
| or anaerobic ponds |
| Aerated Industrial wastes 0.008 - 0.32 7-20 2-6 0.26-0.30 |
| Overloaded facultative |
| ponds |
| Situations where limited |
| land area is available |
| b |
| Aerobic Generally used to treat 0.021 - 0.043 10-40 0.3-0.45 0.14-0.34 |
| effluent from other |
| processes, produces |
| effluent low in soluble |
| BOD and high in algae |
| sol$^{5}$ids |
| Anaerobic Industrial wastes 0.16 - 0.80 20-50 2.5-5 0.08-0.16 |

a Based on a typical depth of 2 m. b Based on a typical depth of 0.4 m.

5-20 facility the values may change with time. For example, a study conducted over 12 months at an aerobic impoundment used to treat municipal wastewater reported suspended solids levels of 0.02 to 0.1 g/L and volatile suspended solids of 0.01 to 0.06 g/L. [21] Another study of eight quiescent impoundments at four different sites with confirmed biological activity estimated active biomass concentrations from the rate of oxygen consumption that ranged from 0.0014 to 0.22 g/L with an average of 0.057 g/L. [22] The biomass concentration is an important parameter in estimating biodegradation rates. The best value to use for a specific site is a direct measurement such as volatile suspended solids for the system of interest. In the absence of site-specific data, a number may be chosen from the ranges for suspended solids given in Tables 5-3 and 5-4. Alternatively, typical or default values for biomass concentration given in Table 5-5 may be used.

a

**TABLE 5-5. TYPICAL OR DEFAULT VALUES FOR BIOMASS CONCENTRATION**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-5-p138)

| Unit | Biomass concentration, g/L |
| --- | --- |
|  | b |
| Quiescent impoundments | 0.05 |
|  | c |
| Aerated impoundments | 0.25 |
|  | d |
| Activated sludge units | 4.0 |

a These values are recommended for use in the emission equa-tions when site-specific data are not available. b Based on the range (0.0014 to 0.22) and average (0.057) from actual impoundments as discussed in the text. c From the data in Table 4-4 for aerated impoundments. Assumes biomass is approximated by the suspended solids level. Range is typically 0.05 to 0.30. d Midrange value from Table 4-3 for CSTR based on mixed liquor suspended solids.

The major mechanisms of organic removal in biologically active systems include biodegradation, volatilization, removal with the effluent, and removal by adsorption on the waste sludge. A study by Petrasek et al. of purgeable volatile organics in a pilot-scale wastewater treatment system showed that less than 0.4 percent (generally less than 0.1 percent) of the volatiles were found in the waste-activated sludge. [23] Bishop, in a study of municipal wastewater treatment, concluded that only a modest amount of purgeable toxics were transferred to the sludge. [24] Hannah et al. [25] found that the concentrations of volatile organics in sludges from pilot-scale systems were generally comparable to or less than the corresponding concen-trations in the process effluent. This indicated that volatile organics do not have a high affinity for wastewater solids and do not concentrate in the sludges. Kincannon and Stover found that 0 to 1 percent of three compounds (1,2-dichloroethane, phenol, and 1,2-dichlorobenzene) was adsorbed on the sludge. [26] Melcer, in a review of biological removal studies, concluded that polycyclic aromatic hydrocarbons, pyrene, anthracene, fluoranthene, and chrysene were the most commonly occurring priority pollutants found in sludges. [27] These studies suggest that the compounds most likely to be emitted to the air (volatiles) do not concentrate on sludges; however, some of the relatively nonvolatile organics may be adsorbed. Consequently, the modeling approach presented in this section assumes that the removal of volatile organics with the waste sludge is not significant. The major removal mechanisms that are considered include volatilization, biodegradation, and removal with the effluent.

### 5.3.2 Rate of Biodegradation

Numerous models have been proposed for the removal of organic compounds by biodegradation and include design equations for activated sludge systems and stabilization or ,29 oxidation impoundments. [28] There is general agreement in the literature that, for high organic loadings relative to biomass, the biodegradation rate is zero-order with respect to concentration (i.e., the rate is independent of organic concentration). For lower residual levels, the rate becomes first order with respect to concentration or follows ,31,32 Monod-type kinetics. [30] The Monod-type biodegradation rate equation can be written as follows:

$$
r_B=\frac{VK_{\max}b_i C}{K_s+C_L}\tag{5-13}
$$

where,

$$
r_{B} = biodegradation rate, g/s;
$$

$$
V = volume, m^{3} ;
$$

$$
b_{i} = biomass concentration, g/m^{3} ;
$$

$$
K_{max} = maximum rate constant, g/s-g biomass;
$$

$$
C_{L} = component concentration, g/m^{3} ; and
$$

$$
K_{s} = half saturation constant, g/m^{3} .
$$

The Monod model was originally developed to describe microbial growth rates for a single microbial population based upon a single, rate-limiting substrate. A yield coefficient was subsequently employed to determine the utilization rate of that substrate. For convenience of use, the biodegradation rate model given in Equation (5-13) has been written directly for component disappearance in terms of overall biomass concentration. It is assumed that Equation (5-13) applies to each organic constituent in the waste (although the rate constants will be different for each constituent), and that the biodegradation of any one constituent is independent of the concentrations of other constituents. Subsequent references to the Monod or the Monod-type model in this report refer specifically to Equation (5-13). The significant features of this model are:

1. At high concentrations (specifically, C >> K ), C s dominates the denominator and can, therefore, be eliminated from Equation (5-13). The biodegradation rate is then independent of (i.e., zero order with respect to) the component concentration.

2. At low concentrations (C < K , and the s biodegradation rate becomes directly proportional (i.e., first order with respect) to the component concentration. The apparent first-order rate constant is: K = K /K .

1 max s Theoretical Monod curves for several different compounds are presented in Figure 5-1 to illustrate these features.

A literature review was conducted to determine appropriate rate constants for the Monod model. References that served as primary sources of biodegradation rate data included: Pitter, [33] Kincannon et al., [34] Petrasek et al., [35] and Hannah et al. [36] Data obtained from each reference included rate constants as reported, influent concentrations, effluent concentrations, biomass concentration, retention time (RT), and fraction of the amount of component removed by biodegradation (F ). Using this information and field data B collected during specially designed biodegradation rate studies, Coburn et al. developed a base of component-specific biological removal rates that contains nearly 500 entries and removal data for 90 different organic constituents. [37]

![Figure 5-1. Theoretical relationship between concentration](figures/figure-5-1-p142.png)

**Figure 5-1. Theoretical relationship between concentration**

and biodegradation rates normalized by the amount of biomass as predicted using the Monod model for phenol, benzene, and chloroform.

Appendix C contains a listing of the Monod parameters for 88 compounds. Some of these 88 compounds do not have a listing for both Monod parameters. The values of the Monod parameters presented in Appendix C were selected primarily from the Coburn data base. The following paragraphs describe how these biorates were derived.

For most compounds, there were inadequate biodegradation rate data to determine the Monod rate constants using traditional methods (e.g., Lineweaver-Burke plot). However, when reported, values for K were generally between 1 and 10 s mg/L for a variety of different compounds. Thus, the Monod constant, K , was calculated from organic removal data when max high concentrations (C > 10 mg/L) were employed by assuming L strict zero-order kinetics as follows:

$$
K_{\max}=\frac{F_B(C_i-C_L)}{(RT)b_i}\tag{5-14}
$$

where, F = the fraction of component removal attributed B to biodegradation;

$$
C_{o} = inlet concentration, g/m^{3} ;
$$

![EPA source expression](figures/math-p143-26.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p143-26)

$$
(RT) = residence time, s.
$$

Note that, with zero-order kinetics, Equation (5-14) applies to both continuous, well-mixed systems and to plug-flow and batch systems.

The half-saturation constant K was estimated (knowing s K ) from the apparent first-order rate constants when low max concentrations were present (specifically, K = K /K ).

s max 1 The equation used to calculate the apparent first-order rate, K , depends on the type of experimental system that was 1 employed. For continuous, well-mixed systems, K was 1 calculated as follows:

$$
K_1=\frac{F_B(C_i-C_L)}{(RT)b_iC_L}\tag{5-15}
$$

For batch systems and for continuous, plug-flow systems, the equation used to calculate K was:

1

$$
K_1=\frac{F_B\ln(C_o/C_L)}{(RT)b_i}\tag{5-16}
$$

Using this approach, rate constants for specific compounds in the biodegradation rate data base were determined. These rate constants are provided in Appendix C, Table C-2. Upon evaluating the biodegradation rate data from several different laboratory and field studies, it is recognized that biodegradation rates can vary widely from site to site. Therefore, the following priority schedule is provided as guidance in determining the appropriate biodegradation rate constants to be employed in the emission models:

- Use site-specific biodegradation rate data in experiments controlled for air emissions where available.

- Use the rate constants suggested in Appendix C, Table C-2, as available.

- Estimate the biodegradation rate constants using the following methodology:

-- Approximate Kma from available data for Kma for x x compounds of similar structure and/or functional groups; and

-- Approximate K either by using the [1] correlation:

$$
K_1=3.75\times10^{-8}K_{ow}^{0.38}\tag{5-17}
$$

where Kow = octanol-water partitioning coefficient,or by using the default (average) value for K1, which is:

$$
K1 = 1 L/h/g (2.78 x 10^{-7} m^{3} /s/g), and then calculate
$$

$$
Ks as: Ks = Kmax/K1.
$$

The correlation provided in Equation (5-17) was developed based upon the assumption that biodegradation was primarily an intracellular phenomenon. As such, the first-order biodegradation rate can be limited either by the rate of the internal reaction or by the rate of diffusion of the chemical through the cell membrane and into the cell. If the internal component concentrations are assumed to be proportional to the concentration of components absorbed onto the cell membranes, then, regardless of what limits the first-order biodegradation rate, the limiting first-order biodegradation rate will be directly proportional to the concentration of constituent absorbed onto the membrane. Because the octanol-water parti-tioning coefficient has been used to correlate the absorption ,39 partitioning of organic chemicals onto biomass, [38] it follows that the octanol-water partitioning coefficient may also be used to correlate the limiting first-order biorate constant since the observed biorate is based on bulk liquid concentrations. To that end, the limiting first-order rate constants for a variety of compounds were plotted versus their corresponding octanol-water partitioning coefficient. The results, presented in Figure 5.2, indicate a fair correlation between the octanol-water partitioning coefficients and the limiting first-order rate constants for most compounds. The primary discrepancies are for ionizable or polar compounds.

The simple correlation with K should be used with caution.

ow Figure 5-2 indicates a range of 25, with most of the data scattered between a line five times the correlation and another line one-fifth of the correlation. Some compounds may biologically react slowly. For those compounds, the K ow correlation would significantly overpredict the biorate.

Activated sludge biorates are published in the literature and can be a useful data source. Published biorates can be useful if the biorate accounts for volatilization, if the waste treatment system is the same as the system used for the published biorates, and if the waste and operational parameters are similar to the system as used for the published biorates. The biorate is expected to be a strong function of several system variables. The recommended priority schedule for the selection of biorates reflects procedures that are based on an average biorate for many different systems. It is possible that the literature biorate may not accurately reflect the performance of specific systems, and the error could possibly be greater than some of the simple correlations presented in the priority schedule.

Assuming continuous, steady-state operation for a system that is well-mixed, a mass balance on the system can be written as follows:

$$
QC_i=QC_L+\frac{VK_{\max}b_iC_L}{K_s+C_L}+K_{\mathrm{other}}VC_L\tag{5-18}
$$

where,

$$
Q = flow rate, m^{3} /s;
$$

Kot = sum of apparent first-order rate constants for her competing mechanisms, 1/s; and the other symbols are as previously defined. Note that Equation (5-18) was written in a general fashion so that, if desired, the rate of removal via adsorption onto

![Figure 5.2. Correlation of Octanol-water Partition Coefficient](figures/figure-5-2-p147.png)

**Figure 5.2. Correlation of Octanol-water Partition Coefficient**

and the first order biorate constant.

biomass solids can be included. For most volatile organics, however, the adsorption pathway is negligible so that K is other dominated by the volatilization rate. Consequently,

$$
K_{\mathrm{other}}=\frac{KA}{V}\tag{5-19}
$$

where,

$$
K = overall mass transfer coefficient, m/s; and
$$

$$
A = area, m^{2} .
$$

To determine the fraction of the organic compound emitted or biodegraded using the Monod model, one first has to solve for the effluent concentration. The effluent concentration can be determined by rearranging Equation (5-18) as follows:

$$
K^\prime C_L^2+\left[K_SK^\prime+(V/Q)K_{\max}b_i-C_i\right]C_L-K_SC_i=0\tag{5-20}
$$

where

$$
K' = (K_{other} )(V/Q) + 1, dimensionless.
$$

Equation (5-20) is easily solved using the quadratic formula as follows:

$$
C_L=\frac{-b+\sqrt{b^2-4ac}}{2a}\tag{5-21}
$$

where, a = K' = (K )(V/Q) + 1;

other

$$
b = K_{s} K' + (V/Q)K_{max} b_{i} - C_{i} ; and
$$

$$
c = -K_{s} C_{i} .
$$

The plus sign is selected in Equation (5-21) to ensure positive effluent concentrations. Note that, because all of the rate constants and concentrations must have positive values, the constant, c, must be negative so that the quadratic equation always has real, positive roots.

Once the effluent concentration is calculated, the fraction of the component feed emitted to the air (f ) is:

air

$$
f_{\mathrm{air}}=\frac{KAC_L}{QC_i}\tag{5-22}
$$

Emissions (E, g/s) are calculated from:

$$
E = f_{air} QC_{i} .\tag{5-23}
$$

[Verify equation (5-23)](TRANSCRIPTION-ISSUES.md#eq-5-23-p149)

Similarly, the fraction of the component feed biodegraded (f ) bio is:

$$
f_{\mathrm{bio}}=\frac{VK_{\max}b_iC_L}{(K_s+C_L)QC_i}\tag{5-24}
$$

If the biological system is operated with plug flow, the treated wastewater does not mix with the influent. The biodegradation rate and air emission rate change as the treatment progresses toward completion. For plug flow, the rate of disappearance of a compound by biodegradation and air emissions is given by:

-d C (V) VK b C

$$
-\frac{d(C_t V)}{dt}=\frac{VK_{\max}b_i C_t}{K_S+C_t}+KAC\tag{5-25}
$$

where,

$$
C_{t} = concentration at time = t; and
$$

$$
t = time, s.
$$

and with the other symbols as previously defined. Due to the nonlinear nature of the biodegradation rate term, Equation (5-25) cannot be directly integrated. Therefore, it is further assumed that first-order kinetics dominates the system's biodegradation.

Equation (5-25) can then be rearranged as follows:

$$
\frac{d C_{t}}{C_{t}} = (-K_{1} b_{i} - KA/V) dt\tag{5-26}
$$

[Verify equation (5-26)](TRANSCRIPTION-ISSUES.md#eq-5-26-p149)

where K = K /K , m³ /g biomass.

1 max s Integrating Equation (5-26) from C = C at t = 0 to C = C t i t L (effluent concentration) at t = V/Q (one residence time) gives:

$$
C_{e} /C_{o} = \exp  (-K_{1} b_{i} V/Q - KA/Q) .\tag{5-27}
$$

[Verify equation (5-27)](TRANSCRIPTION-ISSUES.md#eq-5-27-p150)

The ratio C /C represents the fraction leaving with the L i effluent; consequently, 1 -~C /C represents the sum of the L i fractions that are biodegraded and emitted to the air. The fractions of component feed emitted to the air and biodegraded are calculated from their relative rates:

$$
f_{\mathrm{air}}=\left(1-\frac{C_L}{C_i}\right)\frac{KA}{KA+K_1b_iV}\tag{5-28}
$$

$$
f_{\mathrm{bio}}=\left(1-\frac{C_L}{C_i}\right)\frac{K_1b_iV}{KA+K_1b_iV}\tag{5-29}
$$

The average emissions rate (E, g/s) is:

$$
E = f_{air} QC_{i} .\tag{5-30}
$$

[Verify equation (5-30)](TRANSCRIPTION-ISSUES.md#eq-5-30-p150)

### 5.3.3 Example Calculation for Quiescent Impoundments

The application of the biodegradation model to quiescent impoundments is presented in the form of an example calculation. The calculation is based on the quiescent impoundment's operating parameters from Table 5-2. For other types of impoundments, the application of the biodegradation model is illustrated in subsequent sections.

The waste stream for the example calculation is defined as containing benzene at 10 ppm with a total organic content of 250 ppm (0.25 g/L). The resultant organic loading on the impoundment on a daily basis is 12.8 kg/1,000 m³ . The active biomass is assumed to be 0.05 g/L from a reported range from eight quiescent impoundments of 0.0014 to 0.22 g/L.

a. Calculate the effluent concentration of benzene for a well-mixed system from Equation (5-21):

.5

$$
C_{L} = [-b + (b^{2} - 4ac)^{0.5} ] /2a
$$

where a = K' = (KA/V) (V/Q) + 1 = KA/Q + 1

$$
b = K_{s} K' + (V/Q) K_{max} b_{i} - C_{i}
$$

![EPA source expression](figures/math-p151-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-05)

![EPA source expression](figures/math-p151-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-08)

$$
A = 1,500 m^{2}
$$

![EPA source expression](figures/math-p151-10.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-10)

K = [6] 19 mg/g/L = 5.28 x 10 g/g/s (from Appendix C, max Table C-2) K = 13.6 mg/L = 13.6 g/m³ (from Appendix C, s Table C-2), kS = kMA /k1 X

$$
b_{i} = 0.05 g/L = 50 g/m^{3}
$$

$$
V = 2,700 m^{3}
$$

![EPA source expression](figures/math-p151-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-22)

![EPA source expression](figures/math-p151-25.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-25)

[3] a = K' = (6.3 x 10 m³ /s)/(0.00156 m³ /s) + 1 = 5.0

$$
b = (13.6 g/m^{3}_{-} )(5.0) + (2,700 m^{3} /0.00156 m^{3} /s)
$$

[6] (5.28 x 10 g/g/s) (50 g/m³ ) - (100 g/m³ )

$$
b = 425 g/m^{3}
$$

$$
c = -(13.6 g/m^{3} )(100 g/m^{3} ) = -1,360 g^{2} /m^{6}
$$

![EPA source expression](figures/math-p151-33.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-33)

$$
C_{L} = (-425 g/m^{3} + 455.9 g/m^{3} )/10
$$

$$
C_{L} = 3.09 g/m^{3} .
$$

b. Calculate the fraction emitted for a well-mixed system from Equation (5-22):

$$
f_{air} = KAC_{L} /(QC_{o} )
$$

where, -

![EPA source expression](figures/math-p151-47.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p151-47)

$$
f_{air} = 0.124 .
$$

c. Calculate benzene emissions for well-mixed system:

$$
E(g/s) = f_{air} Q C_{o}
$$

$$
= (0.124)(0_{-}.00156 m^{3} /s)(100 g/m^{3} )
$$

![EPA source expression](figures/math-p152-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-05)

d. For a plug-flow system, calculate fraction removed with the effluent from Equation (5-27):

$$
C_{L} /C_{i} = \exp  (- K_{1} b_{i} V/Q - KA/Q)
$$

where, - K [7] = 1.4 L/g-h = 3.89 x 10 m³ /g-s (from Appendix 1 C, Table C-1);

$$
b_{i} = 0.05 g/L = 50 g/m^{3} ;
$$

$$
V = 2,700 m^{3} ;
$$

$$
Q = 0.00156 m^{3} /s
$$

![EPA source expression](figures/math-p152-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-19)

![EPA source expression](figures/math-p152-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-22)

![EPA source expression](figures/math-p152-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-23)

![EPA source expression](figures/math-p152-25.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-25)

![EPA source expression](figures/math-p152-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-28)

![EPA source expression](figures/math-p152-30.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-30)

- - [2] -5.25 x 10 m³ /s [3] 6.3 x 10 m³ /s

![EPA source expression](figures/math-p152-33.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-33)

[3] 1.56 x 10 m³ /s [3] 1.56 x 10 m³ /s

$$
C_{L} /C_{i} = \exp  (-37.7) = 0.00 .
$$

e. Calculate fraction emitted from Equation (5-28):

![EPA source expression](figures/math-p152-40.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-40)

![EPA source expression](figures/math-p152-43.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p152-43)

[2] 5.25 x 10 m³ /s)

$$
f_{air} = 0.107 .
$$

f. Calculate benzene emissions for plug flow:

$$
E(g/s) = f_{air} Q C_{i}
$$

$$
= (0.107)(0.00156 m^{3} /s)(10 g/m^{3} )
$$

-

$$
= 1.67 x 10^{-3} g/s = 0.053 Mg/\mathrm{yr}.
$$

## 5.4 MECHANICALLY AERATED IMPOUNDMENTS AND ACTIVATED SLUDGE

UNITS Some impoundments and tanks are mechanically agitated to improve mixing or to transfer air to the liquid (e.g., treatment tanks designed for biodegradation). The agitation creates a turbulent liquid surface that enhances mass transfer to the air. A significant difference from the approach for quiescent surfaces discussed in Section 5.2 is the appropriate correlations for the individual mass transfer coefficients.

### 5.4.1 Emission Model Equations

The calculation of the overall mass transfer coefficient for mechanically aerated systems considers that the liquid surface is composed of two zones, quiescent and turbulent. The individual mass transfer coefficients for the turbulent zone are based on the correlations of Thibodeaux [40] and Reinhardt. [41] Thibodeaux's model was developed from accepted interphase mass transfer concepts, published rate coefficient correlations, and existing operating data on 13 aerated basins at 11 pulp and paper mills. The basins represented a wide range of design and operating parameters, in spite of being from only one industry type. The simulation employed 11 organic chemical species common to industrial wastewater.

Reinhardt absorbed ammonia in aqueous sulfuric acid to measure the gas-phase mass transfer coefficient associated with flat-blade surface agitators in developing his correlation to calculate the gas-phase mass transfer coefficient. [42]

Table 5-6 summarizes the correlations developed by Thibodeaux and Reinhardt. These correlations are used to estimate the individual mass transfer coefficients for the turbulent portion of the liquid surface. The individual coefficients are then used in Equation (5-2) to calculate an overall mass transfer coefficient for the turbulent zone. An overall mass transfer coefficient for the quiescent zone is

**TABLE 5-6. EQUATIONS FOR CALCULATING INDIVIDUAL MASS TRANSFER COEFFICIENTS FOR VOLATILIZATION OF ORGANIC SOLUTES FROM TURBULENT SURFACE IMPOUNDMENTS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-6-p154)

| Column 1 | Column 2 |
| --- | --- |
| Liquid phase |  |
| Thibodeaux: [43] | ,44 |
| - | t-20 |
| [9] k =[8.22 10 J(POWR)(1.024) | 0 10⁶ MW /(Va ρ )] (D /D ) |
| L | t L v L w O ,w |
| where, | 2 |
| k = L | mass transfer coefficient based on liquid, (m/s); |
| J = | oxygen transfer rating of surface aerator, lb |
|  | O /h·hp; |
|  | 2 |
| POWR = | total power to aerators, hp; |
| T = | water temperature, °C; |
| Ot = | oxygen transfer correction factor; |
| MW = L | molecular weight of liquid; |
| V = | volume affected by aeration, ft³ ; |
| a = | surface-to-volume ratio of surface impoundment, |
| v | - |
|  | [1] ft |
| ρ = L | density of liquid, g/cm³ ; |
| D = w | diffusivity of constituent in water, cm² /s; and |
|  | -5 |
| D = O ,w 2 Gas phase | diffusivity of oxygen in water = 2.4 x 10 , cm/ [2]s. |
| Reinhardt: [45] | ,46 |
|  | -7 1.42 0.4 0.5 -0.21 |
| k = 1.35 x 10 | R p Sc F D MW /d (m/s) |
| G where, | e G r a a |
| R | = d$^{2}$ wρ /µ = Reynold's number; |
| e | a a |
| d = impeller diameter, cm; |  |
| w = rotational speed of impeller, rad/s; |  |

(continued)

**TABLE 5-6 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-6-p155)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| ρ a | = | density of air, g/cm³ ; |
| µ | = | viscosity of air, g/cm·s; |
| a |  | - - |
|  | = | [7] [4] 4.568 x 10 T(°C) + 1.7209 x 10 ; |
|  |  | * |
| p | = | P [5] g /(ρ d w [3] ) = power number; |
|  |  | I c L |
| P | = | power to impeller, ft·lb /s |
| I |  | f |
|  | = 0.85 (POWR) (550 ft·lb /s·hp)/number of aerators, |  |
|  |  | f |
|  |  | where 0.85 = efficiency of aerator motor; |
| g | = | gravitation constant, 32.17 lb ·ft/s² /lb ; |
| c |  | m f |
| ρ L | = | density of liquid, lb/ft³ ; |
| d* | = | impeller diameter, ft; |
| Sc | = | Schmidt number on gas side = µ /ρ D ; |
| G |  | a a a |
| F | = | d*w$^{2}$ /g = Froude number ; |
| r |  | c |
| D a | = | diffusivity of constituent in air, cm² /s; and |
| MW a | = | molecular weight of air. |

calculated as described in Section 5.2. The two overall coefficients are combined to obtain a single coefficient for the system based on the relative areas of the turbulent and quiescent zones. For example, if 25 percent of the surface of the impoundment is turbulent, the overall coefficient would be the sum of 25 percent of the value for the turbulent area coefficient plus 75 percent of the value for the quiescent zone.

The model for mechanically aerated systems also incorporates biodegradation as a competing mechanism. The extent of biodegradation is difficult to predict in a generally applicable form because it is very dependent upon the constituent of interest, the waste matrix, the design and operation of the biodegradation unit, and the concentrations and properties of the microorganisms.

### 5.4.2 Model Plant Parameters for Mechanically Aerated

Impoundments The dimensions of the treatment impoundment used as an example to estimate emissions were derived from the Westat data as described in Section 5.2.2 for storage impoundment. A median area of 1,500 m² and a depth of 1.8 m were chosen, which yields a total volume of 2,700 m³ . The retention time in treatment impoundments is expected to be less than the retention time in storage impoundments. Two design manuals listed typical retention times for aerated (biologically active) ponds as 7 to 20 days [47] and 3 to 10 days. [48] For the example case, a retention time of 10 days was chosen from the design range of 3 to 20 days. The resulting flow rate is 3.1 L/s (0.0031 m³ /s).

The correlations of Thibodeaux and Reinhardt given in Table 5-6 require values for the parameters that describe the mechanical aeration system. Metcalf and Eddy, Inc., [49] suggest a range of 0.5 to 1.0 hp/1,000 ft³ for mixing in an impoundment. However, more power may be needed to supply additional oxygen or to mix certain treatment solutions. A review of trip reports showed power usage as high as 3.5 hp/1,000 ft³ at a specific TSDF impoundment. [50] For this analysis, a midrange value of 0.75 hp/1,000 ft³ from Metcalf and Eddy was used to generate an estimate of 75 hp required for mixing in the model unit.

Data from Reference 51 indicated that five aerators with 15-hp motors and 61-cm diameter propellers turning at 126 rad/s would agitate a volume of 441 m³ (15,590 ft³ ). Assuming a uniform depth in the impoundment of 1.8 m, the agitated surface area was estimated as 245 m² (441/1.8). The agitated surface is assumed to be turbulent and comprises 16 percent (245/1,500)(100) of the total area. The balance of the surface area of the impoundment (84 percent) is assumed to be quiescent. As a comparison, Thibodeaux reported a turbulent area of 5.22 m² /hp and investigated a range of 0.11 to 20.2 m² /hp. The value of 5.22 m² /hp and a total of 75 hp yields an estimated turbulent area of 392 m² (26 percent), which is greater than the 16-percent turbulent area calculated by the above procedure. [52] (Very few data are available on the distribution of turbulent areas for aerated impoundments. The extent of turbulence depends in part on the number, size, and placement of aerators. The example is based on typical aerator requirements to mix the contents of the impoundment.)

Typical values were chosen for the oxygen transfer rating of the aerator and the oxygen transfer correction factor. A value of 3.0 lb O /hp/h was chosen for oxygen transfer rating from a range 2 of 2.9 to 3.0. [53] A value of 0.83 was used for the correction factor from a typical range of 0.80 to 0.85. [54] The transfer of power to the impeller was assumed to be 85 percent efficient, yielding an estimate of 64 hp for the impeller power.

The model for biodegradation requires the system's biomass concentration as an input parameter. The concentration of biomass in real systems can be highly variable depending upon the system's design and method of operation. For this analysis, the specified biomass is assumed to be actively degrading the constituent of interest. A value of 250 g/m³ (0.25 g/L) of biomass was chosen from the values presented in Table 5-5.

The example constituent (benzene) and the meteorological conditions chosen for the example calculation are the same as those chosen for storage impoundments. Input parameters for the mechanically aerated model unit are summarized in Table 5-7.

### 5.4.3 Example Calculation for Mechanically Aerated Treatment

Impoundments The example calculation for emissions from a mechanically aerated impoundment includes an estimate of the overall mass transfer coefficient for the turbulent zone. The overall mass transfer coefficient for the quiescent zone for storage impoundments is calculated as illustrated in Section 5.2.3 and will not be repeated here. Biodegradation is included as a competing removal mechanism. a. Calculate turbulent liquid-phase mass transfer coefficient, k . Use Thibodeaux (Table 5-6): L

0.5 D -9 T-20 6 w * k (m/s)=[8.22 10 J(POWR)(1.024) 0 10 MW /(Va ρ )]$^{*}$$_{*}$* * L t L v L D [*] * O,w * 2 where,

$$
J = 0_{2} transfer rating, use 3.0 \mathrm{lb} O_{2} /h\cdot hp
$$

$$
POWR = 75 hp
$$

$$
T = water temperature = 25 {}^{\circ}C
$$

$$
O_{t} = 0_{2} transfer correction factor, use 0.83
$$

$$
MW_{L} = molecular wt of liquid (water) = 18 g_{\mathrm{ft}}/g_{2} \mathrm{mol}
$$

[2] [*] (Va ) = agitated area in ft² = 240.0 m *0.0929 m$^{2*}$ * v

![EPA source expression](figures/math-p158-40.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p158-40)

$$
\rho _{L} = water de_{-}nsity = 1 g/\mathrm{cm}^{3}
$$

![EPA source expression](figures/math-p158-44.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p158-44)

![EPA source expression](figures/math-p158-47.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p158-47)

**TABLE 5-7. INPUT PARAMETERS--TREATMENT IMPOUNDMENTS (MECHANICALLY AERATED)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-7-p159)

| Entry |
| --- |
| Area: 1,500 m² Number of impellers: 5 |
| Depth: 1.8 m Total power: 75 hp |
| Volume: 2,700 m³ Power to impeller: 13 hp |
| Retention time: 10 days Impeller speed: 126 rad/s |
| Flow: 0.0031 m³ /s Impeller diameter: 61 cm |
| Turbulent area: 240 m² (16%) |
| O transfer: 3 lb/h/hp |
| 2 |
| Quiescent area: 1,260 m² O correction factor: 0.83 |
| 2 |
| Temperature: 25 °C |
| Windspeed: 4.47 m/s |
| - |
| Viscosity of air: [4] 1.8 x 10 g/cm·s |
| - |
| Density of air: [3] 1.2 x 10 g/cm³ |
| - |
| Diffusivity of O in water: [5] 2.4 x 10 cm² /s |
| 2 |
| Density of liquid: 1 g/cm³ |
| Molecular weight of liquid: 18 g/g·mol |
| Molecular weight of air: 29 g/g·mol |
| Constituent: benzene with other biodegradable organics in water |
| Concentration (benzene): 100 g/m³ (100 ppm) |
| Concentration (total organics): 250 g/m³ (250 ppm) |
| - |
| Henry's law constant (benzene): [3] 5.5 x 10 atm·m³ /g mol |

(continued)

**TABLE 5-7 (continued)**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-7-p160)

| Entry |
| --- |
| Diffusivity in air (benzene): 0.088 cm² /s |
| - |
| Diffusivity in water (benzene): [6] 9.8 x 10 cm² /s |
| Maximum biorate (benzene and other organics): |
| - |
| [6] 19 mg/h/g of biomass = 5.28 x 10 g/g biomass·s |
| Limiting first-order biorate constant: |
| - |
| [7] 1.4 L/h/g = 3.89 x 10 m³ /s/g biomass |
| Biomass concentration: 0.3 g/L = 300 g/m³ |

.5 + -9 5$^{+}$*(0.83)(10⁶ )(18)$^{,}$* *9.8 x 10$^{6,}$ * [0] k = (8.22 x 10 [*] )(3)(75)(1.024) * * * * L * * - . (2,583) (1) - .2.4 x 10$^{5*}$ - -

$$
= 7.7 x 10^{-3} m/s .
$$

b. Calculate turbulent gas-phase mass transfer coefficient, k .

G Use Reinhardt (see Table 5-6):

-7 1.42 0.4 0.5 -0.21

![EPA source expression](figures/math-p161-13.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-13)

where ρ d$^{2}$ w a

![EPA source expression](figures/math-p161-18.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-18)

$$
d = impeller diameter = 61 \mathrm{cm}
$$

$$
w = impeller speed = 126 rad/s
$$

-

![EPA source expression](figures/math-p161-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-24)

![EPA source expression](figures/math-p161-27.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-27)

-3 (61$^{2}$ ) (126) (1.2 x 10 ) 6

$$
Re = \frac{(61^{2} ) (126) (1.2 x 10^{-3} )}{-} = 3.1 x 10^{6}
$$

[4] 1.81 x 10 P g I c

![EPA source expression](figures/math-p161-36.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-36)

550 ft lb f

$$
P_{I} = 12.8 hp \frac{550 \mathrm{ft} lb_{f}}{s\cdot hp} = 7,040
$$

lb·ft

$$
g_{c} = 32.17 \frac{\mathrm{lb}\cdot \mathrm{ft}}{s^{2} lb_{f}}
$$

$$
\rho _{L} = 62.37 \mathrm{lb}/\mathrm{ft}^{3}
$$

d* = impeller diameter in feet = 2.0

$$
w = 126 rad/s
$$

(7,040) (32.17) -5

![EPA source expression](figures/math-p161-54.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p161-54)

Sc = 1.71 (from Section 5.2.3, part b) G d$^{*}$ w$^{2}$ (2)(126) [2] 2

$$
Fr = Froude number = \frac{d^{*} w}{g_{c}}^{2} = \frac{(2)(126)}{32.17}^{2} = 9.9 x 10^{2}
$$

$$
D_{a} = 0.088 \mathrm{cm}^{2} /s (benzene)
$$

$$
MW_{a} = 29 g/g \mathrm{mol}
$$

d = impeller diameter in cm = 61 cm

-7 6 1.42 -5 0.4 0.5 2 -0.21

![EPA source expression](figures/math-p162-11.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p162-11)

-

$$
k_{G} = 5.7 x 10^{-2} m/s .
$$

c. Calculate overall mass transfer coefficient for turbulent area, K:

1 1 1 1 1

$$
\frac{1}{K} = \frac{1}{k} + \frac{1}{Keq k} = \frac{1}{-} + \frac{1}{-} = 208
$$

L G [3] 7.7 x 10 [2] (0.225)(5.7 x 10 )

$$
K = 0.0048 m/s .
$$

d. Calculate overall mass transfer coefficient for combined quiescent and turbulent areas, K:

- [6] From Section 5.2.3, K for quiescent area = 4.2 x 10 m/s;

- [3] From Part C, K for turbulent area = 4.8 x 10 m/s;

$$
Turbulent area = 240 m^{2} ; and
$$

$$
Quiescent area = 1,260 m^{2} .
$$

- [6] (4.2 x 10 )(1,260)+(0.0048) (240) -4 K (m/s) = = 7.7 x 10 m/s.

(1,260 + 240) (weighted by area)

e. Calculate the effluent concentration for benzene for a well-mixed system from Equation (5-21):

.5

$$
C_{L} = [-b + (b^{2} - 4ac)^{0.5} ] /2a
$$

where a = K' = (KA/V) (V/Q) + 1 = KA/Q + 1 b = K K' + (V/Q) K b - C s max i o c = -K C s o - K = [4] 7.7 x 10 m/s A = 1,500 m² Q = 0.0031 m³ /s - K = [6] 5.28 x 10 g/s/g biomass max b = 0.3 g/L = 300 g/m³ i V = 2,700 m³ C = 100 ppm = 100 g/m³ o K = K /K s max 1 - - K [6] [7] = (5.28 x 10 g/s/g)/(3.89 x 10 m³ /s/g) s K = 13.6 g/m³ s - KA [4] = (7.74 x 10 m/s)(1,500 m² ) = 1.16 m³ /s a = K' =(1.16 m³ /s)/(0.0031 m³ /s) + 1 = 375 b = (13.6 g/m³ )(373) + (2,700 m³ /0.0031 m³ /s) - [6] (5.28 x 10 g/s/g) (300 g/m³ ) - (100 g/m³ ) b = 6,352 g/m³ c = -(13.6 g/m³ )(100 g/m³ ) = -1,360 g² /m [6] C = {-[6,352 g/m³ ] + [(6,352 g/m³ ) [2] L .5 - 4(373) (-136 g² /m [6] )] [0] }/ [2(373)] C = (-6,352 g/m³ + 6,509 g/m³ )/746 L C = 0.021 g/m³ . L f. Calculate the fraction emitted for a well-mixed system from Equation (5-22):

$$
f_{air} = KAC_{L} /(QC_{o} )
$$

where

$$
f_{air} = (1.15 m^{3} /s)(0.21 g/m^{3} )/[(0.0031 m^{3} /s)(100 g/m^{3} )]
$$

$$
f_{air} = 0.78 .
$$

g. Calculate benzene emissions for well-mixed system:

$$
E(g/s) = f_{air} Q C_{o}
$$

$$
= (0.79)(0.0031 m^{3} /s)(100 g/m^{3} )
$$

$$
= 0.24 g/s = 7.7 Mg/\mathrm{yr} .
$$

h. For a plug-flow system, calculate the fraction removed with the effluent from Equation (5-27):

![EPA source expression](figures/math-p164-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-05)

![EPA source expression](figures/math-p164-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-08)

$$
b_{i} = 0.3 g/L = 300 g/m^{3}
$$

$$
V = 2,700 m^{3}
$$

$$
Q = 0.0031 m^{3} /s
$$

![EPA source expression](figures/math-p164-14.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-14)

![EPA source expression](figures/math-p164-17.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-17)

![EPA source expression](figures/math-p164-18.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-18)

![EPA source expression](figures/math-p164-20.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-20)

![EPA source expression](figures/math-p164-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-22)

![EPA source expression](figures/math-p164-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-24)

-0.315 g/s 1.15 m³ /s

![EPA source expression](figures/math-p164-26.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p164-26)

L i 0.0031 m³ /s 0.0031 m³ /s i. Calculate fraction emitted from Equation (5-28):

$$
f_{air} = (1 - C_{L} /C_{i} )(KA)/(KA + K_{1} b_{i} V)
$$

$$
f_{air} = (1 - 0)(1.15 m^{3} /s)/(1.15 m^{3} /s + 0.315 m^{3} /s)
$$

$$
f_{air} = 0.78 .
$$

j. Calculate benzene emissions for plug flow:

$$
E(g/s) = f_{air} Q C_{i}
$$

$$
= (0.78)(0.0031 m^{3} /s)(100 g/m^{3} )
$$

$$
= 0.24 g/s = 7.7 Mg/\mathrm{yr} .
$$

### 5.4.4 Example Calculation for Activated Sludge Unit

As discussed in Section 5.2, an activated sludge unit usually consists of a concrete tank that is aerated and contains a relatively high concentration of active biomass. A model unit is defined in this section for this process, and the results of intermediate and final calculations are given. Detailed example calculations are not presented because the approach is exactly the same as that used for the mechanically aerated impoundment. The only significant difference in the method of operation is the recycle of solids back to the activated sludge unit, which results in a higher biomass concentration. For this model unit, a biomass concentration of 4 g/L (4,000 g/m³ ) was chosen from the range of 1.5 to 6 g/L in Table 5-3 and the recommended values in Table 5-5. Other differences between the aerated impoundment and activated sludge tank include, for the tank, a smaller surface area, a shorter retention time, a greater turbulent area, and a smaller F/D ratio. 70 percent of the unit surface is assumed to be turbulent. The aerated surface area was estimated as described in Section 5.4.2. An aerator with a 7.5-hp motor will agitate a volume of 56.9 m³ (2,010 ft³ ). For a uniform depth of 4 m, the agitated volume yields an agitated surface area of 14.2 m² (56.9 m³ /4 m). The input parameters are defined for this model unit in Table 5-8, and the results of the calculations are presented in Table 5-9.

## 5.5 DISPOSAL IMPOUNDMENTS WITH QUIESCENT SURFACES

### 5.5.1 Emission Model Equations

A disposal impoundment is defined as a unit that receives a waste for ultimate disposal rather than for storage or treatment. This type of impoundment differs from the storage and treatment impoundments in that there is no liquid flow out of the impoundment (seepage into the ground is neglected). For this case, the well-mixed system with a bulk concentration that is at equilibrium (i.e., the bulk concentration does not change

**TABLE 5-8. INPUT PARAMETERS--MECHANICALLY AERATED ACTIVATED SLUDGE UNIT**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-8-p166)

| Entry |
| --- |
| Area: 27 m² |
| Depth: 4 m |
| Volume: 108 m³ |
| Retention time: 4 h |
| Flow: 0.0075 m³ /s |
| Turbulent area: 19 m² (70%) |
| Quiescent area: 8.0 m² |
| Total power: 7.5 hp |
| Power to impeller: 6.4 hp |
| Impeller speed: 126 rad/s |
| Impeller diameter: 61 cm |
| O transfer: 3 lb/h/hp |
| O$^{2}$ correction factor: 0.83 |
| 2 |
| Temperature: 25 °C |
| Windspeed: 4.47 m/s |
| - |
| Viscosity of air: [4] 1.8 x 10 g/cm·s |
| - |
| Viscosity of water: [3] 9 x 10 g/cm·s |
| - |
| Density of air: [3] 1.2 x 10 g/cm³ |
| - |
| Diffusivity of O in water: [5] 2.4 x 10 cm² /s |
| Density of liqui [2]d: 1 g/cm³ |
| Molecular weight of liquid: 18 g/g·mol |
| Molecular weight of air: 29 g/g·mol |
| Constituent: benzene with other biodegradable organics in water |
| Concentration (benzene): 10 g/m³ (10 ppm) |
| Concentration (total organics): 250 g/m³ (250 ppm) |
| - |
| Henry's law constant (benzene): [3] 5.5 x 10 atm·m³ /g·mol |
| Diffusivity in air (benzene): 0.088 cm² /s |
| - |
| Diffusivity in water (benzene): [6] 9.8 x 10 cm² /s |
| - |
| Maximum biorate (benzene and other organics): [6] 5.28 x 10 g/s/g |
| biomass |
| - |
| [7] Limiting first-order biorate constant = 3.89 x 10 m³ /s/g biomass |
| Biomass concentration: 4.0 g/L = 4,000 g/m³ |

**TABLE 5-9. INTERMEDIATE AND FINAL CALCULATION RESULTS FOR ACTIVATED SLUDGE MODEL UNIT**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-9-p167)

| Entry |
| --- |
| Quiescent zone: |
| - |
| k [6] = 6.5 x 10 m/s |
| L |
| - |
| k [3] = 8.9 x 10 m/s |
| g |
| - |
| [6] K = 6.5 x 10 m/s |
| Turbulent zone: |
| - |
| k [2] = 9.7 x 10 m/s |
| L |
| - |
| k [2] = 4.3 x 10 m/s |
| g |
| - |
| [3] K = 4.88 x 10 m/s |
| - |
| [3] Overall mass transfer coefficient = 3.4 x 10 m/s |
| For well-mixed system: |
| C = 3.17 |
| L |
| f = 0.391 |
| air |
| Emissions = 0.30 g/s = 9.3 Mg/yr |
| For plug-flow system: |
| f = 0.391 |
| air |
| Emissions = 0.30 g/s = 9.3 Mg/yr |

with time) is not applicable. The quantity of a constituent in a disposal impoundment will decrease with time after the waste is placed in the impoundment because of the loss of volatiles to the air.

The calculation of the overall mass transfer coefficient is the same as that presented for impoundments with quiescent surfaces. If the disposal impoundment is aerated, K is calculated as described for aerated impoundments in Section 5.4. The emission estimating procedure differs in the calculation of the liquid-phase concentration that is the driving force for mass transfer to the air. For a disposal impoundment that is filled with a batch of waste, the rate of disappearance of a compound by biodegradation and air emissions is described by Equation (5-26).

Integrating Equation (5-26) from C = C at t = 0 to C = t i t

- at t = t gives: t

$$
\frac{C_t}{C_i}=\exp(-K_1b_i t-KAt/V)\tag{5-31}
$$

For an impoundment with a uniform depth, V/A = D. Substituting V/A = D into Equation (5-31) yields:

$$
\frac{C_t}{C_i}=\exp(-K_1b_i t-Kt/D)\tag{5-32}
$$

When Equation (5-32) is evaluated after some fixed time t, the ratio C /C represents the fraction of the compound remaining in t i the impoundment; consequently, 1 - C /C represents the fraction t i that has been removed by biodegradation and air emissions. The fractions emitted to the air and biodegraded after some time (t) are calculated from their relative rates:

$$
f_{\mathrm{air}}=\left(1-\frac{C_t}{C_i}\right)\frac{KA}{KA+K_1b_iV}\tag{5-33}
$$

$$
f_{\mathrm{bio}}=\left(1-\frac{C_t}{C_i}\right)\frac{K_1b_iV}{KA+K_1b_iV}\tag{5-34}
$$

The quantity emitted after some time (t) is given by:

$$
\text{Emitted quantity (g)}=f_{\mathrm{air}}VC_i\tag{5-35}
$$

The average emission rate over the period of time = t is:

$$
E\ (\mathrm{g/s})=\frac{f_{\mathrm{air}}VC_i}{t}\tag{5-36}
$$

Alternatively, a simplifying assumption may be made that, because the impoundment is designed for disposal, all significantly volatile compounds are eventually emitted to the air. Emissions under this assumption would simply be QC where Q i equals the disposal rate in cubic meters/second. This assumption is probably valid for volatile compounds; however, compounds that are relatively nonvolatile may be removed slowly and the assumption may result in an overestimate of emissions.

### 5.5.2 Model Plant Parameters for Disposal Impoundments

The Westat data summary for impoundments indicated that disposal impoundments generally have higher surface areas and shallower depths than storage and treatment impoundments. The median surface area for disposal impoundments was approximately 9,000 m² (compared to 1,500 m² for storage impoundments), and the median depth was approximately 1.8 m. The disposal impoundment is assumed to be filled with waste every 6 months (two turnovers per year).

The meteorological conditions and type of waste (water containing benzene and other organics for the example calculation are the same as those used for quiescent and aerated impoundments with biodegradation. The inputs for the example calculation of emissions from disposal impoundments are summarized in Table 5-10.

### 5.5.3 Example Calculations for Disposal Impoundments

Example calculations are presented below for the model unit defined to represent disposal impoundments. a. Calculate liquid-phase mass transfer coefficient, k . Use L Springer's model (see Table 5-1):

0.5 0.5 Area* ,000*

![EPA source expression](figures/math-p170-09.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p170-09)

07

$$
F/D = Effective diameter/depth = \frac{107}{1.8} = 59.5 .
$$

$$
Windspeed = 4.47 m/s (U_{10} \ge  3.25 m/s)
$$

.67 * D *$^{0}$ - * w *

![EPA source expression](figures/math-p170-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p170-19)

**TABLE 5-10. INPUT PARAMETERS--DISPOSAL IMPOUNDMENTS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-10-p171)

| Entry |
| --- |
| Area: 9,000 m² |
| Depth: 1.8 m |
| Volume: 16,200 m³ |
| Turnovers per year: 2 |
| Temperature: 25 °C |
| Windspeed: 4.47 m/s |
| - |
| Diffusivity in water (ether): [6] 8.5 x 10 cm² /s |
| - |
| Viscosity of air: [4] 1.81 x 10 g/cm·s |
| - |
| Density of air: [3] 1.2 x 10 g/cm³ |
| Constituent: benzene with other biodegradable organics in water |
| Concentration (benzene): 100 g/m³ (100 ppm) |
| Concentration (total organics): 250 g/m³ (250 ppm) |
| - |
| Henry's law constant (benzene): [3] 5.5 x 10 atm·m³ /g mol |
| Diffusivity in air (benzene): 0.088 cm² /s |
| - |
| Diffusivity in water (benzene): [6] 9.8 x 10 cm² /s |
| - |
| Limiting first-order biorate constant: [6] 3.89 x 10 m³ /s/g biomass |
| Biomass concentration: 0.05 g/L = 50 g/m³ |

**TABLE 5-11. INPUT PARAMETERS--DIFFUSED AIR ACTIVATED SLUDGE UNIT**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-11-p172)

| Entry |
| --- |
| Area: 27 m² |
| Depth: 4 m |
| Volume: 108 m³ |
| Retention time: 4 h |
| Flow: 0.0075 m³ /s |
| Quiescent area: 8.0 m² |
| Diffused air rate: 0.04 m³ /s |
| Temperature: 25 °C |
| Windspeed: 4.47 m/s |
| - |
| Viscosity of air: [4] 1.81 x 10 g/cm·s |
| - |
| Density of air: [3] 1.2 x 10 g/cm³ |
| - |
| Diffusivity of O in water: [5] 2.4 x 10 cm² /s |
| Density of liqui [2]d: 1 g/cm³ |
| Molecular weight of liquid: 18 g/g·mol |
| Molecular weight of air: 29 g/g·mol |
| Constituent: benzene with other biodegradable organics in water |
| Concentration (benzene): 100 g/m³ (100 ppm) |
| Concentration (total organics): 250 g/m³ (250 ppm) |
| - |
| Henry's law constant (benzene): [3] 5.5 x 10 atm·m³ /g·mol |
| Diffusivity in air (benzene): 0.088 cm² /s |
| - |
| Diffusivity in water (benzene): [6] 9.8 x 10 cm² /s |
| - |
| Maximum biorate (benzene and other organics): [6] 5.28 x 10 g/s/g |
| biomass |
| - |
| Limiting first-order biorate constant: [7] 3.89 x 10 m³ /s/g biomass |
| Biomass concentration: 4.0 g/L = 4,000 g/m³ |

where,

![EPA source expression](figures/math-p173-02.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-02)

![EPA source expression](figures/math-p173-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-05)

![EPA source expression](figures/math-p173-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-08)

Then, .67 - .8 x 10-6

![EPA source expression](figures/math-p173-13.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-13)

![EPA source expression](figures/math-p173-17.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-17)

b. Calculate gas-phase mass transfer coefficient, k . Use g MacKay and Matasugu (see Table 5-1):

-3 0.78 -0.67 -0.11

![EPA source expression](figures/math-p173-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-23)

where,

$$
U = windspeed = 4.47 m/s
$$

Schmidt No. viscosity of gas

![EPA source expression](figures/math-p173-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-28)

G for gas (gas density)(diffusivity of i in gas)

![EPA source expression](figures/math-p173-30.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-30)

![EPA source expression](figures/math-p173-32.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-32)

![EPA source expression](figures/math-p173-34.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-34)

Diffusivity (benzene in air) = 0.088 cm² /s

- [4] 1.81 x 10 g/cm·s

![EPA source expression](figures/math-p173-38.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-38)

[3] (1.2 x 10 g/cm³ ) (0.088 cm² /s)

$$
d_{e} = effective diameter = 107 m .
$$

Then, -3 0.78 -0.67 -0.11

![EPA source expression](figures/math-p173-45.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-45)

![EPA source expression](figures/math-p173-48.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p173-48)

c. Calculate overall mass transfer coefficient, K:

1 1 1

$$
\frac{1}{K} = \frac{1}{k_{L}} + \frac{1}{Keq k_{G}}
$$

where, - H [3] 5.5 x 10 m³ ·atm/mol

![EPA source expression](figures/math-p174-04.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p174-04)

[5] (8.21 x 10 )$^{*}$$_{*}$* * (298 K) mol K*

Then 1 1 1

$$
\frac{1}{K} = \frac{1}{-} + \frac{1}{-} = 1.76 x 10^{5}
$$

[6] 5.7 x 10 [3] (0.225)(6.5 x 10 ) -

$$
K = 5.7 x 10^{-6} m/s .
$$

d. Calculate the fraction remaining from Equation (5-32). The impoundment is filled with waste initially, and 6 month later it will be filled again. Calculate the fraction remaining after the initial 6-month period:

![EPA source expression](figures/math-p174-20.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p174-20)

![EPA source expression](figures/math-p174-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p174-23)

$$
b_{i} = 50 g/m^{3} ;
$$

$$
t = 6 mo = 1.58 x 10^{7} s;
$$

![EPA source expression](figures/math-p174-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p174-28)

![EPA source expression](figures/math-p174-31.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p174-31)

$$
D = 1.8 m;
$$

-

$$
K_{1} b_{i} t = (3.89 x 10^{-7} m^{3} /s/g biomass)(50 g/m^{3} )(1.58 x 10^{7} s);
$$

$$
= 307;
$$

-

$$
Kt/D = (5.7 x 10^{-6} m/s)(1.58 x 10^{7} s) / 1.8 m = 50.0; and
$$

$$
C_{t} /C_{i} = \exp  (-307 - 50) = 0 .
$$

f. Calculate the fraction emitted from Equation (5-33):

$$
f_{air} = (1 - C_{t} /C_{i} )(KA) / (KA + K_{1} b_{i} V)
$$

![EPA source expression](figures/math-p175-04.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p175-04)

![EPA source expression](figures/math-p175-07.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p175-07)

Since the concentration is high enough for zero-order kinetics, K b V is replaced with K 1 i max

$$
f_{air} = (1 - 0)(0.051 m^{3} /s) / (0.051 m^{3} /s + 0.315 m^{3} /s)
$$

$$
f_{air} = 0.14 .
$$

g. Calculate the average emission rate over the 6-mo period from Equation (5-36):

$$
E (g/s) = f_{air} V C_{i} /t
$$

$$
= (0.14)(16,200 m^{3} )(100 g/m^{3} )/1.58 x 10^{7} s
$$

-

$$
= 1.4 x 10^{-2} g/s.
$$

## 5.6 DIFFUSED AIR SYSTEMS

### 5.6.1 Emission Model Equations

Some impoundments and open tanks (e.g., activated sludge units) are sparged with air to promote biodegradation or air stripping. To estimate emissions from diffused air systems, the model assumes that the air bubbling through the liquid phase reaches equilibrium with the liquid-phase concentration of the constituent. The emissions leaving with the diffused air are estimated by:

$$
E = Q_{a} KeqC_{L}\tag{5-37}
$$

[Verify equation (5-37)](TRANSCRIPTION-ISSUES.md#eq-5-37-p175)

where,

$$
E = emissions, g/s;
$$

$$
Q_{a} = air flow rate, m^{3} /s;
$$

$$
Keq = equilibrium constant; and
$$

C = concentration in the liquid phase, g/m³ . L Emissions can also occur from wind blowing across the surface. If the air sparging creates a very turbulent surface similar to the surface of mechanically aerated systems, then the emission rate should be based on values of K typical for mechanically aerated systems. If the air sparging rate does not result in a turbulent surface, then K can be estimated from the correlations given for quiescent surfaces in Section 5.2.

The approach to estimate total emissions for flowthrough tanks and impoundments sparged with diffused air is similar to that described for quiescent and aerated systems. Because the unit is sparged with air, the liquid phase is assumed to be well mixed and the plug-flow model is not used. A material balance around this well-mixed system is identical to Equation (5-18) in Section 5.3.2, but now K is:

other

$$
K_{other} = (KA + Q_{a} Keq)/V\tag{5-38}
$$

[Verify equation (5-38)](TRANSCRIPTION-ISSUES.md#eq-5-38-p176)

where all of the symbols have been previously defined. The steady-state liquid phase concentration (C ) is then calculated L using Equation (5-21). Air emissions are estimated as the sum from wind blowing across the surface and from the diffused air:

$$
E = KAC_{L} + Q_{a} Keq C_{L} .\tag{5-39}
$$

[Verify equation (5-39)](TRANSCRIPTION-ISSUES.md#eq-5-39-p176)

The fraction of the component feed emitted to the air (f ) air is:

$$
f_{\mathrm{air}}=\frac{KC_LA+Q_a K_{eq}C_L}{QC_i}\tag{5-40}
$$

For disposal impoundments with diffused air systems, the steady-state assumptions of the flowthrough models do not apply. Emissions are greatest when the waste is first placed in the impoundment and gradually decrease with time. To incorporate the contribution to mass transfer from diffused air, an equivalent mass transfer coefficient is defined:

$$
K_{D} = KeqQ_{a} /A\tag{5-41}
$$

[Verify equation (5-41)](TRANSCRIPTION-ISSUES.md#eq-5-41-p176)

where

$$
K_{D} = equivalent mass transfer coefficient for diffused air,
$$

m/s and all of the other symbols are as previously defined.

The mass transfer coefficient for wind blowing across the surface (K) is calculated as described previously for flowthrough systems. A combined overall mass transfer coefficient (K ) is c defined as:

$$
K_{c} = K_{D} + K .\tag{5-42}
$$

[Verify equation (5-42)](TRANSCRIPTION-ISSUES.md#eq-5-42-p177)

The overall mass transfer coefficient (K ) is used in the c equations for disposal impoundments (Section 5.5.1) to estimate the fraction emitted (Equation 5-33) and the average emission rate (Equation 5-36). The combined overall mass transfer coefficient defined above includes the mass transfer effects from both removal mechanisms (wind and diffused air).

### 5.6.2 Model Unit Parameters for Activated Sludge Unit with

Diffused Air A model unit for the activated sludge process was defined in Section 5.4.4 and Table 5-8. The same dimensions are used here to define an activated sludge unit that uses diffused air instead of mechanical aeration. The only additional parameter that must be specified is the diffused air rate, which typically ranges from 0.3 to 0.5 m³ /s per 1,000 m³ of volume (20 to 30 ft³ /min per 1,000 ft³ of volume). [55] For the model unit with a volume of 108 m³ , an estimate of 0.04 m³ /s is recommended based on the mid-point of the design range. The model unit input parameters are summarized in Table 5-11.

### 5.6.3 Example Calculation for Diffused Air Activated Sludge Unit

An example calculation is presented below for the model unit defined in Table 5-11.

a. Calculate the liquid-phase, gas-phase, and overall mass transfer coefficients. This procedure was illustrated for quiescent surfaces and the results for this model unit are given in Table 5-9:

-

$$
k_{L} = 6.5 x 10^{-6}_{-} m/s;
$$

![EPA source expression](figures/math-p178-12.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-12)

[3] K = 3.42 x 10 m/s (weighted by area).

b. Calculate the equilibrium constant, Keq. The compound is benzene in water, and Keq has been presented as 0.225 in the previous sample calculations (from Equation 5-5).

c. Calculate the equilibrium liquid concentration in the unit (C ) from Equation (5-21):

L

$$
Q = 0.0075 m^{3} /s
$$

![EPA source expression](figures/math-p178-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-23)

![EPA source expression](figures/math-p178-26.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-26)

$$
A = 27 m^{2}
$$

$$
Qa = 0.04 m^{3} /s
$$

![EPA source expression](figures/math-p178-29.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-29)

![EPA source expression](figures/math-p178-31.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-31)

![EPA source expression](figures/math-p178-34.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-34)

$$
= 13.6 g/m^{3}
$$

$$
b_{i} = 4,000 g/m^{3}
$$

$$
V = 108 m^{3}
$$

![EPA source expression](figures/math-p178-41.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-41)

![EPA source expression](figures/math-p178-44.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-44)

![EPA source expression](figures/math-p178-46.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-46)

other =(KA + Q Keq)/V (from Equation 5-38) a - -

$$
= [(9.23^{a}x10^{-2}_{-} m^{3} /s)+(9.0x10^{-3} m^{3} /s)]/(108 m^{3} )
$$

![EPA source expression](figures/math-p178-53.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p178-53)

$$
V/Q =(108 m^{3} )/(0.0075_{-} m^{3} /s) = 14,400 s
$$

[4] a = K' = (9.29 x 10 1/s)(14,400 s) + 1 = 14.5 -

$$
b = (13.6 g/m^{3} )(14.5)+(14,400 s)(5.28 x 10^{-6} g/s/g)
$$

(4,000 g/m³ ) - 100 g/m³

$$
= 401 g/m^{3}
$$

$$
c = -(13.6 g/m^{3} )(100 g/m^{3} ) = -1,360 g^{2} /m^{6}
$$

![EPA source expression](figures/math-p179-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p179-06)

$$
= [(-401 g/m^{3} ) + (490 g/m^{3} )]/29
$$

$$
= 3.06 g/m^{3} .
$$

d. Calculate air emissions from Equation (5-39).

- -

$$
E = (9.23 x 10^{-2} m^{3} /s)(3.06 g/m^{3} ) + (9.0 x 10^{-3}
$$

m³ /s)(3.06 g/m³ )

$$
= 0.31 g/s = 9.7 Mg/\mathrm{yr}.
$$

## 5.7 OIL FILM SURFACES

Some wastes discharged into impoundments may contain volatile organics and oil. Many volatile organics will partition mostly into the oil, so the oil phase can contain most of the volatiles. The oil phase will rise to the surface of the impoundment where it is exposed to the atmosphere.

Some impoundments may have a floating film of oil on the surface. A rigorous approach to estimating emissions from this type of source would consider three resistances acting in series:

- From the aqueous phase to the oil

- Through the oil

- From the oil to the air. Such an approach would require estimates of these three resistances and estimates of the equilibrium partitioning between both the aqueous and oil phases and the oil and air phases. Because these estimates are not generally available, a simplifying assumption is that the oil film is relatively thin, that the oil originally contains the volatile constituents, and that mass transfer is controlled by the gas-phase resistance. For this case, Equation (5-2) reduces to:

$$
K = k_{G} Keq\tag{5-43}
$$

[Verify equation (5-43)](TRANSCRIPTION-ISSUES.md#eq-5-43-p180)

where k is calculated from the correlation of MacKay and Matasugu G (Table 5-1) and Keq is calculated from Raoult's law by:

$$
K_{eq}=\frac{P^*D_aMW_{\mathrm{oil}}}{D_LMW_aP_o}\tag{5-44}
$$

$$
Ke_{*}q = dimensionless equilibrium constant
$$

P = vapor pressure of the volatile compound of interest, atm

![EPA source expression](figures/math-p180-18.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p180-18)

$$
\rho _{a} = density of air, g/\mathrm{cm}^{3}
$$

$$
\rho _{L} = density of oil, g/\mathrm{cm}^{3}
$$

MW = molecular weight of oil, g/g mol oil MW = molecular weight of air, 28.8 g/g mol. a The value of K calculated above is substituted into the equations for flow-through systems to estimate emissions. For the well-mixed flow models, C and C in Equations (5-1) and (5-6) i L represent the organic compound concentration in the oil phase (entering and leaving the impoundment, respectively), and the flowrate Q is the volumetric flow rate of oil. Biodegradation is neglected because the oil film inhibits the transfer of oxygen.

The procedure described above assumes that the oil layer in the impoundment is well mixed. For example, changes in wind direction in units with retention times on the order of days may tend to move the oil layer in different directions and result in mixing. However, some systems may be designed for or characterized by plug flow. This flow model assumes that the oil film moves across the impoundment's surface without backmixing. For plug flow of the oil film in flowthrough impoundments and tanks, the fraction of organic compound in the oil layer emitted to the air is given by Equation (5-11), and air emissions are estimated from Equation (5-12). In these equations, C is the L organic compound concentration in the oily effluent, C is the i initial concentration in the oil layer entering the impoundment, τ is the residence time, D is the oil-film thickness, and Q is the volumetric flowrate of oil.

For an oil film on a disposal impoundment, emissions are calculated as described in Section 5.5. However, biodegradation is neglected and Equation (5-32) reduces to:

$$
C_{L} /C_{i} = \exp  (-Kt/D)\tag{5-45}
$$

[Verify equation (5-45)](TRANSCRIPTION-ISSUES.md#eq-5-45-p181)

and the fraction emitted to the air is:

$$
f_{air} = 1 - \exp  (-Kt/D)\tag{5-46}
$$

[Verify equation (5-46)](TRANSCRIPTION-ISSUES.md#eq-5-46-p181)

where, C = concentration in the oil film at time = t; t C = initial concentration in the oil film; and L

![EPA source expression](figures/math-p181-21.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p181-21)

and with the other symbols as previously defined. The average emission rate E, in units of g/s, over the period of time equal to t is:

$$
E = f_{air} V C_{i} /t\tag{5-47}
$$

[Verify equation (5-47)](TRANSCRIPTION-ISSUES.md#eq-5-47-p181)

where V = volume of oil in the impoundment, m³ and with the other symbols as previously defined. An example calculation of this approach is given in Section 7.0 for applying an oil film to soil, which is analogous to an oil film on a disposal impoundment because there is no flow out in either case and emissions are a function of the time since disposal.

## 5.8 DISCUSSION OF ASSUMPTIONS AND SENSITIVITY ANALYSIS

### 5.8.1 Removal Mechanisms

The organic constituents present in wastes that are treated, stored, or disposed of in surface impoundments and open tanks may leave the unit by any of several mechanisms. Because of the large open surface area and relatively high volatility of many organic constituents, emissions to the air may be a primary removal mechanism for certain constituents. Other constituents may be destroyed in impoundments and tanks specifically designed for biodegradation. Aeration is often used to supply oxygen to biologically active systems. Unfortunately, aeration also greatly enhances the mass transfer of organic constituents to the air. Other removal mechanisms include adsorption on solids, seepage through the ground, or degradation (e.g., by photolysis or hydrolysis). For flowthrough systems, the organic constituents may leave the unit with the effluent that will subsequently be treated, stored, or disposed of.

Initial studies suggest that emission to air is a primary removal mechanism, especially for volatile constituents. Biodegradation in specific systems, particularly for semivolatiles, may also be significant. For flowthrough systems, the removal of semivolatiles with the effluent may also be a primary removal mechanism. Other forms of degradation, adsorp-tion, and seepage are neglected in this analysis for several reasons. These mechanisms are not believed to be significant for most systems and most constituents; however, they may be removal routes in a specific system or for a specific constituent. For example, an open tank may be designed specifically for liquid-phase carbon adsorption. These mechanisms are also difficult to model in a manner that is generally applicable considering the relatively sparse data on such removal mechanisms, especially in hazardous waste impoundments and tanks. Consequently, the modeling effort focuses on mass transfer to the air and some consideration of biodegradation.

Numerous studies have been conducted to assess mass transfer to the air; these include theoretical assessments, correlations based on laboratory and bench-scale measurements, and field measurements at actual sources. Additional data on specific wastes have been collected in air- stripping studies as more air-stripping columns have been used to remove organic constituents from water. The result is that the state of knowledge of mass transfer from the liquid to the gas phase (e.g., ambient air) is probably advanced compared to the state of knowledge of other removal mechanisms. The level of confidence in the air emission models is probably highest for the volatile constituents because of very high mass transfer rates. The level of confidence is somewhat lower for the relatively nonvolatile constituents because of potentially significant rates of removal by other mechanisms.

Much of the data on the performance of systems designed for biodegradation are reported as total removal from measurement of the influent and effluent concentrations. This total would include removal to the air and biodegradation. Some studies have been conducted in closed systems in which the biodegradation rate may be measured directly (loss to the air is deliberately prevented). These data are useful for comparing the relative rates of removal by biodegradation among constituents and make possible a ranking of these constituents with respect to biodegradability. In addition, the estimated rate of biodegradation may be compared to the estimated rate of air emissions to assess the relative extent of each.

The biodegradation model has not been validated and is used in this report as an approximate measure of the extent of biodegradation. For any specific treatment system, measurements of actual biodegradation rates should be used if available. Any user of the biodegradation model should be aware that the predicted rate is very sensitive to the choice of values for the biorate, biomass concentration, and the concentration of organic constituents in the waste. An environmentally conservative approach with respect to air emissions would be to neglect biodegradation (assume the rate is zero). This approach is probably valid for volatile constituents in aerated systems; however, the approach may tend to overestimate emissions of relatively nonvolatile constituents that are destroyed in treat-ment systems specifically designed for biodegradation.

### 5.8.2 Major Assumptions

An inherent assumption in the emission estimating procedure is that the mass transfer correlations chosen earlier are generally applicable. A paper that compares several different models concludes that, in most cases, many different models yield comparable results for volatile constituents. [56] The choice of models may affect the estimated mass transfer coefficients for semivolatiles more than those for volatiles. The calculations indicate that emissions of volatiles are controlled by the liquid-phase resistance. Consequently, the value for the overall mass transfer coefficient (K) is primarily determined by the correlation used for the liquid-phase mass transfer coefficient (k ). For constituents with decreasing volatility, both the L liquid-phase and gas-phase resistance begin to contribute to the overall resistance to mass transfer. For these constituents, the choices of correlations for both k and k become important, and G L the choice of correlations may significantly affect the emission estimates.

The flow model chosen for storage and treatment impoundments assumes that the impoundment's contents are well mixed and that the system is operated at steady-state conditions. The flow for specific facilities may be better represented by plug flow or a model that accounts for axial dispersion. The choice of flow model does not make a significant difference in the estimated emissions. However, if the loading of the impoundment is cyclical or intermittent instead of continuous, the emissions from the impoundment are likely to be cyclical or intermittent. Estimates of short-term emission rates are very dependent upon the method of operation of the system. For disposal impoundments, peak emissions occur when the waste is first placed in the impoundment and then decrease with time. The approach used in this report estimates the average emission rate over a given period of time and does not provide an estimate of the initial peak emissions.

The calculation of Henry's law constant also contains inherent assumptions. The approach is valid for dilute solutions and has been applied successfully in the design of air-stripping columns. However, specific mixtures may deviate from Henry's law because of component interactions or because of concentrations outside the range of applicability. Errors in applying Henry's law are generally environmentally conservative; i.e., the actual gas-phase concentration is not likely to be underestimated.

For concentrated mixtures of organics in a separate oil layer, the use of Raoult's law is recommended. This approach is valid for mixtures of constituents with similar properties, especially when the concentration of the component of interest is very high. A preferred approach would be to avoid the use of Henry's law or Raoult's law and actually measure the equilibrium partitioning between the liquid and gas phase of a waste. However, very few data are available for equilibrium partitioning that can be applied generally to hazardous waste mixtures.

### 5.8.3 Sensitivity Analysis

The emission correlations were evaluated for sensitivity to each of the input parameters. [57] In the analysis, each input parameter was varied individually over the entire range of reasonable values. The effect on emissions was noted, and the most sensitive parameters were identified.

Detention time is an important parameter that affects emissions from the impoundment. The emission estimates for volatile constituents are sensitive to short detention times, and the estimates for semivolatiles are sensitive to long detention times. Essentially all of the volatile constituents are emitted for longer detention times (several days), and very little of the semivolatiles are emitted for short detention times (a few days). However, significant emissions of the semivolatiles may occur for long detention times in storage impoundments or in disposal impoundments.

The value of Henry's law constant was not important for volatile constituents. The correlations indicated that these constituents are controlled by the liquid-phase resistance, which is not affected by Henry's law constant. The value of Henry's law constant has a direct effect on the emissions of semivolatiles (such as phenol), and the greatest effect is on those relatively nonvolatile compounds for which mass transfer is controlled by the gas-phase resistance.

Windspeed has a direct effect on the emission estimates for quiescent surfaces and has little effect on those from aerated systems. The results showed that a standard windspeed of 5.5 m/s was reasonable compared with the results for windspeed distributions at actual sites.

Temperature did not affect the emission estimates for the volatile constituents. However, temperature did affect the emission estimates for nonvolatile constituents with mass transfer controlled by the gas phase. The temperature dependence of Henry's law constant accounts for this effect.

The diffusivity in air and water for a wide variety of constituents spans a relatively narrow range of values. The analysis showed that the emission estimates were not sensitive to the choice of values for diffusivity.

For mechanically aerated systems, the choice of values for impeller diameter, impeller speed, oxygen transfer rate, and oxygen correction factor did not affect the emission estimates significantly. The total horsepower and turbulent area had a direct effect on emissions of semivolatiles (e.g., phenol). However, there was no significant effect on emissions of volatile constituents because the models predicted that they would be stripped almost completely from the water over the full range of aeration values.

The biodegradation model was very sensitive to all parameters investigated. The sensitive parameters include organic concentration, biomass concentration, and biorate.

Two meteorological parameters required in the models are temperature and windspeed. The emission estimates are based on a standard temperature of 25 °C and a windspeed of 4.47 m/s (10 mi/h). These standard values were evaluated by estimating emissions for windspeed/temperature combinations at actual sites based on their frequency of occurrence. Over a 1-yr period, the results from site-specific data on windspeed and temperature were not significantly different from the results using the standard values. Consequently, the standard values were judged adequate to estimate annual emissions. For short-term emissions, the actual temperature and windspeed over the short-term interval should be used to avoid underestimating emissions during high-windspeed /high-temperature conditions.

A sensitivity analysis was performed for three impoundment model units (storage, mechanically aerated, and disposal) presented in the example calculations in this section. Three compounds were chosen to represent relatively nonvolatile compounds (p-cresol), moderately volatile compounds (acetone), and relatively volatile compounds (benzene). Each of these compounds can be biodegraded. The results are given in Tables 5-12, 5-13, and 5-14. The key input parameters identified in the tables were increased by 50 percent from the base case to determine the effect on the percent of the compound in the waste that is emitted to the air.

For each of the different types of impoundments, the volatility appears to be important only for the low volatility category. As discussed previously, the windspeed (air turbulence) has a direct effect for each of the compounds in a storage impoundment and does not affect the mechanically aerated unit's results. The low volatility compounds are the most sensitive to changes in depth and biomass concentration for all three types of impoundments. An assumption of no biodegradation also has the most dramatic effect on the low volatility compound with smaller effects observed for the higher volatility compounds. The effects of retention time are small except for the results shown for the disposal impoundment after 5 days. The disposal impoundment results show that for short times, the time since disposal is an important parameter affecting emissions.

**TABLE 5-12. RESULTS OF SENSITIVITY ANALYSIS FOR QUIESCENT STORAGE IMPOUNDMENT**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-12-p189)

| Key emission model inputs | Percent emitted for given Henry's - [7] 10 | law constant, atm·m³ /mole - [5] 10 | - [3] 10 |
| --- | --- | --- | --- |
| a |  |  |  |
| Base case | 2.9 | 58 | 59 |
|  | b |  |  |
| 50-percent increase from base case |  |  |  |
|  | c |  |  |
| Volatility | 4.2 (45) | 61 (5) | 59 (0) |
| Air turbulence | 4.0 (38) | 72 (24) | 76 (29) |
| Retention time | 3.2 (10) | 62 (7) | 62 (5) |
| Depth | 2.1 (-28) | 50 (-14) | 49 (-17) |
| Biomass concentration d | 2.1 (-28) | 52 (-10) | 52 (-12) |
| No biodegradation | 10 (245) | 74 (28) | 80 (36) |

a This corresponds to the model unit for storage impoundments used in the example calculation. b Each parameter is increased individually by 50 percent from its base case value. c Values in parentheses are percent change from the base case. d Base case with no biodegradation.

**TABLE 5-13. RESULTS OF SENSITIVITY ANALYSIS FOR MECHANICALLY AERATED IMPOUNDMENTS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-13-p190)

| Key emission model inputs | Percent emitted for given Henry's law constant, atm·m³ /mole - [7] 10 | - [5] 10 | - [3] 10 |
| --- | --- | --- | --- |
| a |  |  |  |
| Base case | 2.7 | 79 | 99 |
|  | b |  |  |
| 50-percent increase from base case |  |  |  |
|  | c |  |  |
| Volatility | 3.9 (44) | 85 (8) | 99 (0) |
| Air turbulence | 2.8 (4) | 80 (1) | 99 (0) |
| Water turbulence | 3.6 (33) | 85 (8) | 99 (0) |
| Retention time | 2.7 (0) | 80 (1) | 99 (0) |
| Depth | 1.8 (-33) | 73 (-8) | 98 (-1) |
| Biomass concentration d | 1.8 (-33) | 73 (-8) | 98 (-1) |
| No biodegradation | 20 (640) | 94 (28) | 100 (1) |

a This corresponds to the model unit for mechanically aerated impoundments used in the example calculation. b Each parameter is increased individually by 50 percent from its base case value. c Values in parentheses are percent change from the base case. d Base case with no biodegradation.

**TABLE 5-14. RESULTS OF SENSITIVITY ANALYSIS FOR DISPOSAL IMPOUNDMENTS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-5-14-p191)

| Key emission model inputs | Column 2 | Percent emitted for given Henry's - [7] 10 | law constant, atm·m³ /mole - [5] 10 | - [3] 10 |
| --- | --- | --- | --- | --- |
| a |  |  |  |  |
| Base case |  | 13 | 93 | 92 |
| 50-percent increase from base case |  |  |  |  |
|  |  | b |  |  |
| Volatility |  | 18 (38) | 94 (1) | 92 (0) |
| Air turbulence c |  | 17 (31) | 96 (3) | 96 (4) |
| Retention time |  | 2.3 (-82) | 55 (-41) | 72 (-22) |
| Depth |  | 9 (-31) | 89 (-4) | 88 (-4) |
| Biomass |  | 9 (-31) | 89 (-4) | 89 (-3) |
|  | d |  |  |  |
| No biodegradation |  | 84 (550)100 (8) |  | 100 (9) |

a Based on the dimensions given in the example calculation, 100 mg/L of the constituent in 1,000 mg/L total organics, and a time since disposal of 12 months. b Values in parentheses are percent change from base case. c A retention time of 5 days was selected here to show the sensitivity to retention time soon after disposal. d Base case with no biodegradation.

## 5.9 REFERENCES

1. Lunney, P. D. Characterization of Wind and Depth Effects Upon Liquid Phase Mass Transfer Coefficients: Simulation Studies. Master's thesis, University of Arkansas, Fayetteville, AR. January 1983. p. 119.

2. Springer, C., P. D. Lunney, and K. T. Valsaraj. Emission of Hazardous Chemicals from Surface and Near Surface Impoundments to Air. U.S. Environmental Protection Agency, Solid and Hazardous Waste Research Division. Cincinnati, OH. Project Number 808161-02. December 1984. p. 3-4 to 3-16.

3. Reference 2, p. 3-16 to 3-19.

4. Reference 2, p. 3-18.

5. Hwang, S. T. Toxic Emissions from Land Disposal Facilities. Environmental Progress. 1:46-52. February 1982.

6. Mackay, D., and A. Yeun. Mass Transfer Coefficient Correlations for Volatilization of Organic Solutes from Water. Environmental Science and Technology. 17:211-217. 1983.

7. Reference 6, p. 214.

8. GCA Corporation. Air Emissions for Quiescent Surface Impoundments--Emissions Data and Model Review. Draft Technical Note. Prepared for U.S. Environmental Protection Agency. Contract No. 68-01-6871, Assignment 49. August 1985. p. 5-1 and 5-2.

9. Reference 8, p. 4-4.

10. Reference 5, p. 47.

11. Thibodeaux, L. J. Air Stripping of Organics from Wastewater. A Compendium. Air/Water. p. 373. (In publication.)

12. Westat Corporation. National Survey of Hazardous Waste Generators and TSDF's Regulated Under RCRA in 1981. Prepared for the U.S. Environmental Protection Agency. Contract No. 68-01-6861. April 1984.

13. Metcalf and Eddy, Inc. Wastewater Engineering. New York, McGraw-Hill. 1972. p. 542-554.

14. Eckenfelder, W., M. Goronszy, and T. Quirk. The Activated Sludge Process: State of the Art. CRC Critical Reviews in Environmental Control. 15(2):148. 1984.

15. Beardsley, M., and J. Coffey. Bioaugmentation: Optimizing Biological Wastewater Treatment. Pollution Engineering. December 1985. p. 32.

16. Reference 13, p. 586.

17. Reference 15, p. 32.

18. Reference 13, p. 520-521.

19. U.S. Environmental Protection Agency. EPA Design Manual:

Municipal Wastewater Stabilization Ponds. Publication No. EPA-625/1-83-015. October 1983. p. 3.

20. Reference 13, p. 557.

21. Englande, A. J. Performance Evaluation of the Aerated Lagoon System at North Gulfport, Mississippi. Prepared for U.S. Environmental Protection Agency. Publication No. EPA- 600/2-80-006. March 1980. p. 39-41.

22. Allen, C. Project Summary: Site Visits of Aerated and Nonaerated Surface Impoundments. Prepared for U.S. Environmental Protection Agency. Contract No. 68-03-3253. Assignment 2-8. June 1987. p. 2.

23. Petrasek, A., B. Austern, and T. Neiheisel. Removal and Partitioning of Volatile Organic Priority Pollutants in Wastewater Treatment. Presented at the Ninth U.S.-Japan Conference on Sewage Treatment Technology. Tokyo, Japan. September 1983. p. 16.

24. Bishop, D. The Role of Municipal Wastewater Treatment in Control of Toxics. Presented at the NATO/CCMS Meeting. Bari, Italy. September 1982. p. 18.

25. Hannah, S., B. Austern, A. Eralp, and R. Wise. Comparative Removal of Toxic Pollutants by Six Wastewater Treatment Processes. Journal WPCF. 58(1):30. 1986.

26. Kincannon, D., and E. Stover. Fate of Organic Compounds During Biological Treatment. Presented at ASCE Environmental Engineering Conference. 1981. p. 6.

27. Melcer, H. Biological Removal of Organic Priority Pollutants. Presented at Hazardous Substances in Wastewater Seminar. Toronto, Canada. November 1982.

p. 20.

28. Reference 19, p. 75-146.

29. Reference 13, p. 481-573.

30. Reference 14, p. 119.

31. Bailey, J. E., and D. F. Ollis. Biochemical Engineering Fundamentals. New York, McGraw-Hill. 1977. p. 343-349.

32. Kincannon, D., and E. Stover. Determination of Activated Sludge Biokinetic Constants for Chemical and Plastic Industrial Wastewaters. Prepared for U.S. Environmental Protection Agency. Publication No. EPA-600/2-83-073a. August 1983. p. 18-20.

33. Pitter, P. Determination of Biological Degradability of Organic Substances. Water Research. 10:231-235. 1976.

34. Kincannon, D., A. Weinert, R. Padorr, and E. L. Stover.

Predicting Treatability of Multiple Organic Priority Pollutant Wastewater from Single Treatability Studies. Presented at the 37th Purdue Industrial Waste Conference, West Lafayette, IN. May 1982.

35. Reference 23, p. 4-16.

36. Reference 25, p. 27-34.

37. Coburn, J., C. Allen, D. Green, and K. Leese. Site Visits of Aerated and Nonaerated Impoundments. Revised Draft Summary Report. Prepared for U.S. Environmental Protection Agency. Contract No. 68-03-3253, Work Assignment No. 3-8. April 1988. p. A-1 to A-34.

38. Matter-Muller, C., W. Gujer, W. Giger, and W. Stumm. Non- Biological Elimination Mechanisms in a Biological Sewage Treatment Plant. Prog. Water Tech. 12:305. 1980.

39. Dobbs, R., M. Jelus, and K. Chang. Partitioning of Toxic Organic Compounds on Municipal Wastewater Treatment Plant Solids. Proceedings of the International Conference on Innovative Biological Treatment of Toxic Wastewaters. Scholze, R. J., Ed. Arlington, VA. June 1986. p. 585- 601.

40. Reference 5, p. 46.

41. Reinhardt, J. R. Gas-Side Mass-Transfer Coefficient and Interfacial Phenomena of Flat-Bladed Surface Agitators. Ph.D. dissertation, University of Arkansas, Fayetteville, AR. 1977. 96 p.

42. GCA Corporation. Emissions Data and Model Review for Wastewater Treatment Operations. Draft Technical Note. Prepared for U.S. Environmental Protection Agency. Contract No. 68-01-6871, Assignment 49. August 1985.

p. 4-3.

43. Reference 42, p. 4-2.

44. Reference 5, p. 47.

45. Reference 42, p. 4-3.

46. Reference 41, p. 48.

47. Reference 19, p. 3.

48. Reference 13, p. 557.

49. Reference 13, p. 519.

50. GCA Corporation. Hazardous Waste TSDF Waste Process Sampling. Prepared for U.S. Evironmental Protection Agency. Report No. EMB/85-HNS-3. October 1985. p. 1-11.

51. GCA Corporation. Evaluation and Selection of Models for Estimating Air Emissions from Hazardous Waste Treatment, Storage, and Disposal Facilities. Prepared for U. S. Environmental Protection Agency. Publication No. EPA- 450/3-84-020. December 1984. p. 69.

52. Thibodeaux, L., and D. Parker. Desorption Limits of Selected Gases and Liquids from Aerated Basins. AIChE Sumposium Series. 72(156):424-434. 1976.

53. Reference 51, p. 67.

54. Reference 51, p. 67.

55. Reference 13, p. 519.

56. Allen, C. C. Prediction of Air Emissions from Surface Impoundments. Paper 31a. (Presented at 1986 Summer Meeting of AIChE. Boston, MA. August 1986.) 26 p.

57. Branscome, M., and A. Gitelman. Sensitivity Analysis:

Emission Estimates for Surface Impoundments. Prepared for the U.S. Environmental Protection Agency. March 1986. 67 p.
