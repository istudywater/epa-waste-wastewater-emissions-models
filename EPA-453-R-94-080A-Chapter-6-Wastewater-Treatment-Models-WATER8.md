# 6.0 Wastewater treatment models (WATER8)

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=196) · [Transcription issues](TRANSCRIPTION-ISSUES.md#chapter-6)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

This section describes a series of wastewater models that can be used to estimate air emissions from miscellaneous wastewater treatment units. Many of the models presented in this section are not included with CHEMDAT8 due to the nature of the calculations that are required. Section 6.1 presents an overview of the models that are included in WATER8 and some general guidance for the use of these models. Section 6.2 presents a discussion of trickling filters and a proposed model for trickling filters. Section 6.3 discusses a cooling tower model. Section 6.4 discusses a model for an API separator. Table 6-1 lists selected units and the appropriate models.

## 6.1 UNITS FOR MODELING EMISSIONS OF VOLATILE COMPOUNDS

Although presented as discrete units, it should be noted that these units are present in a number of different treatment plants, and that most treatment plants can be composed of unit processes that fit into the broad categories of the units defined here. For example, a trickling filtration unit could be used in the treatment train ahead of an activated sludge unit. In this capacity, the trickling filter operates as a roughing filter to pretreat wastewater prior to secondary treatment and not as a secondary treatment process.

It should be emphasized that treatment systems vary widely depending on the nature of the wastewater, the availability of land, prior regulatory pressure, the composition and flow rate

**TABLE 6-1. REFERENCE TABLE FOR THE LOCATION OF WASTEWATER TREATMENT UNITS MODELS AND RELATED DISCUSSION.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-1-p197)

| Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- |
| Unit Description | WATER8 | CHEMDAT8 | THIS REPORT |
| Collection system | YES | NO | Section 4 |
| Sump | YES | NO | Section 4 |
| Cooling tower | YES | NO | Section 6 |
| Wastewater separator | YES | NO | Section 6 |
| Trickling filters | YES | NO | SECTION 6 |
| mix tanks | YES | YES | SECTION 5 |
| Activated sludge | YES | YES | SECTION 5 |
| Agitated impoundment | YES | YES | SECTION 5 |
| Disposal impoundment | YES | YES | SECTION 5 |
| Plug flow system | YES | NO | SECTION 5 |
| Trench | YES | NO | SECTION 4 |
| Clarifier | YES | NO | SECTION 4 |
| Storage tank | YES | NO | SECTION 9 |
| Waterfall or weir | YES | NO | SECTION 4 |
| Pretreatment | YES | NO | SECTION 6 |
| Oil film surface | YES | YES | SECTION 5 |

that may have existed at the time the system was designed, and many other factors. The units that follow do not represent a "typical" system. The unit parameters can be defined as those of a specific system component parameters to estimate the air emissions from that specific system component.

### 6.1.1 Conventional Activated Sludge System

A typical configuration of an activated sludge system is pretreatment, optional primary sedimentation (primary clarifier) followed by the aeration process including secondary clarification, and post treatment. The principal treatment process is the aeration tank. This is a continuous flow, biological treatment process characterized by the turbulent suspension of microscopic aerobes. The turbulence promotes mixing and induces a relatively homogenous state in which the microbes are able to absorb and oxidize soluble and colloidal organics. The process involves an aeration step followed by a solid-liquid separation step in which part of the separated sludge is recycled back to the system for mixing with the raw influent.

There are many variations of the activated sludge process; however, they generally can be reduced to looking at either the loading rates in terms of BOD or the physical arrangement of the process train. The loading is typically one of three basic types. High rate takes advantage of the settleability of sludge when the system is loaded at a rate of 0.80-1.15 g of BOD/g of mixed liquor suspended solids per day. Conventional rate is of the range 0.2 to 0.5 g BOD/g mixed liquor volatile suspended solids per day. This rate is typical for most larger municipal treatment plants. Extended aeration rate is the lowest range of process loading and is used in those plants which are small in size and do not receive 24 hour supervision. As such they are generally conservatively designed and operate in the range of 0.05-0.15 g of BOD applied/g of MLVSS/day; industrial wastewaters vary widely in terms of influent concentration and biodegradability. Thus, a wide range of loading rates are used depending on individual circumstances.

Physical arrangements are of three types; the complete mix activated sludge, plug flow activated sludge, and activated sludge with reaeration. In the complete mix arrangement, the return sludge and the wastewater are uniformly introduced into the aeration basin through several points in order to obtain a homogeneous mixture. In a plug flow arrangement both the untreated wastewater and the return sludge are introduced at the head of the plant and flow through the plant in a modified plug flow. Such plants are often compartmentalized to maintain the plug flow regime. Activated sludge with sludge reaeration constitutes a rearrangement of process streams. In this instance the sludge is compartmentalized and aerated prior to its contact with the untreated waste.

### 6.1.2 Sludge handling

Sludge handling involves the stabilization of the solid-water mixtures derived from the primary and secondary clarifier as well as the excess biomass from the activated sludge process and chemical reactions. These mixtures undergo thickening, anaerobic or aerobic digestion and dewatering prior to ultimate disposal. Anaerobic digestion is designed for minimal air/sludge contact. Emissions from the other processes are likely to be insignificant because the upstream processing units will have provided extensive opportunities for volatilization prior to the sludge handling operations.

### 6.1.3 Conventional Activated Sludge (Mechanical Aeration)

The principle component of the mechanical aeration system is the aerator. There are two types in general use today, surface aerators and turbine aerators. The surface aerator is highly developed and widely used, particularly in the treatment of industrial waste. The surface aerators may either float or be mounted on supports in the aeration basin. They enhance the entrainment of atmospheric air in the aeration basin by producing a region of high turbulence around the periphery of the aerator. Oxygen transfer efficiency of these aerators increases with the depth of submersion, as does power cost; consequently, there is a trade off between efficiency and cost.

Since 1950, the submerged turbine has been widely used in the chemical industry. It offers an attractive means of upgrading existing facilities to handle increased loads. These aerators are used because of improved oxygen transfer efficiency and lower horsepower requirements. Oxygen transfer efficiency for aerators, as rated in terms of mass of oxygen transferred per energy input, is typically on the order of 1.2 Kg 02/KW-hr (2 lb 02/hp.hr). Air and energy requirements for an aeration system are typically on the order of 50-90 m³ /kg BOD removed and 0.040 to 0.26 Kw/m³ of basin volume. [1]

