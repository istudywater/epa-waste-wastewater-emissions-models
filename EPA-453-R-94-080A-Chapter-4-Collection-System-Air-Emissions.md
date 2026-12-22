# 4.0 Collection system air emissions

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=39) · [Transcription issues](TRANSCRIPTION-ISSUES.md#chapter-4)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

## 4.1 INTRODUCTION

This chapter presents the methods used to estimate air emissions from wastewater collection systems. Air emission factors are developed that can be used to predict the release of volatiles to the atmosphere from liquid wastes discharged in the waste collection system. As a waste stream containing a volatile waste constituent is discharged into a collection system, the volatile constituent can be emitted into the atmosphere through the mechanism of mass transfer to the air flowing through the collection system. Air can enter and leave a collection system by openings in drains, open channels, channels with grates, openings in manhole covers, junction boxes, sumps, and other openings. Estimation of the flow of air in a collection system unit (drain, manhole) relative to the flow of wastewater flowing under the collection system unit permits an estimation of the fraction of the volatile constituent lost to the atmosphere as it passes under the unit.

The assumptions that were made to characterize chemical collection conduit designs include the following:

- The design depth in the drain channel is assumed to be half full.

- The flow in the channel for estimating fractional emissions is assumed to be 80 percent of design depth. (Lower depths result in higher emissions.)

- The air exiting the system is assumed to be at equilibrium with the volatiles in the channels.

- A typical wind velocity is assumed to be 1.6 m/s (3.5 MPH).

The assumption of equilibrium in wastewater collection units is considered an appropriate approximation for national emission estimates. For certain site specific emission estimates mass transfer may be a more suitable method. Additional information concerning the unit to be modeled will be needed if the mass transfer approach is taken.

The emission factors for the collection units are sensitive to the magnitude of the flow rates in the channels. The loss of volatiles in the channels could be less than the equilibrium amount if the rate of mass transfer from the bulk of the wastewater to the air was slow enough. This mass transfer rate is expected to be sensitive to the depth in the channel, with equilibrium not achieved for high flows of air across deep channels. For the case of channel depths at a fraction of the design depths and relatively low air rates (manhole covers and enclosed collection systems), the assumption of equilibrium is expected to be appropriate.

The assumption of equilibrium in wastewater collection units is expected to be more accurate for systems with restricted headspace ventilation. Mass transfer is not expected to be the rate controlling mechanism in the situation of restricted ventilation, and the assumption of equilibrium will limit air emissions to the equilibrium value.

Since the air emission factors are sensitive to environmental factors such as temperature, humidity, and wind pressure, the measured air emissions from wastewater collection systems are expected to be variable. Monte Carlo methods are used to simulate the effect of variable environmental factors on a waste collection system. Because of the degree of difficulty in performing the Monte Carlo calculations with site specific calculations, a short-cut technique using unit emission factors is presented here. The fraction lost from waste passing under specific units is estimated for common unit types and waste constituents of varying volatility.

For the model systems a temperature difference of 5 degrees Celsius was chosen as a temperature difference between the ambient air and the collection system temperature. This temperature difference was used to estimate gas flows due to air density differences. The actual temperature differences would be site specific.

## 4.2 COLLECTION SYSTEM EMISSION FACTORS

### 4.2.1 The Use of Emission Factors

The emission factors developed in this document are expressed in terms of the fraction of material in the collection conduit main emitted per unit. The collection conduit is the subsurface pipe or covered trench that the wastewater flows in by gravity from unit to unit on the path of the waste to the wastewater collection system. When the path of the waste placed in the collection system is specified, the amount of material remaining in the original waste stream is recalculated each time the waste flows under a unit with a potential emission source (drain connection, manhole, lift station, sump, etc.): Emissions from unit = amount present x unit emission factor New amount present = amount present - emissions from unit.

Table 4-1 illustrates how the toluene emissions from a waste discharge into a collection system can be estimated. The waste flows into an open trench drain. Forty feet downstream, additional waste flows into the trench for an additional 20 ft. The flow in the trench discharges into a drain. The subsurface channel in the collection conduit has an additional drain connection and a manhole before discharge into a covered sump with a vent.

This application of the unit emission factors to a wastewater collection system for toluene wastes indicates that a substantial fraction of the original toluene in the waste can be lost due to mass transfer to the air that flows in the collection

**TABLE 4.1 EXAMPLE OF THE USE OF EMISSION FACTORS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-1-p042)

| Unit | Emission factor | Amount present, (g) | Emissions, (g) |
| --- | --- | --- | --- |
| Open trench drain (40 ft) | 0.045 | 100 | 4.5 |
| Open trench drain (20 ft) | 0.022 | 95.5 | 2.1 |
| Drain | 0.08 | 93.4 | 7.5 |
| Drain connection | 0.08 | 85.9 | 6.7 |
| Manhole at junction | 0.0083 | 79.2 | 0.66 |
| Covered sump with vent | 0.11 | 78.5 | 8.6 |
| Overall collection units | 0.30 | 70 | 30 |

system. Another way of interpreting these data is that for every 70 g of toluene that enter the wastewater treatment plant, 30 g are emitted in the collection system before the waste reaches the wastewater treatment plant (43 percent).

These emission factors for wastewater collection systems are not expected to be applicable for all systems. They are for a wastewater collection system designed to aerate the wastewater, either for safety, for corrosion reduction, or for odor control. There are a number of equipment changes that can reduce the air emissions to levels much lower than can the system presented here. Emissions can be reduced by using covers for sumps, manhole covers with fewer and smaller openings, seals on drain openings, or solid metal covers for trenches; by purging the system with excess water; and by other methods. Increasing the external wind speed will increase emissions from the collection systems, according to the models. The collection system air emissions can be increased by any discharge of steam into the collection conduit, the presence of open sumps or open junctions, and the presence of a complex collection systems with many units (potential emission sources) before discharge.

Computational techniques that have been used to improve the accuracy of the estimates of emission factors include considering mass transfer at the liquid-gas interface and using Monte Carlo simulation of collection system characteristics.

### 4.2.2 Collection System Units

Ten cases for induced airflow in collection conduits are illustrated with cases A1-D1. Cases A1, A2, and A3 illustrate potential airflows from process drains. Cases B1, B2, and B3 illustrate air emissions from manholes. Cases C1, C2, and C3 illustrate airflow out of collection conduit lines. Case D1 represents emissions from a covered sump with an open vent, and Case D2 illustrates airflow out of drain grates. The following brief explanations describe some of the assumptions used in estimating the induced flow of air for each of these units:

- Case A1 estimates airflow into a drain annulus induced by water flow. The air drawn in will escape somewhere and be in equilibrium with the water at that point.

- Case A2 estimates airflow into a collection conduit through a drain annulus. No water is flowing into the drain. The air comes to equilibrium with the water flowing in the collection conduit and escapes at some point upstream or downstream of the drain.

- Case A3 estimates airflow from saturated air rising from a drain annulus due to a density difference between the air in the collection conduit and the ambient air. No water is flowing through the drain. The air is drawn in at a point upstream or downstream of the drain and reaches thermal and chemical equi-librium with the wastewater flowing in the collection conduit by the time it reaches the drain.

- Case B1 estimates airflow from manhole cover vents caused by a density difference between air in the collection conduit and the ambient air. The air flowing out of the vents is in thermal and chemical equilibrium with the water flowing in the collection conduit at that point.

- Case B2 estimates airflow through manhole cover vents induced by wind blowing in the upstream end of a collection conduit that is blocked off after the manhole. The air is in equilibrium with the water in the manhole.

- Case B3 estimates the airflow from manhole cover vents induced by wind blowing in one end of a collection conduit and flowing past the manhole to some point downwind. The air is in equilibrium with the water in the collection conduit at the manhole. No drains or vents are in the line between the upwind collection conduit end and the manhole.

- Case C1 estimates the airflow induced by wind blowing in one end of a collection conduit and out another. The air is in equilibrium with water at the downwind end of the collection conduit.

- Case C2 estimates the airflow into the collection conduit from a junction box induced by water flow through the junction box. This air escapes somewhere (e.g., the next junction box downstream) in equilibrium with the water flowing through at that point.

- Case C3 estimates airflow from the discharge end of a partially filled collection conduit resulting from density differences between the ambient air and the warm humid air in equilibrium with the wastewater.

- Case D1 estimates the airflow induced through a stack on an enclosed sump. Air is in equilibrium with the wastewater and is drawn into the system at some point upstream or downstream of the sump.

- Case D2 estimates airflow from an open trench based upon mass transfer in the rapid flowing water.

Enviromega of Burlington, Ontario, Canada recently measured air emissions from a laboratory simulation of industrial wastewater collection system elements [1] . The new measurement data has been used to test and refine existing analytical procedures used to estimate emissions from air and water sources. Models for four separate cases are developed on the basis of data collected by Enviromega. The models are as follows:

- Case E1 estimates air emissions from wastewater in a J trap without wastewater flow into the trap,

- Case E2 estimates air emissions from the wastewater flowing into a J trap,

- Case E3 estimates air emissions from a lift station where the pump is periodically lifting wastewater from a splash filled covered sump, and

- Case E4 estimates air emissions from wastewater flow into open sumps or junction boxes.

### 4.2.3 A Listing of Emission Factors

Air emissions factors are presented for induced airflow in collection conduit systems accepting hazardous aqueous waste. The major sources of induced airflow into and out of a collection conduit system are process drains, manholes, and junction boxes. Tables 4-2 through 4-8 describe the estimated fraction of the organic emitted from the three units of the collection conduit. The emission factors are listed for five different organic compounds that differ in volatility: 1,3-butadiene, toluene, naphthalene, 1-butanol, and phenol.

The airflow induced by the wind is sensitive to the geometry of the source, the direction of flow of the wind, and the velocity of the wind. Because of the large numbers of significant factors that could conceivably influence the rate of emissions due to wind, the emission estimates are presented as a range, with zero as the lower bound of the range and a combination of values from the three cases as the upper range. The upper range is not the greatest possible value of the estimated emissions, because higher collection system temperatures or higher wind speed could increase the emission rate. The choice of a specific value to be used for estimating emission factors from induced airflow in the collection conduit component is also presented in Tables 4-2 to 4-8. In some cases, the effects of the various mechanisms for airflow can be additive, but in some cases the effects would tend to cancel each other.

The summary of the result of the model weir calculations are presented in Table 4-8.

**Table 4-2. Estimated fraction emitted from dilute aqueous 1,3-butadiene in a waste collection system (a)**

| Case | Drains (A) | Manholes (B) | Collection conduits (C) |
| --- | --- | --- | --- |
| Case 1 | 0.63 | 0.087 | 0.95 |
| Case 2 | 0.73 | 0.21 | 0.79 |
| Case 3 | 0.54 | 0.147 | 0.56 |
| Typical value | 0.63 | 0.15 | 0.77 |