The mechanical aerator approach is found in large open basins particularly in those plants operating in a complete mix, conventional activated sludge mode. The turbulence introduced by the rotary action of the aerator blades promotes a homogeneous mixing and enhances the overall complete mix mode of operation.

### 6.1.4 Conventional Activated Sludge (Diffused Air: Coarse and

Fine Bubble) A second approach to aeration is the use of diffuser systems which are generally used in plug flow systems and sludge reaeration systems, the most common types of aeration systems used in activated sludge plants. The distribution system consists of an array of diffusers situated near the bottom of the basin. These diffusers are designed to produce either coarse or fine bubbles and are supplied with air by compressors. In the period from 1950 to 1978, the fine bubble systems were in wide use. At that time, it was felt that the increase in oxygen transfer efficiency of the smaller bubble diameter (8 percent vs.

5 percent for the coarse bubble) was important. Later, however, inefficiencies such as clogging decreased the overall attractiveness of these systems.

The most common type of fine bubble diffusers are nylon or Dacron socks and saran wrapped tubes. Other systems include porous ceramic plates that generate small diameter bubbles. Coarse bubble diffusers can be tubes covered with synthetic fabric or wound with filaments, and sprayers with multiple openings created by drilling holes in pipes or loosely attaching plates or discs to a supporting piece of pipe. Although the oxygen transfer efficiency is lower, coarse bubble diffusers do not suffer from clogging and have lower initial cost and maintenance. Many treatment plants are reported to have switched to the coarse bubble systems in order to take advantage of these features. [2]

### 6.1.5 Aerated Lagoons (Mechanical Air)

Aerated lagoon systems are medium depth basins designed for biological treatment on a continuous flow basis. They are equipped with surface aerators and are primarily used to treat wastes of low-medium strength in areas where land is inexpensive. They are not as widely used as stabilization ponds, but their feasibility has been fully demonstrated and they may represent an upgrading of an oxidation pond.

Aerated lagoons have detention times on the order of 3- 10 days. Aerated lagoons are staged in series and are designed to achieve partial mixing. Consequently, aerobic and anaerobic stratification can occur. A large fraction of the incoming solids may in fact settle out near the head of the plant. [3]

### 6.1.6 Spray Evaporation Ponds

Spray evaporation ponds are used primarily to reduce the amount of water contained in a waste. These are basically ponds equipped with submersible pumps attached to vertical pipes ending in standard irrigation spray headers. Water is pumped through this system and dispersed in the air. As the droplets fall back to the pond they are enriched with oxygen and subjected to evaporative processes. These ponds occur primarily in waste treatment systems involving large quantities of recycled water. Evaporation ponds without spray headers are termed solar evaporation ponds and are not intentionally aerated.

### 6.1.7 Dissolved Air Flotation (DAF)

Dissolved air flotation is widely used in industry to remove suspended solids by flotation. The flotation of the particulate is induced by microscopic air bubbles attaching to the particulate or agglomerate and giving it buoyancy. Particles are floated to the surface where they are removed by skimmers for further treatment.

The DAF system generates a supersaturated solution of wastewater and air by pressurizing either the influent wastewater (or a side stream of the influent wastewater) and introducing compressed air. The pressure is then released in the detention tank generating the numerous microscopic bubbles which adhere to particulates or are trapped by any floc which may be present.

### 6.1.8 Neutralization (Equalization) Process

Although neutralization and equalization units perform different functions, i.e., pH neutralization vs. flow equalization, these operations can be considered together as they permit similar modes of air/water contact. Primarily, these units are open basins or tanks with varying size depending upon the desired retention time. Mechanical agitation by stirrers is used to assure a homogeneous mixture. The design criteria for these processes are dependent on the variation in influent composition. For example, when the objective is equalization, more erratic fluctuations in the influent composition necessitates longer residence times.

### 6.1.9 Miscelaneous Physical-Chemical Treatment Systems

Physical-chemical processes are generally defined as those operations which effect the removal and/or destruction of undesirable constituents in wastewater by means other than biological degradation or biological conversion.

Physical-chemical processes include a wide array of traditional and innovative processes. These processes include dissolved air flotation, and mechanically agitated equalization/neutralization basins. These processes can be used as adjuncts to the model plant flow charts presented in this section. If appropriate, an open agitated tank model can be used to characterize some of the miscelaneous wastewater treatment operations.

## 6.2 AIR EMISSIONS OF VOLATILE COMPOUNDS FROM TRICKLING FILTERS

The typical trickling filter plant consists of the following units: pretreatment, primary clarifier, trickling filter, secondary clarifier and post-treatment unit (see Figure 6-1). The heart of the system is the trickling filter itself, which consists of a circular basin 1-2.4 m deep packed with a bed of either rock or plastic media, over which wastewater is sprayed. A zoogleal slime which attaches to the media assimilates and oxidizes the organics in the wastewater. Oxygen and organic matter diffuse into the zoogleal mass and end products of oxidation counter-diffuse back into the flowing liquid or to the void spaces. The treated water and any particulates from the filter bed are collected in an underdrain system and sent to secondary clarifiers for sedimentation.

The packing media is typically dosed with a rotary distributor which sprays the waste over the media. The media may be either plastic or rock. The rock medium represents a traditional approach; the plastic however, offers advantages such as lower specific weights and higher void spaces and is amenable to above ground installation.

The performance of the unit is affected by many factors such as hydraulic and organic loadings, depth and physical characteristic of the media, the method of wastewater distribution, ventilation, and characteristics of the applied wastewater. [2] Municipal wastewater and a wide variety of industrial wastewaters are amenable to treatment in trickling filters.

inlet water recycle to filter

![Figure 6-1. Illustration of a trickling filter.](figures/figure-6-1-p204.png)

**Figure 6-1. Illustration of a trickling filter.**

The principal components of the trickling filter process are:

1. The distribution system

2. The filter media

3. The underdrain

4. Final sedimentation. The rotary distributor consists of two or more horizontal arms mounted on a turntable assembly anchored to a center column. The wastewater is uniformly distributed over the media through orifices located in the arms. The principal drive mechanism for these arms is the reaction force from the spray on the radial arms. The arms are sized to limit velocities to 1.2 m/sec at maximum flow. The rotation speed of the arms varies with flow rate in the range of 0.1-2 rpm.

Ventilation is extremely important in achieving efficient filter operation. Usually, if the underdrain is properly sized, the differences in air and water temperature will provide a natural driving force for ventilation. An air flow rate of approximately 0.03 m³ /m² filter area per minute is required to sustain aerobic conditions within the bed. When forced ventilation systems are required, they are typically designed to provide an air flow of 0.3 m³ /m² of filter area per minute.

Organic and hydraulic loading determines the classification of the filters: low-rate, high-rate, or roughing-rate. Low-rate filters are generally not equipped with recirculation an are rarely used. High-rate filters use recirculation to dilute the influent organic strength and to flush the media voids. This permits higher BOD loadings per volume of media and promotes the return of activated organisms as a seed. The high-rate filters are generally designed to accept a continuous flow of wastewater and may be either single stage or two staged. High-rate filters also have a number of modifications of the basic recirculation scheme.

Roughing rate trickling filters provide an intermediate stage of treatment and are used frequently to precede activated sludge units or second stage filters. The purpose of this operation is to reduce high organic loadings prior to further treatment. This intermediate stage is typical for industrial systems.

The trickling filter model is based on a design currently in operation in a U.S. municipality. [2] It represents a single train of a multi-train high rate process. The operating conditions and specifications fall within the range expected for industrial waste treatment. The design parameters are given in Table 6-2.

## 6.3 AIR EMISSIONS OF VOLATILE COMPOUNDS FROM COOLING TOWERS

Cooling towers are used in the chemical industry and in the pulp and paper industry to cool the wastewater before biological treatment. Excessively high wastewater temperatures can cause the biological treatment plant to fail to perform as designed. Cooling towers have been used in pulp mills, even in the cooler climate of the north central United States. Part of the wastewater evaporates, cooling the wastewater. An illustration of a cooling tower is presented in Figure 6-2.

Cooling towers may not be needed to cool high temperature wastewater if aeration basins are located before the biological units. It has been observed in several plants that only part of the wastwater has been diverted to the cooling tower. The overall temperature of the combined wastewater should be less than 50 °C. A cooling tower is typically a forced air cooling tower where the wastewater is contacted with ambient air. In the mass transfer with the ambient air, volatile organics can transfer to the air along with the water.

**TABLE 6-2. MODEL PLANT OPERATIONAL PARAMETERS: TRICKLING FILTER**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-2-p207)

| Parameter | Value |
| --- | --- |
| Plant Flow | 6.4 MGD (0.28 m³ /s) |
| Plant Performance | 85 percent BOD Removal |
|  | 75 percent Suspended Solids Removal |
| Influent BOD | 183 mg/1 |

Influent Suspended 188 mg/1 Solids Trickling Filter Diameter 190 ft (58 m) Depth 5 ft (1.5 m) Area 28353 ft² (2640 m² ) Volume 141764 ft³ (3960 m³ ) Hydraulic loading 29 MGD/acre (1.1 m3/m² -hr) Recirculation 190 percent Clarifiers Diameter 100 ft (30 m) Depth 9.2 ft (2.8 m) Area 7854 ft² (730 m² ) Weir height 1 ft (30 cm) Surface loading 1350 gal/ft² /day (0.47 m³ /m² -day) Detention time 1.2 hours

![Figure 6-2. Cooling tower.](figures/figure-6-2-p208.png)

**Figure 6-2. Cooling tower.**

### 6.3.1 Cooling Tower Default Parameters

The typical operating conditions of cooling towers at pulp and paper mills are presented in Table 6-3. [3]

### 6.3.2 Performance Data of Cooling Towers

Reference 3 indicates in the abstract that 25 percent to 30 percent BOD reduction (presumably predominantly methanol) can be achieved by cooling tower treatment. This corresponds to physical stripping of volatile components at a rate of 60,000 lb BOD/day or 11,000 tons BOD/year from a Kraft linerboard mill of 850 ton/day. The wastes treated included the pulp mill condensates, the decker filtrate, turpentine decanter underflow, and the condenser waters from a barometric type evaporator.

The BOD removal in a laboratory cooling tower was related to the liquid to gas ratio. Lower liquid rates permitted a cooling tower to remove up to 70 percent of the BOD. There was some evidence of biodegradation contributing to the removal of BOD in the cooling tower, up to 15 percent of the total BOD removal. It was demonstrated that the main removal mechanism was air stripping.

Figure 6-1 illustrates a cooling tower with recycle. Some of the cooled water is recycled to the entrance of the cooling tower. This permits multiple passes of part of the wastewater being treated with the cooling tower. basins are located before the biological units. It has been observed in several plants that only part of the wastwater has been diverted to the cooling tower.

### 6.3.3 Air Emission Modeling for Cooling Tower

The method selected for the modeling of air emissions from a cooling tower is to model both the mass transfer of water and the mass transfer of methanol by the same mechanism. The predicted performance of the cooling tower would then be subject to

**TABLE 6-3 TREATMENT OF SELECTED INTERNAL KRAFT MILL WASTES IN A COOLING TOWER.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-3-p210)

| Column 1 | Column 2 |
| --- | --- |
| Parameter | Value |
| Air velocity | 200-600 ft/min |
| Waste loading | 1-4 gal/min-ft² |
| Inlet temperature | 50 C |
| Exit temperature | 32 C |
| Recycle ratio for treatment | 0.8 gal recycled/gal leaving |
|  | the tower |
| Blowdown | 15 percent to 20 percent of |
|  | tower flow |
| Recycle ratio for cooling | none, assumed for current case |

verification and model parameter adjustment by temperature measurements. The overall mass transfer of the methanol in the cooling tower is given by the two resistance model. In the case of water, the resistance of the liquid phase is negliable.

$$
K_{ol}=\left(\frac1{K_l}+\frac1{40.9K_gH}\right)^{-1}\tag{6-1}
$$

where, the above equation has the following variables and units:

Kol cm/s overall mass transfer coefficient;

Kl cm/s liquid phase mass transfer coefficient;

Kg cm/s gas phase mass transfer coefficient;

H atm-m3/mol Henry's law constant; and 40.9 mol/atm-m3 1/RT (at 25C, R is the gas constant).

For computational purposed, the cooling tower is divided into ten equal sections by partitioning with imaginary horizontal planes. The number of moles transferred in each volume element of the cooling tower is given by the following equation:

$$
\frac{dm}{dt}=\frac{K_{ol}}{18}A\left(x_{tL}-\frac{Y}{K}\right)\tag{6-2}
$$

where, the above equation has the following variables and units:

dm mols mols transferred to the gas phase; t sec time;

Kol cm/s overall mass transfer coefficient;