(a) Case A1 is Unit A with Case 1 conditions. The preceding discussion of units and cases defines the conditions.

**Table 4-3. Estimated fraction emitted from dilute aqueous toluene in a waste collection system (a)**

| Case | Drains (A) | Manholes (B) | Collection conduits (C) |
| --- | --- | --- | --- |
| Case 1 | 0.073 | 0.0045 | 0.48 |
| Case 2 | 0.113 | 0.0123 | 0.148 |
| Case 3 | 0.053 | 0.008 | 0.057 |
| Typical value | 0.08 | 0.0083 | 0.23 |

(a) Case A1 is Unit A with Case 1 conditions. The preceding discussion of units and cases defines the conditions.

**Table 4-4. Estimated fraction emitted from dilute aqueous naphthalene in a waste collection system (a)**

| Case | Drains (A) | Manholes (B) | Collection conduits (C) |
| --- | --- | --- | --- |
| Case 1 | 0.014 | 0.0008 | 0.14 |
| Case 2 | 0.022 | 0.0022 | 0.03 |
| Case 3 | 0.0098 | 0.0014 | 0.02 |
| Typical value | 0.015 | 0.0015 | 0.06 |

(a) Case A1 is Unit A with Case 1 conditions. The preceding discussion of units and cases defines the conditions.

**Table 4-5. Estimated fraction emitted from dilute aqueous 1-butanol in a waste collection system (a)**

| Case | Drains (A) | Manholes (B) | Collection conduits (C) |
| --- | --- | --- | --- |
| Case 1 | 0.0001 | 0.000006 | 0.00123 |
| Case 2 | 0.00017 | 0.000017 | 0.00023 |
| Case 3 | 0.00007 | 0.000011 | 0.00008 |
| Typical value | 0.00012 | 0.00001 | 0.0005 |

(a) Case A1 is Unit A with Case 1 conditions. The preceding discussion of units and cases defines the conditions.

**Table 4-6. Estimated fraction emitted from dilute aqueous phenol in a waste collection system (a)**

| Case | Drains (A) | Manholes (B) | Collection conduits (C) |
| --- | --- | --- | --- |
| Case 1 | 0.0000053 | $3\times10^{-7}$ | 0.000063 |
| Case 2 | 0.0000086 | $8.5\times10^{-7}$ | 0.000012 |
| Case 3 | 0.0000038 | $5.5\times10^{-7}$ | 0.0000041 |
| Typical value | 0.000006 | $6\times10^{-7}$ | 0.000026 |

(a) Case A1 is Unit A with Case 1 conditions. The preceding discussion of units and cases defines the conditions.

**Table 4-7. Estimated fraction emitted from wastewater in an open trench section**

| Compound | Partition coefficient (Y/X) | Fraction emitted to air |
| --- | --- | --- |
| 1,3-Butadiene | 7900 | 0.059 |
| Toluene | 371 | 0.045 |
| Naphthalene | 65.6 | 0.025 |
| Butanol | 0.494 | 0.0004 |
| Phenol | 0.0252 | 0.0002 |

(a) The compounds represent different compound types according to the partition coefficient or Henry’s law constant.

**Table 4-8. Fraction of a volatile component emitted from a model weir**

| Component | Fraction emitted |
| --- | --- |
| 1,4 Butadiene | 0.35 |
| Toluene | 0.20 |
| Naphthalene | 0.056 |
| 1-Butanol | 0.00062 |
| Phenol | 0.000033 |

## 4.3 AIR EMISSION MODELS

### 4.3.1 Case A1 Air Flow Induced by Waste Flow into Drain

Case A1 considers airflow into a drain induced by wastewater discharged to the collection conduit through a pipe inserted in the drain. The air is assumed to be drawn into the annulus with a velocity equal to that of the flowing water at the air/water interface. The velocity of the induced air is assumed to decrease to zero at the wall of the drain. The assumed air velocity profile has not been experimentally confirmed. The air drawn into the drain is assumed to escape at some other point in the system after coming to equilibrium with the wastewater. In relatively tight systems or systems with long runs of collection conduit between openings, the resistance to airflow will inhibit this mechanism of air induction. An illustration of this case is presented in Figure 4-1.

The calculation requires the following inputs: flow rate of wastewater, ratio of wastewater pipe area to drain pipe area, partition coefficient applicable to the pollutant of interest at the wastewater temperature, concentration of wastewater stream, and temperature of the ambient air. The molar air density is calculated at the ambient temperature based on the ideal gas law assuming an ambient pressure of one atmosphere. The influent flow rate of organics is calculated from the mass flow rate of wastewater and the mass fraction of organics in the wastewater. The influent air linear flow rate is calculated as one-fourth the linear wastewater flow rate based on the assumed airflow profile. This is converted to a molar airflow rate by multiplying by the area ratio (drain pipe area to wastewater pipe area) and the molar density of air.

The fraction emitted is calculated by multiplying the dimensionless partition coefficient by the ratio of molar flows of air to the total molar flow of air and water.

![Figure 4-1. Case A1. Air flow induced by waste flow into drain.](figures/figure-4-1-p051.png)

**Figure 4-1. Case A1. Air flow induced by waste flow into drain.**

$$
F=\frac{Arr(0.25)(0.0121/T_a)K}{Arr(0.25)(0.0121/T_a)K+0.0555}\tag{4-1}
$$

The above symbols are defined in Figure 4.1. Note that, within the limits of the assumption, a smaller wastewater pipe flowing at an equivalent volumetric flow rate will induce a greater airflow (and cause greater emissions) due to its higher linear velocity.

Note also that slightly greater emissions will occur on cooler days because more moles of denser ambient air will be drawn in (it is assumed that this air will come to thermal equilibrium with the wastewater before it escapes from the system).

The calculation results are presented in Table 4-9.

### 4.3.2 Case A2 Air Flow in Drain Due to Wind Pressure

Case A2 considers airflow into a drain and through the collection conduit. No water is flowing down the drain. The pressure creating the airflow is due to changes in wind velocity. The air pressure is estimated from the maximum pressure obtained from wind flowing at 160 cm/s (3.5 mph) with the pitot tube pointed into the wind. The drain would not normally be oriented into the wind, but wind flow patterns and pressures are expected to be influenced by the location of the drain relative to wind, buildings, sumps, etc. An illustration of this case is presented in Figure 4-2.

The air flowing into the drain is assumed to escape at some other point in the system after coming to equilibrium with the wastewater. The frictional drag on the drain and in the headspace of the collection conduit will determine the flow of air in response to the pressure exerted by the wind. The general assumptions about case A2 are presented in Table 4-10.

**TABLE 4-9. RESULTS OF CALCULATIONS FOR AIR EMISSIONS FROM A DRAIN.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-9-p053)

| arr | K | Ta | T(C) | F |
| --- | --- | --- | --- | --- |
| 4 | 371 | 298 | 25 | 0.21 |
| 4 | 371 | 273 | 0 | 0.23 |
| 4 | 0.5 | 298 | 25 | 0.00037 |
| 4 | 0.5 | 273 | 0 | 0.0040 |
| 13.7 | 371 | 298 | 25 | 0.48 |
| 13.7 | 371 | 273 | 0 | 0.50 |
| 13.7 | 0.5 | 298 | 25 | 0.00125 |
| 13.7 | 0.5 | 273 | 0 | 0.00137 |

Air

![Figure 4-2. Case A2. Air flow induced by wind](figures/figure-4-2-p054.png)

**Figure 4-2. Case A2. Air flow induced by wind**

**TABLE 4-10. GENERAL ASSUMPTIONS AND CALCULATIONS FOR CASE A2**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-10-p055)

| Column 1 | Column 2 |
| --- | --- |
| Air temperature | 25 °C |
| Relative humidity | 50 percent |
| Collection conduit temperature | 30 °C |
| Friction factor for air | 0.006 |
| Wind velocity | 156 cm/s (3.5 MPH) |
| Radius of collection conduit | 30.48 cm (12 in) |
| Depth of liquid in collection conduit | 24.4 cm (9.6 in) |
| Headspace hydraulic radius | 10.9 cm |
| Flow of water in collection conduit | 42,000 cm³ /s |
| Headspace area in collection conduit | 1,830 cm² |
| Density of air at 25 °C | 0.0012 g/cm³ |
| K partition coefficient (Y/X) | 371 |
| Weight fraction organics in water | 0.0005 |
| Flow of organics in collection conduit water | 21.1 g/s |
| Molar density of air in collection conduit | 0.00004 mol/cm³ . |

The maximum pressure exerted by the wind is calculated based on a solution of the Bernoulli equation:

$$
\Delta P=\frac{\nu^2\rho}{2g_c}\tag{4-2}
$$

where, ΔP = calculated pressure, g force/cm² ;

$$
\nu  = wind velocity, 156 \mathrm{cm}/s (3.5 mph);
$$

ρ = density of air at 25 °C, 0.0012 g/cm³ ; and

$$
gc = 980.665 g-\mathrm{cm}/gF-s^{2} .
$$

156$^{2}$ 0.0012 g force

$$
\Delta P =\frac{156^{2} 0.0012}{2 980.665} = 0.015 \frac{g force}{\mathrm{cm}^{2}}
$$

This value of the maximum pressure is equated to the energy of the air velocity in the collection conduit and the frictional losses in the collection conduit:

$$
\frac{\Delta P}{\rho}=\left(1+K_e+\frac{4FL}{D}Arr^2+\frac{4FL_2}{D_2}+K_1\right)\frac{\nu^2}{2g_c}\tag{4-3}
$$

where,

$$
\Delta P = pressure, 0.015 g force/\mathrm{cm}^{2} ;
$$

ρ = density of air, 0.0012 g/cm³ ;

$$
Ke = diameter change coefficient, 0.31;
$$

F = friction factor of air, 0.006;

L = length of collection conduit, (1,220 cm for example case A2); and D = equivalent diameter of the headspace in the collection conduit, 40.4 cm (four times the hydraulic radius).

Arr = area ratio of collection conduit segment,