A cm2 wetted surface area in tower section; xlL mol fraction methanol in water; 18 cm/s per mol/cm2-s-mol fraction;

K y/x Henry's law constant; and y mol fraction methanol in the gas.

The mass transfer is calculated for each of the ten segments in the cooling tower. The values of the temperature of the gas, the temperature of the liquid, the equilibrium concentration of water vapor, the flow rate of the gas phase, and the Henry's law value is calculated separately for each of the segments in the cooling tower.

### 6.3.4 Material Balance with Recycle

The following terms describe the cooling tower recycle concentrations: xi = the inlet mol fraction of the wastewater; xou = the outlet mol fraction of the treated wastewater; t f = the fraction of the component removed each treatment pass; r = the recycle fraction of the cooling tower water; c = the ratio of xou to xi; and t F = the overall fraction removed by the cooling tower.

The overall removal may be written as follows:

$$
C = ( 1 - F )\tag{6-3}
$$

[Verify equation (6-3)](TRANSCRIPTION-ISSUES.md#eq-6-3-p212)

$$
F=\frac{x_i-x_{\mathrm{out}}}{x_i}\tag{6-4}
$$

On a single pass the removal is a function of the inlet and outlet concentrations:

$$
f = (xi (1-r) + xout (r) - xout) / (xi (1-r) + xout (r) )\tag{6-5}
$$

[Verify equation (6-5)](TRANSCRIPTION-ISSUES.md#eq-6-5-p212)

or,

$$
f = (1-r + c r - c) / (1-r + c r )\tag{6-6}
$$

[Verify equation (6-6)](TRANSCRIPTION-ISSUES.md#eq-6-6-p212)

Rearranging the previous equation,

$$
f- fr+ fcr =1 -r +cr -c\tag{6-7}
$$

[Verify equation (6-7)](TRANSCRIPTION-ISSUES.md#eq-6-7-p212)

Substituting the equation for c into the above equation,

$$
f - fr + fr(1 - F) = 1 - r + (r - 1)(1 - F)\tag{6-8}
$$

[Verify equation (6-8)](TRANSCRIPTION-ISSUES.md#eq-6-8-p213)

Solving for f, an equation is obtained which relates the single pass removal to the removal with recycle:

$$
f=\frac{(1-r)F}{1-r+r(1-F)}\tag{6-9}
$$

1 − r + r 1 − F

Reference 3 reported 20 to 30 percent removal of methanol with a recycle ratio of r = 0.8. Assuming an average value of 25 percent removal, F = 0.25. Substituting the values of r and F into the above equation, the single pass removal fraction f is estimated as 0.0625.

1 − 0.8 0.25

![EPA source expression](figures/math-p213-13.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p213-13)

1 − 0.8 + 0.8 1 − .25

With 15 percent removal under the same conditions, the single pass removal fraction f is estimated as 0.034. From the available data from Table 6-3, it is concluded that the removal of methanol in the wastewater treated in a cooling tower is between 3 and 6 percent. Greater removal of methanol is expected with cooling tower recycle.

## 6.4 ESTIMATION OF AIR EMISSIONS FROM API SEPARATOR UNITS

This section presents the model for the API separator and illustrates the use of the model with a sample calculation. The API separator model is composed of three regions: the flow distribution region, the separation region, and the exit region that may have flow over a weir. The total air emissions are the sum of the air emissions from the three regions.

### 6.4.1 API Separator Model Elements

The API separator is modeled as the unit which separates oil from the wastewater. If additional units are used to treat the wastewater before separation in the API unit, those additional units should be modeled separately. Also, if additional units are used to dewater the oil by heating or other methods, those additional oil units should be modeled separately.

#### 6.4.1.1 Region 1 flow distribution. The mass transfer from

the wastewater in the flow distribution region is characterized by the resistance of two phases, the liquid phase resistance and the gas phase resistance. The overall mass transfer from this two-resistance model, K , is a combination of the gas and the liquid mass transfer coefficients:

$$
K_o=\left(\frac1{K_l}+\frac1{40.9K_gKf_p}\right)^{-1}\tag{6-10}
$$

K$_{l}$ 40.9 K$_{g}$ K f$_{p}$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s);

fp = the fraction of the compound in the water phase; and

K = the partition coefficient (atm-m³ /mol).

Kg is estimated by:

.67 .78 −.11 0.0012 D$_{g}$ V dia

![EPA source expression](figures/math-p214-27.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p214-27)

Kl is estimated by:

.67 2 D$_{l}$ V

![EPA source expression](figures/math-p214-34.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p214-34)

where, V = the wind velocity at 10 meters over the surface (cm/s); dia = the width of the region (cm);

Dg = the gas phase diuffusivity (cm² /s); and Dl = the liquid phase diffusivity (cm² /s).

The fraction of the compound in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient.

$$
OWR=OWPC\,\frac{\mathrm{oilfract}}{1-\mathrm{oilfract}}\tag{6-11}
$$

$$
f_o=\frac{OWR}{1+OWR}\tag{6-12}
$$

$$
F_p=1-f_o\tag{6-13}
$$

where, OWPC = the octanol water partition coefficient;

oilfract = the fraction of the waste that is oil and insoluble in water;

OWR = the ratio of the amount in oil to the amount in the water;

fo = the fraction of the component in the oil phase;

and

fp = the fraction of the component in the water phase.

The air losses, fai , from the two-resistance model are as r1 follows:

$$
f_{\mathrm{air1}}=1-\exp(-K_oA/q)\tag{6-14}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

q = the liquid flow rate (m³ /s);

A = the surface area of the region (m² ); and fai = the liquid flow rate (m³ /s), r1

#### 6.4.1.2 Region 2 oil film separation. The mass transfer

from the floating oil on the wastewater surface is characterized by a resistance of only one phase, the gas phase resistance. The overall mass transfer from this one resistance model, Ko, is estimated as follows:

$$
K_{o} = 240 K_{g} K_{eq}\tag{6-15}
$$

[Verify equation (6-15)](TRANSCRIPTION-ISSUES.md#eq-6-15-p216)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kg = the gas phase mass transfer coefficient (identical to region 1, m/s);

Keq = the partition between the gas phase and the oil phase;

and

K = the partition coefficient (atm-m³ /mol).

The fraction of the compound in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient as described above.

The partition between the gas phase and the oil phase is estimated as follows:

0.0012 V$_{p}$ mwt

$$
K_{eq}=\frac{0.0012V_p\,mwt}{\rho(28.8)(760)}\tag{6-16}
$$

where, Vp = the vapor pressure of the pure component at the surface temperature (mm Hg);

mwt = the molecular weight of the compound (g/g-mol); and

ρ = the liquid density (g/cm³ ).

The air losses, fai , from the one-resistance model are as r2 follows:

$$
f_{\mathrm{air2}}=1-\exp(-f_oK_oA/q)\tag{6-17}
$$

where Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

q = the liquid flow rate (m³ /s);

fo = the fraction of the compound in the oil phase;

A = the surface area of the region (m² ); and

fai = the liquid flow rate (m³ /s). r2

The concentration in the oil phase on the surface is assumed to be in equilibrium with the concentration in the aqueous phase. The exponential form of the estimation of fai prevents the r2 possibility of estimating air emissions that are in excess of the total amount present.

Some of the component will be removed with the oil that is removed from the surface. The fraction in the oil is estimated with the following equation. Components removed with the oil are not available for contributing to air emissions in region 3.

$$
f_{\mathrm{roil}}=(1-f_{\mathrm{air1}})(1-f_{\mathrm{air2}})f_o\tag{6-18}
$$

#### 6.4.1.3 Region 3 weir overflow. The air emissions from the

weir outfall of the API separator are estimated by a modification of the weir model presented by Nakasone. [4] The equations used in this method are presented in this section.

$$
\ln  (r) = 0.0785 Z^{1.31} q^{0.428} h^{0.310}\tag{6-19}
$$

[Verify equation (6-19)](TRANSCRIPTION-ISSUES.md#eq-6-19-p218)

where, r = Cs/(Cs-Co) deficit ratio, assumes that there is no oxygen before the weir;

$$
Cs = saturated oxygen concentration;
$$

$$
Co = outlet oxygen concentration;
$$

Z = distance of fall (m), includes 1.5 times the distance from the weir top to the critical depth above the weir;

q = flow rate per length of weir (m3/h-m); and

h = the tailwater depth (m).

It is assumed that the rate limiting step for the diffusion of oxygen is the mass transfer in the liquid phase (oxygen is only slightly soluble in the water). From the following equation, a value of the liquid phase mass transfer coefficient can be estimated for volatile organics, after correcting for the relative diffusion coefficient of the organic and oxygen in water.

$$
K_l\ (\mathrm{m/s})=\frac{q}{Z}\left(\frac{D_{lv}}{D_{lo}}\right)^{0.66}\ln(r)\left(\frac{\mathrm{hr}}{3600\,\mathrm{s}}\right)\tag{6-20}
$$

s Z D$_{lo}$ 3600 s

where, Kl = the mass transfer coefficient of the volatile organic in water (m/s);

ln(r) = the natural log of the deficit ratio for oxygen in the water flowing over the weir;

Dlv = the diffusion coefficient of the volatile organic in water (cm² /s);

Dlo = the diffusion coefficient of oxygen in water (0.000024 cm² /s);

Z = distance of fall (m), includes 1.5 times the distance from the weir top to the critical depth above the weir; and

q = flow rate per length of weir (m³ /h-m).

The gas phase mass transfer coefficient of the flow at the weir is estimated as 0.05 m/s for benzene. This is approximately the magnitude for mechanically aerated systems. The assumption of a gas phase mass transfer coefficient of this magnitude will lower the estimate of the oxygen transfer from the correlation by only a few percent. Significantly lower gas phase mass transfer coefficients will lower the predicted oxygen transfer to an extent not predicted by the correlation.

$$
k_g\ (\mathrm{m/s})=0.05\left(\frac{D_{gv}}{D_{go}}\right)^{0.66}\tag{6-21}
$$

where, kg = the mass transfer coefficient of the volatile organic in air (m/s);

Dgv = the diffusion coefficient of the volatile organic in air (cm² /s);

Dgo = the diffusion coefficient of the reference material in air (0.088 cm² /s); and

0.05 = the assumed mass transfer coefficient of a turbulent surface.

The value of the overall mass transfer coefficient is estimated by combining the liquid and gas mass transfer coefficients.

$$
K_o=\left(\frac1{K_l}+\frac1{40.9K_gK}\right)^{-1}\tag{6-22}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s); and K = the partition coefficient (atm-m³ /mol).

The fraction of the volatile components that are emitted to the air is estimated by the following relationship:

$$
f_{\mathrm{air}}=1-\exp\left(-\frac{K_oZ}{q}\frac{3600\,\mathrm{s}}{\mathrm{hr}}\right)\tag{6-23}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

q = the liquid flow rate per length of the weir(m³ /h-m);

Z = the distance of fall (m); and

fai = the fraction of the volatile component emitted to r the air.

### 6.4.2 Example Calculation

It is assumed that an aqueous stream with 1 percent dispersed oil is cleaned in an open API separator. The oil stream is stored in a heated fixed roof tank to remove the water from the oil. The heated tank is vented without a condenser to the atmosphere. In this example the air emissions of benzene is estimated from the separator unit.

The open API oil/water separator used for the example calculations was characterized as having three regions, an entrance distribution region of 20 m² , a separation region where the floating oil was removed, and a third region with a weir.

Since the concentration of benzene in the wastewater is not specified, the estimates of air emissions should be expressed in fraction of inlet benzene that is lost to the atmosphere.

#### 6.4.2.1 Properties of benzene and unit specifications.

Properties of benzene as well as the constants needed for the sample calculations are presented in Tables 6-4 and 6-5.

#### 6.4.2.2 Region 1 Calculations. The fraction of the compound

in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient: where,

$$
OWR = \frac{OWPC oilfract}{1 - oilfract}\tag{6-24}
$$

[Verify equation (6-24)](TRANSCRIPTION-ISSUES.md#eq-6-24-p221)

$$
0.412 = 1 - 0.588
$$

41.25(0.01)

$$
1.4268 = \frac{141.25(0.01)}{1 - 0.01}
$$

OWR

$$
F_{o} = \frac{OWR}{1 + OWR}
$$

1.4268

$$
0.588 = \frac{1.4268}{1 + 1.4268}
$$

**TABLE 6-4. PROPERTIES OF BENZENE USED FOR SAMPLE CALCULATIONS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-4-p221)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| Variable | Symbol | Number and units |
| Diffusivity in water | Dl | 0.98 x 10⁻⁵ cm² /s |
| Diffusivity in air | Dv | .088 cm² /s |
| Molecular weight | Mwt | 78 g/g-mol |
| Henry's law constant | H | 0.00555 atm-m³ /mol |
| Diffusivity O2 in water | Do | 2.5 x 10⁻⁵ cm² /s |
| Vapor pressure benzene | vp | 95.2 mm Hg |
| Octanol water partition coefficient | owpc | 141.25 |

**TABLE 6-5. UNIT PARAMETER NAMES AND SPECIFICATIONS FOR EXAMPLE CALCULATIONS.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-5-p222)

| Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- |
| Unit Specification | Symbol | Variable Name | Value |
| Wastewater flow rate | q | q | 0.10 m³ /s |
| Wind speed | v | v | 447 cm/s |
| Number of units | n | n% | 1 |
| Temperature | T | T | 25 deg. C |
| Region 1 area |  | area.enter | 20 m² |
| Region 2 area |  | area.oil | 50 m² |
| Oil in waste | fo | oilfract | 0.01 |
| Density of oil | do | densoil | 0.7 g/cm³ |
| Oil molecular weight | mwt | mwtoil | 180 |
| Waterfall drop height | h | drop | 20 cm |
| Waterfall width | w | widthfall | 4 m |

OWPC = the octanol water partition coefficient;

oilfract = the fraction of the waste that is oil and insoluble in water;

OWR = the ratio of the amount in oil to the amount in the water;

fo = the fraction of the component in the oil phase; and

fp = the fraction of the component in the water phase.

$$
f_{p} = 1 - f_{o}
$$

The effective diameter of the region 1 surface is estimated with the following general equations:

$$
\mathrm{dia}=\sqrt{\frac{4\,\mathrm{Area}}{\pi}}\tag{6-25}
$$

20 m² (4) cm

![EPA source expression](figures/math-p223-17.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p223-17)

In region 1, the area is 20 m² (see Table 6-5). The mass transfer from the wastewater in the flow distribution region is characterized by two phases, the liquid phase resistance and the gas phase resistance. The overall mass transfer from this two-resistance model, K, is a combination of the gas Kg and the liquid mass transfer coefficients Kl . Kg is estimated by:

.67 .78 −.11 0.0012 D$_{v}$ V dia

![EPA source expression](figures/math-p223-29.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p223-29)

.78 −.11 .67 447 505 (0.0012) (0.088)

![EPA source expression](figures/math-p223-33.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p223-33)

m

$$
k_{g} = 9.04 10^{-3} \frac{m}{\mathrm{sec}}
$$

Kl is estimated by:

.67 2 D$_{l}$ V

![EPA source expression](figures/math-p224-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p224-06)

where, V = the wind velocity at 10 meters over the surface (447 cm/s); dia = the width of the region (505 cm);

Dg = the gas phase diuffusivity (0.088 cm² /s); and Dl = the liquid phase diffusivity (0.98 10⁻⁵ cm² /s).

2 .67 447 0.0000098

![EPA source expression](figures/math-p224-16.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p224-16)

m

$$
k_{l} = 5.73 10^{-6} \frac{m}{\mathrm{sec}}
$$

The overall mass transfer can then be written as follows:

−1 1 1

![EPA source expression](figures/math-p224-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p224-24)

K$_{l}$ 40.9 K$_{g}$ K f$_{p}$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (5.736 10⁻⁶ m/s);

Kg = the gas phase mass transfer coefficient (9.04 10⁻³ m/s); fp = the fraction of the compound in the water phase, 0.4121;

and K = the partition coefficient (0.0055 atm-m³ /mol).

−1 1 1

![EPA source expression](figures/math-p224-37.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p224-37)

(5.736) (10⁻⁶ ) (40.9) (9.04) (10⁻³ ) (0.00555) (0.412) m

$$
K_{o} = 5.697 \odot  10^{-6} \frac{m}{\mathrm{sec}}
$$

The air losses, fai , from the two-resistance model are as r1 follows, using Equation 6-14:

K$_{o}$ A

![EPA source expression](figures/math-p225-08.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p225-08)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (5.697 10⁻⁶ m/s); q = the liquid flow rate (0.10 m³ /s);

A = the surface area of the region (20 m² ); and fai = the fraction emitted to the air in the entrance r1 region.

(5.697) (10⁻⁶ ) (20)

![EPA source expression](figures/math-p225-20.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p225-20)

$$
f_{air1} = 0.001139
$$

#### 6.4.2.3 Region 2 calculations. Oil floats to the surface

of region 2, where it is removed. Since the refinery is assumed to be operating without abnormal problems, the oil is a relatively small fraction of the wastewater and the concentration in the oil is assumed to be in equilibrium with the water. The partition between the gas phase and the oil phase is estimated as follows, using Equation 6-16: where, Vp = the vapor pressure of the pure component at the surface temperature (95.2 mm Hg);

mwt = the molecular weight of the oil (180 g/g-mol); and ρ = the oil density (0.7 g/cm³ ).

0.0012 V$_{p}$ mwt

![EPA source expression](figures/math-p226-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p226-03)

(0.0012) (95.2) (180)

![EPA source expression](figures/math-p226-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p226-06)

$$
K_{eq} = 0.00134
$$

The mass transfer from the thin floating oil layer on the wastewater surface is characterized a resistance of only one phase, the gas phase resistance. The overall mass transfer from this one resistance model, K, is estimated as follows:

$$
K_o=K_g K_{eq}\tag{6-27}
$$

$$
K_{o} = (0.00904) (0.00134)
$$

m

$$
K_{o} = 1.19 \odot  10^{-5} \frac{m}{\mathrm{sec}}
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kg = the gas phase mass transfer coefficient (identical to region 1, m/s); and Keq = the partition between the gas phase and the oil phase, 0.001342. The fraction of the compound in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient as described above.

The air losses, fai , from the one-resistance model are as r2 follows:

$$
f_{\mathrm{air2}}=1-\exp(-K_oA\,OWPC/q)\tag{6-27}
$$

1.19 ⊙ 10⁻⁵ (50) (144.2)

![EPA source expression](figures/math-p227-06.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p227-06)

$$
f_{air2} = 0.576
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (1.19 10⁻⁵ m/s);

q = the liquid flow rate (0.10 m³ /s);

A = the surface area of the region (50 m² ); and

fai = the fraction emitted to the air in region 2. r2

The concentration in the oil phase on the surface is assumed to be in equilibrium with the concentration in the aqueous phase. The exponential form of the estimation of fai prevents the r possibility of estimating air emissions that are in excess of the total amount present.

Some of the component will be removed with the oil that is removed from the surface. The fraction in the oil is estimated with the following equation. Components removed with the oil are not available for contributing to air emissions in region 3.

$$
f_{\mathrm{roil}}=(1-f_{\mathrm{air1}})(1-f_{\mathrm{air2}})f_o\tag{6-29}
$$

![EPA source expression](figures/math-p227-30.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p227-30)

$$
f_{roil} = 0.25
$$

#### 6.4.2.4 Weir calculations. In the case of benzene, the

deficit ratio is calculated using the following factors:

$$
\ln  (r) = 0.0785 Z^{1.31} q^{0.428} h^{0.310}\tag{6-30}
$$

[Verify equation (6-30)](TRANSCRIPTION-ISSUES.md#eq-6-30-p228)

1.31 0.428 0.310

$$
\ln  (r) = 0.0785 (0.2)^{1.31} (90)^{0.428} (0.3)^{0.310}
$$

$$
\ln  (r) = 0.04503
$$

where the above constants are for the situation where Z < 1.2 m and q < 235, r = Cs/(Cs-Co) deficit ratio, assumes that there is no oxygen before the weir,

$$
Cs = saturated oxygen concentration,
$$

$$
Co = outlet oxygen concentration,
$$

Z = distance of fall (0.2 m), includes 1.5 times the distance from the weir top to the critical depth above the weir,

q = flow rate per length of weir (90 m3/h-m), and

h = the tailwater depth (.3 m).

The natural log of the deficit ratio, ln(r), is calculated as 0.20363. Next, the liquid phase mass transfer coefficient is estimated:

$$
K_l\ (\mathrm{m/s})=\frac{q}{Z}\left(\frac{D_{lv}}{D_{lo}}\right)^{0.67}\ln(r)\left(\frac{\mathrm{hr}}{3600\,\mathrm{s}}\right)\tag{6-31}
$$

s Z D$_{lo}$ 3600 s

0.66 m 90 0.98 hr

![EPA source expression](figures/math-p228-29.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p228-29)

s 0.2 2.4 3600 s

Next, the gas phase mass transfer coefficient of toluene is estimated, based upon the reference mass transfer coefficient of benzene.

$$
k_g\ (\mathrm{m/s})=0.05\left(\frac{D_{gv}}{D_{go}}\right)^{0.66}\tag{6-32}
$$

where, Kg = the mass transfer coefficient of the volatile organic in air (m/s);

Dgv = the diffusion coefficient of the volatile organic in air (0.088 cm2/s);

Dgo = the diffusion coefficient of the reference material in air (0.088 cm2/s); and

0.05 = the assumed mass transfer coefficient of a turbulent surface.

0.66 m 0.088

![EPA source expression](figures/math-p229-17.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p229-17)

The estimated gas phase mass transfer coefficient is 0.05 m/s. Next, the overall mass transfer coefficient is calculated.

−1 1 1

![EPA source expression](figures/math-p229-24.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p229-24)

−1 1 1

![EPA source expression](figures/math-p229-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p229-28)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (0.00305 m/s);

Kg = the gas phase mass transfer coefficient (0.05 m/s); and

K = the partition coefficient (0.00555 atm-m³ /mol).

The overall mass transfer coefficient is 0.00241 m/s. Next, the fraction of air emissions is estimated.

K$_{o}$ Z 3600 sec

![EPA source expression](figures/math-p230-05.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p230-05)

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (0.000868 m/s);

q = the liquid flow rate per length of the weir (90 m³ /h-m);

Z = the distance of fall (0.2 m); and

fai = the fraction of the volatile component emitted to the r air.

0.00241 (0.2) 3600 sec

![EPA source expression](figures/math-p230-17.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p230-17)

The fraction of benzene that is emitted to the air due to the weir drop is 0.019.

$$
f_{air1} = f_{rEnt} + (1 - f_{rEnt} ) f_{roil} + (1 - f_{rEnt} ) (1 - f_{roil} ) (1 - f_{rinoil} ) f_{rwf}
$$

$$
f_{air1} = 0.0012+( 1-0.0012).576+( 1-0.0012)( 1-0.576 )(1-.25) 0.019
$$

$$
fair1 = 0.584
$$

The overall fraction of benzene that is emitted from the API separator is as follows: frE = the fraction lost from the entrance region, 0.001139; nt fro = the fraction lost from the separator region, 0.576; il fri = the fraction removed by the recovered oil, 0.25; and noil frw = the fraction lost from the waterfall; 0.019. f The overall loss of benzene from the API separator as air emissions is estimated as 0.584. This does not include the fraction recovered in the oil. Estimates of air emissions from the recovered oil are not included in this unit.

## 6.5 MODEL FOR PRETREATMENT UNITS

In the entrance to a wastewater treatment plant, a pretreatment unit can be used to remove solid objects, grit, or other items that can be separated from the wastewater. The following model is recommended for the estimation of air emissions from a pretreatment unit.

This section provides the following:

- the equations used for the estimation, and

- an example calculation.

### 6.5.1 Pretreatment Equations

This section presents the model for the pretreatment unit and illustrates the use of the model with a sample calculation. The pretreatment unit has an agitated surface, and can contain agitation by forced submerged air. The total air emissions are the sum of the air emissions from the surface volatilization and the submerged air flow.

If oil is present in the unit, some of the volatile materials will partition into the oil and reduce the concentrations in the water phase.

The mass transfer from the surface of the wastewater in the pretreatment unit is characterized by the resistance of two phases, the liquid phase resistance and the gas phase resistance. The overall mass transfer from this two-resistance model, K, is a combination of the gas and the liquid mass transfer coefficients in Equation 6-10:

−1 1 1

![EPA source expression](figures/math-p231-32.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p231-32)

K$_{l}$ 40.9 K$_{g}$ K f$_{p}$ where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (m/s);

Kg = the gas phase mass transfer coefficient (m/s);

fp = the fraction of the compound in the water phase; and K = the partition coefficient (atm-m³ /mol). Kg is estimated by

100 .000462 US

![EPA source expression](figures/math-p232-10.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p232-10)

v .5

![EPA source expression](figures/math-p232-15.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p232-15)

$$
K_{1} = 0.001
$$

.5

$$
NSCH = \frac{0.5}{D}
$$

where, V = the wind velocity at 10 meters over the surface (cm/s);

and

Dg = the gas phase diffusivity (cm² /s).

The fraction of the compound in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient.

OWPC oilfract

$$
OWR = \frac{OWPC oilfract}{1 - oilfract}
$$

$$
f_{p} = 1 - f_{o}
$$

OWR

$$
f_{o} = \frac{OWR}{1 + OWR}
$$

where:

OWPC = the octanol water partition coefficient,

oilfract = the fraction of the waste that is oil and insoluble in water,

OWR = the ratio of the amount in oil to the amount in the water,

fo = the fraction of the component in the oil phase, and

fp = the fraction of the component in the water phase.

The air losses, fai , from the two-resistance model are as r follows, from Equation 6-14:

K$_{o}$ A

![EPA source expression](figures/math-p233-21.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p233-21)

where,

Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

q = the liquid flow rate (m³ /s);

A = the surface area of the region (m² ); and

fai = the liquid flow rate (m³ /s). r1

### 6.5.2 Pretreatment Examples

It is assumed that an aqueous stream with no dispersed oil is pretreated in a bar screen unit. The open-bar screen unit used for the example calculations was characterized as having a turbulent region of 20 m² . Since the concentration of benzene in the wastewater is one part per million by weight. Properties of benzene as well as the constants needed for the sample calculations are presented in Tables 6-6 and 6-7.

The fraction of the compound in the water phase is used to correct the partitioning in the gas phase. The fraction of the compound in the water phase is estimated from the octanol-water partition coefficient.

OWPC oilfract

$$
OWR = \frac{OWPC oilfract}{1 - oilfract}
$$

$$
f_{o} = 0
$$

OWR

$$
f_{o} = \frac{OWR}{1 + OWR}
$$

$$
F_{o} = 0
$$

$$
f_{p} = 1 - f_{o}
$$

$$
f_{p} = 1
$$

where, OWPC = the octanol water partition coefficient;

oilfract = the fraction of the waste that is oil and insoluble in water;

OWR = the ratio of the amount in oil to the amount in the water;

fo = the fraction of the component in the oil phase; and

fp = the fraction of the component in the water phase.

The effective diameter of the region 1 surface is 20 m² . The mass transfer from the wastewater in the flow distribution region is characterized by two phases, the liquid phase resistance and the gas phase resistance. The overall mass transfer from this two-resistance model, K, is a combination of the gas Kg and the liquid mass transfer coefficients Kl. Kg is estimated by the following calculations. (See TABLE 4-1) The Schmidt number, NSC , H and the friction velocity U* are needed for the calculation of Kg.

0.5

$$
N_{SCH} = \frac{0.5}{0.088}
$$

**TABLE 6.6 PROPERTIES OF BENZENE USED FOR SAMPLE CALCULATIONS**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-6-p235)

| Column 1 | Column 2 | Column 3 |
| --- | --- | --- |
| Variable | Symbol | Number and units |
| Diffusivity in water | Dl | 0.98 x 10⁻⁵ cm² /s |
| Diffusivity in air | Dv | .088 cm/s2 |
| Molecular weight | Mwt | 78 g/g-mol |
| Henry's law constant | H | 0.00555 atm-m3/mol |
| Diffusivity O2 in water | Do | 2.5 x 10⁻⁵ cm² /s |
| Vapor pressure benzene | vp | 95.2 mm Hg |
| Octanol water partition coefficient | owpc | 141.25 |

**TABLE 6-7. UNIT PARAMETER NAMES AND SPECIFICATIONS FOR EXAMPLE CALCULATIONS.**

[Check transcription](TRANSCRIPTION-ISSUES.md#tbl-6-7-p236)

| Column 1 | Column 2 | Column 3 | Column 4 |
| --- | --- | --- | --- |
| Unit Specification | Symbol | Variable Name | Value |
| Wastewater flow rate | q | q | 0.10 m³ /s |
| Wind speed | v | v | 447 cm/s |
| Number of units | n | n% | 1 |
| Temperature | T | T | 25 deg. C |
| Region 1 area |  | area.enter | 20 m² |
| Oil in waste | fo | oilfract | 0.00 |
| Density of oil | do | densoil | 0.7 g/cm³ |
| Oil molecular weight | mwt | mwtoil | 180 |

447

0.5

![EPA source expression](figures/math-p237-03.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p237-03)

$$
U^{\times} = 13.35
$$

100 0.000462 13.35

![EPA source expression](figures/math-p237-07.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p237-07)

upon evaluation, the liquid mass transfer coefficient is specified:

$$
K_{l} = 0.001 (m/s)
$$

$$
K_{g} = 2.178 10^{5} (g \mathrm{mol}/cm2-s)
$$

The overall mass transfer can then be written as follows, from Equation 6-10:

1 1

![EPA source expression](figures/math-p237-18.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p237-18)

K$_{l}$ 40.9 K$_{g}$ K f$_{p}$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (m/s);

Kl = the liquid phase mass transfer coefficient (0.001 m/s);

Kg = the gas phase mass transfer coefficient (2.187 10⁻³ m/s);

fp = the fraction of the compound in the water phase, 1; and

K = the partition coefficient (0.0055 atm-m³ /mol).

m 1 1

![EPA source expression](figures/math-p237-28.png)

[Transcription issue](TRANSCRIPTION-ISSUES.md#math-p237-28)

(40.9) (2.187) (10⁻⁵ ) (0.00555) (1) The air losses, fair, from the two-resistance model are as follows from Equation 6-14:

K$_{o}$ A

$$
f_{air1} = 1 - EXP (- \frac{K_{o} A}{q})
$$

where, Ko = the overall mass transfer coefficient based upon the liquid concentrations (5.48 10⁻⁴ m/s);

q = the liquid flow rate (0.10 m³ /s);

A = the surface area of the region (20 m² ); and

fai = the fraction emitted to the air in the entrance r1 region.

(5.48) (10⁻⁴ ) (20)

$$
f_{air1} = 1 - EXP (- \frac{(5.48) (10^{-4} ) (20)}{0.10})
$$

$$
fair1 = 0.104
$$

## 6.6 REFERENCES

1. GCA Corporation, Hazardous Waste TSDF Process Sampling. EMB Report 85-HWS-3. October, 1985.

2. U.S. Environmental Protection Agency. Municipal Operations Branch. Process Control Manual for Aerobic Biological Wastewater Treatment Facilities. Publication No. EPA-430/9-77-

006. March 1977.

3. Treatment of Selected Internal Kraft Mill Wastes in a Cooling Tower. Georgia Kraft Co. Rome Georgia. August 1971. NTIS 208 217.

4. Nakasone, H. Study of Aeration at Weirs and Cascades. Journal of Environmental Engineering, ASCE. 113:64. 1987.