0.219 L2 = length of drain, (61 cm x 2 drains = 122 cm for Case A2 D2 = diameter of drain, 20.3 cm

$$
K1 = loss coefficient, 5
$$

$$
gc = 980.665 g-\mathrm{cm}/gF-s2
$$

Solving for ν, the velocity of air in the drain is 62 cm/s (122 ft/min). The sectional area of the drain is 324 cm² permitting a calculated airflow of 20,000 cm³ /s.

$$
M = \rho  Q = 0.81
$$

where, M = molar flow rate of air, mol/s; ρ = density of air, 4 10⁻⁵ mol/cm³ ; and

$$
Q = volumetric flow rate, 2 10^{4} \mathrm{cm}^{3} /s.
$$

The molar flow rate of the air is then calculated as 0.81 mol/s.

The flow rate of organics in the air at equilibrium with the initial concentration of organics in the water is as follows:

$$
O = M K C Mw\tag{4-4}
$$

[Verify equation (4-4)](TRANSCRIPTION-ISSUES.md#eq-4-4-p057)

$$
2.7 = (.81)(371)(0.0005)(18)
$$

where, O = molar flow rate of organic in air, mol/s;

M = molar flow rate of air, 0.81 mol/s;

$$
K = organic partition coefficient 371 \mathrm{mol}/\mathrm{mol};
$$

C = concentration of organic, 0.0005 g/g water;

and Mw = molecular weight of water, 18 g/mol. The flow of organic in the exit air is then 2.7 g/s.

The fraction of organics present in the air at equilibrium, f, is independent of concentration (as long as K is a constant).

The fraction of organics in the air is the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

$$
f = O / ( O + M )\tag{4-5}
$$

[Verify equation (4-5)](TRANSCRIPTION-ISSUES.md#eq-4-5-p058)

$$
f = 2.7/(21.1 + 2.7)
$$

$$
f = 0.11.
$$

The fraction of organics present in the air is also the fraction lost as air emissions.

### 4.3.3 Case A3 Airflow Induced by Density Differences

Case A3 considers airflow up from a drain induced by density differences between the ambient air outside the manhole and the warm humid air in the collection conduit. No water is flowing in the drain. The wastewater in the collection conduit is assumed to be flowing in a direction perpendicular to the airflow through the vents; the air is assumed to be saturated with water and at chemical and thermal equilibrium with the wastewater. In the case considered, the drain is assumed to be 10 cm (4 in.) in diameter and 61 cm (2 ft) long. Frictional losses through both the drain and the collection conduit are considered, based on a friction factor of 0.06. The height of the "stack" is assumed to be 61 cm (2 ft). This is the vertical distance between the level of the water in the collection conduit and the drain. Ambient conditions are assumed to be 25 °C and 50 percent relative humidity. The wastewater temperature is assumed to be 30 °C, and a greater difference in the ambient temperature and the sewer temperature would tend to increase the effect of density differences. An illustration of this case is presented in Figure 4-3. The assumptions about Case A3 are presented in Table 4-11. These assumptions are used for the calculations in this section.

![Figure 4-3. Case A3. Air flow induced by density differences](figures/figure-4-3-p059.png)

**Figure 4-3. Case A3. Air flow induced by density differences**

**TABLE 4-11. GENERAL ASSUMPTIONS AND CALCULATIONS FOR CASE A3**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-11-p060)

| Column 1 | Column 2 |
| --- | --- |
| Air temperature | 25 °C |
| Relative humidity | 50 percent |
| Collection conduit temperature | 30 °C |
| Friction factor for air | 0.006 |
| Radius of collection conduit | 30.48 cm |
| Depth of liquid in collection conduit | 24.4 cm |
| Headspace hydraulic radius | 10.9 cm |
| Flow of water in collection conduit | 42,000 is |
| Headspace area in collection conduit | 1,828 cm2 |
| Density of saturated air at 40 °C | 0.00117 g/cc |
| Density of air at 25 °C | 0.0012 g/cc |
| K partition coefficient (Y/X) | 371 |
| Weight fraction organics in water | 0.0005 |
| Flow of organics in |  |
| collection conduit water | 21.3 g/s |
| Molar density of air in collection conduit | 0.00004 |
|  | mol/cm³ . |

The densities of ambient air and warm humid collection conduit air are calculated, and the density difference across the drain system is calculated as 0.0000839 g/cm³ . The maximum pressure from density differences is the product of the density difference and height. This value of the maximum pressure from density differences is equated to the energy of the air velocity in the collection conduit and the frictional losses in the collection conduit:

$$
\nu=\sqrt{\frac{2g_c\Delta P/\rho}{1+K_e+\dfrac{4FL}{D}Arr^2+\dfrac{4FL_2}{D_2}+K_1}}\tag{4-6}
$$

where, ν = the velocity of air exiting the drain hub (cm/s);

$$
\Delta P = pressure, 0.0019 g force/\mathrm{cm}^{2} ;
$$

ρ = density of air, 0.0012 g/cm³ ;

$$
Ke = diameter change coefficient, 0.31;
$$

F = friction factor of air, 0.006;

L = length of collection conduit, 610 cm;

D = equivalent diameter of the headspace in the collection conduit, 43.6 cm (four times the hydraulic radius);

Arr = area ratio of collection conduit segment, 0.219;

L2 = length of drain, 61 cm;

D2 = diameter of drain, 20.3 cm;

$$
K1 = loss coefficient, 3; and
$$

$$
gc = 980.665 g-\mathrm{cm}/gF-s^{2} .
$$

Solving for ν, the velocity of air in the drain hub is 26.9 cm/s (53 ft/min). The sectional area of the drain hub is 324 cm2 permitting a calculated airflow of 8,716 cm³ /s. The molar density of the air is 4.0 10⁻⁵ mol/cm³ . a molar airflow rate is then calculated as (8,716 cm³ /s)(4.0 10⁻⁵ mol/cm³ ), or 0.35 mol/s. The flow rate of organics in the air at equilibrium with the initial concentration of organics in the water is calculated using Equation 4-4:

$$
O = (0.35 \mathrm{mol}/s)(371)(0.0005 g/g)(18 g/\mathrm{mol}).
$$

$$
O = 1.17 g/s.
$$

The fraction of organics present in the air at equilibrium is independent of concentration (as long as K is a constant). The fraction of organics in the air is the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

f = O / ( O + M ), where the variables are as previously defined in case A2,

$$
f = 1.17 / (1.17 + 21.3)
$$

$$
f = 0.053.
$$

### 4.3.4 Case B1 Manhole venting due to density effects

Case B1 considers airflow from the vents in a manhole cover induced by density differences between the ambient air outside the manhole and the warm humid air in the collection conduit. An illustration of this case is presented in Figure 4-4. The wastewater in the collection conduit is assumed to be flowing in a direction perpendicular to the airflow through the vents; the air is assumed to be saturated with water and at chemical and thermal equilibrium with the wastewater. In the case considered, the manhole cover is assumed to have four vent holes of 2.5 cm (1 in.) diameter. Frictional losses through the manhole are assumed negligible relative to losses through the manhole cover vents. The height of the "stack" is assumed to be 67 cm (2 ft). This is the vertical distance between the level of the water in the collection conduit and the manhole cover.

![Figure 4-4. Case B1. Manhole venting induced by density](figures/figure-4-4-p063.png)

**Figure 4-4. Case B1. Manhole venting induced by density**

differences Ambient conditions are assumed to be 25 °C and 50 percent relative humidity. The wastewater temperature is assumed to be 30 °C.

The densities of ambient air and warm humid collection conduit air are calculated, and the density difference across the manhole cover is determined. The gas velocity through the manhole cover vents was then calculated from the density difference using the equation for a sharp edged orifice:

$$
\nu  = 0.61 ( 2 g_{c} h \frac{\Delta \rho }{\rho } )^{0.5}\tag{4-7}
$$

[Verify equation (4-7)](TRANSCRIPTION-ISSUES.md#eq-4-7-p064)

where, ν = linear velocity through the vent hole, cm/s;

$$
gc = Gravitational constant, 981 \mathrm{cm}/s^{2} ;
$$

h = height of manhole above conduit, 61 cm (2 ft); Δρ = density difference of air above and below manhole, 3.2 10⁻⁵ g/cm³ ; and ρ = density of warm humid air, 0.00117 g/cm³ .

(Frictional losses through the thickness of the cover are negligible.)

0.5 3.2 10⁻⁵

![EPA source expression](figures/math-p064-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p064-24)

The air velocity is converted to a volumetric flow rate by multiplying by the cross-sectional area of the vent holes, 20 cm²

cm

$$
\nu  = 34.9 \frac{\mathrm{cm}}{s}
$$

(0.022 ft² ) by the vent velocity 34.9 cm/s. Based on this airflow, 710 cm³ /s, the wastewater flow in the collection conduit, and a partition coefficient appropriate for the compound of interest at the wastewater temperature, the fractional emission is calculated. (The wastewater flow is 2,360 mol/s and was calculated from an assumed collection conduit size, slope, roughness, and an assumed wastewater depth in the collection conduit.) The fraction emitted is calculated as

$$
F=\frac{GK}{GK+L}\tag{4-8}
$$

0.0285 x 371 F = 0.0285 x 371 + 2360

$$
F = 0.0045
$$

where,

![EPA source expression](figures/math-p065-12.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p065-12)

G = airflow rate from the cover vents, 0.0285 mol/s;

K = 371, air/water partition coefficient for compound of interest at wastewater temperature, dimensionless; and

$$
L = wastewater flow rate through collection conduit,
$$

2,360 mol/s.

### 4.3.5 Case B2 Manhole Venting Due to Wind

Case B2 estimates airflow through manhole cover vents resulting from wind blowing into the upstream end of a collection conduit.

An illustration of this case is presented in Figure 4-5. The air flows down the collection conduit to the manhole where further airflow is obstructed. This might occur where a collection conduit ends at a pump sump or where a change in pipe size or slope results in a completely filled pipe with no air space. The airflow rate is estimated by calculating the air velocity through the manhole cover vents that would result in a frictional head loss equal to that available from the wind blowing into the

![Figure 4-5. Case B2. Manhole venting due to wind](figures/figure-4-5-p066.png)

**Figure 4-5. Case B2. Manhole venting due to wind**

upstream end of the collection conduit. Frictional losses through the collection conduit, the manhole, and the cover thickness are assumed to be negligible in comparison to losses through the cover vents.

Frictional losses through the cover vents are calculated using an equation for flow through a sharp-edged orifice:

$$
\nu=0.61\left(\nu_w^2\frac{D_a}{D_s}\right)^{0.5}\tag{4-9}
$$

where,

$$
\nu  = linear velocity through vent cover, \mathrm{cm}/s;
$$

$$
\nu w = wind velocity, 156 \mathrm{cm}/s (3.5 mph);
$$

$$
\rho a = ambient air density, 0.0012 g/\mathrm{cm}^{3} ; and
$$

ρs = density of warm humid air in collection conduit, 0.00117 g/cm³ . Substituting into Equation 4-9 to estimate the velocity out of the manhole vent cover openings,

0.5 .0012

![EPA source expression](figures/math-p067-21.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p067-21)

$$
\nu  = 96.3 \mathrm{cm}/s (2.1 mph)
$$

The manhole cover is assumed to have four vents of 2.5 cm (1 in.) diameter. The wind velocity in the direction of the collection conduit is assumed to be 156 cm/s (3.5 mph). The factor of 0.61 is an orifice coefficient that will be approximately constant for the range of flows considered.

The molar airflow rate can be calculated from the linear velocity through the cover vents (96.3 cm/s) by multiplying by the total area of the four vents, 20 cm² (0.022 ft² ), and by the molar density at the warm humid collection conduit conditions, 0.00004 mol/cm³ .

0.078 mol/s = (96.3 cm/s)(20cm² )(0.00004) The wastewater flow rate in the collection conduit is implicitly specified on the basis of assumed collection conduit depth, diameter, slope, and roughness (2,360 mol/s).

The fractional emission of organics is calculated from Equation 4-8, using the molar flow rates of air and water, and a dimensionless partition coefficient appropriate for the compounds of interest at the wastewater temperature:

GK

$$
F = \frac{GK}{GK + L}
$$

where,

$$
G = airflow rate, 0.078 \mathrm{mol}/s;
$$

![EPA source expression](figures/math-p068-13.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p068-13)

$$
L = water flow rate, 2,360 \mathrm{mol}/s.
$$

$$
F = (0.078)(371)/ [(0.078)(371)+ 2360]
$$

$$
F = 0.121
$$

### 4.3.6 Case B3 Manhole venting due to wind underflow

Case B3 considers emissions from manhole cover vents over a flowing, partially filled collection conduit. Air resulting from wind blowing in one end of the collection conduit is flowing in the upper portion of the collection conduit. The direction of the airflow relative to the water flow is not considered; it is assumed that the air in the collection conduit is at thermal and chemical equilibrium with the wastewater at the location of the manhole. An illustration of this case is presented in Figure 4-6.

The air velocity resulting from the wind pressure is calculated from a Bernoulli equation based on frictional losses through the unfilled section of the pipe;

$$
\nu=\left(\frac{\nu_w^2D_a/D_s}{1+4fL/D}\right)^{0.5}\tag{4-10}
$$

where, ν = linear velocity of air through unfilled section of collection conduit, 80 cm/s (1.79 mph);

νw = velocity of wind, 156 cm/s (3.5 mph); ρa = density of ambient air, 0.0012 g/cm³ ; ρs = density of humid air in collection conduit, 0.00117 g/cm³ ;

f = friction factor for air, assumed constant at 0.006, dimensionless;

L = length of collection conduit, 4,570 cm; and D = equivalent diameter (four times the hydraulic radius) of unfilled section of collection conduit, 40.4 cm.

0.5 .0012 156$^{2}$ .00117

![EPA source expression](figures/math-p069-19.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p069-19)

$$
\nu  = 80 \mathrm{cm}/s (1.79 mph).
$$

The velocity is then used to calculate the pressure drop through the shorter length of collection conduit between the manhole and the discharge end of the collection conduit:

4 f L$_{s}$ ν [2] ρ$_{s}$

![EPA source expression](figures/math-p069-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p069-28)

where:

$$
\Delta P = pressure drop through collection conduit between
$$

manhole and discharge end, g force/cm2 Ls = length of collection conduit between manhole and gas exit, 3,050 cm

$$
gc = gravitational constant, 981 g \mathrm{cm}/g force-52
$$

![Figure 4-6. Case B3. Manhole venting due to wind underflow](figures/figure-4-6-p070.png)

**Figure 4-6. Case B3. Manhole venting due to wind underflow**

4 (.006) (3050) (80) [2] (.00117)

![EPA source expression](figures/math-p071-02.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p071-02)

$$
\Delta P = 0.0069
$$

This pressure (0.0064 g force/cm2) is then used as the driving force in the equation for flow through a square-edged orifice to calculate the linear velocity of air emitted from the manhole cover vents:

ΔP 5

$$
\nu _{c} = 0.61 (2 g_{c} \frac{\Delta P}{\rho _{s}})^{0.5}
$$

where:

νc = linear velocity through the cover vents, cm/s

$$
0.61 = orifice coefficient (dimensionless) appropriate
$$

for the velocity range expected.

ν$^{2}$ 5

$$
\nu _{c} = 0.61 ( 4 f L_{s} \frac{\nu ^{2}}{D})^{0.5}
$$

cm

$$
\nu _{c} = 65.7 \frac{\mathrm{cm}}{s}
$$

Note that the above equations can be combined:

0.5 (.0069)

![EPA source expression](figures/math-p071-27.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p071-27)

The linear velocity can be converted to a molar flow rate by multiplying by the cross-sectional area of the vents, 20 cm2 (four vents each 2.5 cm [1 in.] in diameter assumed in the example), and the molar density of warm humid air at the wastewater temperature, 4·10⁻⁵ mol/cm³ . The wastewater flow rate, 2,360 mol/s, has been implicitly specified in the example from the depth, diameter, slope, and roughness of the collection conduit. The fraction of organics emitted is calculated from Equation 4-8, using the molar flow rates and a dimensionless partition coefficient appropriate for the compound of interest at the wastewaters' temperature:

GK

$$
F = \frac{GK}{GK + L}
$$

where, F = fraction of organics emitted through manhole cover vents;

![EPA source expression](figures/math-p072-14.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p072-14)

$$
K = partition coefficient, 371, dimensionless; and
$$

$$
L = wastewater flow rate, 2,360 \mathrm{mol}/s.
$$

(.053)(371)

$$
F = \frac{(.053)(371)}{(.053)(371) + 2360}
$$

$$
F = 0.008
$$

### 4.3.7 Case C1 Conduit air flow due to wind

Case C1 considers air blowing directly into one end of a collection conduit, reaching thermal and compositional equilibrium within the collection conduit and exiting a junction box. An illustration of this case is presented in Figure 4-7. The general assumptions of Case C1 are presented in Table 4-12.

The maximum pressure exerted by the wind is calculated based on a solution of the Bernoulli equation (see Equation 4-2):

![Figure 4-7. Case C1. Conduit air flow induced by wind](figures/figure-4-7-p073.png)

**Figure 4-7. Case C1. Conduit air flow induced by wind**

**TABLE 4-12. GENERAL ASSUMPTIONS AND CALCULATIONS FOR CASE C1:**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-12-p074)

| Column 1 | Column 2 |
| --- | --- |
| Air temperature | 25 °C |
| Relative humidity | 50 percent |
| Collection conduit temperature | 30 °C |
| Friction factor for air | 0.006 |
| Wind velocity | 156 cm/s (3.5 MPH) |
| Radius of collection conduit | 30.48 cm (12 in.) |
| Depth of liquid in collection conduit | 24.4 cm (9.6 in.) |
| Headspace hydraulic radius | 10.9 cm |
| Flow of water in collection conduit | 42,196 cm³ /s |
| Headspace area in collection conduit | 1,828 cm² |
| Density of air at 25 °C | 0.0012 g/cm³ |
| K partition coefficient (Y/X) | 371 |
| Weight fraction organics in water | 0.0005 |
| Flow of organics in collection conduit water 21.1 g/s |  |

Molar density of air in collection conduit 0.00004 mol/cm³ .

ρ

$$
\Delta P = \nu ^{2} \frac{\rho }{2 g_{c}}
$$

where, ΔP = calculated pressure, g force/cm² ;

$$
\nu  = wind velocity, 156 \mathrm{cm}/s (3.5 mph);
$$

ρ = density of air at 25 °C, 0.0012 g/cm³ ; and

$$
gc = 980.665 g-\mathrm{cm}/gF-s^{2} .
$$

156$^{2}$ 0.0012 g force

$$
\Delta P =\frac{156^{2} 0.0012}{2 980.665} = 0.015 \frac{g force}{\mathrm{cm}^{2}}
$$

This value of the maximum pressure is equated to the energy of the air velocity in the collection conduit and the frictional losses in the collection conduit:

$$
\frac{\Delta P}{\rho } = ( 1 + \frac{4 F L}{D} ) \frac{\nu ^{2}}{2 g_{c}}\tag{4-11}
$$

[Verify equation (4-11)](TRANSCRIPTION-ISSUES.md#eq-4-11-p075)

where,

$$
\Delta P = pressure, 0.015 g force/\mathrm{cm}^{2} ;
$$

ρ = density of air, 0.0012 g/cm³ ; F = friction factor of air, 0.006; L = length of collection conduit, 4570 cm; D = equivalent diameter of the headspace in the collection conduit, 40.4 cm (four times the hydraulic radius), and

$$
gc = 980.665 g-\mathrm{cm}/gF-s^{2} .
$$

Solving for ν, the velocity of air in the collection conduit is 80 cm/s (1.8 mph). The sectional area of the headspace is 1,828 cm² permitting a calculated airflow of 146,000 cm³ /s. The molar density of the air is 4 10⁻⁵ mol/cm³ ; a molar airflow rate is then calculated as (1.46 10⁵ cm³ /s) (4 10⁻⁵ mol/cm³ ), or 5.8 mol/s. The concentration of organics in the air at equi-librium with the initial concentration of organics in the water is as follows:

(5.8 mol/s)(371)(0.0005 g/g)(18 g/mol) or 19.4 g/s . The fraction of organics present in the air at equilibrium is independent of concentration (as long as K is a constant). The fraction of organics in the air is estimated with Equation 4-8, using the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

f = O / ( O + M ), where the variables are as previously defined in case A2,

$$
f = 19.4 / (21.1 +19.4)
$$

$$
f = 0.48.
$$

### 4.3.8 Case C2 Conduit Air Flow Induced by Water Flow

Case C2 estimates airflow into a collection conduit from a junction box, induced by water flow in the collection conduit. This air reaches thermal and compositional equilibrium within the collection conduit and is discharged from the collection conduit at the next junction box. An illustration of this case is presented in Figure 4-8. The assumptions are presented in Table 4-13.

The velocity profile for the surface of the water in the collection conduit is assumed to be given by the following empirical relationship:

$$
\nu^+=8.5+2.5\ln(Y/e)\qquad[Y>e]\tag{4-12}
$$

where:

ν$^{+}$ = velocity quotient, the ratio of the velocity to the friction velocity,

$$
e = surface roughness, \mathrm{cm}
$$

Y = distance from a point on the surface to the nearest wall surface interface, cm.

Air

![Figure 4-8. Case C2. Conduit air flow induced by water flow](figures/figure-4-8-p077.png)

**Figure 4-8. Case C2. Conduit air flow induced by water flow**

**TABLE 4-13. GENERAL ASSUMPTIONS AND CALCULATIONS, CASE C2.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-13-p078)

| Column 1 | Column 2 |
| --- | --- |
| Air temperature | 25 °C |
| Relative humidity | 50 percent |
| Collection conduit temperature | 30 °C |
| Friction factor for air | 0.006 |
| Radius of collection conduit | 30.48 cm |
| Depth of liquid in collection conduit | 24.4 cm |
| Headspace hydraulic radius | 10.9 cm |
| Flow of water in collection conduit | 42,196 cm³ /s |
| Headspace area in collection conduit | 1,828 cm² |
| Density of air at 25 °C | 0.0012 g/cm³ |
| g partition coefficient (Y/X) | 371 |
| Weight fraction organics in water | 0.0005 |
| Flow of organics in collection conduit water 21.1 g/s |  |
| Molar density of air in collection conduit | 0.00004 mol/cm³ |
| Reynolds number for airflow | 2,100 |
| Average velocity of water | 39 cm/s |
| Surface velocity of water | 42 cm/s |
| Roughness of collection conduit wall | 0.21 cm |
| Slope of collection conduit | 0.000431. |

The average velocity in the collection conduit is estimated as 38.7 cm/s integrating the above equation for average flow. The average surface velocity was 42.2 cm/s. The perimeter of the surface was 60 cm, and the perimeter of the collection conduit headspace was 108 cm. The average velocity of the airflow was established as follows:

cm cm 60 cm

![EPA source expression](figures/math-p079-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p079-08)

s s 60 cm + 108 cm This average air velocity of 15.07 cm/s is 36 percent of the water velocity in the collection conduit. This estimated ratio of air velocity to water velocity compares favorably to a reported percentage of 35 for laminar airflow due to liquid drag² . The estimated Reynolds number for the above flow conditions suggests that the flow of air may be in the transitional zone. The assumption of laminar flow of air may have overestimated the flow of air by 20 percent.

The estimated velocity of air in the collection conduit is 15 cm/s (0.33 MPH). The sectional area of the headspace is 1,828 cm2 permitting a calculated airflow of 27,000 cm³ /s. The molar density of the air is 4 10⁻⁵ mol/cm³ ; a molar airflow rate is then calculated as (2.7 10⁴ cm³ /5)(4 10⁻⁵ mol/cm³ ), or 1.08 mol/s. The flow rate of organics in the air at equilibrium with the initial concentration of organics in the water is as follows:

(1.08 mol/s)(371)(0.0005 g/g)(18 g/mol) or 3.61 g/s .

The fraction of organics present in the air at equilibrium is independent of concentration (as long as K is a constant). The fraction of organics in the air is estimated with Equation 4-8, using the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

f = O / ( O + M ), where the variables are as previously defined in case A2,

$$
f = 3.61 / (21.1 + 3.61), and
$$

$$
f = 0.146.
$$

### 4.3.9 Case C3 Conduit air flow due to density differences

This calculation considers airflow from the discharge end of a partially filled collection conduit to the influent end of the collection conduit resulting from a density difference between the cooler ambient air and the warm humid air in equilib-rium with the wastewaters. The air flowing from the collection conduit is assumed to be in thermal and chemical equilibrium with the wastewater. Air and water flow countercurrently. An illustration of this case is presented in Figure 4-9.

The ambient temperature and relative humidity and the wastewater temperature are used to calculate the density difference; the slope and length of the collection conduit are used to calculate the elevation difference producing the "stack effect." Based on the length, diameter, and depth in the collection conduit, the frictional resistance to airflow is determined as a function of air velocity. The air velocity is calculated from a balance of the "stack effect" and the frictional losses using a form of the Bernoulli equation (see Equation 4-6):

$$
\nu=\left[\frac{2g_c\,\Delta\rho\,h}{\rho(1+4FL/D)}\right]^{0.5}\tag{4-13}
$$

ρ ( 1 + ) D

where, Air

![Figure 4-9. Case C3. Conduit air flow induced by air density](figures/figure-4-9-p081.png)

**Figure 4-9. Case C3. Conduit air flow induced by air density**

differences ν = velocity of air through the collection conduit headspace, 5.3 cm/s; gc = acceleration of gravity, 981 cm/s²

$$
\Delta \rho  = density difference between ambient air and warm
$$

humid air in collection conduit, 3.2 10⁻⁵ g force/cm2; h = elevation difference determined from collection conduit length and slope, 2 cm; ρ = density of warm humid air in collection conduit, 0.00117 g/cm³ ; F = friction factor for airflow through collection conduit, assumed constant at 0.006, dimensionless;

$$
L = collection conduit length, 4,570 \mathrm{cm}; and
$$

D = diameter of circle having equivalent area to the cross section of the collection conduit headspace, 40.4 cm.

This velocity is converted to a molar flow rate by multiplying by the equation cross-sectional area of the headspace in the collection conduit, 1,828 cm² and the molar density of air at the wastewater temperature, 4.0 10⁻⁵ mol/cm² .

M = ρ A V = 0.387 where, M = molar flow rate of air, 0.382 mol/s; ρ = density of air, 0.00004 mol/cm³ ;

A = cross-sectional area, 1828 cm² ; and

$$
V = velocity, 5.3 \mathrm{cm}/s.
$$

The water flow rate (2,360 mol/s) is specified implicitly by the slope, diameter, depth, and roughness of the collection conduit. The fraction of influent organics that is emitted is calculated from the molar flow rates of water and air and the dimensionless partition coefficient for the compound of interest at the wastewater temperature. Air emitted from the collection conduit is assumed to be in equilibrium with influent wastewater. The fractional emissions are calculated as:

$$
F = G K / (G K+ L) = 0.057,
$$

where,

$$
G = airflow rate, 0.387 \mathrm{mol}/s;
$$

K = 371, dimensionless partition coefficient for compound of interest; and

$$
L = wastewater flow rate, 2,360 \mathrm{mol}/s.
$$

### 4.3.10 Case D1 Stack Vent Air Flow

Case Dl considers emissions from a stack on a sump. The stack was designed to promote the discharge of fumes above workers' heads so that their exposures to environmental releases would be reduced. Case Dl uses a method identical to Case A3 to estimate the airflow due to the stack effect. An illustration of this case is presented in Figure 4-10. The assumptions are presented in Table 4-14.

Case Dl considers airflow up from a sump; through a vent induced by density differences between the ambient air outside the sump and the warm humid air in the collection conduit. The wastewater in the collection conduit is assumed to be flowing in a direction perpendicular to the airflow through the vents; the air is assumed to be saturated with water and at chemical and thermal equilibrium with the wastewater. In the case considered, the vent is assumed to be 10 cm (4 in.) in diameter and 366 cm (12 ft) long. Frictional losses through both the drain and the collection conduit are considered, based on a friction factor of 0.06. The height of the "stack" is assumed to be 366 cm (12 ft). This is the vertical distance between the top of the sump and the vent top. Ambient conditions are assumed to be 25 °C and 50

![Figure 4-10. Case D1. Closed junction box vent induced by air](figures/figure-4-10-p084.png)

**Figure 4-10. Case D1. Closed junction box vent induced by air**

density differences from open exit conduit.

**TABLE 4-14. GENERAL ASSUMPTIONS AND CALCULATIONS, CASE D-1.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-14-p085)

| Column 1 | Column 2 |
| --- | --- |
| Air temperature | 25 °C |
| Relative humidity | 50 percent |
| Collection conduit temperature | 30 °C |
| Friction factor for air | 0.006 |
| Radius of collection conduit | 30.48 cm |
| Depth of liquid in collection conduit | 24.4 cm |
| Headspace hydraulic radius | 10.9 cm |
| Flow of water in collection conduit | 42,000 cm³ /s |
| Headspace area in collection conduit | 1,830 cm² |
| Density of saturated air at 30 °C | 0.00117 g/cm³ |
| Density of air at 25 °C | 0.0012 g/cm³ |
| K partition coefficient (Y/X) | 371 |
| Weight fraction organics in water | 0.0005 |
| Flow of organics in |  |
| collection conduit water | 21.3 g/s |
| Molar density of air in collection |  |
| conduit | 0.00004 |
|  | mol/cm³ . |

percent relative humidity. The wastewater temperature is assumed to be 30°C.

The maximum pressure from a warm humid collection conduit air is calculated from the product of the density difference and height. This value of the maximum pressure from density differences is equated to the energy of the air velocity in the collection conduit and the frictional losses in the collection conduit (see Equation 4-3):

ΔP 4 F L 4 F L2 ν$^{2}$

![EPA source expression](figures/math-p086-10.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p086-10)

ρ D D2 2 g$_{c}$ where,

$$
\Delta P = pressure, 0.0117 g force/\mathrm{cm}^{2} ;
$$

ρ = density of air, 0.0012 g/cm³ ;

$$
Ke = diameter change coefficient, 0.378;
$$

F = friction factor of air, 0.006;

L = length of collection conduit, 3,048 cm;

D = equivalent diameter of the headspace in the collection conduit, 43.6 cm (four times the hydraulic radius);

Arr = area ratio of collection conduit segment, 0.055;

L2 = length of drain, 366 cm;

D2 = diameter of vent stack, 10 cm;

$$
K1 = loss coefficient, 3; and
$$

$$
gc = 980.665 g-\mathrm{cm}/gF-s2.
$$

Solving for ν, the velocity of air in the vent stack is 62 cm/s (118 ft/min). The sectional area of the vent is 324 cm² permitting a calculated airflow of 20,000 cm³ /s. The molar density of the air is 4.0 10⁻⁵ mol/cm³ . a molar airflow rate is then calculated as (20,000 cm³ /s)(4.0 10⁻⁵ mol/cm³ ), or 0.8 mol/s. The flow rate of organics in the air at equilibrium with the initial concentration of organics in the water is as follows:

(0.8 mol/s)(371)(0.0005 g/g)(18 g/mol) or 2.7 g/s .

The fraction of organics present in the air at equilibrium is independent of concentration (as long as K is a constant). The fraction of organics in the air is the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

f = O / ( O + M ), where the variables are as previously defined in case A2,

$$
f = 2.7 / (21.3 + 2.7)
$$

$$
f = 0.11.
$$

### 4.3.11 Case D2 Stack Vent Working Loss

Case D2 considers emissions from a stack on a sump due to working losses in the enclosed headspace of the sump. An illustration of this case is presented in Figure 4-11. The stack is designed to promote the discharge of working loss fumes above workers' heads so that their exposures to environmental releases would be reduced. Case D2 assumes that the working losses are assumed to be saturated with water and at chemical and thermal equilibrium with the wastewater. In the case considered, the sump has a working loss due to flow variability in the system.

$$
Q = 1.157 10^{-5} V T
$$

where, Q = flow rate of air from vent, L/s;

V = volume of headspace in the sump, 10,000 L; and T = turnovers of headspace, 3 per day.

Q = 1.157 10⁻⁵ (10,000L) (3 per day)

$$
Q = 0.35 L/s (350 \mathrm{cm}^{3} /s).
$$

![Figure 4-11. Case D2. Closed junction box vent induced by](figures/figure-4-11-p088.png)

**Figure 4-11. Case D2. Closed junction box vent induced by**

working losses from water seal on entrance and exit conduit.

The molar density of the air is 4.0 10⁻⁵ mol/cm3; a molar airflow rate is then calculated as (350 cm³ /s)(4.0 10⁻⁵ mol/cm³ ), or 0.014 mol/s. The flow rate of organics in the air at equilibrium with the initial concentration of organics in the water is as follows:

(0.014 mol/s)(371)(0.0005 g/g)(18 g/mol) or 0.047 g/s .

The fraction of organics present in the air at equilibrium is independent of concentration (as long as K is a constant). The fraction of organics in the air is estimated from Equation 4-8, using the ratio of the mass flow in the air divided by the sum of the mass flow in the air and water:

f = O / ( O + M ), where the variables are as previously defined in case A2,

$$
f = 0.047 / (21.3 + 0.047)
$$

$$
f = 0.0022.
$$

### 4.3.12 Case D3 Trench volatilization loss

Case D3 considers emissions from open trenches around process equipment. These trenches are used to collect process wastes, tank cleaning wastes, unplanned leaks, and water. Air blows across the top of a grate covering the open top channel of the trench. An illustration of this case is presented in Figure 4-12.

The mass transfer coefficient of the gas phase is estimated from a modified "j factor" equation. The average velocity is required for that equation. The average wind speed is estimated as one half the specified wind speed. The modified equation converts a specified wind speed to an estimated average wind speed.

![Figure 4-12. Case D3. Open trench.](figures/figure-4-12-p090.png)

**Figure 4-12. Case D3. Open trench.**

The modified equation is as follows:

−6 0.804 −0.194 0.667

$$
k_{g} = 2.3 10^{-6} V^{0.804} l^{-0.194} D^{0.667}_{v}
$$

with,

$$
\mathrm{kg} = mass transfer coefficient,
$$

1.6 10⁻⁵ gmol/cm² s (0.0038 m/s);

$$
V = wind velocity, 447 m/s;
$$

$$
l = characteristic length, 1000 \mathrm{cm}; and
$$

$$
Dv = diffusion coefficient, 0.088 \mathrm{cm}^{2} /s.
$$

The liquid mass transfer coefficient is calculated by Owens, Edwards, and Gibbs³ .

$$
K_{al}=21.6\frac{V^{0.67}}{H^{1.85}}\frac{K}{K_o}\tag{4-14}
$$

where,

$$
Kal = liquid mass transfer coefficient, 176 /\mathrm{day};
$$

$$
v = velocity, 1.5 \mathrm{ft}/s;
$$

$$
H = depth, 0.25 \mathrm{ft}; and
$$

K/Ko = ratio of mass transfer coefficients of toluene and air, 0.477.

Equation 4-14 was developed for highly volatile components and therefore provides the liquid mass transfer coefficient. Because the overall mass transfer coefficient is needed for more general use, the overall mass transfer coefficient is obtained by modifying Equation 4-14. The desired overall equation is obtained by summing the resistance of the two regions of mass transfer in series:

$$
K_a=\left(\frac1{K_{al}}+\frac{H}{C K_g K(0.000736)}\right)^{-1}\tag{4-15}
$$

Kal (C Kg K 0.000736)

where:

Ka = the overall mass transfer coefficient, 150/day, calculated from the above equation;

Kal = 176, calculated from Equation 4-14;

$$
H = 0.25 \mathrm{ft};
$$

C = a conversion factor, 24 x 3,600 / 12 / 2.54 x 100 (ft/day) (s/m);

$$
Kg = 0.00325 m/s;
$$

0.00736 = a conversion factor; and

$$
K = 371 (Y/X).
$$

The residence time in a 40-ft length of channel is 40 ft / 1.5 ft/s) or 27 s or 3.1 10⁻⁴ days. The fraction lost during flow through the 40-ft channel is estimated with the following equation:

$$
f = 1- EXP (-Ka t)
$$

![EPA source expression](figures/math-p092-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p092-06)

$$
f = 0.045,
$$

where f and Ka are defined above, and t is the time in days.

Therefore, 4.5 percent of toluene is estimated to be emitted over the 40-ft section of channel.

### 4.3.13 Case E1 J Trap Sealed with Wastewater with No Wastewater

Flow Case E1 applies to the case where a waste flows periodically into a drain hub with a J trap. Waste is retained in the J trap and emissions occur by diffusion and air flow out of the drain hub. Air flow out of the hub is generated when changes in the level of the liquid in the J trap displaces air in the column above the waste. Fluctuations in the liquid level are caused by pressure changes in the collection system induced by either wind fluctuations or wastewater flow rate fluctuations. The air displaced from over the surface in the J trap mixes with the air in the drain hub in the proposed theoretical model. An illustration of this case is presented in Figure 4-13.

Air emissions from a J trap during the time when no wastewater flow is occurring into the hub can be described by the following equations. The equation for air loss is:

$$
D_{eff} = \frac{h^{2}}{t}\tag{4-16}
$$

[Verify equation (4-16)](TRANSCRIPTION-ISSUES.md#eq-4-16-p092)

![Figure 4-13. Case E1. Open J drain trap with waste: no waste](figures/figure-4-13-p093.png)

**Figure 4-13. Case E1. Open J drain trap with waste: no waste**

flow.

where, Def = the effective diffusivity, cm² /s; f h = the waste displacement, cm; and t = the period of the displacement, s. This equation can be used to estimate the emission rate with the following equation:

$$
e=\frac{D_{\mathrm{eff}}}{d}A\tag{4-17}
$$

where, Def = the effective diffusivity, cm² /s; f d = the distance from the waste to the top of the hub, cm;

A = the hub cross-section open area, cm² ; and e = the emission rate, cm³ /s. The emission rate in units more conventient for emissions estimation is estimated from Equation 4-18.

$$
E = K \frac{18}{24400} e\tag{4-18}
$$

[Verify equation (4-18)](TRANSCRIPTION-ISSUES.md#eq-4-18-p094)

where, K = the partition coefficient, y/x; 18 = the weight of a mol of water, g/mol; 24400 = the volume of a mol of gas, cm³ /mol; e = the emission rate, cm³ /s; and E = the emission rate, g/s per weight fraction in the wastewater.

The following example calculation illustrates the use of these equations to estimate emissions of toluene from a 4 inch diameter hub.

The following conditions are assumed for Case E1.

h = 7.62 cm (3 in)

$$
t = 30 s (0.5 min)
$$

$$
d = 45.7 \mathrm{cm} (1.5 \mathrm{ft})
$$

$$
A = 81 \mathrm{cm}^{2}
$$

$$
K = 357 (y/x)
$$

The effective diffusivity, Def , is calculated as follows:

f

(7.62) [2] cm²

$$
D_{eff} = \frac{(7.62)^{2}}{30} = 1.935 \frac{\mathrm{cm}^{2}}{s}
$$

The value of the emission rate, e, is estimated.

(1.935) (81) cm³

![EPA source expression](figures/math-p095-15.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p095-15)

45.7 s

The emission rate E is calculated as follows.

(357) (18) (3.43) g E = = 0.9034 per weight fract. toluene water 24,400 s The ratio of the emission rate of toluene to the underflow rate is (0.9034 g/s)/(2833 g/s), or .00032.

### 4.3.14 Case E2 J Trap Water Sealed with Wastewater Flow

Case E2 applies to a case where a waste flows continuously into a drain hub with a J trap. An illustration of this case is presented in Figure 4-14. The flow of waste is exposed to the wind for a short distance over the top of the drain hub. The model approach is to identify correlations of the mass transfer coefficients with the drain characteristics. These correlations were developed empirically using Enviromega data [1] rather than

![Figure 4-14. Case E2. Open J drain trap with waste flow.](figures/figure-4-14-p096.png)

**Figure 4-14. Case E2. Open J drain trap with waste flow.**

from first principles. Extrapolation beyond the range of waste flow and physical dimensions upon which the correlation is based should be used with caution.

This case can be described by the following equations. The equation for the gas phase mass transfer coefficient is composed of an empirical constant with a correction for the gas diffusion coefficient.

$$
k_g=0.178\left(\frac{D_g}{0.088}\right)^{0.66}\tag{4-19}
$$

where, Kg = the gas phase mass transfer coefficient, m/s, 0.088 = the reference gas diffusion coefficient, cm² /s, and Dg = the gas phase diffusion coefficient, cm² /s.

The equation for the liquid phase mass transfer coefficient is composed of an empirical constant with a correction for the liquid diffusion coefficient and a correction for the waste velocity. The mass transfer coefficient is assumed to be proportional to the velocity of waste entering the hub.

$$
k_l=0.041 V\left(\frac{D_l}{0.0000088}\right)^{0.66}\tag{4-20}
$$

where, Kl = the liquid phase mass transfer coefficient, m/s;

V = the waste velocity, cm; 0.0000088 = the reference liquid diffusion coefficient, cm² /s; and Dl = the liquid phase diffusion coefficient, cm² /s.

The overall mass transfer from a two-resistance model, Ko , is a combination of the gas and the liquid mass transfer coefficients:

$$
K_{o} = ( \frac{1}{K_{l}} + \frac{1}{40.9 K_{g} K} )^{-1}\tag{4-21}
$$

[Verify equation (4-21)](TRANSCRIPTION-ISSUES.md#eq-4-21-p098)

where,

Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s); and K = the partition coefficient (atm-m³ /mol).

The air losses, fai , from the two-resistance model are as r follows:

$$
f_{air} = 1 - EXP (- \frac{K_{o} A}{q})\tag{4-22}
$$

[Verify equation (4-22)](TRANSCRIPTION-ISSUES.md#eq-4-22-p098)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (cm/s); q = the liquid flow rate (cm³ /s);

A = the area of the exposed surface (cm² ); fai = the fraction of the component emitted to the r air. The area of the mass transfer surface is assumed to equal the product of the circumference of the inlet pipe and the depth of fall of the wastewater stream before it enters the hub.

The following example calculation illustrates the use of these equations to estimate air emissions of toluene. The assumed conditions are:

$$
K = 357 (y/x)
$$

$$
q = 250 \mathrm{cm}^{3} /s
$$

$$
pipe diameter = 2 in
$$

$$
pipe cross section area = 20.27 \mathrm{cm}^{2}
$$

$$
pipe circumference = 15.96 \mathrm{cm}
$$

distance from pipe exit to hub inlet = 3.81 cm(1.5 in)

The waste velocity can be calculated as follows:

cm³ 250 s cm

![EPA source expression](figures/math-p099-11.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p099-11)

The values of the gas and liquid diffusivities are almost identical to the reference values in the correlations, and the ratio can be assumed to equal unity. The liquid phase mass transfer coefficient can be estimated as follows.

m 6

$$
k_{l} = (0.0041)(12.33)(1)^{.66} = 0.05 \frac{m}{s} .
$$

This value of the liquid phase mass transfer coefficient is approximately 6 times greater than an estimate for the turbulent zone of an agitated aeration basin.

The gas phase mass transfer coefficient can be estimated:

m 6

$$
k_{g} = (0.178)(1)^{.66} = 0.178 \frac{m}{s} .
$$

This value of the gas phase mass transfer coefficient is approximately 25 times as much as the mass transfer surface of a quiescent impoundment. The higher value for the gas phase mass transfer coefficient may be related to the form induced eddies around the stream of water and the much smaller eddy size near the flowing water when compared to the quiescent impoundment.

The overall mass transfer coefficient can be calculated as follows (based on liquid concentrations).

−1 1 1 m

![EPA source expression](figures/math-p100-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p100-03)

The distance from the pipe exit to the entrance of the hub is 3.81 cm (1.5 in). The circumference of the pipe opening is 15.96 cm (2 in dia.). The value of the area of mass transfer is the product of these two values, 61 cm² .

The fraction emitted is estimated as follows:

(2.4)(61)

![EPA source expression](figures/math-p100-11.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p100-11)

### 4.3.15 Case E3 Lift Station with Periodic Pumping of Wastewater

Case E3 applies to a case where a waste flows continuously into an enclosed sump. The wastewater is lifted by pump from the sump to a collection main at higher elevation. The pump rate is substantially greater than the typical wastewater flow rate (providing excess capacity). The wastewater flows into the sump by splashing at least part of the time. The gas flows out of the headspace as the sump fills. The model approach is to assume a fractional approach to equilibrium in the sump and in the exiting gas. This fractional approach is assumed to be 50%, based in part upon data provided by Enviromega [1] . An illustration of this case is presented in Figure 4-15.

This case can be described by the following equations. The equation for the concentration in the gas phase is obtained from the partition coefficient:

$$
C_{g} = \frac{f H C_{l}}{0.0244}\tag{4-23}
$$

[Verify equation (4-23)](TRANSCRIPTION-ISSUES.md#eq-4-23-p100)

where, Cg = the gas phase concentration of the constituent, moles/m³ gas;

Cl = the liquid phase concentration of the constituent, moles/m³ wastewater; H = the partition coefficient, atm m³ /mol; and f = the fractional approach to equilibrium in the gas phase.

The fraction emitted from lift stations is estimated from the ratio of the concentration in the gas to the concentration in the liquid, since it is assumed that the volumetric flow rate of gas out of the sump equals the volumetric flow rate of the wastewater into the sump.

$$
f_{e} = \frac{C_{g}}{C_{l}} = \frac{f H}{0.0244}\tag{4-24}
$$

[Verify equation (4-24)](TRANSCRIPTION-ISSUES.md#eq-4-24-p101)

The following example calculation illustrates the use of these equations to estimate air emissions of toluene. The assumed conditions are:

$$
H = 0.00643 \mathrm{atm}-m^{3} /\mathrm{mol}
$$

$$
f = 0.5
$$

The fraction of toluene that is emitted as air emissions is estimated as follows:

(0.5)(.00643)

$$
f_{e} = \frac{(0.5)(.00643)}{0.0244} = 0.13
$$

![Figure 4-15. Case E3. Lift station with periodic pumping.](figures/figure-4-15-p102.png)

**Figure 4-15. Case E3. Lift station with periodic pumping.**

### 4.3.16 Case E4 Open Surfaces in Sumps

Case E4 applies to a case where a waste flows continuously into a sump or junction box and the surface of the waste in the sump or junction box is open to the atmosphere. Enviromega collected data for two situations [1] , (1) flow of waste below the surface and (2) the flow of waste into the surface from a partially filled inlet wastewater conduit. The model approach is to identify a method for applying the turbulent flow mass transfer model (trench model) to flow in sumps and junction boxes. The Enviromega data [1] was used as the basis of the development of this extension of the trench model. The equation developed here may be applicable to other open surfaces in sumps and junction boxes. An illustration of this case is presented in Figure 4-16.

This case can be described by the following equations. The equation for the liquid phase mass transfer coefficient is composed of an empirical constant with a correction for the liquid diffusion coefficient, the depth of flow, and the waste velocity in the sump. The trench model for liquid phase mass transfer is modified, equating the depth of flow to the depth of entrance flow. The width of flow is assumed to equal the square root of the surface area:

$$
k_l=1.41\times10^{-4}\frac{V^{0.67}}{d^{0.85}}\left(\frac{D_l}{0.000021}\right)^{0.83}\tag{4-25}
$$

where, Kl = the liquid phase mass transfer coefficient, m/s;

V = the waste velocity, cm/s, equals the flow rate cm³ /s divided by both the depth and the width; d = the depth of liquid flow into the sump, cm; 0.000021 = the reference liquid diffusion coefficient, cm² /s; and Dl = the liquid phase diffusion coefficient, cm² /s.

![Figure 4-16. Case E4. Open junction box with submerged flow.](figures/figure-4-16-p104.png)

**Figure 4-16. Case E4. Open junction box with submerged flow.**

The equation for the gas phase mass transfer coefficient is composed of the empirical model developed by McKay [4] .

The overall mass transfer from a two-resistance model, Ko , is a combination of the gas and the liquid mass transfer coefficients:

1 1

$$
K_{o} = ( \frac{1}{K_{l}} + \frac{1}{40.9 K_{g} H} )^{-1}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s); Kg = the gas phase mass transfer coefficient (m/s); and H = the partition coefficient (atm-m³ /mol). The air losses, fai , from the two-resistance model are as r follows:

$$
f_{air} = \frac{K_{o} A}{K_{o} A + q}\tag{4-27}
$$

[Verify equation (4-27)](TRANSCRIPTION-ISSUES.md#eq-4-27-p105)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s); q = the liquid flow rate (m³ /s);

A = the area of the exposed surface (m² ); and fai = the fraction of the component emitted to the air. r The area of the mass transfer surface is the area of the surface of the wastewater in the sump or junction box. The following example calculation illustrates the use of these equations to estimate air emissions of toluene.

The assumed conditions are:

$$
H = 0.00643 \mathrm{atm}-m3/\mathrm{mol}, 357 (y/x);
$$

$$
q = 0.001888 m^{3} /s;
$$

$$
d = 19 \mathrm{cm} (15 \mathrm{cm} inside pipe diameter + 4 \mathrm{cm}
$$

submerged) pipe fraction full on surface

$$
inlet = 0.5;
$$

$$
h = 1.37 m; and
$$

$$
A = 1.77 m2.
$$

In the case where the waste discharges below the surface of the sump, the water is assumed to flow across the entire cross section of the sump. As an approximation, the cross sectional area of that flow is assumed equal to the product of the square root of the sump area (the sump width) and the depth of wastewater in the sump. The waste velocity in the subsurface flow case can be calculated as follows:

q .001888 m

$$
V = \frac{q}{2} = \frac{.001888}{2} = 0.0074 \frac{m}{s} .
$$

A$^{1/}$ d (1.77$^{1/}$ ) (.19) where V = the waste velocity across the surface of the sump, m/s.

If the waste discharges from a pipe that is located at the surface of the sump, the water will flow across the surface of the sump. The depth of flow, d, is one half of the pipe diameter, or 0.075 meters. As a rough approximation, the cross sectional area of that flow is assumed equal to the product of the width of the sump and the depth of flow in the entrance conduit. The waste velocity in the surface flow case can be estimated as follows:

q .001888 m

$$
V = \frac{q}{A^{1/2} d} = \frac{.001888}{(1.77)^{1/2} (0.075)} = 0.01892 \frac{m}{s} .
$$

The values of the gas and liquid diffusivities are almost identical to the reference values in the correlations, and the ratio can be assumed to equal unity. The liquid phase mass transfer coefficient can be estimated as follows using Equation 4-25.

.83 7 0.746$^{.6}$ 0.0000086 m

![EPA source expression](figures/math-p107-07.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p107-07)

0.000021 s 19$^{.8}$

The overall mass transfer from a two-resistance model, Ko , is obtained from a combination of the gas and the liquid mass transfer coefficients:

m

$$
k_{g} = 0.00521 \frac{m}{s}
$$

The air losses, fai , from the two-resistance model are r estimated using the following equation with the previously defined terms:

1 1

![EPA source expression](figures/math-p107-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p107-22)

K$_{o}$ A

$$
f_{air} = \frac{K_{o} A}{K_{o} A + q}
$$

(4.5 10⁻⁶ ) 1.77

![EPA source expression](figures/math-p107-30.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p107-30)

(4.5 10⁻⁶ ) 1.77 + 0.001888

### 4.3.17 Case F1 Primary Clarifier Weir

An illustration of this case is presented in Figure 4-17. Albert Pincinci [5] (11/7/89) presented equations for the air emissions from a primary clarifier weir:

$$
\ln  (r) = 0.042 Z^{0.872} q^{0.509} primary\tag{4-28}
$$

[Verify equation (4-28)](TRANSCRIPTION-ISSUES.md#eq-4-28-p108)

$$
\ln  (r) = 0.077 Z^{0.623} q^{0.66} secondary\tag{4-29}
$$

[Verify equation (4-29)](TRANSCRIPTION-ISSUES.md#eq-4-29-p108)

where,

$$
r = Ci/Co deficit ratio;
$$

$$
Ci = inlet concentration;
$$

$$
Co = outlet concentration;
$$

$$
Z = distance of fall (m); and
$$

q = flow rate per length of weir (m3/h-m).

The fraction lost to the air over the weir is calculated from the ratio r:

$$
f_{air} = 1 - \frac{1}{r}\tag{4-30}
$$

[Verify equation (4-30)](TRANSCRIPTION-ISSUES.md#eq-4-30-p108)

The equivalent liquid mass transfer coefficient is as follows:

$$
Kl = (m/s) = fair q/(3600 Z)\tag{4-31}
$$

[Verify equation (4-31)](TRANSCRIPTION-ISSUES.md#eq-4-31-p108)

The overall mass transfer from a two-resistance model, K , is a combination of the gas and the liquid mass transfer coefficients:

1 1

$$
K_{o} = ( \frac{1}{K_{l}} + \frac{1}{40.9 K_{g} K} )^{-1}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s); and K = the partition coefficient (atm-m³ /mol).

Parameter Units Value

Drop distance of waterfall m 1.22

Flow rate of water over the weir m³ /s 0.065

![Figure 4-17. Case F1. Flow over a weir.](figures/figure-4-17-p109.png)

**Figure 4-17. Case F1. Flow over a weir.**

The air losses, fai , from the two-resistance model are as r follows:

K$_{o}$ Z

$$
f_{air} = 1 - EXP (- \frac{K_{o} Z}{q})
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s); q = the liquid flow rate per length of the weir (m³ /h-m);

Z = the distance of fall (m); and fai = the fraction of the component emitted to the r. r The input parameters are as follows:

Diameter of clarifier, d 19.5 m Depth 2.4 m Flow of liquid, q 0.07 m3/s Height of waterfall, Z 0.3 m Clarifier weir/circumference 1 Partition coefficient (Y/X) 305 The circumference of the clarifier is π d = 61.30 m Kl from secondary clarifier model 1.05 x 10-3 g-mol/cm2-s The gas mass transfer coefficient 1.13 x 10-5 g-mol/cm2-s The area of the waterfall (61 m) (0.3 m) 18.4 m2

1

![EPA source expression](figures/math-p110-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p110-28)

$$
Ko = 8.0 x 10^{-4} g-\mathrm{mol}/cm2-s (1.44 x 10^{-4} m/s )
$$

The fraction of VO lost to air is

$$
fair = 1 - EXP [-Ko (area)/q]
$$

$$
= 1 - EXP (-1.44 x 10^{-4} x 18.4/0.07)
$$

$$
= 0.0371 .
$$

### 4.3.18 Case F2 Secondary Clarifier Weir

Albert Pincinci [1] presented the following equation for the air emissions from a secondary clarifier weir:

623 66

$$
\ln  (r) = 0.077 Z^{0.623} q^{0.66} (secondary)
$$

where,

$$
r = Ci/Co deficit ratio;
$$

$$
Ci = inlet concentration;
$$

$$
Co = outlet concentration;
$$

$$
Z = distance of fall (m); and
$$

q = flow rate per length of weir (m3/h-m).

### 4.3.18 Case F3 General Weir Model

The preceding two models were obtained by Princinci for volatiles flowing over clarifier weirs. For the general weir model, the model presented by Nakasone [6] is adapted for use for weirs. The model is modified to account for gas phase resistance.

$$
\ln  (r) = 0.0785 Z^{1.31} q^{0.428} h^{0.310}\tag{4-33}
$$

[Verify equation (4-33)](TRANSCRIPTION-ISSUES.md#eq-4-33-p111)

where, r = Cs/(Cs-Co) deficit ratio, assumes that there is no oxygen before the weir;

$$
Cs = saturated oxygen concentration;
$$

$$
Co = outlet oxygen concentration;
$$

Z = distance of fall (m), includes 1.5 times the distance from the weir top to the critical depth above the weir; q = flow rate per length of weir (m3/h-m); and h = the tailwater depth (m).

The constants in the above equation are a function of the flow rate and the distance of fall. Table 4-15 presents constants that can be used in the above equation.

It is assumed that the rate limiting step for the diffusion of oxygen is the mass transfer in the liquid phase (oxygen is only slightly soluble in the water). From this equation, a value of the liquid phase mass transfer coefficient can be estimated for organics, after correcting for the relative diffusion coefficient of the organic and oxygen in water.

$$
K_l=\frac{q}{Z}\left(\frac{D_{lv}}{D_{lo}}\right)^{0.66}\ln(r)\left(\frac{\mathrm{hr}}{3600\,\mathrm{s}}\right)\tag{4-34}
$$

where, Kl = the mass transfer coefficient of the organic in water (m/s); ln(r) = the natural log of the deficit ratio for oxygen in the water flowing over the weir;

Dlv = the diffusion coefficient of the organic in water (cm2/s); Z = distance of fall (m), includes 1.5 times the distance from the weir top to the critical depth above the weir; and q = flow rate per length of weir (m3/h-m).

The gas phase mass transfer coefficient of the flow at the weir is assumed to equal 0.05 for benzene. This is approximately the magnitude for mechanically aerated systems. The assumption of a gas phase mass transfer coefficient of this magnitude will lower the estimate of the oxygen transfer from the correlation by only a few percent. Significantly lower gas phase mass transfer coefficients will lower the predicted oxygen transfer to an extent not predicted by the correlation.

$$
k_g=0.05\left(\frac{D_{gv}}{D_{go}}\right)^{0.66}\tag{4-35}
$$

where, Kg = the mass transfer coefficient of the organic in air (m/s);

Dgv = the diffusion coefficient of the organic in air (cm2/s);

Dgo = the diffusion coefficient of the reference material in air (0.088 cm2/s); and 0.05 = the assumed mass transfer coefficient of a turbulent surface.

**TABLE 4-15 . PARAMETERS FOR USE IN THE EQUATION OF H. NAKASONE.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-15-p113)

| Column 1 | Column 2 | Column 3 | Column 4 | Column 5 |
| --- | --- | --- | --- | --- |
| applicable range |  | constant | Z exponent | q |
|  |  |  |  | exponent |
| Z <= 1.2 m | q<=235 | 0.0785 | 1.31 | 0.428 |
| Z > 1.2 m | q<=235 | 0.0861 | 0.816 | 0.428 |
| Z <=1.2 m | q >235 | 5.39 | 1.31 | -0.363 |
| Z >1.2 m | q >235 | 5.92 | 0.816 | -0.363 |

The value of the overall mass transfer coefficient is estimated by combining the liquid and gas mass transfer coefficients.

1 1

$$
K_{o} = ( \frac{1}{K_{l}} + \frac{1}{40.9 K_{g} K} )^{-1}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s); and K = the partition coefficient (atm-m³ /mol).

The fraction of the components that are emitted to the air is estimated by the following relationship:

$$
f_{air} = 1 - EXP (- \frac{K_{o} Z}{q} \frac{3600 \mathrm{sec}}{\mathrm{hr}})\tag{4-36}
$$

[Verify equation (4-36)](TRANSCRIPTION-ISSUES.md#eq-4-36-p114)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s); q = the liquid flow rate per length of the weir (m³ /h-m);

Z = the distance of fall (m); and fai = the fraction of the component emitted to the air. r In the example case of toluene, the deficit ratio is calculated using the following equations:

0.816 0.428 0.310

$$
\ln  (r) = 0.0861 Z^{0.816} q^{0.428} h^{0.310}
$$

where the above constants are for the situation where Z > 1.2 m and q < 235 (See TABLE 4-15).

r = Cs/(Cs-Co) deficit ratio, assumes that there is no oxygen before the weir;

$$
Cs = saturated oxygen concentration;
$$

$$
Co = outlet oxygen concentration;
$$

Z = distance of fall (1.219 m), includes 1.5 times the distance from the weir top to the critical depth above the weir; q = flow rate per length of weir (117 m3/h-m);

and h = the tailwater depth (1 m). The natural log of the deficit ratio, ln(r), is calculated as 0.7769. Next, the liquid phase mass transfer coefficient is estimated.

$$
K_l=\frac{Q}{Z}\left(\frac{D_{lv}}{D_{lo}}\right)^{0.66}\ln(r)\left(\frac{\mathrm{hr}}{3600\,\mathrm{s}}\right)\tag{4-37}
$$

117 0.86 hr 66

$$
K_{l} = \frac{117}{1.219} ( \frac{0.86}{2.5} )^{0.66} 0.7769 (\frac{\mathrm{hr}}{3600 s})
$$

m

$$
K_{l} = 0.0102 \frac{m}{s}
$$

**TABLE 4-16 . PLANT PARAMETERS FOR A MODEL WEIR.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-4-16-p115)

| Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- |
| Parameter | Units | Symbol | Value |
| distance of fall | m | Z | 1.22 |
| flow rate | m3/s | Q | 0.065 |
| length of weir | m |  | 2 |
| flow rate per length | m3/h-m | q | 117 |
| tail water depth | m | h | 1 |

Using (0.86/2.5) as the ratio of the diffusion coefficients of toluene and air, the estimated value of kl is 0.0102 m/s.

Next, the gas phase mass transfer coefficient of toluene is estimated, based upon the reference mass transfer coefficient of benzene.

D$_{gv}$ 66

![EPA source expression](figures/math-p115-22.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p115-22)

where, Kg = the mass transfer coefficient of the organic in air (m/s);

Dgv = the diffusion coefficient of the organic in air (0.087 cm2/s);

Dgo = the diffusion coefficient of the reference material in air (0.088 cm2/s); and 0.05 = the assumed mass transfer coefficient of a turbulent surface.

0.087 66

$$
k_{g} = 0.05 ( \frac{0.087}{0.088} )^{0.66}
$$

m

$$
k_{g} = 0.0496 \frac{m}{s}
$$

The estimated gas phase mass transfer coefficient is 0.0496.

Next, the overall mass transfer coefficient is calculated:

1 1

$$
K_{o} = ( \frac{1}{K_{l}} + \frac{1}{40.9 K_{g} K} )^{-1}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (0.0102 m/s);

Kg = the gas phase mass transfer coefficient (0.49624 m/s); and K = the partition coefficient (0.00668 atm-m³ /mol).

1 1

![EPA source expression](figures/math-p116-23.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p116-23)

m

$$
K_{o} = 0.00583 \frac{m}{s}
$$

The overall mass transfer coefficient is 0.00583 m/s. Next, the fraction of air emissions are estimated.

K$_{o}$ Z 3600 sec

$$
f_{air} = 1 - EXP (- \frac{K_{o} Z}{q} \frac{3600 \mathrm{sec}}{\mathrm{hr}})
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (0.00583 m/s); q = the liquid flow rate per length of the weir(117 m³ /h-m); Z = the distance of fall (1.2192 m); and fai = the fraction of the component emitted to the air. r

0.00583 1.219 3600 sec

$$
f_{air} = 1 - EXP (- \frac{0.00583 1.219}{117} \frac{3600 \mathrm{sec}}{\mathrm{hr}})
$$

The fraction of toluene that is emitted to the air is 0.20.

$$
f_{air} = 0.2
$$

## 4.4 REFERENCES

1. "Measurement of Hazardous Air Pollutant Emissions from Wastewater Collection System Components," Enviromega, Burlington, Ontario, Canada, April 7, 1993.

2. Pescod and Price, Journal WPCF, vol. 54, no. 4, April 1982,

p. 393.

3. Owens, Edwards, and Gibbs, (Int. J. Air Wat. Poll., vol. 8 (1964), pp. 469-486).

4. McKay and Yeun. "Mass Transfer Coefficient Correlations for Volatilization of Organic Solutes from Water, Environmental Science and Technology, 17:211-217. 1983.

5. Pincinci, A. "Calculating Emissions of Wolatile Organic Compounds from Wastewater Treatment Plants", (4/28/88)

6. Nakasone, "Study of Aeration at Weirs and Cascades.", Journal of Environmental Engineering, ASCE., 113, 64, 1987
