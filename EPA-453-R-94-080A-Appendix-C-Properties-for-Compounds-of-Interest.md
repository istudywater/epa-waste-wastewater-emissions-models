# Appendix C. Properties for compounds of interest

Markdown transcription of *Air Emissions Models for Waste and Wastewater*, EPA-453/R-94-080A, November 1994.

[EPA report, beginning of this section](https://www.epa.gov/sites/default/files/2020-08/documents/air_emission_models_waste_wastewater.pdf#page=501) · [Transcription issues](TRANSCRIPTION-ISSUES.md#appendix-c)

Review edition. Confirm equations, table cells, and units against the EPA source before using them in calculations. Source images accompany material that still needs transcription.

note: these compound properties may be updated. Please check the EPA distribution site for current property sets.

This appendix contains compound-specific properties of about 500 chemicals, most of which are not included in CHEMDAT8. These data, presented as a source of information, can be easily incorporated into CHEMDAT8. These compounds are stored in a file named "datatwo.wk1". These compound properties greatly increase the utility of CHEMDAT8. These chemicals represent those chemicals that could be encountered in industrial facilities and that are useful for calculating emission rates for the facilities modeled in the body of this report. The list was extracted from the GCA Physical/Chemical Database, WET model stream compositions, and the Industrial Studies Database. Specific chemical properties were updated as additional information became available, especially the Henry's law constants for hazardous volatile chemicals. Missing compound properties were estimated.

The compounds listed in this appendix were not all included in CHEMDAT8 because their inclusion would seriously slow the execution time of the program, and the memory requirements would prevent the program from being run on many machines. Compounds included in the CHEMDAT8 program were selected on the basis of the estimated frequency with which they are found in hazardous wastes and on their position in prioritized lists of pollutants.

It is recognized that biodegradation rates can vary widely from site to site. Therefore, the following priority schedule is provided as guidance in determining the appropriate biodegradation rate constants to be employed in the emission models:

- Use site-specific biodegradation rate data where available.

- Use the rate constants suggested in the following table.

- Estimate the biodegradation rate constants using the following method.
  1. Approximate $K_{\max}$ from available values for compounds of similar structure or functional groups.
  2. Approximate $K_1$ using the correlation below, or use the default average of 1 L/(h·g). Here $K_{ow}$ is the octanol–water partition coefficient.

$$
K_1\ (\mathrm{L/(h\cdot g)})=0.135\,K_{ow}^{0.38}
$$

Calculate $K_s$ from the two rates.

$$
K_s=K_{\max}/K_1
$$

Table C-1 lists the compound type code, molecular weight, density, vapor pressure at 25 °C, solubility, Henry's law constant, diffusion coefficients in water and air, and boiling point. The prose lists solubility. See the [column review item](TRANSCRIPTION-ISSUES.md#source-app-c-columns) for the printed table.

Table C-2 lists the Antoine coefficients, $\ln(OW)$, the $K_{\max}$ biorate in mg/(g·h), the $K_1$ biorate in L/(g·h), and the hydrolysis rate in s⁻¹.

Use the Antoine coefficients $A$, $B$, and $C$ to estimate vapor pressure at temperatures other than 25 °C. Here $T$ is temperature in °C.

$$
\log_{10}\!\left(P^*/\mathrm{mm\,Hg}\right)=A-\frac{B}{T+C}
$$

Two approaches may be used to introduce a new compound and its properties into CHEMDAT8. First, the data for one compound in CHEMDAT8 may be replaced with data for the compound of interest in the columns specified above. With this approach, the number of compounds in CHEMDAT8 remains constant. The second approach involves appending the new compound and its properties to the existing list of chemi-cals in CHEMDAT8. All the equations/calculations must then be copied from one of the existing rows via Lotus 1,2,3 into the appropriate cells in the new row of the spreadsheet. As mentioned above, the inclusion in CHEMDAT8 of all or a large part of the chemicals listed in this appendix could result in increasing the time required to exercise CHEMDAT8 and could prevent its use on some microcomputers.

The properties of interest listed above mimic those in columns B-Q of the CHEMDAT8 spreadsheet.

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2,4 D | C | 221 | 1.41 | 0.0828648 | 0.0000227 | 0.0000073 | 0.0231 | 240.1 |
| 2,4,5 T | C | 255.48 | 1.41 | 5.250e-09 | 6.348e-12 | 0.0000067 | 0.0192 | 276 |
| 50% PEG | H | 115 | 1 | 0 | 0.0003 | 0.0000088 | 0.0645 | 0 |
| ACENAPHTHENE | A | 154.21 | 1.07 | 0.005 | 0.00771 | 0.0000077 | 0.0421 | 278 |
| ACENAPHTHYLENE | A | 152.21 | 1.02 | 0.022952 | 0.000114 | 0.0000075 | 0.04386 | 265 |
| ACETAL | H | 118.17 | 0.8254 | 41.76573 | 0.000353 | 0.0000077 | 0.0677 | 102.7 |
| ACETALDEHYDE | O | 45.06 | 0.788 | 870 | 0.0000877 | 0.0000141 | 0.124 | 21 |
| ACETALDOL | H | 81.11 | 1 | 0.1450557 | 3.350e-08 | 0.0000108 | 0.10487 | 185 |
| ACETAMIDE | N | 73.1 | 1.15 | 86.06205 | 1.800e-09 | 0.0000125 | 0.1148 | 80.1 |
| ACETIC ACID | O | 60.05 | 1.05 | 15.4 | 0.0000056 | 0.000012 | 0.113 | 118 |
| ACETONE | O | 58 | 0.79 | 266 | 0.000025 | 0.0000114 | 0.124 | 56.2 |
| ACETONITRILE | N | 41.03 | 0.78 | 90 | 0.0000199 | 0.0000166 | 0.128 | 81.6 |
| ACETOPHENONE | O | 120.16 | 1.03 | 0.297 | 0.0000092 | 0.0000087 | 0.06 | 202.3 |
| ACETYL CHLORIDE | C | 78.5 | 1.11 | 288 | 0.000199 | 0.0000115 | 0.099 | 52 |
| ACETYLAMINOFLUORENE,2- | A | 223.27 | 1.02 | 0.0012 | 0.0000013 | 0.000006 | 0.02654 | 300 |
| ACETYLMETHYLPHTHALATE 4 | A | 252.22 | 1.02 | 0 | 0.011 | 0.0000056 | 0.0226 | 0 |
| ACETYL-2-THIOUREA,1- | N | 118.15 | 1.15 | 0 | 0.1933 | 0.0000094 | 0.0585 | 0 |
| ACIFLUORFEN | A | 361 | 1 | 0.0022605 | 0.00151 | 0.0000044 | 0.0145 | 306.0001 |
| ACROLEIN | O | 56.1 | 0.84 | 244 | 0.0000822 | 0.0000122 | 0.105 | 53 |
| ACRYLAMIDE | N | 71.09 | 1.12 | 0.012 | 2.610e-10 | 0.0000106 | 0.097 | 125 |
| ACRYLIC ACID | O | 72.07 | 0.97 | 5.2 | 0.0000002 | 0.0000106 | 0.098 | 141.6 |
| ACRYLONITRILE | N | 53.1 | 0.81 | 114 | 0.000098 | 0.0000134 | 0.122 | 77.4 |
| ADENINE | N | 135.13 | 1.15 | 0.1191207 | 8.850e-11 | 0.0000087 | 0.0487 | 220 |
| ADIPONITRILE | H | 108.14 | 0.951 | 0.0018275 | 1.310e-08 | 0.0000089 | 0.0718 | 295 |
| ALDICARB | P | 190.29 | 1.18 | 0.0001 | 3.168e-08 | 0.0000072 | 0.0305 | 287 |
| ALDRIN | P | 364.93 | 1.18 | 0.000006 | 0.000496 | 0.0000049 | 0.0132 | 398 |
| ALLYL ALCOHOL | O | 58.1 | 0.85 | 23.3 | 0.000018 | 0.0000114 | 0.114 | 97 |
| ALLYL CHLORIDE | C | 76.53 | 0.94 | 368 | 0.00927 | 0.0000108 | 0.11653 | 45 |
| ALLYL ETHER, diallyl ether | H | 98.14 | 0.805 | 58.94663 | 0.0022624 | 0.0000085 | 0.0882 | 94 |
| ALPHA METHYL STYRENE | A | 118.18 | 1.02 | 0.076 | 0.00591 | 0.0000114 | 0.264 | 166 |
| AMETRYN | H | 227.35 | 1 | 0.0758461 | 1.880e-11 | 0.0000059 | 0.0261 | 228.4 |
| AMINOBIPHENYL,4- | N | 169.23 | 1.15 | 0.0004959 | 0.0000003 | 0.0000076 | 0.0361 | 302 |
| AMINOPHENOL(-o) | N | 109.12 | 1.15 | 0.511 | 0.0000037 | 0.0000086 | 0.0774 | 174 |
| AMINOPHENOL(-p) | N | 109.12 | 1.15 | 0.893 | 0.0000197 | 0.0000024 | 0.0774 | 164 |
| AMINOPYRIDINE,4- | N | 94.12 | 1.15 | 0.002 | 0.1933 | 0.0000108 | 0.0802 | 273 |
| AMYL ACETATE(-n) | O | 130.18 | 0.88 | 5.42 | 0.000464 | 0.0000012 | 0.064 | 148.4 |
| ANILINE | N | 93.1 | 1.02 | 1 | 0.0000018 | 0.0000083 | 0.07 | 184 |
| ANISIDINE,o- | A | 123.15 | 1.096 | 0.0551848 | 0.0000017 | 0.0000089 | 0.0565 | 225 |
| ANTHRACENE | A | 178.23 | 1.25 | 0.0000013 | 0.0675 | 0.0000077 | 0.0324 | 0 |
| ANTHRAQUINONE | O | 210.24 | 1.43 | 3.000e-08 | 3.200e-09 | 0.0000076 | 0.0245 | 380 |
| AZIRIDINEethylene imine | H | 43.1 | 1 | 160 | 0.000454 | 0.0000158 | 0.2646 | 56 |
| BENZAL CHLORIDE | C | 127 | 1.26 | 0.07 | 0.00741 | 0.0000095 | 0.051 | 207 |
| BENZALDEHYDE | O | 106.13 | 0.97 | 1 | 0.0000423 | 0.0000091 | 0.073 | 178.9 |
| BENZENE | A | 78.1 | 0.87 | 95.2 | 0.0055502 | 0.0000098 | 0.088 | 80.1 |
| BENZIDINE | A | 184.23 | 1.02 | 0.0000004 | 1.360e-11 | 0.000015 | 0.034 | 400 |
| BENZOFURAN 2,3 | A | 118.14 | 1.072 | 2.009953 | 0.000237 | 0.000009 | 0.0603 | 174 |
| BENZOIC ACID | O | 122.13 | 1.27 | 0.00704 | 1.820e-08 | 0.000008 | 0.0536 | 122.12 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BENZONITRILE | N | 103.07 | 1.15 | 1 | 0.0000136 | 0.0000102 | 0.0706 | 0 |
| BENZOPHENONE | O | 182.23 | 0.97 | 0.0001763 | 0.00911 | 0.0000066 | 0.0353 | 0 |
| BENZOTRICHLORIDE | C | 195.47 | 1.38 | 0.2 | 0.000981 | 0.0000078 | 0.0275 | 221 |
| BENZOYL CHLORIDE | C | 113.57 | 1.41 | 214 | 0.000188 | 0.0000109 | 0.0567 | 0 |
| BENZO(A)ANTHRACENE | A | 228.3 | 1.11 | 0.0000002 | 1.380e-09 | 0.000009 | 0.051 | 435 |
| BENZO(A)PYRENE | A | 252.3 | 1.11 | 0.000568 | 1.380e-09 | 0.000009 | 0.043 | 312 |
| BENZO(B)FLUORANTHENE | A | 252.32 | 1.02 | 1562.767 | 0.0000201 | 0.0000056 | 0.0226 | 4 |
| BENZO(k)FLUORANTHENE | A | 252.32 | 1.02 | 9.590e-11 | 0.011 | 0.0000056 | 0.0226 | 480 |
| BENZYL ALCOHOL | O | 108.15 | 0.97 | 0.15 | 0.0000006 | 0.000009 | 0.0712 | 0 |
| BENZYL CHLORIDE | C | 126.6 | 1.1 | 1.21 | 0.000319 | 0.0000078 | 0.075 | 179.4 |
| BIPHENYL | B | 154.2 | 1.18 | 1 | 0.000408 | 0.0000082 | 0.0404 | 254 |
| BISPHENOL(A) | O | 228.28 | 0.97 | 0.0759058 | 0.00228 | 0.0000057 | 0.0264 | 232 |
| BIS(1,1,2,2-TETRACHLOROPROPYL) ET | HER |  |  |  |  |  |  |  |
|  | C | 377.7 | 1.41 | 875 | 43.5 | 0.0000053 | 0.0116 | 21.3 |
| BIS(2-CHLOROETHYL)ETHER | C | 143 | 1.22 | 1.4 | 0.000013 | 0.0000075 | 0.0692 | 178 |
| BIS(2-ETHYLHEXYL)PHTHALATE | H | 390.56 | 1 | 0.0000002 | 0.0000003 | 0.0000037 | 0.0351 | 384 |
| BIS(CHLOROMETHYL)ETHER | C | 115 | 1.32 | 30 | 0.0000903 | 0.0000094 | 0.0573 | 104 |
| BROMACIL | H | 261.11 | 1 | 0.0877172 | 137.4758 | 0.0000054 | 0.021917 | 239 |
| BROMOBENZENE | C | 157.02 | 1.4952 | 4.1344 | 0.00486 | 0.0000093 | 0.0355 | 0 |
| BROMOCHLOROMETHANE | C | 129.39 | 1.41 | 146.3781 | 25.9 | 0.00001 | 0.0474 | 0 |
| BROMODICHLOROMETHANE | C | 163.8 | 1.97 | 59.2 | 0.2050041 | 0.0000106 | 0.0298 | 90 |
| BROMOFORM | C | 252.77 | 2.89 | 5.6 | 0.000532 | 0.0000103 | 0.0149 | 149.5 |
| BROMOMETHANE | C | 94.95 | 1.41 | 1590 | 0.0068591 | 0.0000121 | 0.0728 | 4.6 |
| BROMOTOLUENE 4 | C | 171 | 1.3959 | 1.0868 | 0.00241 | 0.0000085 | 0.0326 | 0 |
| BROMOXYNIL | A | 276.92 | 1 | 0.0017175 | 2.140e-08 | 0.0000052 | 0.0203 | 281 |
| BUTADIENE-(1,3) | H | 54.09 | 0.76 | 2100 | 0.0713 | 0.0000108 | 0.249 | -4.4 |
| BUTANE | H | 58.12 | 0.76 | 1522.124 | 0.2910089 | 0.0000112 | 0.1896 | -0.5 |
| BUTANEDINITRILE | N | 80.09 | 1.15 | 6 | 0.0000049 | 0.0000118 | 0.1008 | 265 |
| BUTANOL ISO | O | 74 | 0.79 | 10 | 0.0000022 | 0.0000093 | 0.086 | 0 |
| BUTANOL(S) | O | 74.14 | 0.97 | 10 | 0.0000127 | 0.0000112 | 0.1207 | 0 |
| BUTANOL-1 | O | 74.1 | 0.81 | 6.5 | 0.0000089 | 0.0000093 | 0.08 | 0 |
| BUTENE | H | 56.1 | 0.6255 | 2218.377 | 0.0411 | 0.0000102 | 0.2166 | -6.47 |
| BUTYL ACETATE(-n) | O | 116 | 0.88 | 15 | 0.000164 | 0.0000081 | 0.0675 | 0 |
| BUTYL ACRYLATE | O | 128.2 | 0.8986 | 5.8 | 0.000611 | 0.0000077 | 0.0584 | 145 |
| BUTYL BENZENE | A | 134.22 | 1.02 | 1 | 0.0883 | 0.0000081 | 0.0519 | 0 |
| BUTYL CARBITOL | H | 162.23 | 0.96 | 0.00468 | 0.0811 | 0.000007 | 0.0414 | 0 |
| BUTYL CELLOSOLVE | H | 118.2 | 0.9 | 1.61 | 0.0000003 | 0.0000081 | 0.0651 | 170 |
| BUTYLAMINE | N | 73.14 | 0.7327 | 72 | 0.0000165 | 0.0000096 | 0.1385 | 77.9 |
| BUTYLENE GLYCOL-(1,3) | O | 90.14 | 1.004 | 0.06 | 0.0000036 | 0.0000102 | 0.0902 | 207.5 |
| BUTYLISOBUTYRATE | H | 102.13 | 0.891 | 68.94406 | 0.00719 | 0.0000088 | 0.0799 | 90 |
| BUTYRALDEHYDE | O | 72.11 | 0.97 | 104.2284 | 0.000258 | 0.0000114 | 0.1255 | 74.8 |
| BUTYRALDEHYDE ISO | O | 72.12 | 0.794 | 170 | 0.000147 | 0.0000101 | 0.1365 | 63 |
| BUTYRIC ACID | O | 88.1 | 0.97 | 0.84 | 0.0000017 | 0.0000101 | 0.0945 | 163.5 |
| c10 linear | H | 168 | 0.75 | 2.009953 | 0.0512 | 0.0000059 | 0.0443 | 174 |
| CAPROLACTAM | N | 113.16 | 1.02 | 0.0072722 | 3.600e-09 | 0.000009 | 0.06545 | 270 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CAPTAN | A | 300.57 | 1 | 0.00006 | 0.0000468 | 0.0000049 | 0.0183 | 312.111 |
| CARBARYL sevin | N | 201.22 | 1.232 | 0.00004 | 0.0000324 | 0.0000071 | 0.0278 | 274 |
| CARBENDAZIM | H | 191.18 | 1 | 0.3060232 | 0.0000025 | 0.0000065 | 0.0327 | 214 |
| CARBON DISULFIDE | S | 76.1 | 1.26 | 366 | 0.019152 | 0.00001 | 0.104 | 46.3 |
| CARBON TETRACHLORIDE | C | 153.8 | 1.59 | 113 | 0.0302007 | 0.0000088 | 0.078 | 76.8 |
| CARBONYL SULFIDE | O | 60 | 1 | 3062.283 | 0.0000991 | 0.000013 | 0.1617 | -13.11 |
| CATECHOL | A | 110 | 1.02 | 0.0153211 | 4.020e-11 | 0.0000092 | 0.068 | 245.5 |
| CHLORACETOPHENONE,2- | A | 154.59 | 1.32 | 0.044 | 0.0000009 | 0.0000087 | 0.0383 | 244 |
| CHLORAL | O | 147.4 | 1.51 | 50 | 0.00097 | 0.0000097 | 0.0385 | 97.6 |
| CHLORAMBEN | C | 171.58 | 1.41 | 3.418682 | 0.0000341 | 0.0000085 | 0.0323 | 147 |
| CHLORAMBUCIL | C | 304.23 | 1.41 | 0 | 10.6 | 0.000006 | 0.0153 | 0 |
| CHLORDANE | P | 409.8 | 1.11 | 0.00001 | 0.0000367 | 0.0000044 | 0.0118 | 391 |
| CHLORNAPHAZINE | C | 268.2 | 1.41 | 0 | 10.6 | 0.0000065 | 0.018 | 0 |
| CHLORO 2 BUTENE,1 trans | H | 90.55 | 0.9295 | 87.02964 | 0.00187 | 0.0000097 | 0.0926 | 84 |
| CHLOROACETALDEHYDE | C | 78.5 | 1.11 | 60 | 0.000026 | 0.0000115 | 0.099 | 85 |
| CHLOROACETIC ACID | C | 94.5 | 1.41 | 0.13832 | 6.480e-08 | 0.0000121 | 0.0733 | 189 |
| CHLOROALLYL ALCOHOL 2 | C | 92.53 | 1.41 | 1.5 | 0.0000183 | 0.0000123 | 0.0755 | 146 |
| CHLOROANILINE(2) | C | 127.6 | 1.41 | 1 | 0.0168 | 0.0000101 | 0.0483 | 0 |
| CHLOROANILINE(3) | C | 127.57 | 1.213 | 1 | 0.0168 | 0.0000093 | 0.0515 | 209 |
| CHLOROANILINE,p- | C | 127.57 | 1.41 | 0.015 | 10.6 | 0.0000101 | 0.0483 | 232 |
| CHLOROAZOBENZENE | C | 216.7 | 1.41 | 0.0757537 | 0.0108 | 0.0000074 | 0.0237 | 0 |
| CHLOROBENZENE | C | 112.6 | 1.11 | 11.8 | 0.003762 | 0.0000087 | 0.073 | 132 |
| CHLOROBENZILATE | C | 325.2 | 1.41 | 0.0000022 | 9.414e-08 | 0.0000058 | 0.0141 | 400 |
| CHLOROBENZOPHENONE (PARA) | C | 216.67 | 1.41 | 0.0000026 | 3.400e-09 | 0.0000074 | 0.0237 | 330 |
| CHLOROBENZOTRIFLUORIDE, P | H | 120.53 | 1 | 103.0833 | 0.0652549 | 0.0000086 | 0.0605 | 79.6001 |
| CHLOROBENZYL ALCOHOL -(m) | C | 142.59 | 1.41 | 0.0050423 | 0.0000029 | 0.0000095 | 0.0415 | 237 |
| CHLOROBENZYLATE | O | 325.2 | 0.97 | 2.664e-09 | 5.080e-10 | 0.0000046 | 0.0168 | 415 |
| CHLOROBUTADIENE,1 | H | 88.54 | 0.96 | 160.0874 | 0.010102 | 0.00001 | 0.0943 | 68 |
| CHLOROETHANE (ethyl chloride) | C | 64.51 | 1.41 | 1200 | 0.0120961 | 0.0000115 | 0.271 | 12.4 |
| CHLOROETHYLENE | C | 63.5 | 1.41 | 2946.029 | 0.00544 | 0.0000154 | 0.1299 | 0 |
| CHLOROHYDRIN, a 3 CHLORO 1,2 PRO | PANE | DIOL |  |  |  |  |  |  |
|  | H | 110.54 | 1.345 | 0.024749 | 5.350e-09 | 0.0000107 | 0.06 | 213 |
| CHLOROMETHYL METHYL ETHER | C | 80.51 | 1.41 | 223.079 | 0.0000864 | 1.34E-5 | 0.092 | 59.1 |
| CHLORONAPHTHALENE,2- | C | 162.62 | 1.41 | 0.017 | 0.0182 | 0.0000088 | 0.0347 | 256 |
| CHLORONITROBENZENE(-o) | C | 157.56 | 1.52 | 0.0760185 | 0.00788 | 0.0000094 | 0.0351 | 242 |
| CHLORONITROBENZENE, p | A | 157.57 | 1.534 | 0.1022261 | 0.0000914 | 0.0000094 | 0.0349 | 236 |
| CHLOROPHENOL-2 | C | 128.6 | 1.26 | 1.4 | 0.0000083 | 0.0000095 | 0.0501 | 175.6 |
| CHLOROPHENOL-3 | C | 128.6 | 1.24 | 0.5 | 0.0000033 | 0.0000094 | 0.0505 | 214 |
| CHLOROPHENOL-4 | C | 128.6 | 1.31 | 0.18 | 0.0000011 | 0.0000097 | 0.0493 | 217 |
| CHLOROPRENE | C | 88.5 | 0.958 | 273 | 0.0009293 | 0.00001 | 0.104 | 0 |
| CHLOROPROPANE-1 | C | 78.54 | 0.89 | 350 | 0.013 | 0.0000103 | 0.1153 | 0 |
| CHLOROPROPANE-2 | C | 78.54 | 0.87 | 523 | 0.017 | 0.0000101 | 0.1164 | 0 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CHLOROPROPENE 3 | C | 75.6 | 1.41 | 361 | 0.359 | 0.0000139 | 0.1008 | 0 |
| CHLOROPROPIONITRILE,3- | C | 89.53 | 1.41 | 2.5 | 0.0000051 | 0.0000125 | 0.0791 | 0 |
| CHLOROPROPYLENE-2 | C | 76.53 | 1.41 | 0 | 0.3589956 | 0.0000138 | 0.099 | 0 |
| CHLOROTOLUENE-4 | C | 126.6 | 1.07 | 2.8 | 0.00466 | 0.0000087 | 0.055 | 162 |
| CHRYSENE | A | 228.2 | 1.11 | 5.760e-10 | 1.180e-09 | 0.0000062 | 0.0248 | 488 |
| CRESOL | O | 108 | 1.03 | 0.3 | 0.0000016 | 0.0000093 | 0.0694 | 195 |
| CRESOL(-m) | O | 108.1 | 1.03 | 0.08 | 0.0000007 | 0.00001 | 0.074 | 202 |
| CRESOL(-o) | O | 108.1 | 1.05 | 0.24 | 0.0000016 | 0.0000083 | 0.074 | 190.8 |
| CRESOL(-p) | O | 108.1 | 1.03 | 0.11 | 0.0000007 | 0.00001 | 0.074 | 203 |
| CROTONALDEHYDE | O | 70.09 | 0.85 | 30 | 0.0000154 | 0.0000102 | 0.0903 | 99 |
| CUMENE HYDROPEROXIDE | H | 152.2 | 1.03 | 0.733844 | 0.0000312 | 0.0000076 | 0.0436 | 158 |
| CUMENE (isopropylbenzene) | A | 120.2 | 0.86 | 4.6 | 0.0131 | 0.0000071 | 0.065 | 153 |
| CYANOGEN | N | 52.04 | 0.95 | 3980 | 0.00496 | 0.0000137 | 0.20355 | -21.2 |
| CYCLOHEXANE | H | 84.2 | 0.78 | 100 | 0.0137 | 0.0000091 | 0.0839 | 81 |
| CYCLOHEXANOL | O | 100.2 | 0.95 | 1.22 | 0.0000045 | 0.0000083 | 0.214 | 161 |
| CYCLOHEXANONE | O | 98.2 | 0.95 | 4.8 | 0.0000041 | 0.0000086 | 0.0784 | 157 |
| CYCLOHEXYLAMINE | N | 99.17 | 1.15 | 8.664001 | 0.0000423 | 0.0000104 | 0.0745 | 0 |
| CYCLOPENTADIENE | H | 66.1 | 0.82 | 4 | 19.3 | 0.0000109 | 0.1525 | 40 |
| CYMENE,para | H | 134.22 | 0.86 | 1.75365 | 0.0183 | 0.0000073 | 0.056 | 177 |
| DAZOMET | H | 162.27 | 1 | 0.2642225 | 0.0000021 | 0.0000072 | 0.0406 | 217 |
| DDE,p,p'- | C | 318.03 | 1.41 | 0.0000065 | 0.000068 | 0.0000059 | 0.0144 | 348.111 |
| DDT | P | 354.49 | 1.18 | 0.0000002 | 0.114 | 0.000005 | 0.0137 | 260 |
| DIAZINON | H | 304.36 | 1 | 0.0000118 | 2.150e-08 | 0.0000049 | 0.018 | 369.2 |
| DIAZOMETHANE | N | 42.04 | 1.15 | 3811.993 | 0.000013 | 0.0000175 | 0.260532 | -23 |
| DIBENZOFURANS | A | 222 | 1.02 | 0.006698 | 0.00399 | 0.000006 | 0.0267 | 287 |
| DIBENZOPYRENE1,2,7,8 | A | 302.4 | 1.02 | 0 | 0.011 | 0.000005 | 0.018 | 0 |
| DIBROMOCHLOROMETHANE | C | 208.29 | 2.451 | 15 | 0.000783 | 0.0000105 | 0.0196 | 120.2 |
| DIBROMOETHANE-1,2 | C | 187.88 | 1.41 | 11.78 | 0.0109 | 0.0000081 | 0.0287 | 0 |
| DIBROMOMETHANE | C | 173.85 | 1.41 | 48 | 0.000998 | 0.0000084 | 0.0318 | 0 |
| DIBROMO-3-CHLOROPROPANE,1,2 | C | 236.36 | 1.41 | 0.8 | 0.0000236 | 0.000007 | 0.0212 | 196 |
| DIBROMO-4-HYDROXYBENZONITRILE, | 3,5 |  |  |  |  |  |  |  |
|  | A | 290.93 | 1 | 0.0167509 | 0.0000005 | 0.000005 | 0.0191 | 244.0 |
| DIBUTYLPHTHALATE | O | 278.3 | 1.043 | 0.0001 | 0.0000003 | 0.0000079 | 0.0438 | 340 |
| DICHLORO 2-PROPANOL 1,3 | C | 129 | 1.35 | 0.27 | 0.00046 | 0.0000098 | 0.0484 | 174 |
| DICHLORO PROPANOL 2,3 | C | 129 | 1.35 | 7 | 0.0000234 | 0.0000098 | 0.0484 | 182 |
| DICHLOROANILINE 2,3 | A | 162 | 1 | 0.0033803 | 0.0000005 | 0.0000072 | 0.0407 | 272 |
| DICHLOROANILINE(2,3) | A | 162.03 | 1 | 0.0114387 | 0.0000018 | 0.0000072 | 0.0407 | 252 |
| DICHLOROBENZENE(1,2) (-o) | C | 147 | 1.31 | 1.5 | 0.00194 | 0.0000079 | 0.069 | 179 |
| DICHLOROBENZENE(1,4) (-p) | C | 147 | 1.29 | 1.2 | 0.00317 | 0.0000079 | 0.069 | 173.4 |
| DICHLOROBENZIDINE,3,3'- | C | 253.13 | 1.41 | 0.0013037 | 0.0000027 | 0.0000067 | 0.0194 | 287.111 |
| DICHLOROBENZONITRILE,2,6- | P | 172.01 | 1.18 | 0.0005 | 0.0000063 | 0.0000076 | 0.0349 | 270 |
| DICHLOROBENZOPHENONE P,P | C | 251.11 | 1.41 | 0.0000029 | 0.0000047 | 6.8E-6 | 0.0196 | 353 |
| DICHLOROETHANE(1,1) ethylidenedichlo | ride |  |  |  |  |  |  |  |
|  | C | 98.96 | 1.17 | 591 | 0.0056 | 0.0000105 | 0.0742 | 0 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DICHLOROETHANE(1,2) | C | 99 | 1.26 | 80 | 0.0011769 | 0.0000099 | 0.104 | 0 |
| DICHLOROETHENE 1,2 trans | C | 96.94 | 1.41 | 331 | 0.0644767 | 0.0000119 | 0.0707 | 47.7 |
| DICHLOROETHENE(1,1) vinylidene chlor | ide |  |  |  |  |  |  |  |
|  | C | 96.97 | 1.213 | 630 | 0.0259005 | 0.0000104 | 0.09 | 31.9 |
| DICHLOROETHYL ETHER | C | 143.02 | 1.41 | 8.230494 | 0.0000205 | 0.0000095 | 0.0413 | 142 |
| DICHLOROETHYLENE(1,2) cis | C | 96.95 | 1.28 | 200 | 0.0154982 | 0.0000113 | 0.0736 | 60.7 |
| DICHLOROMONOFLUOROMETHANE | C | 102.92 | 1.41 | 1360 | 921 | 0.0000115 | 0.0650 | 9 |
| DICHLOROPHENOL | A | 163.01 | 1 | 3.600194 | 0.0000501 | 0.0000071 | 0.0404 | 145 |
| DICHLOROPHENOL 2,5 | A | 163.01 | 1 | 0.1120569 | 0.0000016 | 0.0000071 | 0.0404 | 211 |
| DICHLOROPHENOL(2,4) | C | 163.01 | 1.41 | 0.12 | 0.0000048 | 0.0000088 | 0.0346 | 210 |
| DICHLOROPHENOL(2,6) | C | 163 | 1.41 | 0.034 | 0.0000048 | 0.0000088 | 0.0347 | 220 |
| DICHLOROPHENOXYACETIC ACID(2,4) | C | 221 | 1.41 | 290 | 0.0621 | 0.0000065 | 0.0588 | 47.2 |
| DICHLOROPROPANE 1,2 | C | 112.99 | 1.156 | 40 | 0.002862 | 0.0000087 | 0.0782 | 95.5 |
| DICHLOROPROPENE(1,3) | C | 111 | 1.2 | 43 | 0.0035499 | 0.00001 | 0.0626 | 112 |
| DICHLOROPROPYLENE,1,2- (cis) | C | 110.97 | 1.41 | 375.841 | 0.00898 | 0.000011 | 0.0586 | 92.5 |
| DICHLOROPROPYLENE,1,2-(trans) | C | 110.97 | 1.41 | 113.8602 | 0.011 | 0.000011 | 0.0586 | 77 |
| DICHLORO-2-BUTENE 1,2 | C | 124.9 | 1.41 | 0 | 10.6 | 0.0000103 | 0.0498 | 0 |
| DICHLORO-2-BUTENE(1,4) | C | 125 | 1.19 | 2.87 | 0.000259 | 0.0000081 | 0.0725 | 158 |
| DICHLORO-2-BUTENE, 1,4 | H | 125 | 1.188 | 18.3067 | 0.00165 | 0.0000093 | 0.0534 | 123 |
| DICHLORVOS | A | 220.98 | 1.415 | 0.012 | 0.0000003 | 0.0000073 | 0.02315 | 227.111 |
| DIELDRIN | P | 380.93 | 1.18 | 0.0000002 | 0.0000584 | 0.0000047 | 0.0125 | 0 |
| DIETHANOLAMINE | N | 105.14 | 1.0881 | 0.0005463 | 1.800e-12 | 0.0000098 | 0.0704 | 268.8 |
| DIETHYL AMINE | N | 73.14 | 1.15 | 224.959 | 0.00731 | 0.0000125 | 0.1147 | 0 |
| DIETHYL ETHER | O | 74.14 | 0.97 | 534.1944 | 0.000265 | 0.0000086 | 0.0782 | 245 |
| DIETHYL SULFATE | S | 154.19 | 1.177 | 0.0342 | 0.0000061 | 0.0000081 | 0.0409 | 208 |
| DIETHYL (N,N) ANILINE | N | 149.23 | 0.93 | 0.00283 | 5.740e-08 | 0.0000059 | 0.0513 | 0 |
| DIETHYLBENZENE P | A | 134.22 | 1.02 | 0.9956 | 0.00671 | 0.0000081 | 0.0519 | 0 |
| DIETHYLENE GLYCOL DIETHYL ETHER | H | 162.23 | 0.909 | 1.214403 | 0.0000021 | 0.0000068 | 0.0424 | 185 |
| DIETHYLENE GLYCOL DIMETHYL ETHE | R |  |  |  |  |  |  |  |
|  | H | 162.23 | 0.937 | 3.443058 | 0.0000015 | 0.0000069 | 0.0418 | 162 |
| DIETHYLENE GLYCOL MONOBUTYL ET | HER |  |  |  |  |  |  |  |
|  | H | 162.23 | 0.967 | 7.556084 | 2.160e-08 | 0.000007 | 0.0412 | 231 |
| DIETHYLENE GLYCOL MONOETHYL ET | HER |  |  |  |  |  |  |  |
|  | H | 134.18 | 0.999 | 0.0501 | 4.860e-08 | 0.000008 | 0.0524 | 202 |
| DIETHYLENE GLYCOL MONOETHYL ET | HER | ACETATE |  |  |  |  |  |  |
|  | H | 192.23 | 1 | 0.113302 | 0.0000006 | 0.0000065 | 0.0325 | 189 |
| DIETHYLENE GLYCOL MONOMETHYL E | THE | R |  |  |  |  |  |  |
|  | H | 120.15 | 1.01 | 8.298628 | 4.140e-08 | 0.0000086 | 0.0605 | 194 |
| DIETHYLHYDRAZINE N,N | H | 88.2 | 1 | 0 | 0.0003 | 0.0000103 | 0.0932 | 0 |
| DIETHYLTHIOPHOSPHATEBENZO M ET | HYL | PETHER |  |  |  |  |  |  |
|  | H | 253.31 | 1 | 0.0000095 | 2.120e-08 | 0.0000055 | 0.0227 | 392.001 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I COMPOUND NAME MWT DENS. VP@25C HL@25C Dl Dv Bpt g/cc mmHg atm-m3/mol cm2/s cm2/s deg. C**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DIISOBUTYLENE | H | 112.22 | 0.708 | 44.69303 | 0.1177248 | 0.0000073 | 0.0778 | 101 |
| DIISODECYL PHTHALATE | H | 446.7 | 1 | 0.0000001 | 0.000408 | 0.0000039 | 0.0111 | 451.01 |
| DIISOPROPYL BENZENE (PARA) | A | 162.28 | 1.02 | 1 | 0.107 | 0.0000072 | 0.0402 | 0 |
| DIISOPROPYL KETONE | H | 114.19 | 0.806 | 12.99374 | 0.000568 | 0.0000078 | 0.0717 | 124 |
| DIISOPROPYLAMINE | H | 101.19 | 0.722 | 73.17715 | 0.000307 | 0.0000078 | 0.0887 | 84 |
| DIMETHOXY-(3,3')-BENZIDINE | O | 244.32 | 0.97 | 0.0758996 | 0.00244 | 0.0000055 | 0.0242 | 311 |
| DIMETHYL AMINE | N | 45.09 | 1.15 | 1520 | 0.0000052 | 0.0000167 | 0.2342 | 6.9 |
| DIMETHYL BENZYLAMINE N,N | N | 135.23 | 1.15 | 0.07587 | 0.00135 | 0.0000087 | 0.0487 | 0 |
| DIMETHYL BENZ(A)ANT 7,12 | A | 212.28 | 1 | 0 | 0.0003 | 0.0000061 | 0.0285 | 0 |
| DIMETHYL CARBAMOYL CHLORIDE | C | 107.54 | 1.168 | 1.757571 | 0.0000004 | 0.00001 | 0.0662 | 167 |
| DIMETHYL DISULFIDE | S | 94.2 | 1.046 | 29.488 | 0.0000015 | 0.0000101 | 0.0834 | 109 |
| DIMETHYL FORMAMIDE | N | 73.09 | 0.9445 | 4 | 0.0000002 | 0.0000103 | 0.0939 | 153 |
| DIMETHYL HYDRAZINE(1,1) | H | 60.1 | 0.791 | 157 | 0.0000016 | 0.0000109 | 0.106 | 63.9 |
| DIMETHYL PHTHALATE | A | 194.2 | 1.19 | 0.0002 | 0.000001 | 0.0000063 | 0.0568 | 283.8 |
| DIMETHYL SULFATE | S | 126.14 | 1.26 | 0.1 | 0.000004 | 0.0000096 | 0.0514 | 188 |
| DIMETHYL SULFIDE | S | 62.12 | 1.26 | 420 | 0.00545 | 0.0000146 | 0.140 | 36.2 |
| DIMETHYL TRISULFIDE | H | 126 | 1 | 2.200398 | 3.034249 | 0.0000083 | 0.057 | 172 |
| DIMETHYLACETAMIDE | H | 45.082 | 0.688 | 1483.699 | 0.0000102 | 0.0000123 | 0.286963 | 7 |
| DIMETHYLAMINOAZOBENZENE,4- | N | 212 | 1.15 | 0.0006401 | 7.320e-08 | 0.0000066 | 0.0268 | 298.111 |
| dimethylaniline N,N | N | 128 | 0.956 | 0.708 | 0.0000139 | 0.0000141 | 0.152982 | 193 |
| DIMETHYLBENZIDINE 3,3 | A | 212.28 | 1.02 | 0.0000014 | 1.352e-09 | 0.0000062 | 0.0283 | 384 |
| DIMETHYLBENZ(A)ANTHRACENE(7,12) | A | 256.33 | 1.02 | 1.620e-09 | 2.730e-10 | 0.000005 | 0.0461 | 477 |
| DIMETHYLETHYLAMINE | N | 73.19 | 1.11 | 20 | 0.000385 | 0.0000122 | 0.1163 | 0 |
| DIMETHYLPHENOL(2,4) | O | 122.16 | 1.04 | 0.0573 | 0.000921 | 0.0000087 | 0.0584 | 211.5 |
| DIMETHYLPHENOL(3,4) | O | 122.17 | 0.97 | 0 | 0.0072 | 0.0000083 | 0.0602 | 0 |
| DIMETHYLSULFONE | H | 94.33 | 1 | 0.0923178 | 2.270e-08 | 0.0000099 | 0.0849 | 238 |
| DIMETHYLSULFOXIDE | H | 58.08 | 1 | 0 | 0.0003 | 0.0000132 | 0.1696 | 0 |
| DIMETHYLSULFOXIDE | H | 78.13 | 1 | 1.008534 | 0.0000005 | 0.0000111 | 0.111 | 189 |
| DINITROBENZENE M | N | 168.1 | 1.56 | 0.05 | 0.000022 | 0.0000076 | 0.279 | 0 |
| DINITROPHENOL 2,4 | N | 184 | 1.68 | 0.014 | 0.0000051 | 0.0000091 | 0.0273 | 250 |
| DINITROTOLUENE 2,6 | N | 182.14 | 1.15 | 6 | 0.0000091 | 0.0000073 | 0.0327 | 0 |
| DINITROTOLUENE(2,4) | N | 182.1 | 1.31 | 0.0051 | 0.0000072 | 0.0000071 | 0.203 | 0 |
| DINITRO-o-CRESOL(4,6) | N | 198 | 1.15 | 0.018 | 0.0000014 | 0.0000069 | 0.0293 | 254.7 |
| DIOXANE(1,4) | O | 88.2 | 1.03 | 37 | 0.0000055 | 0.0000102 | 0.229 | 0 |
| DIPHENYLHYDRAZINE(1,2) | B | 184.23 | 1.19 | 0.000052 | 0.0000002 | 0.0000074 | 0.0317 | 220 |
| DIPHENYLMETHANE | B | 168.23 | 1.19 | 0.0003899 | 0.0000363 | 0.0000078 | 0.0358 | 0 |
| DIPROPYLAMINE | N | 101.22 | 1.15 | 189.9606 | 0.000253 | 0.0000103 | 0.0724 | 0 |
| DIPROPYLBUTRAL | H | 156 | 1 | 0.2041487 | 0.0000867 | 0.0000073 | 0.0428 | 209.8 |
| DIPROPYLENE GLYCOL | H | 146 | 1.023 | 0.0388421 | 1.590e-08 | 0.0000077 | 0.0463 | 206 |
| DI-n-OCTYL PHTHALATE | H | 390.56 | 0.76 | 4.849e-09 | 0.137 | 0.0000036 | 0.0151 | 490 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dodecane | H | 170 | 0.75 | 0.2747982 | 0.0664 | 0.0000059 | 0.0436 | 216.2 |
| ENDOSULFAN | P | 406.95 | 1.18 | 0.00001 | 0.0000191 | 0.0000046 | 0.0115 | 390 |
| ENDRIN | P | 380.93 | 1.18 | 0.0000002 | 0.0000004 | 0.0000047 | 0.0125 | 445 |
| EPICHLOROHYDRIN | C | 92.5 | 1.18 | 17 | 0.0000335 | 0.0000098 | 0.086 | 117 |
| EPOXYBUTANE 1,2 | C | 72.11 | 0.826 | 207.912 | 0.000461 | 0.0000103 | 0.1343 | 61 |
| ETHANE | H | 30 | 0.76 | 2970 | 0.0494 | 0.0000167 | 0.5139 | 0 |
| ETHANOL | O | 46.1 | 0.79 | 50 | 0.0000303 | 0.000013 | 0.123 | 0 |
| ETHANOLAMINE(mono-) | N | 61.09 | 1.02 | 0.4 | 0.0000003 | 0.0000114 | 0.107 | 172 |
| ETHOXYETHANOL-2 | O | 90 | 0.9 | 5.4 | 0.0000064 | 0.0000096 | 0.0947 | 135 |
| ETHYL ACRYLATE | O | 100 | 0.92 | 40 | 0.000254 | 0.0000086 | 0.077 | 100 |
| ETHYL CARBAMATE | C | 89.09 | 1.41 | 0.6218955 | 1.170e-08 | 0.0000126 | 0.0796 | 183 |
| ETHYL ETHER | O | 74.12 | 0.71 | 520 | 0.00068 | 0.0000093 | 0.074 | 34.5 |
| ETHYL MORPHOLINE, ethyl diethylene ox | ime |  |  |  |  |  |  |  |
|  | H | 115.18 | 1 | 0.4095041 | 0.0000002 | 0.0000088 | 0.0644 | 208 |
| ETHYL TOLUENE, 4 | H | 120.2 | 0.861 | 3.44306 | 0.0128 | 0.0000078 | 0.0649 | 162 |
| ETHYL VINYL ETHER | H | 72.11 | 0.754 | 573.6588 | 0.00213 | 0.0000098 | 0.1396 | 33 |
| ETHYLACETATE | O | 88.1 | 0.9 | 100 | 0.000128 | 0.0000097 | 0.0732 | 77 |
| ETHYLAMINE | N | 45 | 1.15 | 1057.349 | 0.0000256 | 0.0000168 | 0.2349 | 0 |
| ETHYLBENZENE | A | 106.2 | 0.87 | 10 | 0.0078806 | 0.0000078 | 0.075 | 136.2 |
| ETHYLENE DIAMINE | N | 60.11 | 1.15 | 10.18362 | 0.0000085 | 0.0000141 | 0.152523 | 126 |
| ETHYLENE DIBROMIDE | C | 187.88 | 2.7 | 14 | 0.00065 | 0.0000119 | 0.0217 | 131.6 |
| ETHYLENE GLYCOL | O | 62.08 | 1.11 | 0.126 | 1.800e-09 | 0.0000122 | 0.108 | 0 |
| ETHYLENE GLYCOL DIMETHYL ETHER | H | 90.12 | 0.867 | 83.73 | 0.000035 | 0.0000094 | 0.0961 | 85 |
| ETHYLENE GLYCOL MONOBUTYL ETHE | R |  |  |  |  |  |  |  |
|  | H | 118.18 | 0.903 | 0.339572 | 0.0000005 | 0.0000082 | 0.065 | 171 |
| ETHYLENE GLYCOL MONOBUTYL ETH | ER A | CETATE |  |  |  |  |  |  |
|  | H | 176 | 1 | 3.416916 | 0.0000049 | 0.0000068 | 0.0365 | 208 |
| ETHYLENE GLYCOL MONOETHYL ETH | ER A | CETATE |  |  |  |  |  |  |
|  | H | 148.17 | 1 | 1.746256 | 0.0000018 | 0.0000076 | 0.0458 | 143 |
| ETHYLENE GLYCOL MONOETHYL ETHE | R Ce | llosol |  |  |  |  |  |  |
|  | H | 90.12 | 0.93 | 2.746598 | 0.0000011 | 0.0000098 | 0.0932 | 135 |
| ETHYLENE GLYCOL MONOMETHYL ET | HER |  |  |  |  |  |  |  |
|  | H | 76.1 | 1 | 4.928497 | 0.0000008 | 0.0000112 | 0.114805 | 124.5 |
| ETHYLENE GLYCOL MONOMETHYL ET | HER | ACETATE |  |  |  |  |  |  |
|  | H | 134.14 | 1 | 5.066 | 0.0000022 | 0.000008 | 0.0529 | 124 |
| ETHYLENE GLYCOL MONOPHENYL ET | HER |  |  |  |  |  |  |  |
|  | H | 138.17 | 1.102 | 5.042345 | 6.840e-08 | 0.0000084 | 0.0482 | 237 |
| ETHYLENE GLYCOL MONOPROPYL ET | HER |  |  |  |  |  |  |  |
|  | H | 104.16 | 1 | 3.072762 | 0.0000009 | 0.0000093 | 0.0739 | 133 |
| ETHYLENE OXIDE | O | 44 | 0.87 | 1250 | 0.0002381 | 0.0000145 | 0.104 | 0 |
| ETHYLENE THIOUREA | N | 102.17 | 1.15 | 0.3716955 | 1.520e-10 | 0.0000102 | 0.0715 | 198.222 |
| ETHYLHEXYLACRYLATE,2- | H | 184.28 | 0.88 | 1.271859 | 0.00294 | 0.0000061 | 0.0364 | 184 |
| ETHYLPHENOL,3- | P | 122.17 | 1.18 | 1 | 0.0000001 | 0.0000094 | 0.0553 | 0 |
| ETHYL(2) HEXANOL | O | 130.22 | 0.8344 | 0.36 | 0.0000617 | 0.0000073 | 0.0592 | 184 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FLUORANTHENE | A | 202 | 1.02 | 0.0177 | 0.067 | 0.0000064 | 0.0302 | 250 |
| FORMALDEHYDE | O | 30 | 0.97 | 3500 | 0.0000003 | 0.0000198 | 0.178 | -14 |
| FORMAMIDE | O | 45 | 0.97 | 342.0861 | 0.0000012 | 0.0000151 | 0.2509 | 0 |
| FORMIC ACID | O | 46.03 | 1.22 | 42 | 0.0000007 | 0.0000014 | 0.079 | 100.7 |
| FREON 11, fluorotrichloromethane | C | 137.37 | 1.494 | 795.2637 | 0.0527 | 0.00001 | 0.0426 | 23.7 |
| FREON 12 DICHLORODIFLUOROMETH | ANE |  |  |  |  |  |  |  |
|  | C | 120.92 | 1.41 | 5000 | 0.401 | 0.0000105 | 0.052 | -29.8 |
| FREON 12, dichlorodifluoromethane | C | 120.91 | 1 | 6768.665 | 0.7809416 | 0.0000085 | 0.0603 | -41.001 |
| FUMARIC ACID | O | 116.07 | 0.97 | 0.0760844 | 0.0000017 | 0.0000086 | 0.0646 | 0 |
| FURAN | O | 68.08 | 0.94 | 596 | 0.00534 | 0.0000122 | 0.104 | 31.4 |
| FURFURAL | O | 96.09 | 1.16 | 2 | 0.0000811 | 0.0000104 | 0.0872 | 161.7 |
| Generic Organic material | H | 100 | 1 | 25 | 0.000018 | 0.0000096 | 0.0782 | 125 |
| GLUTARIC ACID | O | 132.13 | 0.97 | 0.0002911 | 2.060e-08 | 0.000008 | 0.0542 | 340 |
| GLYCERIN (GLYCEROL) | O | 92.09 | 1.25 | 0.00016 | 1.300e-08 | 0.0000115 | 0.0798 | 216 |
| GLYOXAL | O | 58.04 | 1.27 | 221.1501 | 0.000011 | 0.0000153 | 0.1544 | 51 |
| GLYPHOSATE | H | 169.07 | 1 | 0.1363822 | 7.800e-09 | 0.000007 | 0.0385 | 186.001 |
| GUTHION | H | 317.34 | 1 | 0.0002913 | 1.680e-09 | 0.0000048 | 0.0171 | 340.001 |
| GYLCIDOL | O | 74.08 | 1.11 | 0.925 | 0.0000009 | 0.0000122 | 0.114272 | 162 |
| HEPTACHLOR | C | 373.35 | 1.57 | 0.0003 | 0.0023 | 0.0000057 | 0.0112 | 339 |
| HEPTANE ISO | H | 100.21 | 0.76 | 66 | 4.35 | 0.0000071 | 0.187 | 0 |
| HEPTANE(-n) | H | 100.02 | 0.68 | 46 | 2.01998 | 0.0000076 | 0.0926 | 0 |
| HEXACHLOROBENZENE | C | 284.8 | 2.04 | 0.0048 | 0.0017001 | 0.0000059 | 0.0542 | 322 |
| HEXACHLOROBUTADIENE | C | 260.8 | 1.67 | 0.15 | 0.0103002 | 0.0000062 | 0.0561 | 215 |
| HEXACHLOROCYCLOHEXANE (GAMMA | ISO | MER) |  |  |  |  |  |  |
|  | C | 290.83 | 1.87 | 0.0000109 | 0.0000078 | 0.0000073 | 0.0142 | 390 |
| HEXACHLOROCYCLOPENTADIENE | C | 272.77 | 1.7 | 0.081 | 10.6 | 0.0000072 | 0.0161 | 239 |
| HEXACHLOROETHANE | C | 237 | 2.09 | 0.65 | 0.0083501 | 0.0000068 | 0.0025 | 186 |
| HEXAFLUOROACETONE | O | 166.02 | 1 | 57353.46 | 162.7182 | 0.0000071 | 0.0394 | -101 |
| HEXAMETHYLENE 1,6 DIISOCYANATE | N | 168.27 | 1.04 | 0.0382011 | 0.0000003 | 0.0000072 | 0.038 | 255 |
| HEXAMETHYLPHOSPHORAMIDE | N | 179.2 | 1.03 | 0.1190317 | 1.280e-13 | 6.9E-6 | 0.0352 | 233 |
| HEXANE(-n) | H | 86.2 | 0.66 | 150 | 0.7680137 | 0.0000078 | 0.2 | 69 |
| HEXANOIC ACID | O | 116.06 | 0.9265 | 0.0763529 | 0.0000011 | 0.0000084 | 0.0659 | 205.7 |
| HEXANOL-1 | O | 102.18 | 0.82 | 0.812 | 0.0000182 | 0.0000075 | 0.059 | 158 |
| HEXEN-2-ONE 5 | O | 98.16 | 0.847 | 10.85701 | 0.00008 | 0.0000088 | 0.0862 | 128 |
| HYDRAZINE | N | 32.06 | 1.0081 | 14.4 | 0.0000007 | 0.000019 | 0.4164 | 113.5 |
| HYDROGEN SULFIDE | C | 34.1 | 1.41 | 15200 | 0.023 | 0.0000161 | 0.176 | -60.2 |
| HYDROQUINONE | O | 110.11 | 1 | 0.0006957 | 1.440e-09 | 0.000009 | 0.06853 | 286 |
| HYDROXYACETIC ACID | O | 76.05 | 0.97 | 189.8651 | 0.00019 | 0.000011 | 0.11638 | 216.001 |
| INDENO(1,2,3-cd)-PYRENE | N | 276.34 | 1.15 | 1.000e-09 | 5.070e-13 | 0.0000057 | 0.019 | 536 |
| ISOBUTYLENE | H | 56.11 | 0.626 | 2250.243 | 0.0366 | 0.0000102 | 0.216458 | -6.9 |
| ISODECANOL | H | 152.2 | 1 | 0.0264044 | 0.0000053 | 0.0000074 | 0.0442 | 212 |
| ISOPHORONE | H | 138.21 | 0.92 | 0.439 | 0.0000066 | 0.0000068 | 0.0623 | 215 |
| LINDANE hexachlorocyclohexane | C | 290.85 | 1.41 | 0.0309093 | 0.0021 | 0.0000062 | 0.0162 | 259 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MALEIC ACID | O | 116.07 | 1.59 | 0.075846 | 1.470e-08 | 0.0000115 | 0.0523 | 260.001 |
| MALEIC ANHYDRIDE | O | 98.1 | 0.93 | 0.0013406 | 0.0000002 | 0.0000111 | 0.095 | 200 |
| METHACRYLIC ACID | O | 86.1 | 1.0153 | 0.1 | 0.0000113 | 0.0000105 | 0.0958 | 163 |
| METHANOL | O | 32 | 0.79 | 114 | 0.0000052 | 0.0000164 | 0.15 | 0 |
| METHOMYL | H | 162.2 | 1 | 0.00005 | 0.0000008 | 0.0000072 | 0.0407 | 144.0001 |
| METHOXYCHLOR | O | 345.65 | 0.97 | 0.0001552 | 0.000259 | 0.0000045 | 0.0156 | 350 |
| METHYL 1-PENTENE 2 | H | 84 | 0.76 | 270.7512 | 10.5 | 0.000009 | 0.113 | 0 |
| METHYL ACETATE | O | 74.1 | 0.934 | 235 | 0.000102 | 0.00001 | 0.104 | 56.9 |
| METHYL ACRYLATE | O | 86.1 | 0.97 | 88 | 0.0000001 | 0.0000102 | 0.0976 | 77 |
| METHYL AMINE | N | 31.06 | 1.15 | 1520 | 0.00538 | 0.000021 | 0.417 | 0 |
| METHYL AZIRIDINE 2 | N | 57.1 | 1.15 | 0 | 0.1933 | 0.0000145 | 0.164502 | 0 |
| METHYL BENZYL ALCOHOL 4 | O | 122.17 | 1.015 | 0.0864688 | 0.0000139 | 0.0000086 | 0.059 | 215 |
| METHYL CHLORIDE | C | 50.5 | 0.95 | 3830 | 0.0088201 | 0.0000065 | 0.126 | -24 |
| METHYL CHOLANTHRENE 3 | A | 268.36 | 1.02 | 0.000759 | 0.000134 | 0.0000054 | 0.0209 | 0 |
| METHYL CYCLOHEXANE | H | 92.2 | 0.76 | 43 | 0.979 | 0.0000085 | 0.0986 | 0 |
| METHYL ETHERdimethyl ether | O | 46.08 | 0.97 | 3980 | 0.00318 | 0.0000149 | 0.242 | -23.6 |
| METHYL ETHYL KETONE, 2 butanone | O | 72.1 | 0.82 | 100 | 0.00013 | 0.0000098 | 0.0808 | 79.6 |
| METHYL FORMATE | O | 60.05 | 0.97 | 500 | 0.13 | 0.0000127 | 0.1635 | 0 |
| METHYL HYDRAZINE | N | 46.09 | 0.866 | 49.6 | 0.0000004 | 0.0000139 | 0.253053 | 87 |
| METHYL IODIDE | M | 141.94 | 1.65 | 400 | 0.00253 | 0.0000104 | 0.039 | 42.4 |
| METHYL ISOBUTYL KETONE | O | 100.2 | 0.8 | 15.7 | 0.0003901 | 0.0000078 | 0.075 | 115.8 |
| METHYL ISOCYANATE | N | 57.06 | 1.15 | 461.743 | 0.0105 | 0.0000145 | 0.1647 | 39.1 |
| METHYL ISOPROPYL KETONE | H | 86.15 | 0.805 | 189.8966 | 0.000458 | 0.0000092 | 0.1057 | 94 |
| METHYL MERCAPTAN | S | 48.1 | 0.999 | 1728.82 | 0.00363 | 0.0000148 | 0.2244 | 1 |
| METHYL METHACRYLATE | O | 100.1 | 0.95 | 39 | 0.0001409 | 0.0000086 | 0.077 | 101 |
| METHYL MORPHOLINE | H | 101.15 | 0.92 | 17.7398 | 0.0000033 | 0.000009 | 0.0798 | 117 |
| METHYL NAPTHALENE(1-) | A | 142.19 | 1.02 | 0.0539 | 0.00071 | 0.0000078 | 0.048 | 0 |
| METHYL NAPTHALENE(2-) | A | 142.19 | 1.02 | 0.06772 | 0.000058 | 0.0000078 | 0.048 | 0 |
| METHYL PARATHION | P | 263.23 | 1.18 | 0.0000098 | 6.789e-08 | 0.0000059 | 0.02 | 0 |
| METHYLENE CHLORIDE, dichloromethan | e |  |  |  |  |  |  |  |
|  | C | 85 | 1.34 | 438 | 0.003 | 0.0000117 | 0.101 | 39.8 |
| METHYLENE DIPHENYL DIISOCYANATE | N | 236 | 1.15 | 0.0006439 | 4.860e-08 | 0.0000062 | 0.0233 | 327.111 |
| METHYLENE DIPHENYLAMINE (MDA) | H | 198 | 1 | 0.000351 | 2.810e-08 | 0.0000064 | 0.0313 | 337 |
| METHYLENEDIANILINE 4,4 | N | 172 | 1.15 | 0.0004037 | 0.0000005 | 0.0000075 | 0.0353 | 305.111 |
| METHYLENE-BIS (2-CHLOROANILINE),4 | ,4'- |  |  |  |  |  |  |  |
|  | N | 267.15 | 1.15 | 0.0000694 | 0.0000003 | 0.0000058 | 0.0199 | 331 |
| METHYLSTYRENE (-4) | A | 118.19 | 1.02 | 1.6188 | 0.00591 | 0.0000088 | 0.0616 | 0 |
| METHYL-TERTIARY-BUTYL ETHER | O | 83.1 | 0.97 | 185.949 | 0.0005551 | 0.0000105 | 0.1024 | 64 |
| MONOMETHYL FORMANIDE | O | 59.07 | 1.011 | 0.7626558 | 9.670e-10 | 0.0000132 | 0.1647 | 184 |
| MORPHOLINE | N | 87.12 | 1 | 10 | 0.0000573 | 0.0000096 | 0.091 | 129 |
| NABAM | H | 256.35 | 1 | 0.0000004 | 2.500e-16 | 0.0000054 | 0.0224 | 416.0001 |
| NAPHTHALENE | A | 128.2 | 1.14 | 0.23 | 0.0004831 | 0.0000075 | 0.059 | 218 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NAPHTHOL,alpha- | O | 144.18 | 0.97 | 0.002204 | 2.540e-08 | 0.0000076 | 0.0482 | 0 |
| NAPHTHOL,beta- | O | 144.17 | 0.97 | 10 | 1.390e-08 | 0.0000076 | 0.0482 | 285 |
| NAPHTHYLAMINE,alpha- | N | 143.19 | 1.15 | 0.0005366 | 5.000e-08 | 0.0000084 | 0.0451 | 300.8 |
| NAPHTHYLAMINE,beta- | N | 143.19 | 1.15 | 0.0003781 | 3.520e-08 | 0.0000084 | 0.0451 | 306.1 |
| NEOPENTYL GLYCOL | O | 104 | 0.97 | 0.0341692 | 1.600e-08 | 0.0000092 | 0.0751 | 208 |
| NITRO m XYLENE, 2 | A | 151.17 | 1.117 | 0.1869559 | 0.000427 | 0.000008 | 0.0425 | 224 |
| NITROANILINE P | N | 138.14 | 1.15 | 0.0015 | 0.000227 | 0.0000086 | 0.0473 | 0 |
| NITROBENZENE | N | 123.1 | 1.2 | 0.3 | 0.0000239 | 0.0000086 | 0.076 | 0 |
| NITROBIPHENYL,4- | B | 199.21 | 1.19 | 0.0002913 | 0.0000073 | 0.000007 | 0.0286 | 340 |
| NITROGLYCERIN | N | 227.09 | 1.6 | 0.0036 | 6.000e-19 | 0.0000078 | 0.0211 | 260 |
| NITROMETHANE | N | 61.05 | 1.15 | 27.8 | 0.0235 | 0.000014 | 0.1491 | 0 |
| NITROPHENOL,2- | N | 139.11 | 1.15 | 0.0013423 | 0.0000001 | 0.0000085 | 0.0469 | 216 |
| NITROPHENOL,4- | N | 139.11 | 1.4 | 0.0001 | 1.314e-09 | 0.0000096 | 0.043 | 279 |
| NITROPROPANE 2 | N | 89.09 | 0.9876 | 101.517 | 0.000119 | 0.0000101 | 0.0923 | 120.3 |
| NITROSODIMETHYLAMINE N | N | 74.08 | 1.15 | 8 | 0.0000008 | 0.0000124 | 0.1126 | 152 |
| NITROSOMORPHOLINE | N | 116.14 | 1.15 | 0.0990759 | 8.540e-08 | 0.00001 | 0.059 | 225 |
| NITROSO-N-METHYLUREA N | N | 103.1 | 1.15 | 0.8041194 | 2.590e-08 | 0.0000102 | 0.0706 | 178 |
| NITROTOLUENE (-p) | N | 137.13 | 1.15 | 1 | 0.000408 | 0.0000086 | 0.0478 | 0 |
| NITROTOLUENE, m | A | 137.13 | 1.063 | 0.1384812 | 0.0000684 | 0.0000082 | 0.0495 | 230 |
| NITROTOLUENE, o | A | 137.14 | 1.163 | 0.1778758 | 0.0000879 | 0.0000087 | 0.0475 | 225 |
| NITROTOLUENE, o | A | 137.13 | 1.163 | 0.1778758 | 0.0000879 | 0.0000087 | 0.0476 | 225 |
| NONANOL, n | H | 144.26 | 0.827 | 0.021735 | 0.0000045 | 0.0000069 | 0.0518 | 215 |
| OCTANE | H | 114.3 | 0.7 | 17 | 3.87 | 0.0000071 | 0.0763 | 125.7 |
| OCTANOL 1 | O | 130.3 | 0.8259 | 0.124 | 0.0000434 | 0.0000073 | 0.0593 | 0 |
| OCTANOL 2 | O | 130.3 | 0.8207 | 0.15808 | 0.0000118 | 0.0000073 | 0.0595 | 0 |
| OCTANOL 3 | O | 130.3 | 0.8216 | 0.09424 | 0.0000071 | 0.0000073 | 0.0595 | 0 |
| OCTANOL 4 | O | 130.3 | 0.8192 | 0.12464 | 0.0000094 | 0.0000073 | 0.0595 | 0 |
| OIL | H | 170 | 0.76 | 0 | 3.5 | 0.0000059 | 0.0433 | 0 |
| OXALIC ACID | O | 90.04 | 1.65 | 0.0006077 | 3.600e-09 | 0.0000137 | 0.0736 | 155 |
| PARALDEHYDE | O | 132.3 | 0.99 | 25.3 | 0.0000367 | 0.000008 | 0.0536 | 125 |
| PARATHION | P | 291.3 | 1.26 | 0.0000378 | 0.0000006 | 0.0000058 | 0.017 | 375 |
| PCB'S (Aroclors) | B | 292 | 1.19 | 0.0041 | 0.000864 | 0.000008 | 0.0175 | 306.111 |
| PENTACHLOROBENZENE | C | 250.34 | 1.61 | 0.0046 | 0.0073 | 0.0000063 | 0.057 | 277 |
| PENTACHLOROETHANE | C | 202.3 | 1.67 | 4.4 | 0.021 | 0.0000073 | 0.066 | 162 |
| PENTACHLORONITROBENZENE | C | 295.36 | 1.41 | 0.0000991 | 0.000385 | 0.0000061 | 0.0159 | 357 |
| PENTACHLOROPHENOL | C | 266.4 | 1.98 | 0.005 | 0.0000882 | 0.0000061 | 0.056 | 310 |
| PENTADIENE 1,2 | H | 67.1 | 0.76 | 367.458 | 0.0119 | 0.0000103 | 0.154 | 0 |
| PENTAERYTHRITOL | H | 136.15 | 0.659 | 0.0098698 | 3.700e-10 | 0.0000062 | 0.0621 | 227 |
| PHENOL | O | 94.1 | 1.07 | 0.341 | 0.0000013 | 0.0000091 | 0.082 | 182 |
| PHENYLCYCLOHEXANONE 4 | O | 175 | 0.97 | 1.4668 | 0.00875 | 0.0000067 | 0.0373 | 0 |
| PHENYLENE DIAMINE(-m) | N | 108.14 | 1.14 | 0.028 | 1.080e-08 | 0.0000099 | 0.0663 | 284 |
| PHENYLENE DIAMINE(-o) | N | 108.14 | 1.15 | 0.008 | 1.080e-08 | 0.0000099 | 0.066 | 258 |
| PHENYLENE DIAMINE(-p) | N | 108.14 | 1.15 | 0.0046 | 1.260e-09 | 0.0000099 | 0.06615 | 267 |
| PHENYLPHENOL P | O | 170.2 | 0.97 | 10 | 0.0032 | 0.0000068 | 0.0387 | 0 |
| PHOSGENE (decomposes) | O | 98.92 | 1 | 1390 | 0.0140401 | 0.0000011 | 0.108 | 8.1 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PHOSPHINE | S | 34 | 1 | 2000 | 0.2270003 | 0.0000182 | 0.381 | -87.78 |
| PHTHALIC ACID | O | 166.14 | 1.59 | 121 | 0.0132 | 0.0000068 | 0.064 | 72.6 |
| PHTHALIC ANHYDRIDE | O | 148.1 | 1.33 | 0.0015 | 0.0000008 | 0.0000086 | 0.071 | 284 |
| PHTHALIMIDE | N | 147.1 | 1.15 | 118 | 0.0114 | 0.0000083 | 0.0435 | 69.5 |
| PINENE(alpha-) | H | 136.2 | 0.86 | 5 | 0.0262 | 0.0000073 | 0.0549 | 156 |
| PIPERAZINE | H | 86.14 | 1 | 3.72 | 0.0000422 | 0.0000104 | 0.091 | 146 |
| PROPANE | H | 44.09 | 0.76 | 760 | 0.022 | 0.0000132 | 0.285 | 0 |
| PROPANE SULTONE,1,3- | H | 122.14 | 1.392 | 0.0011886 | 9.010e-09 | 0.0000103 | 0.0515 | 300 |
| PROPANOIC ACID | O | 74.08 | 0.97 | 8.553405 | 0.0000018 | 0.0000112 | 0.120812 | 141.1 |
| PROPANOL | O | 60.1 | 0.8037 | 20.824 | 0.0000019 | 0.0000114 | 0.176 | 97.2 |
| PROPANOL ISO | O | 60.09 | 0.79 | 42.8 | 0.000015 | 0.0000104 | 0.098 | 82.4 |
| PROPENE | H | 42.08 | 0.61 | 8168.507 | 0.0427 | 0.0000119 | 0.334106 | -47 |
| PROPIOLACTONE b | O | 72.1 | 0.97 | 3.4 | 0.0000001 | 0.0000114 | 0.125 | 162.3 |
| PROPIONALDEHYDE | O | 58.08 | 0.81 | 300 | 0.0000598 | 0.0000114 | 0.102 | 49.5 |
| PROPIONIC ACID | O | 74.09 | 0.97 | 10 | 0.0000487 | 0.0000112 | 0.1208 | 0 |
| PROPORUR (Baygon) | N | 209.24 | 1.15 | 0.0171961 | 5.770e-08 | 0.0000067 | 0.0273 | 255.111 |
| PROPYL ACETATE ISO | O | 102.13 | 0.87 | 73.954 | 0.000317 | 0.0000087 | 0.0807 | 88.2 |
| PROPYL AMINE ISO | N | 59.08 | 0.694 | 460 | 0.000358 | 0.0000105 | 0.192 | 33 |
| PROPYL ETHER ISO | O | 102.18 | 0.97 | 150 | 0.00224 | 0.0000093 | 0.0769 | 68.4 |
| PROPYLENE | H | 42.12 | 0.76 | 7600 | 2.11 | 0.0000136 | 0.305 | 0 |
| PROPYLENE CHLOROHYDRIN | H | 94.54 | 1.103 | 3.072759 | 0.0000024 | 0.0000105 | 0.0811 | 133 |
| PROPYLENE GLYCOL | O | 76.11 | 1.04 | 0.3 | 0.0000015 | 0.0000102 | 0.093 | 188 |
| PROPYLENE OXIDE | O | 58.1 | 0.83 | 525 | 0.0003559 | 0.00001 | 0.104 | 33.9 |
| PROPYLENIMINE 1,22 methyl aziridine | N | 57.09 | 1.15 | 153.257 | 0.0000094 | 0.0000145 | 0.1645 | 66 |
| PROPYL(-n) ACETATE | O | 102.13 | 0.89 | 35 | 0.000294 | 0.0000088 | 0.0799 | 101.6 |
| PROPYL(-n) BENZENE | A | 120.19 | 0.86 | 2.5 | 0.00659 | 0.0000078 | 0.065 | 0 |
| PROPYN-1-OL 2(PROPARLGYL) | O | 56.06 | 0.97 | 11.6 | 0.0000086 | 0.0000133 | 0.181 | 113.6 |
| PYRIDINE | O | 79.1 | 0.98 | 20 | 0.0000236 | 0.0000076 | 0.091 | 115.5 |
| QUINOLINE | A | 129.16 | 1.02 | 0.095 | 0.0000003 | 0.0000083 | 0.0546 | 237.7 |
| QUINONE | N | 108.09 | 1.318 | 172.1972 | 0.000001 | 0.0000107 | 0.0624 | 63.111 |
| RESORCINOL | O | 110.12 | 0.97 | 0.00026 | 1.880e-08 | 0.0000087 | 0.078 | 280 |
| SILVEX | P | 269.51 | 1.18 | 0 | 4420 | 0.0000058 | 0.0194 | 0 |
| SODIUM FORMATE | M | 68.01 | 1.65 | 0.0007599 | 1.700e-09 | 0.0000163 | 0.11052 | 0 |
| STYRENE | A | 104.2 | 0.9 | 7.3 | 0.0026048 | 0.000008 | 0.071 | 145 |
| STYRENE OXIDE | O | 120.15 | 1.054 | 0.798015 | 0.0000893 | 0.0000089 | 0.0594 | 194 |
| SUCCINIC ACID | O | 118.09 | 0.97 | 0.0007615 | 1.740e-09 | 0.0000085 | 0.0631 | 0 |
| TAMARON (METHAMIDIPHOS) | H | 141.12 | 1 | 127.3185 | 0.0000045 | 0.0000078 | 0.0489 | 69.0001 |
| TEREPHTHALIC ACID | A | 166.13 | 1 | 0.0039109 | 1.040e-08 | 0.0000071 | 0.0394 | 296.5 |
| TERPINEOL, ALPHA | H | 154.24 | 1 | 2.071076 | 0.000516 | 0.0000074 | 0.0434 | 140 |
| TETRACHLOROBENZENE(1,2,3,4) | C | 215.9 | 1.41 | 0.019 | 0.0027 | 0.0000074 | 0.0239 | 254 |
| TETRACHLOROBENZENE(1,2,3,5) | C | 215.9 | 1.41 | 0.03 | 0.00426 | 0.0000074 | 0.0239 | 246 |

**TABLE C-1. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, I**

| Compound name | Source code | MWT | Density (g/cc) | VP at 25 °C (mm Hg) | Henry coefficient at 25 °C (atm·m³/mol) | $D_l$ (cm²/s) | $D_v$ (cm²/s) | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TETRACHLOROBENZENE(1,2,4,5) | C | 215.9 | 1.86 | 0.03 | 0.00426 | 0.0000088 | 0.0211 | 246 |
| TETRACHLORODIBENZO-p-DIOXIN(2,3, | 7,8) |  |  |  |  |  |  |  |
|  | C | 321.96 | 1.41 | 0.0000012 | 0.0000398 | 0.0000058 | 0.0143 | 421 |
| TETRACHLOROETHANE(1,1,2,2) | C | 168 | 1.59 | 6.5 | 0.0002495 | 7.9e-6 | 0.071 | 146.2 |
| TETRACHLOROETHENE | C | 165.83 | 1.624 | 19 | 0.0177003 | 0.0000082 | 0.072 | 121.4 |
| TETRACHLOROPHENOL(2,3,4,6) | C | 231.9 | 1.41 | 0.89 | 0.0000045 | 0.0000071 | 0.0217 | 164 |
| TETRACHLOROPHENOL(2,3,5,6) | C | 231.9 | 1.41 | 0.01 | 110.9999 | 0.0000071 | 0.0217 | 0 |
| TETRAETHYL LEAD | M | 323.45 | 1.653 | 0.35 | 0.0809 | 0.0000064 | 0.0132 | 200 |
| TETRAETHYLDITHIOPYROPHOSPHATE | S | 322.34 | 1.26 | 0.0000004 | 7.200e-09 | 0.0000055 | 0.015 | 335 |
| TETRAETHYLENE PENTAMINE | H | 189.31 | 1 | 0.0521293 | 1.500e-13 | 6.5e-6 | 0.0331 | 229. |
| TETRAFLUOROMETHANE | C | 104.46 | 1 | 382429.8 | 60.40877 | 0.0000093 | 0.0736 | -176.0 |
| TETRAHYDROFURAN | O | 72.12 | 0.88 | 72.1 | 0.000049 | 0.0000105 | 0.098 | 67 |
| TETRALIN | H | 132.22 | 1 | 0.40318 | 0.00188 | 0.0000081 | 0.0534 | 0 |
| TETRANITROMETHANE | N | 196.03 | 1.15 | 8 | 0.1933 | 0.000007 | 0.0297 | 126 |
| THIOUREA | N | 76.12 | 1.41 | 145 | 0.00016 | 0.0000138 | 0.107 | 182 |
| THIOUREA,1-(o-CHLOROPHENYL)- | N | 186.66 | 1.15 | 0.000002 | 0.1933 | 0.0000072 | 0.0317 | 323 |
| TOLUENE | A | 92.4 | 0.87 | 30 | 0.0064201 | 0.0000086 | 0.087 | 110.7 |
| TOLUENE DIAMINE(2,4) | N | 122 | 1.11 | 1.589889 | 1.260e-09 | 0.0000091 | 0.0569 | 284 |
| TOLUENE DIISOCYANATE(2,4) | N | 174.16 | 1.2 | 0.08 | 0.0000002 | 0.0000062 | 0.061 | 251 |
| TOLUENEDIAMINE(2,6) | N | 122.17 | 1.15 | 0 | 0.1933 | 0.0000092 | 0.0559 | 0 |
| TOLUENEDIAMINE(3,4) | N | 122.17 | 1.15 | 0.0052068 | 3.280e-09 | 0.0000092 | 0.0559 | 265 |
| TOLUENESULFONYL CHLORIDE | A | 190.65 | 1 | 0.0042605 | 0.0000022 | 0.0000065 | 0.0328 | 295 |
| TOLUIC ACID (para-) | O | 136.16 | 0.97 | 0.00031 | 5.600e-09 | 0.0000078 | 0.052 | 275 |
| TOLUIC ALDEHYDE | O | 120.14 | 1.03 | 0.16 | 0.000253 | 0.0000087 | 0.06 | 204 |
| TOLUIDINE m | A | 107.16 | 0.999 | 0.1877656 | 0.0000016 | 0.0000092 | 0.0711 | 203 |
| TOLUIDINE P | A | 107.17 | 1.046 | 1 | 0.0000191 | 0.0000094 | 0.069758 | 200.6 |
| TOLUIDINE (-0) | A | 107.17 | 0.989 | 0.242 | 0.0000024 | 0.0000091 | 0.0714 | 200.4 |
| TOXAPHENE | H | 414 | 1.11 | 0.3 | 0.00489 | 0.0000043 | 0.0116 | 384 |
| TRIBUTYL PHOSPHOROTRITHIOATE S | SS |  |  |  |  |  |  |  |
|  | O | 314.54 | 0.97 | 0.0007587 | 0.000157 | 0.0000047 | 0.0175 | 470. |
| TRIBUTYL TIN ACETATE | H | 230.4 | 1 | 0.0263411 | 0.00696 | 0.0000058 | 0.0257 | 262. |
| TRIBUTYLPHOSPHATE | O | 266.32 | 0.97 | 127 | 0.007543 | 0.0000052 | 0.0216 | 289 |
| TRICHLOROBENZENE 1,2,3 | C | 181.46 | 1.41 | 0.2169527 | 0.00787 | 0.0000082 | 0.03 | 221 |
| TRICHLOROBENZENE 1,2,4 | C | 181.5 | 1.41 | 0.18 | 0.0019201 | 0.0000082 | 0.03 | 213 |
| TRICHLOROBENZENE 1,3,5 | C | 181.5 | 1.41 | 0.23 | 0.0209 | 0.0000082 | 0.03 | 208.5 |
| TRICHLOROETHANE 1,1,1 methyl chlorof | orm |  |  |  |  |  |  |  |
|  | C | 133.4 | 1.33 | 123 | 0.0174002 | 0.0000088 | 0.078 | 75 |
| TRICHLOROETHANE 1,1,2 | C | 133.4 | 1.3 | 25 | 0.0008239 | 0.0000088 | 0.078 | 74 |
| TRICHLOROETHYLENE | C | 131.4 | 1.4 | 75 | 0.0102002 | 0.0000091 | 0.079 | 87 |
| TRICHLOROFLUOROMETHANE | C | 137.37 | 1.49 | 796 | 0.0583 | 0.0000097 | 0.087 | 23.8 |
| TRICHLOROPHENOL 2,4,5 | P | 197.45 | 1.18 | 0.0399045 | 0.0000087 | 0.000007 | 0.0291 | 249 |
| TRICHLOROPHENOL 2,4,6 | O | 197.46 | 1 | 0.0073 | 0.0000177 | 0.0000064 | 0.0314 | 244.5 |
| TRICHLOROPROPANE 1,1,1 | C | 147.43 | 1.41 | 3.1 | 0.029 | 0.0000079 | 0.071 | 107 |
| TABLE C-1. COMPOUND PROPERTIES | FOR | ORGANIC | COMPOU | NDS, I |  |  |  |  |

COMPOUND NAME MWT DENS. VP@25C HL@25C Dl Dv Bpt g/cc mmHg atm-m3/mol cm2/s cm2/s deg. C

TRICHLOROPROPANE(1,1,2) C 147.43 1.41 6.64 0.029 0.0000093 0.0396 140 TRICHLOROPROPANE(1,2,2) C 147.38 1.41 1.37 0.029 0.0000093 0.0397 124 TRICHLOROPROPANE(1,2,3) C 147.4 1.41 3 0.028 0.0000079 0.071 156 TRICHLORO-1,2,2-TRIFLUOROETHANE,1,1,2- C 187.38 1.41 270 0.3915875 0.0000081 0.0288 47.7 TRIETHANOLAMINE N 149.19 1.15 0.01 1.450e-10 0.0000082 0.0427 335.4 TRIETHYLAMINE N 101.22 0.7326 400 0.000125 0.0000079 0.0881 89.6 TRIETHYLENE GLYCOL DIMETHYL ETHER H 178.17 0.986 0.277505 4.680e-08 0.0000067 0.0361 216 TRIFLUOROETHANE(1,1,1) C 84 1.41 9240 84 0.000013 0.0866 -47.3 TRIFLURALIN N 335.29 1.15 0.0014133 0.00016 0.000005 0.0149 314 TRIISOBUTYLENE H 170.32 1 0.4095041 0.0917 0.000007 0.0381 208 TRIISOPROPYLAMINE H 185.34 1 0.216942 0.00343 0.0000066 0.0341 221.001 TRIMETHYL BENZENE, 123 A 120.2 0.89 1.920766 0.0112 0.000008 0.064 175 TRIMETHYLBENZENE (1,3,5) A 120.2 1.02 2.4 0.147 0.0000087 0.0602 0 TRIMETHYLPENTANE 2,2,4 H 114.22 0.76 40.6 3.338133 0.0000075 0.0733 99.2 TRINITROTOLUENE(2,4,6) N 227.1 1.15 0.046 0.0000137 0.0000064 0.0245 0 TRIPROPYLENE GLYCOL H 160.26 1 0.0047115 9.530e-08 0.0000072 0.0413 238 UREA N 60.06 1.34 6.69 0.000264 0.0000137 0.122 133 URETHANE N 89.09 1.15 10 0.0000586 0.0000106 0.0866 -40.3 VINYL ACETATE O 86.09 0.93 115 0.0005078 0.0000092 0.085 73 VINYL ACETYLENE H 52.08 1 14664.62 0.0962 0.0000141 0.1992 -66 VINYL BROMIDE C 106.96 1.517 969.1209 0.00674 0.0000118 0.0598 18 VINYL CHLORIDE C 62.5 0.91 2660 0.0264963 0.0000123 0.106 -13.9 VINYLIDENE CHLORIDE see 1,1dichloroethen C 96.97 1.213 630 0.0259005 0.0000104 0.09 31.9 WARFARIN P 308.33 1.18 0.00001 4420 0.0000054 0.0163 356 XYLENE A 106.2 1.02 8.5 0.00525 0.0000093 0.0714 140 XYLENE(-m) A 106.16 0.86 8 0.0074341 0.0000078 0.07 139 XYLENE(-o) A 106.2 0.88 7 0.004878 0.00001 0.087 144.4 XYLENE(-p) A 106.16 0.86 9.5 0.0074402 0.0000084 0.0769 138.4 XYLENOL(3,4) O 122.17 0.97 0.019 3.940e-08 0.0000083 0.0602 225 XYLIDINEdimethylaniline A 121.18 0.98 0.0819225 0.0000028 0.0000084 0.0606 218

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2,4 D | 6.908157 | 1746.881 | 193.6385 | 3.228066 | 10.76 | 2.275134 | 0 |
| 2,4,5 T | 16.13832 | 7280.503 | 273.16 | 2.854958 | 10.76 | 1.64144 | 0 |
| 50% PEG | 0 | 0 | 0 | -4.232786 | 15.3 | 0.00332 | 0 |
| ACENAPHTHENE | 7.728 | 2534.234 | 245.576 | 3.92 | 31.1 | 4.16815 | 0 |
| ACENAPHTHYLENE | 7.72819 | 2534.234 | 245.576 | 4.07 | 31.1 | 2.7 | 0 |
| ACETAL | 6.849664 | 1279.732 | 219.7466 | 2.287809 | 15.3 | 0.999325 | 0 |
| ACETALDEHYDE | 8.005 | 1600.017 | 291.809 | 0.43 | 82.42 | 0.1966685 | 0 |
| ACETALDOL | 8.206501 | 2072.293 | 204.1096 | 0.1735975 | 15.3 | 0.1571452 | 0 |
| ACETAMIDE | 7.156695 | 1300.449 | 224.0406 | -0.775268 | 9.7 | 0.0685 | 0 |
| ACETIC ACID | 7.387 | 1533.313 | 222.309 | -0.31 | 14 | 0.98 | 0 |
| ACETONE | 7.117 | 1210.595 | 229.664 | -0.24 | 1.3 | 1.15 | 0 |
| ACETONITRILE | 7.119 | 1314.4 | 230 | -0.34 | 9.7 | 0.1002612 | 0 |
| ACETOPHENONE | 7.385889 | 1891.5 | 217.885 | 1.58 | 17.56 | 0.5379447 | 0 |
| ACETYL CHLORIDE | 6.948 | 1115.954 | 223.554 | -0.308331 | 10.76 | 0.1030783 | 0 |
| ACETYLAMINOFLUORENE,2- | 7.25633 | 2110.188 | 182.2596 | 3.482134 | 31.1 | 2.841536 | 0 |
| ACETYLMETHYLPHTHALATE 4 | 0 | 0 | 0 | 2.224537 | 31.1 | 0.9455041 | 0 |
| ACETYL-2-THIOUREA,1- | 0 | 0 | 0 | -0.643182 | 9.7 | 0.0768 | 0 |
| ACIFLUORFEN | 6.934575 | 1974.716 | 181.1196 | 5.0533 | 15.3 | 11.2357 | 0 |
| ACROLEIN | 7.212867 | 1297.327 | 246.6905 | -0.09 | 7.8 | 0.36 | 0 |
| ACRYLAMIDE | 11.29315 | 3939.877 | 273.16 | 0.8008422 | 9.7 | 0.2720544 | 0 |
| ACRYLIC ACID | 5.652 | 648.629 | 154.683 | 0.31 | 17.56 | 0.1770657 | 0 |
| ACRYLONITRILE | 7.11 | 1335.674 | 238.207 | -0.92 | 18 | 0.75 | 0 |
| ADENINE | 7.221354 | 1812.02 | 197.4596 | -0.16 | 9.7 | 0.1173636 | 0 |
| ADIPONITRILE | 7.213714 | 2072.084 | 183.2096 | 1.675912 | 15.3 | 0.5850384 | 0 |
| ALDICARB | 6.927094 | 1908.791 | 184.7296 | 2.174818 | 15.3 | 0.9052528 | 0 |
| ALDRIN | 9.357671 | 4347.02 | 273.16 | 5.669268 | 15.3 | 19.26059 | 0 |
| ALLYL ALCOHOL | 9.148151 | 2319.925 | 273.16 | 0.17 | 17.56 | 0.1566514 | 0 |
| ALLYL CHLORIDE | 7.576274 | 1493.914 | 273.16 | 0.95454 | 10.76 | 0.3112157 | 0 |
| ALLYL ETHER, diallyl ether | 6.845911 | 1250.578 | 221.3996 | 2.51897 | 15.3 | 1.223344 | 0 |
| ALPHA METHYL STYRENE | 6.92366 | 1486.88 | 202.4 | 3.463532 | 31.1 | 2.795661 | 0 |
| AMETRYN | 7.225121 | 1843.155 | 195.8636 | 1.204255 | 15.3 | 0.3872162 | 0 |
| AMINOBIPHENYL,4- | 7.500307 | 2235.337 | 181.8796 | 3.605957 | 9.7 | 3.166695 | 0 |
| AMINOPHENOL(-o) | 9.228947 | 2838.639 | 273.16 | 0.5815316 | 9.7 | 0.2245521 | 0 |
| AMINOPHENOL(-p) | -3.357 | 699.157 | -331.343 | 0.5815316 | 9.7 | 0.2245521 | 0 |
| AMINOPYRIDINE,4- | 9.589092 | 3663.803 | 273.16 | 0.28 | 9.7 | 0.1724783 | 0 |
| AMYL ACETATE(-n) | 8.06791 | 2186.68 | 273.16 | 1.708488 | 17.56 | 0.6019543 | 0 |
| ANILINE | 6.9502 | 1467.242 | 177.115 | 0.9 | 7.1 | 21 | 0 |
| ANISIDINE,o- | 7.464861 | 1932.244 | 196.5096 | 1.605756 | 15.3 | 0.5502056 | 0 |
| ANTHRACENE | 8.91 | 3761 | 273.16 | 4.45 | 31.1 | 2.2 | 0 |
| ANTHRAQUINONE | 7.289244 | 2411.734 | 167.0596 | 3.729464 | 17.56 | 3.528086 | 0 |
| AZIRIDINE ethylene imine | 9.389235 | 2142.318 | 273.16 | 0.1757197 | 15.3 | 0.1574373 | 0 |
| BENZAL CHLORIDE | 9.49223 | 3174.547 | 273.16 | 2.152145 | 10.76 | 0.8874708 | 0 |
| BENZALDEHYDE | 8.461938 | 2523.011 | 273.16 | 1.48 | 17.56 | 0.4928757 | 0 |
| BENZENE | 6.905 | 1211.033 | 220.79 | 2.15 | 19 | 1.4 | 0 |
| BENZIDINE | 7.5424 | 2625.8 | 163.256 | 1.81 | 31.1 | 0.6578671 | 0 |
| BENZOFURAN 2,3 | 6.88042 | 1520.652 | 206.1996 | 2.625319 | 15.3 | 1.342646 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BENZOIC ACID | 9.033 | 3333.3 | 273 | 1.86 | 17.56 | 0.6872873 | 0 |
| BENZONITRILE | 6.74631 | 1436.72 | 181 | 2.046477 | 9.7 | 0.8090959 | 0 |
| BENZOPHENONE | 7.34966 | 2331.4 | 185 | 4.525765 | 17.56 | 7.08167 | 0 |
| BENZOTRICHLORIDE | 8.326414 | 2691.007 | 273.16 | 2.92 | 10.76 | 1.737565 | 0 |
| BENZOYL CHLORIDE | 7.9245 | 2372.1 | 273.16 | 1.959114 | 10.76 | 0.7495522 | 0 |
| BENZO(A)ANTHRACENE | 6.9824 | 2426.6 | 156.6 | 5.61 | 31.1 | 18.28721 | 0 |
| BENZO(A)PYRENE | 9.245506 | 3724.363 | 273.16 | 5.98 | 31.1 | 25.27833 | 0 |
| BENZO(B)FLUORANTHENE | 6.809279 | 952.6317 | 238.4996 | 6.843004 | 31.1 | 53.78881 | 0 |
| BENZO(k)FLUORANTHENE | 11.10133 | 6191.376 | 273.16 | 6.84 | 31.1 | 53.64763 | 0 |
| BENZYL ALCOHOL | 7.19817 | 1632.593 | 172.79 | 1.675986 | 17.56 | 0.5850764 | 0 |
| BENZYL CHLORIDE | 7.53029 | 1923.019 | 234.3478 | 2.3 | 17.75 | 1.010042 | 0 |
| BIPHENYL | 7.6317 | 2167.862 | 207.61 | 4.266275 | 19 | 5.643243 | 0 |
| BISPHENOL(A) | 8.64308 | 2910.876 | 273.16 | 4.651325 | 17.56 | 7.904033 | 0 |
| BIS(1,1,2,2-TETRACHLOROPROPYL) ETHER | 7.812044 | 1452.055 | 273.16 | 4.322158 | 10.76 | 5.926039 | 0 |
| BIS(2-CHLOROETHYL)ETHER | 8.210002 | 2404.325 | 273.16 | 1.58 | 10.76 | 0.5379447 | 0 |
| BIS(2-ETHYLHEXYL)PHTHALATE | 10.83704 | 5228.522 | 273.16 | 5.3 | 0.77 | 0.35 | 0 |
| BIS(CHLOROMETHYL)ETHER | 8.178545 | 1998.099 | 273.16 | -0.38 | 10.76 | 0.0968 | 0 |
| BROMACIL | 6.907701 | 1743.059 | 193.8496 | 8.145402 | 15.3 | 168.115 | 0 |
| BROMOBENZENE | 6.86064 | 1438.817 | 205.441 | 3.229374 | 10.76 | 2.277738 | 0 |
| BROMOCHLOROMETHANE | 6.49606 | 942.267 | 192.587 | 0.9726127 | 10.76 | 0.3161761 | 0 |
| BROMODICHLOROMETHANE | 7.9655 | 1846.561 | 273.16 | 1.88 | 10.76 | 0.6994205 | 0 |
| BROMOFORM | 7.988101 | 2158.654 | 273.16 | 2.3 | 10.76 | 1.010042 | 0 |
| BROMOMETHANE | 7.566313 | 1301.449 | 273.16 | 1.1 | 10.76 | 0.3534569 | 0 |
| BROMOTOLUENE 4 | 7.00762 | 1612.35 | 206.36 | 3.536277 | 10.76 | 2.979392 | 0 |
| BROMOXYNIL | 7.531281 | 2171.211 | 185.8696 | 1.989251 | 15.3 | 0.7695807 | 0 |
| BUTADIENE-(1,3) | 7.216854 | 1144.753 | 269.0367 | 1.871113 | 15.3 | 0.6940029 | 0 |
| BUTANE | 3.18243 | 0 | 0 | 1.859488 | 15.3 | 0.6869795 | 0 |
| BUTANEDINITRILE | 8.860728 | 3218.161 | 273.16 | 0.35 | 9.7 | 0.1833727 | 0 |
| BUTANOL ISO | 7.32705 | 1248.48 | 172.92 | 0.75 | 7.8 | 0.11 | 0 |
| BUTANOL(S) | 7.4768 | 1362.39 | 178.77 | 0.75 | 7.8 | 0.11 | 0 |
| BUTANOL-1 | 7.4768 | 1362.39 | 178.77 | 0.83 | 7.8 | 0.11 | 0 |
| BUTENE | 6.805603 | 918.4548 | 240.4889 | 1.865313 | 15.3 | 0.6904899 | 0 |
| BUTYL ACETATE(-n) | 7.127 | 1430.418 | 210.745 | 1.79263 | 17.56 | 0.6479443 | 0 |
| BUTYL ACRYLATE | 8.141759 | 2199.925 | 273.16 | 2.105592 | 17.56 | 0.8520479 | 0 |
| BUTYL BENZENE | 6.98317 | 1577.965 | 201.378 | 4.028965 | 31.1 | 4.585114 | 0 |
| BUTYL CARBITOL | 7.74114 | 2056.904 | 195.655 | 2.202231 | 15.3 | 0.9272288 | 0 |
| BUTYL CELLOSOLVE | 6.956 | 1399.903 | 172.154 | 1.554456 | 15.3 | 0.5260546 | 0 |
| BUTYLAMINE | 8.649454 | 2025.139 | 273.16 | 0.88 | 9.7 | 0.2915654 | 0 |
| BUTYLENE GLYCOL-(1,3) | 9.583491 | 3221.718 | 273.16 | -0.04555 | 17.56 | 0.1297253 | 0 |
| BUTYLISOBUTYRATE | 6.84419 | 1237.194 | 222.1596 | 2.53453 | 15.3 | 1.240113 | 0 |
| BUTYRALDEHYDE | 6.358544 | 913.59 | 185.48 | 1.125761 | 17.56 | 0.3615145 | 0 |
| BUTYRALDEHYDE ISO | 7.983729 | 1715.402 | 273.16 | 1.126484 | 17.56 | 0.3617431 | 0 |
| BUTYRIC ACID | 8.064204 | 2263.387 | 273.16 | 0.7236805 | 17.56 | 0.2542928 | 0 |
| c10 linear | 6.88042 | 1520.652 | 206.1996 | 4.463722 | 15.3 | 6.707476 | 0 |
| CAPROLACTAM | 7.243459 | 1997.954 | 187.9596 | 0.8215773 | 9.7 | 0.2770353 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CAPTAN | 10.25674 | 4316.929 | 273.16 | 2.92452 | 15.3 | 1.74445 | 0 |
| CARBARYL sevin | 11.59653 | 4768.904 | 273.16 | 2.36 | 9.7 | 1.064485 | 0 |
| CARBENDAZIM | 6.897335 | 1657.229 | 198.5996 | 3.384036 | 15.3 | 2.607808 | 0 |
| CARBON DISULFIDE | 6.942 | 1169.11 | 241.59 | 2.16 | 15.3 | 0.8935917 | 0 |
| CARBON TETRACHLORIDE | 6.9339 | 1242.43 | 230 | 2.72 | 1.5 | 1.5 | 0 |
| CARBONYL SULFIDE | 7.117189 | 968.5864 | 241.7505 | -0.275866 | 15.3 | 0.1060484 | 0 |
| CATECHOL | 7.514789 | 2030.245 | 192.6146 | 0.94 | 31.1 | 0.3072813 | 0 |
| CHLORACETOPHENONE,2- | 8.6451 | 2981.1 | 273.16 | 2.594686 | 15.3 | 1.307137 | 0 |
| CHLORAL | 7.734462 | 1799.546 | 273.16 | 1.490009 | 15.3 | 0.4972112 | 0 |
| CHLORAMBEN | 7.427135 | 1629.082 | 211.3296 | 1.593383 | 10.76 | 0.5442809 | 0 |
| CHLORAMBUCIL | 0 | 0 | 0 | 3.274369 | 10.76 | 2.3692 | 0 |
| CHLORDANE | 9.300818 | 4263.922 | 273.16 | 2.78 | 15.3 | 1.537236 | 0 |
| CHLORNAPHAZINE | 0 | 0 | 0 | 3.950025 | 10.76 | 4.279104 | 0 |
| CHLORO 2 BUTENE,1 trans | 6.841615 | 1217.14 | 223.2996 | 1.349343 | 15.3 | 0.43963 | 0 |
| CHLOROACETALDEHYDE | 8.360256 | 1962.524 | 273.16 | -0.219135 | 10.76 | 0.1114454 | 0 |
| CHLOROACETIC ACID | 7.55016 | 1723.365 | 179.98 | -0.621223 | 10.76 | 0.0783 | 0 |
| CHLOROALLYL ALCOHOL 2 | 9.545546 | 2793.597 | 273.16 | 0.3672189 | 10.76 | 0.1861564 | 0 |
| CHLOROANILINE(2) | 7.56265 | 1998.6 | 220 | 0 | 0.27 | 0.86 | 0 |
| CHLOROANILINE(3) | 7.55939 | 2073.75 | 215 | 0 | 0.27 | 0.86 | 0 |
| CHLOROANILINE,p- | 9.386585 | 3286.465 | 273.16 | 1.83 | 0.27 | 0.86 | 0 |
| CHLOROAZOBENZENE | -1.120589 | 0 | 0 | 5.026951 | 10.76 | 10.97962 | 0 |
| CHLOROBENZENE | 6.978 | 1431.05 | 217.55 | 2.5 | 0.39 | 10 | 0 |
| CHLOROBENZILATE | 9.669569 | 4569.931 | 273.16 | 6.169221 | 10.76 | 29.82998 | 0 |
| CHLOROBENZOPHENONE (PARA) | 11.15672 | 4991.71 | 273.16 | 4.209192 | 10.76 | 5.368304 | 0 |
| CHLOROBENZOTRIFLUORIDE, P | 6.839732 | 1202.451 | 224.1356 | 2.560925 | 15.3 | 1.269087 | 0 |
| CHLOROBENZYL ALCOHOL -(m) | 8.235456 | 2309.119 | 194.2296 | 2.436677 | 10.76 | 1.138353 | 0 |
| CHLOROBENZYLATE | 8.326468 | 3133.646 | 160.4096 | 5.37252 | 17.56 | 14.8561 | 0 |
| CHLOROBUTADIENE,1 | 6.8348 | 1163.8 | 226.3396 | 2.454152 | 15.3 | 1.155892 | 0 |
| CHLOROETHANE (ethyl chloride) | 6.986 | 1030.01 | 238.61 | 1.43 | 10.76 | 0.472 | 0 |
| CHLOROETHYLENE | 6.89117 | 905.01 | 239.48 | 0.6267082 | 10.76 | 0.2336062 | 0 |
| CHLOROHYDRIN, a 3 CHLORO 1,2 PROPANED | IOL |  |  |  |  |  |  |
|  | 8.222207 | 2199.559 | 198.7896 | -0.956336 | 15.3 | 0.0584 | 0 |
| CHLOROMETHYL METHYL ETHER | 6.831054 | 1134.219 | 228.0306 | -0.21 | 10.76 | 0.1123397 | 0 |
| CHLORONAPHTHALENE,2- | 8.657456 | 3056.778 | 273.16 | 4.12 | 10.76 | 4.965281 | 0 |
| CHLORONITROBENZENE(-o) | 8.376652 | 2831.246 | 273.16 | 2.603606 | 10.76 | 1.317378 | 0 |
| CHLORONITROBENZENE, p | 6.906466 | 1732.741 | 194.4196 | 2.603606 | 15.3 | 1.317378 | 0 |
| CHLOROPHENOL-2 | 6.877 | 1471.61 | 193.17 | 2.15 | 15 | 0.8858069 | 0 |
| CHLOROPHENOL-3 | 7.900331 | 2445.317 | 273.16 | 1.403233 | 10.76 | 0.4608566 | 0 |
| CHLOROPHENOL-4 | 8.510922 | 2759.663 | 273.16 | 2.480466 | 6.5 | 1.182815 | 0 |
| CHLOROPRENE | 6.161 | 783.45 | 179.7 | 0.57 | 10.76 | 0.2222978 | 0 |
| CHLOROPROPANE-1 | 6.92648 | 1110.19 | 227.94 | 0.9487147 | 10.76 | 0.3096333 | 0 |
| CHLOROPROPANE-2 | 7.771 | 1582 | 288 | 1.048029 | 10.76 | 0.3377439 | 0 |
| CHLOROPROPENE 3 | 5.29716 | 418.375 | 128.168 | 0.9545268 | 10.76 | 0.311212 | 0 |
| CHLOROPROPIONITRILE,3- | 7.32973 | 1732.55 | 211.79 | 0.422814 | 10.76 | 0.1954358 | 0 |
| CHLOROPROPYLENE-2 | 0 | 0 | 0 | 1.985027 | 10.76 | 0.7667412 | 0 |
| CHLOROTOLUENE-4 | 8.177249 | 2304.805 | 273.16 | 3.536277 | 10.76 | 2.979392 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CHRYSENE | 10.68596 | 5940.981 | 273.16 | 5.61 | 31.1 | 1.4 | 0 |
| CRESOL | 8.850432 | 2794.746 | 273.16 | 0 | 23 | 17 | 0 |
| CRESOL(-m) | 7.508 | 1856.36 | 199.07 | 0.97 | 23.21 | 17 | 0 |
| CRESOL(-o) | 7.426974 | 1744.32 | 194.444 | 1.98 | 22.78 | 17 | 0 |
| CRESOL(-p) | 7.035 | 1511.08 | 161.85 | 1.94 | 23.21 | 17 | 0 |
| CROTONALDEHYDE | 8.536501 | 2104.827 | 273.16 | 1.092311 | 17.56 | 0.3510868 | 0 |
| CUMENE HYDROPEROXIDE | 8.191144 | 1950.172 | 209.2396 | 2.308645 | 15.3 | 1.017711 | 0 |
| CUMENE (isopropylbenzene) | 6.963 | 1460.793 | 207.78 | 3.497709 | 31.1 | 2.880526 | 0 |
| CYANOGEN | 3.59986 | 0 | 0 | 0.8077466 | 9.7 | 0.2737029 | 0 |
| CYCLOHEXANE | 6.841 | 1201.53 | 222.65 | 2.529003 | 15.3 | 1.234131 | 0 |
| CYCLOHEXANOL | 6.255 | 912.87 | 109.13 | 1.576838 | 17.56 | 0.5364586 | 0 |
| CYCLOHEXANONE | 7.84918 | 2137.192 | 273.16 | 0.81 | 11.49 | 0.2742431 | 0 |
| CYCLOHEXYLAMINE | 6.68954 | 1229.42 | 188.8 | 1.997921 | 9.7 | 0.7754406 | 0 |
| CYCLOPENTADIENE | 6.823 | 1071 | 271.6 | 2.028058 | 15.3 | 0.7961605 | 0 |
| CYMENE,para | 6.881701 | 1530.862 | 205.6296 | 4.158295 | 15.3 | 5.134476 | 0 |
| DAZOMET | 6.898588 | 1667.51 | 198.0296 | 3.518476 | 15.3 | 2.933347 | 0 |
| DDE,p,p'- | 10.32563 | 4625.263 | 273.16 | 5.69 | 10.76 | 19.61316 | 0 |
| DDT | 15.19374 | 6564.769 | 273.16 | 6.19 | 15.3 | 30.37728 | 0 |
| DIAZINON | 7.284863 | 2370.844 | 169.1116 | 3.821204 | 15.3 | 3.822968 | 0 |
| DIAZOMETHANE | 6.800292 | 864.7323 | 243.6296 | -0.124468 | 9.7 | 0.1210698 | 0 |
| DIBENZOFURANS | 6.927094 | 1908.791 | 184.7296 | 5.695732 | 31.1 | 19.71178 | 0 |
| DIBENZOPYRENE 1,2,7,8 | 0 | 0 | 0 | 8.199224 | 31.1 | 176.2214 | 0 |
| DIBROMOCHLOROMETHANE | 7.288803 | 1733.934 | 273.16 | 2.09 | 10.76 | 0.035 | 0 |
| DIBROMOETHANE-1,2 | 6.72148 | 1280.82 | 201.75 | 1.137044 | 10.76 | 0.3651012 | 0 |
| DIBROMOMETHANE | 1.68123 | 0 | 0 | 0.6958743 | 10.76 | 0.2481805 | 0 |
| DIBROMO-3-CHLOROPROPANE,1,2 | 7.886061 | 2348.271 | 273.16 | 0.2066454 | 10.76 | 0.1617557 | 0 |
| DIBROMO-4-HYDROXYBENZONITRILE, 3,5 | 7.514083 | 2024.306 | 192.8996 | 2.294361 | 15.3 | 1.005071 | 0 |
| DIBUTYLPHTHALATE | 9.386544 | 3955.114 | 273.16 | 5.2 | 0.4 | 1 | 0 |
| DICHLORO 2-PROPANOL 1,3 | 9.783355 | 3086.549 | 273.16 | -0.480189 | 10.76 | 0.0886872 | 0 |
| DICHLORO PROPANOL 2,3 | 6.746815 | 1759.657 | 273.16 | -0.269502 | 10.76 | 0.1066405 | 0 |
| DICHLOROANILINE 2,3 | 7.48674 | 2116.834 | 187.5796 | 3.024556 | 15.3 | 1.904024 | 0 |
| DICHLOROANILINE(2,3) | 7.47752 | 2038.121 | 191.3796 | 3.024556 | 15.3 | 1.904024 | 0 |
| DICHLOROBENZENE(1,2) (-o) | 6.882553 | 1537.672 | 205.2496 | 3.38 | 2.5 | 0.58 | 0 |
| DICHLOROBENZENE(1,4) (-p) | 7.199 | 1690.291 | 218.09 | 3.39 | 6.4 | 2.3 | 0 |
| DICHLOROBENZIDINE,3,3'- | 7.493614 | 2176.46 | 184.7085 | 3.51 | 10.76 | 2.911671 | 0 |
| DICHLOROBENZONITRILE,2,6- | 10.40392 | 4086.263 | 273.16 | 3.75325 | 15.3 | 3.602285 | 0 |
| DICHLOROBENZOPHENONE P,P | 10.5374 | 4794.257 | 273.16 | 6.046987 | 10.76 | 26.80424 | 0 |
| DICHLOROETHANE(1,1) ethylidenedichloride | 6.992756 | 1176.864 | 228.838 | 1.79 | 10.76 | 2.3 | 0 |
| DICHLOROETHANE(1,2) | 7.068385 | 1292.54 | 225 | 1.45 | 2.1 | 0.98 | 0 |
| DICHLOROETHENE 1,2 trans | 6.9651 | 1141.9 | 231.9 | 1.48 | 10.76 | 0.4928757 | 0 |
| DICHLOROETHENE(1,1) vinylidene chloride | 6.9722 | 1099.4 | 237.2 | 0 | 10.76 | 0.9 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DICHLOROETHYL ETHER | 7.6924 | 1990.8 | 235.347 | 0.685801 | 10.76 | 0.2460026 | 0 |
| DICHLOROETHYLENE(1,2) cis | 7.0223 | 1205.4 | 230.6 | 2.202489 | 10.76 | 0.9274379 | 0 |
| DICHLOROMONOFLUOROMETHANE | 7.590301 | 1328.834 | 273.16 | 1.83253 | 10.76 | 0.6709645 | 0 |
| DICHLOROPHENOL | 7.466021 | 1635.588 | 211.7096 | 3.241122 | 15.3 | 2.301272 | 0 |
| DICHLOROPHENOL 2,5 | 7.498359 | 1893.996 | 199.1696 | 3.241122 | 15.3 | 2.301272 | 0 |
| DICHLOROPHENOL(2,4) | 7.497876 | 1890.059 | 199.3596 | 2.75 | 25 | 3.3 | 0 |
| DICHLOROPHENOL(2,6) | 6.899838 | 1677.797 | 197.4596 | 3.241122 | 10.76 | 2.301272 | 0 |
| DICHLOROPHENOXYACETIC ACID(2,4) | 8.500344 | 1800.279 | 273.16 | 2.792008 | 10.76 | 1.553473 | 0 |
| DICHLOROPROPANE 1,2 | 6.98 | 1380.1 | 222.8 | 2.28 | 17 | 1.4 | 0 |
| DICHLOROPROPENE(1,3) | 6.80731 | 1327.64 | 230.1337 | 1.98 | 10.76 | 0.7633762 | 0 |
| DICHLOROPROPYLENE,1,2- (cis) | 6.845289 | 1245.558 | 221.6846 | 2.735832 | 10.76 | 1.478961 | 0 |
| DICHLOROPROPYLENE,1,2-(trans) | 6.838623 | 1193.779 | 224.6296 | 2.568767 | 10.76 | 1.277825 | 0 |
| DICHLORO-2-BUTENE 1,2 | 0 | 0 | 0 | 0.8726078 | 10.76 | 0.2896856 | 0 |
| DICHLORO-2-BUTENE(1,4) | 8.312499 | 2341.934 | 273.16 | 0.8726078 | 10.76 | 0.2896856 | 0 |
| DICHLORO-2-BUTENE, 1,4 | 6.858446 | 1347.971 | 215.8896 | 0.8726076 | 15.3 | 0.2896855 | 0 |
| DICHLORVOS | 9.964257 | 3543.651 | 273.16 | 0.9334952 | 31.1 | 0.3055373 | 0 |
| DIELDRIN | -6.744684 | 0 | 0 | 6.906134 | 15.3 | 56.84358 | 0 |
| DIETHANOLAMINE | 8.252672 | 2454.928 | 188.1876 | -0.66325 | 9.7 | 0.0755 | 0 |
| DIETHYL AMINE | 5.8016 | 583.3 | 144.1 | 1.242518 | 9.7 | 0.4003997 | 0 |
| DIETHYL ETHER | 6.92032 | 1064.07 | 228.8 | 1.639246 | 17.56 | 0.5665672 | 0 |
| DIETHYL SULFATE | 7.838081 | 2173.876 | 230.36 | -0.29 | 15.3 | 0.1048994 | 0 |
| DIETHYL (N,N) ANILINE | 7.466 | 1993.57 | 218.5 | 3.562567 | 9.7 | 3.048722 | 0 |
| DIETHYLBENZENE P | 6.9982 | 1588.31 | 201.97 | 4.158206 | 31.1 | 5.134077 | 0 |
| DIETHYLENE GLYCOL DIETHYL ETHER | 7.86919 | 2094.43 | 231.887 | 2.934824 | 15.3 | 1.760248 | 0 |
| DIETHYLENE GLYCOL DIMETHYL ETHER | 7.083 | 1556.26 | 210.37 | 1.781736 | 15.3 | 0.641797 | 0 |
| DIETHYLENE GLYCOL MONOBUTYL ETHER | 8.232163 | 2281.689 | 195.3696 | 2.202231 | 15.3 | 0.9272288 | 0 |
| DIETHYLENE GLYCOL MONOETHYL ETHER | 8.216066 | 2149.489 | 200.8796 | 1.33416 | 15.3 | 0.4338283 | 0 |
| DIETHYLENE GLYCOL MONOETHYL ETHER AC | ETATE |  |  |  |  |  |  |
|  | 8.208758 | 2090.436 | 203.3496 | 1.267111 | 15.3 | 0.4091089 | 0 |
| DIETHYLENE GLYCOL MONOMETHYL ETHER | 8.211577 | 2113.133 | 202.3996 | 0.9001058 | 15.3 | 0.2967401 | 0 |
| DIETHYLHYDRAZINE N,N | 0 | 0 | 0 | 0.6255218 | 15.3 | 0.2333639 | 0 |
| DIETHYLTHIOPHOSPHATEBENZO M ETHYL PE | THER |  |  |  |  |  |  |
|  | 6.96702 | 2275.218 | 164.7794 | 4.326276 | 15.3 | 5.947427 | 0 |
| DIISOBUTYLENE | 6.84893 | 1274.031 | 220.0696 | 3.671378 | 15.3 | 3.353253 | 0 |
| DIISODECYL PHTHALATE | 6.987966 | 2483.235 | 153.5677 | 9.650949 | 15.3 | 627.6503 | 0 |
| DIISOPROPYL BENZENE (PARA) | 6.9933 | 1663.88 | 194.41 | 4.928876 | 31.1 | 10.07671 | 0 |
| DIISOPROPYL KETONE | 7.177119 | 1459.448 | 215.6996 | 2.171245 | 15.3 | 0.9024271 | 0 |
| DIISOPROPYLAMINE | 7.158473 | 1314.511 | 223.2996 | 2.210661 | 15.3 | 0.9340937 | 0 |
| DIMETHOXY-(3,3')-BENZIDINE | 7.051436 | 2436.322 | 273.16 | 3.150456 | 17.56 | 2.125762 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DIMETHYL AMINE | 7.08212 | 960.242 | 221.67 | 0.05483 | 9.7 | 0.1416346 | 0 |
| DIMETHYL BENZYLAMINE N,N | -1.119923 | 0 | 0 | 2.526956 | 9.7 | 1.231922 | 0 |
| DIMETHYL BENZ(A)ANT 7,12 | 0 | 0 | 0 | 7.456762 | 15.3 | 92.02836 | 0 |
| DIMETHYL CARBAMOYL CHLORIDE | 7.197148 | 1616.599 | 207.5296 | 1.044858 | 10.76 | 0.3368081 | 0 |
| DIMETHYL DISULFIDE | 6.8257 | 1303.5 | 218.4 | 3.410681 | 15.3 | 2.669322 | 0 |
| DIMETHYL FORMAMIDE | 6.928 | 1400.87 | 196.43 | -0.041408 | 9.7 | 0.1301963 | 0 |
| DIMETHYL HYDRAZINE(1,1) | 7.408 | 1305.91 | 225.53 | 0.595338 | 15.3 | 0.2272812 | 0 |
| DIMETHYL PHTHALATE | 4.52232 | 700.31 | 51.42 | 1.87 | 2.2 | 3.1 | 0 |
| DIMETHYL SULFATE | 7.4455 | 1843.343 | 217.055 | 0.318303 | 15.3 | 0.1783568 | 0 |
| DIMETHYL SULFIDE | 7.1509 | 1195.58 | 242 | 1.70649 | 15.3 | 0.6009024 | 0 |
| DIMETHYL TRISULFIDE | 6.879565 | 1513.849 | 206.5796 | 5.829383 | 15.3 | 22.15714 | 0 |
| DIMETHYLACETAMIDE | 7.124729 | 1039.441 | 237.9296 | 0.05483 | 15.3 | 0.1416346 | 0 |
| DIMETHYLAMINOAZOBENZENE,4- | 7.498566 | 2219.947 | 182.6185 | 3.521143 | 9.7 | 2.940198 | 0 |
| dimethylaniline N,N | 7.72649 | 2110.009 | 242.88 | -0.88 | 9.7 | 0.0624 | 0 |
| DIMETHYLBENZIDINE 3,3 | 7.535748 | 2561.72 | 166.2996 | 4.169629 | 31.1 | 5.185646 | 0 |
| DIMETHYLBENZ(A)ANTHRACENE(7,12) | 10.57967 | 5775.389 | 273.16 | 7.456761 | 31.1 | 92.02824 | 0 |
| DIMETHYLETHYLAMINE | 7.08212 | 960.242 | 221.67 | 1.126405 | 9.7 | 0.3617182 | 0 |
| DIMETHYLPHENOL(2,4) | 8.926483 | 2930.103 | 273.16 | 2.42 | 10.7 | 4.7 | 0 |
| DIMETHYLPHENOL(3,4) | 0 | 0 | 0 | 0 | 5.5 | 1.05 | 0 |
| DIMETHYLSULFONE | 6.90729 | 1739.619 | 194.0396 | -0.264333 | 15.3 | 0.107124 | 0 |
| DIMETHYLSULFOXIDE | 0 | 0 | 0 | 0.0361875 | 15.3 | 0.139343 | 0 |
| DIMETHYLSULFOXIDE | 6.886806 | 1571.757 | 203.3496 | 0.3634962 | 15.3 | 0.185551 | 0 |
| DINITROBENZENE M | 4.337 | 229.2 | -137 | 1.52229 | 9.7 | 0.5114555 | 0 |
| DINITROPHENOL 2,4 | 7.516903 | 2048.072 | 191.7596 | 1.54 | 8 | 0.62 | 0 |
| DINITROTOLUENE 2,6 | 4.372 | 380 | -43.6 | 2.05 | 9.7 | 0.8115939 | 0 |
| DINITROTOLUENE(2,4) | 7.981089 | 3074.44 | 280.23 | 2.01 | 9.7 | 0.7836799 | 0 |
| DINITRO-o-CRESOL(4,6) | 8.884898 | 3169.326 | 273.16 | 2.85 | 9.7 | 1.634334 | 0 |
| DIOXANE(1,4) | 7.350545 | 1517.53 | 238.065 | 1.22037 | 17.56 | 0.392715 | 0 |
| DIPHENYLHYDRAZINE(1,2) | 13.8359 | 5402.621 | 273.16 | 3.03 | 19 | 1.913115 | 0 |
| DIPHENYLMETHANE | 6.291 | 1261 | 105 | 4.798269 | 19 | 8.988508 | 0 |
| DIPROPYLAMINE | 2.278649 | 0 | 0 | 2.110636 | 9.7 | 0.8558166 | 0 |
| DIPROPYLBUTRAL | 7.216752 | 1774.272 | 199.3976 | 3.731519 | 15.3 | 3.534435 | 0 |
| DIPROPYLENE GLYCOL | 8.218305 | 2167.685 | 200.1196 | 0.1654824 | 15.3 | 0.1560334 | 0 |
| DI-n-OCTYL PHTHALATE | 7.001507 | 2621.431 | 146.1596 | 9.2 | 15.3 | 423.0154 | 0 |
| dodecane | 6.898254 | 1664.768 | 198.1816 | 5.331716 | 15.3 | 14.33503 | 0 |
| ENDOSULFAN | 9.318406 | 4269.167 | 273.16 | 3.55 | 15.3 | 3.015383 | 0 |
| ENDRIN | 9.681486 | 4883.984 | 273.16 | 5.6 | 15.3 | 18.1279 | 0 |
| EPICHLOROHYDRIN | 8.22943 | 2086.816 | 273.16 | 0.03 | 10.76 | 0.1385906 | 0 |
| EPOXYBUTANE 1,2 | 6.83185 | 1140.529 | 227.6696 | 1.441351 | 10.76 | 0.4764868 | 0 |
| ETHANE | 6.82915 | 663.72 | 256.68 | 0.9913252 | 15.3 | 0.3213955 | 0 |
| ETHANOL | 8.321 | 1718.21 | 237.52 | -0.32 | 8.8 | 0.9 | 0 |
| ETHANOLAMINE(mono-) | 7.456 | 1577.67 | 173.37 | -0.773026 | 9.7 | 0.0686 | 0 |
| ETHOXYETHANOL-2 | 7.874 | 1843.5 | 234.2 | 0.6863381 | 17.56 | 0.2461183 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ETHYL ACRYLATE | 7.964455 | 1897.011 | 273.16 | 1.5014 | 17.56 | 0.5021918 | 0 |
| ETHYL CARBAMATE | 7.364662 | 1737.454 | 204.4896 | -0.447976 | 10.76 | 0.0912 | 0 |
| ETHYL ETHER | 6.92 | 1064.07 | 228.8 | 1.639246 | 17.56 | 0.5665672 | 0 |
| ETHYL MORPHOLINE, ethyl diethylene oxime | 6.894822 | 1636.683 | 199.7396 | 1.924971 | 15.3 | 0.7274908 | 0 |
| ETHYL TOLUENE, 4 | 6.875279 | 1479.869 | 208.4796 | 3.772945 | 15.3 | 3.664899 | 0 |
| ETHYL VINYL ETHER | 6.820354 | 1047.859 | 232.9896 | 1.645062 | 15.3 | 0.5694574 | 0 |
| ETHYLACETATE | 7.101 | 1244.95 | 217.88 | 0.9244851 | 17.58 | 0.303138 | 0 |
| ETHYLAMINE | 7.05413 | 987.31 | 220 | 0.17986 | 9.7 | 0.1580087 | 0 |
| ETHYLBENZENE | 6.975 | 1424.255 | 213.21 | 3.15 | 6.8 | 2.1 | 0 |
| ETHYLENE DIAMINE | 7.337209 | 1521.051 | 215.3196 | -0.269471 | 9.7 | 0.1066435 | 0 |
| ETHYLENE DIBROMIDE | 7.34485 | 1675.301 | 244.82 | 1.6 | 10.76 | 0.5474415 | 0 |
| ETHYLENE GLYCOL | 8.0908 | 2088.9 | 203.5 | -0.914444 | 17.56 | 0.0606 | 0 |
| ETHYLENE GLYCOL DIMETHYL ETHER | 7.232956 | 1377.29 | 232.43 | 1.134076 | 15.3 | 0.3641545 | 0 |
| ETHYLENE GLYCOL MONOBUTYL ETHER | 8.19856 | 2008.895 | 206.7696 | 1.554456 | 15.3 | 0.5260546 | 0 |
| ETHYLENE GLYCOL MONOBUTYL ETHER ACE | TATE |  |  |  |  |  |  |
|  | 7.2159 | 1659.2 | 191.339 | 1.48746 | 15.3 | 0.4961033 | 0 |
| ETHYLENE GLYCOL MONOETHYL ETHER ACE | TATE |  |  |  |  |  |  |
|  | 7.377117 | 1641.85 | 209.2748 | 0.619354 | 15.3 | 0.2321078 | 0 |
| ETHYLENE GLYCOL MONOETHYL ETHER Cello | sol |  |  |  |  |  |  |
|  | 8.177948 | 1846.634 | 213.6096 | 0.2502244 | 15.3 | 0.1680427 | 0 |
| ETHYLENE GLYCOL MONOMETHYL ETHER | 8.171905 | 1799.523 | 215.6046 | 0.2522626 | 15.3 | 0.1683427 | 0 |
| ETHYLENE GLYCOL MONOMETHYL ETHER AC | ETATE |  |  |  |  |  |  |
|  | 7.52829 | 1641.851 | 209.2747 | 0.185323 | 15.3 | 0.1587658 | 0 |
| ETHYLENE GLYCOL MONOPHENYL ETHER | 8.235456 | 2309.119 | 194.2296 | 1.889739 | 15.3 | 0.705406 | 0 |
| ETHYLENE GLYCOL MONOPROPYL ETHER | 8.176798 | 1837.652 | 213.9896 | 1.120402 | 15.3 | 0.3598234 | 0 |
| ETHYLENE OXIDE | 7.128 | 1054.54 | 237.76 | -0.3 | 4.2 | 0.91 | 0 |
| ETHYLENE THIOUREA | 7.211493 | 1731.503 | 201.5974 | -0.641652 | 9.7 | 0.077 | 0 |
| ETHYLHEXYLACRYLATE,2- | 6.884682 | 1554.707 | 204.2996 | 3.773185 | 15.3 | 3.665669 | 0 |
| ETHYLPHENOL,3- | 7.468 | 1856 | 187 | 2.4 | 15.3 | 1.102401 | 0 |
| ETHYL(2) HEXANOL | 9.114945 | 2850.004 | 273.16 | 2.643529 | 17.56 | 1.364211 | 0 |
| FLUORANTHENE | 6.373 | 1756 | 118 | 5.33 | 31.1 | 1.5 | 0 |
| FORMALDEHYDE | 7.195 | 970.6 | 244.1 | 1.94 | 5 | 0.25 | 0 |
| FORMAMIDE | 2.602059 | 19.62512 | 264.1977 | -0.553912 | 17.56 | 0.0831 | 0 |
| FORMIC ACID | 7.581 | 1699.2 | 260.7 | -0.924103 | 17.56 | 0.0601 | 0 |
| FREON 11, fluorotrichloromethane | 6.816687 | 1017.234 | 234.7566 | 2.576381 | 15.3 | 1.286367 | 0 |
| FREON 12 DICHLORODIFLUOROMETHANE | 3.698946 | 0 | 0 | 2.16 | 10.76 | 0.8935916 | 0 |
| FREON 12, dichlorodifluoromethane | 6.795418 | 806.5787 | 247.0498 | 2.402047 | 15.3 | 1.104378 | 0 |
| FUMARIC ACID | -1.118697 | 0 | 0 | -0.445571 | 17.56 | 0.0914 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FURAN | 6.975 | 1060.87 | 227.74 | 1.853527 | 17.56 | 0.6834056 | 0 |
| FURFURAL | 6.575 | 1198.7 | 162.8 | 1.578185 | 17.56 | 0.5370913 | 0 |
| Generic Organic material | 6.859312 | 1354.71 | 215.5096 | 0 | 19 | 1.1 | 0 |
| GLUTARIC ACID | 6.947832 | 2093.118 | 174.6596 | 0.0219418 | 17.56 | 0.1376169 | 0 |
| GLYCERIN (GLYCEROL) | 6.165 | 1036 | 28 | -1.432496 | 17.56 | 0.0385 | 0 |
| GLYOXAL | 8.130124 | 1472.782 | 229.5696 | -1.11614 | 15.3 | 0.0508 | 0 |
| GLYPHOSATE | 8.207067 | 2076.833 | 203.9194 | -0.494987 | 15.3 | 0.0875 | 0 |
| GUTHION | 6.94768 | 2093.121 | 174.6594 | 2.708063 | 15.3 | 1.443459 | 0 |
| GYLCIDOL | 9.224102 | 2760.353 | 273.16 | -0.381763 | 17.56 | 0.0966636 | 0 |
| HEPTACHLOR | 8.961409 | 3722.308 | 273.16 | 5.05 | 10.76 | 11.20331 | 0 |
| HEPTANE ISO | 6.8391 | 1335.41 | 237.2 | 3.162377 | 15.3 | 2.148051 | 0 |
| HEPTANE(-n) | 6.89677 | 1264.9 | 216.54 | 3.161653 | 15.3 | 2.146692 | 0 |
| HEXACHLOROBENZENE | 9.55388 | 3248.572 | 203.07 | 5.47 | 10.76 | 16.17883 | 0 |
| HEXACHLOROBUTADIENE | 7.485238 | 1956.415 | 215.333 | 3.74 | 10.76 | 3.560762 | 0 |
| HEXACHLOROCYCLOHEXANE (GAMMA ISOME | R) |  |  |  |  |  |  |
|  | 6.966292 | 2268.189 | 165.1596 | 0.936952 | 10.76 | 0.3064629 | 0 |
| HEXACHLOROCYCLOPENTADIENE | 8.41529 | 2834.547 | 273.16 | 3.99 | 10.76 | 4.431426 | 0 |
| HEXACHLOROETHANE | 7.2284 | 1347.978 | 132.91 | 3.456234 | 10.76 | 2.777865 | 0 |
| HEXAFLUOROACETONE | 7.105094 | 665.0909 | 258.4496 | 4.214555 | 15.3 | 5.393552 | 0 |
| HEXAMETHYLENE 1,6 DIISOCYANATE | 6.914242 | 1798.169 | 190.8096 | 1.27331 | 9.7 | 0.4113342 | 0 |
| HEXAMETHYLPHOSPHORAMIDE | 6.90523 | 1722.428 | 194.9896 | -0.000432 | 9.7 | 0.1349489 | 0 |
| HEXANE(-n) | 6.876 | 1171.17 | 224.41 | 2.727623 | 15.3 | 1.468376 | 0 |
| HEXANOIC ACID | 9.477544 | 3158.919 | 273.16 | 1.591822 | 17.56 | 0.5435379 | 0 |
| HEXANOL-1 | 7.86 | 1761.26 | 196.66 | 1.774724 | 17.56 | 0.6378716 | 0 |
| HEXEN-2-ONE 5 | 7.178988 | 1474.01 | 214.9396 | 1.344229 | 17.56 | 0.4376675 | 0 |
| HYDRAZINE | 8.683764 | 2243.776 | 273.16 | -1.37 | 9.7 | 0.0407 | 0 |
| HYDROGEN SULFIDE | 6.99392 | 768.13 | 249.09 | 1.173106 | 10.76 | 0.3768052 | 0 |
| HYDROQUINONE | 9.778832 | 3857.106 | 273.16 | 0.59 | 17.56 | 0.2262222 | 0 |
| HYDROXYACETIC ACID | 3.82111 | 459.9652 | 273.16 | -1.097389 | 17.56 | 0.0516 | 0 |
| INDENO(1,2,3-cd)-PYRENE | 9.813007 | 5609.269 | 273.16 | 7.66 | 9.7 | 109.9392 | 0 |
| ISOBUTYLENE | 6.805457 | 917.0536 | 240.5706 | 1.796808 | 15.3 | 0.6503171 | 0 |
| ISODECANOL | 8.22165 | 2195.003 | 198.9796 | 2.920139 | 15.3 | 1.737775 | 0 |
| ISOPHORONE | 7.962584 | 2480.726 | 273.16 | 1.7 | 15.3 | 0.5975001 | 0 |
| LINDANE hexachlorocyclohexane | 6.915866 | 1811.968 | 190.0496 | 0.936952 | 10.76 | 0.3064629 | 0 |
| MALEIC ACID | 7.956923 | 2706.393 | 273.16 | -0.445571 | 17.56 | 0.0914 | 0 |
| MALEIC ANHYDRIDE | 12.6834 | 4638.2 | 273.16 | 0 | 4.08 | 1 | 0 |
| METHACRYLIC ACID | 11.26555 | 3657.094 | 273.16 | 0.6610121 | 17.56 | 0.2407243 | 0 |
| METHANOL | 7.897 | 1474.08 | 229.13 | -0.7 | 18 | 0.2 | 0 |
| METHOMYL | 20.8751 | 7506.508 | 273.16 | -0.301311 | 15.3 | 0.1037134 | 0 |
| METHOXYCHLOR | 6.951463 | 2128.043 | 172.7596 | 6.571831 | 17.56 | 42.42731 | 0 |
| METHYL 1-PENTENE 2 | 6.83529 | 1121.3 | 229.687 | 2.664926 | 15.3 | 1.389991 | 0 |
| METHYL ACETATE | 7.065 | 1157.63 | 219.73 | -0.09 | 19.87 | 0.1247767 | 0 |
| METHYL ACRYLATE | 6.838646 | 1193.779 | 224.6296 | 0.9331476 | 17.56 | 4.3 | 0 |
| METHYL AMINE | 7.3369 | 1011.5 | 233.3 | -0.530324 | 9.7 | 0.0848 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| METHYL AZIRIDINE 2 | 0 | 0 | 0 | 0.6105353 | 9.7 | 0.2303237 | 0 |
| METHYL BENZYL ALCOHOL 4 | 9.069858 | 3021.253 | 273.16 | 2.385993 | 17.56 | 1.088972 | 0 |
| METHYL CHLORIDE | 7.093 | 948.58 | 249.34 | 1.92 | 10.76 | 0.7243333 | 0 |
| METHYL CHOLANTHRENE 3 | -3.119754 | 0 | 0 | 7.430058 | 31.1 | 89.90299 | 0 |
| METHYL CYCLOHEXANE | 6.823 | 1270.76 | 221.42 | 2.963777 | 15.3 | 1.805412 | 0 |
| METHYL ETHER dimethyl ether | 3.59986 | 0 | 0 | 0.6286275 | 17.56 | 0.2339989 | 0 |
| METHYL ETHYL KETONE, 2 butanone | 7.11243 | 1305.006 | 229.2666 | 0.28 | 2 | 0.2 | 0 |
| METHYL FORMATE | 3.027 | 3.02 | -11.9 | 0.0940167 | 17.56 | 0.1465752 | 0 |
| METHYL HYDRAZINE | 6.5762 | 1007.5 | 181.4 | -0.478592 | 9.7 | 0.0888 | 0 |
| METHYL IODIDE | 7.657383 | 1507.3 | 273.16 | 1.69 | 0 | 0.5922948 | 0 |
| METHYL ISOBUTYL KETONE | 6.672 | 1168.4 | 191.9 | 1.38 | 0.74 | 0.4515826 | 0 |
| METHYL ISOCYANATE | 6.822807 | 1067.989 | 231.8306 | 2.84454 | 9.7 | 1.626545 | 0 |
| METHYL ISOPROPYL KETONE | 5.483397 | 955.5712 | 273.16 | 0.9050759 | 15.3 | 0.2980333 | 0 |
| METHYL MERCAPTAN | 6.808206 | 942.8276 | 239.0696 | 1.173106 | 15.3 | 0.3768052 | 0 |
| METHYL METHACRYLATE | 6.5168 | 1052.176 | 188.37 | 1.295875 | 17.56 | 4.3 | 0 |
| METHYL MORPHOLINE | 7.173846 | 1433.993 | 217.0296 | 1.357002 | 15.3 | 0.4425861 | 0 |
| METHYL NAPTHALENE(1-) | 7.03592 | 1826.948 | 195 | 4.132105 | 24.03 | 5.018151 | 0 |
| METHYL NAPTHALENE(2-) | 7.0685 | 1840.264 | 198.4 | 4.132105 | 31.1 | 5.018151 | 0 |
| METHYL PARATHION | -5.008742 | 0 | 0 | 2.04 | 15.3 | 0.8045235 | 0 |
| METHYLENE CHLORIDE, dichloromethane | 6.968411 | 1074.291 | 222.995 | 1.25 | 22 | 0.4 | 0 |
| METHYLENE DIPHENYL DIISOCYANATE | 6.942754 | 2048.169 | 177.1085 | 3.308513 | 9.7 | 2.441051 | 0 |
| METHYLENE DIPHENYLAMINE (MDA) | 6.946537 | 2082.649 | 175.2296 | 3.379612 | 15.3 | 2.597734 | 0 |
| METHYLENEDIANILINE 4,4 | 7.501696 | 2247.655 | 181.2885 | 2.633374 | 9.7 | 1.352142 | 0 |
| METHYLENE-BIS (2-CHLOROANILINE),4,4'- | 7.513116 | 2350.365 | 176.3696 | 4.900831 | 9.7 | 9.832447 | 0 |
| METHYLSTYRENE (-4) | 7.0112 | 1535.1 | 200.7 | 3.463532 | 31.1 | 2.795661 | 0 |
| METHYL-TERTIARY-BUTYL ETHER | 6.85249 | 1103.737 | 222.72 | 1.90147 | 17.56 | 0.712684 | 0 |
| MONOMETHYL FORMANIDE | 7.204987 | 1679.083 | 204.2996 | -0.678949 | 15.3 | 0.0745 | 0 |
| MORPHOLINE | 7.71813 | 1745.8 | 235 | -1.08 | 9.7 | 0.0524 | 0 |
| NABAM | 7.303247 | 2548.42 | 160.2196 | -1.646165 | 15.3 | 0.0319 | 0 |
| NAPHTHALENE | 7.3729 | 1968.36 | 222.61 | 3.37 | 42.47 | 1 | 0 |
| NAPHTHOL,alpha- | 7.28421 | 2077.56 | 184 | 3.076284 | 17.56 | 1.992183 | 0 |
| NAPHTHOL,beta- | 7.347 | 2135 | 183 | 2.84 | 17.56 | 1.620096 | 0 |
| NAPHTHYLAMINE,alpha- | 7.49977 | 2230.587 | 182.1076 | 2.22 | 9.7 | 0.9417578 | 0 |
| NAPHTHYLAMINE,beta- | 7.502136 | 2251.572 | 181.1006 | 2.25 | 9.7 | 0.9668059 | 0 |
| NEOPENTYL GLYCOL | 8.219421 | 2176.788 | 199.7396 | 0.3583827 | 17.56 | 0.1847226 | 0 |
| NITRO m XYLENE, 2 | 6.901502 | 1691.519 | 196.6996 | 3.067034 | 15.3 | 1.976124 | 0 |
| NITROANILINE P | 9.5595 | 4039.73 | 273.16 | 1.182549 | 9.7 | 0.3799313 | 0 |
| NITROBENZENE | 7.115 | 1746.6 | 201.8 | 1.84 | 11 | 2.3 | 0 |
| NITROBIPHENYL,4- | 6.947679 | 2093.118 | 174.6596 | 3.945698 | 19 | 4.262934 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NITROGLYCERIN | 9.636311 | 3601.771 | 273.16 | 0.6459801 | 9.7 | 0.2375789 | 0 |
| NITROMETHANE | 7.28166 | 1446.94 | 227.6 | 0.0639644 | 9.7 | 0.1427711 | 0 |
| NITROPHENOL,2- | 11.86137 | 4392.938 | 273.16 | 1.79 | 9.7 | 0.6464548 | 0 |
| NITROPHENOL,4- | 10.95784 | 4459.823 | 273.16 | 1.91 | 9.7 | 0.7180231 | 0 |
| NITROPROPANE 2 | 7.271697 | 1530.544 | 228.62 | 1.283951 | 9.7 | 0.4151816 | 0 |
| NITROSODIMETHYLAMINE N | 7.5239 | 1974.062 | 273.16 | -0.47 | 9.7 | 0.0894 | 0 |
| NITROSOMORPHOLINE | 7.183389 | 1813.598 | 196.5096 | -0.44 | 9.7 | 0.0918 | 0 |
| NITROSO-N-METHYLUREA N | 7.362276 | 1718.378 | 205.4396 | 0.185811 | 9.7 | 0.1588336 | 0 |
| NITROTOLUENE (-p) | 6.9948 | 1720.39 | 184.9 | 2.45499 | 9.7 | 1.156741 | 0 |
| NITROTOLUENE, m | 6.903989 | 1712.12 | 195.5596 | 2.45499 | 15.3 | 1.156741 | 0 |
| NITROTOLUENE, o | 6.901917 | 1694.951 | 196.5096 | 2.45499 | 15.3 | 1.156741 | 0 |
| NITROTOLUENE, o | 6.901917 | 1694.951 | 196.5096 | 2.45499 | 15.3 | 1.156741 | 0 |
| NONANOL, n | 8.223319 | 2208.672 | 198.4096 | 3.076832 | 15.3 | 1.993139 | 0 |
| OCTANE | 6.918 | 1351.99 | 209.15 | 3.595688 | 15.3 | 3.138369 | 0 |
| OCTANOL 1 | 12.0701 | 4506.8 | 319.9 | 2.642804 | 17.56 | 1.363345 | 0 |
| OCTANOL 2 | 6.3888 | 1060.4 | 122.5 | 2.643529 | 17.56 | 1.364211 | 0 |
| OCTANOL 3 | 5.2215 | 560.3 | 64.7 | 2.643529 | 17.56 | 1.364211 | 0 |
| OCTANOL 4 | 5.7396 | 760.5 | 89.5 | 2.643529 | 17.56 | 1.364211 | 0 |
| OIL | 0 | 0 | 0 | 5.331716 | 15.3 | 14.33503 | 0 |
| OXALIC ACID | 16.86465 | 5987.326 | 273.16 | -1.280351 | 17.56 | 0.044 | 0 |
| PARALDEHYDE | 7.286656 | 1754.238 | 273.16 | 2.303315 | 17.56 | 1.012976 | 0 |
| PARATHION | 9.10235 | 4032.563 | 273.16 | 3.055472 | 15.3 | 1.956233 | 0 |
| PCB'S (Aroclors) | -6.785018 | -5599.125 | 273.16 | 7.308553 | 19 | 80.83541 | 0 |
| PENTACHLOROBENZENE | 9.054626 | 3396.595 | 273.16 | 5.96656 | 10.76 | 24.98281 | 0 |
| PENTACHLOROETHANE | 6.74 | 1378 | 197 | 2.718297 | 10.76 | 1.456443 | 0 |
| PENTACHLORONITROBENZENE | 6.954095 | 2152.518 | 171.4296 | 5.645749 | 10.76 | 18.86828 | 0 |
| PENTACHLOROPHENOL | 8.119069 | 3054.752 | 273.16 | 5.01 | 130 | 3.4 | 0 |
| PENTADIENE 1,2 | 6.9182 | 1104.991 | 228.85 | 2.068878 | 15.3 | 0.8251115 | 0 |
| PENTAERYTHRITOL | 8.229961 | 2263.417 | 196.1296 | -1.547323 | 15.3 | 0.0348 | 0 |
| PHENOL | 7.133 | 1516.79 | 174.95 | 1.46 | 97 | 13 | 0 |
| PHENYLCYCLOHEXANONE 4 | -0.708 | 106.4 | -146.6 | 3.692797 | 17.56 | 3.41669 | 0 |
| PHENYLENE DIAMINE(-m) | 7.984773 | 2843.732 | 273.16 | 0.8427868 | 9.7 | 0.2822246 | 0 |
| PHENYLENE DIAMINE(-o) | 9.250531 | 3383.349 | 273.16 | 0.8427868 | 9.7 | 0.2822246 | 0 |
| PHENYLENE DIAMINE(-p) | 9.309744 | 3472.661 | 273.16 | 0.8427868 | 9.7 | 0.2822246 | 0 |
| PHENYLPHENOL P | 8.6575 | 3022.8 | 216.1 | 3.822525 | 17.56 | 3.827388 | 0 |
| PHOSGENE (decomposes) | 6.842 | 941.25 | 230 | 1.179 | 15.3 | 0.3787535 | 0 |
| PHOSPHINE | 3.301009 | 0 | 0 | 2.344077 | 15.3 | 1.049757 | 0 |
| PHTHALIC ACID | 7.879505 | 1728.354 | 273.16 | 0.8225744 | 17.56 | 0.2772771 | 0 |
| PHTHALIC ANHYDRIDE | 8.022 | 2868.5 | 273.16 | -0.62 | 17.56 | 0.0784 0.0 | 00555 |
| PHTHALIMIDE | 8.300783 | 1857.213 | 273.16 | 0.8427868 | 9.7 | 0.2822246 | 0 |
| PINENE(alpha-) | 6.8525 | 1446.4 | 208 | 3.937396 | 15.3 | 4.232081 | 0 |
| PIPERAZINE | 8.57357 | 2386.184 | 273.16 | 0.4268957 | 15.3 | 0.196135 | 0 |
| PROPANE | 6.80338 | 804 | 247.04 | 1.425412 | 15.3 | 0.4698876 | 0 |
| PROPANE SULTONE,1,3- | 7.256331 | 2110.189 | 182.2596 | -2.82 | 15.3 | 0.0114 | 0 |
| PROPANOIC ACID | 6.866276 | 1409.059 | 212.4506 | 0.2895945 | 17.56 | 0.1739324 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PROPANOL | 7.84767 | 1499.21 | 204.64 | 0.4913113 | 17.56 | 0.2075073 | 0 |
| PROPANOL ISO | 8.117 | 1580.92 | 219.61 | -0.16 | 15 | 0.075 | 0 |
| PROPENE | 6.794065 | 787.2845 | 248.1896 | 1.43124 | 15.3 | 0.4722896 | 0 |
| PROPIOLACTONE b | 7.982566 | 2221.617 | 273.16 | 0.4909006 | 17.56 | 0.2074327 | 0 |
| PROPIONALDEHYDE | 7.2088 | 1235.771 | 237.47 | 0.691664 | 17.56 | 0.2472678 | 0 |
| PROPIONIC ACID | 6.403 | 950.2 | 130.3 | 0.2895945 | 17.56 | 0.1739324 | 0 |
| PROPORUR (Baygon) | 7.236959 | 1942.436 | 190.7885 | 2.322595 | 9.7 | 1.030209 | 0 |
| PROPYL ACETATE ISO | 6.843416 | 1231.175 | 222.5016 | 1.359286 | 17.56 | 0.4434716 | 0 |
| PROPYL AMINE ISO | 11.00768 | 2488.127 | 273.16 | 0.894336 | 9.7 | 0.2952457 | 0 |
| PROPYL ETHER ISO | 6.834991 | 1165.131 | 226.2636 | 2.653113 | 17.56 | 1.375699 | 0 |
| PROPYLENE | 6.77811 | 770.85 | 245.51 | 1.43124 | 15.3 | 0.4722896 | 0 |
| PROPYLENE CHLOROHYDRIN | 8.176797 | 1837.652 | 213.9896 | -0.003456 | 15.3 | 0.1345924 | 0 |
| PROPYLENE GLYCOL | 8.208243 | 2085.9 | 203.5396 | -0.479632 | 17.56 | 0.0887 | 0 |
| PROPYLENE OXIDE | 7.0671 | 1133.267 | 236.1054 | 0.235614 | 17.56 | 0.1659081 | 0 |
| PROPYLENIMINE 1,2 2 methyl aziridine | 7.1502 | 1249.718 | 226.7196 | 0.6105354 | 9.7 | 0.2303237 | 0 |
| PROPYL(-n) ACETATE | 7.016 | 1282.28 | 208.6 | 1.358564 | 17.56 | 0.4431913 | 0 |
| PROPYL(-n) BENZENE | 6.95142 | 1491.297 | 207.14 | 3.594934 | 31.1 | 3.1363 | 0 |
| PROPYN-1-OL 2(PROPARLGYL) | 8.993223 | 2364.043 | 273.16 | 0.2602102 | 17.56 | 0.1695174 | 0 |
| PYRIDINE | 7.041 | 1373.8 | 214.98 | 0.65 | 35.03 | 0.238416 | 0 |
| QUINOLINE | 7.3838 | 2300.405 | 273.16 | 2.03 | 31.1 | 0.7975147 | 0 |
| QUINONE | 7.148885 | 1239.346 | 227.2685 | 1.016473 | 9.7 | 0.3285457 | 0 |
| RESORCINOL | 6.924308 | 1884.547 | 186.0596 | 0.8 | 17.56 | 0.271854 | 0 |
| SILVEX | 0 | 0 | 0 | 4.072398 | 15.3 | 4.76272 | 0 |
| SODIUM FORMATE | -3.119232 | 0 | 0 | -0.439411 | 0 | 0.0919 | 0 |
| STYRENE | 6.945357 | 1437.432 | 208.38 | 3.16 | 31.1 | 0.11 | 0 |
| STYRENE OXIDE | 6.888923 | 1588.822 | 202.3996 | 2.644778 | 17.56 | 1.365701 | 0 |
| SUCCINIC ACID | -3.118326 | 0 | 0 | -0.412145 | 17.56 | 0.0941278 | 0 |
| TAMARON (METHAMIDIPHOS) | 7.309743 | 1307.183 | 226.1496 | 0.5316042 | 15.3 | 0.2149536 | 0 |
| TEREPHTHALIC ACID | 6.930848 | 1941.731 | 182.9246 | 0.8225744 | 15.3 | 0.2772771 | 0 |
| TERPINEOL, ALPHA | 8.180823 | 1869.102 | 212.6596 | 3.182377 | 15.3 | 2.185972 | 0 |
| TETRACHLOROBENZENE(1,2,3,4) | 8.872679 | 3158.681 | 273.16 | 5.206064 | 10.76 | 12.84254 | 0 |
| TETRACHLOROBENZENE(1,2,3,5) | 8.821956 | 3084.413 | 273.16 | 5.206064 | 10.76 | 12.84254 | 0 |
| TETRACHLOROBENZENE(1,2,4,5) | 8.821956 | 3084.413 | 273.16 | 4.51 | 10.76 | 6.984653 | 0.42 |
| TETRACHLORODIBENZO-p-DIOXIN(2,3,7,8) | 6.977444 | 2377.268 | 159.2696 | 6.64 | 10.76 | 45.03498 | 0 |
| TETRACHLOROETHANE(1,1,2,2) | 6.893793 | 1354.506 | 192.43 | 2.56 | 6.2 | 0.68 | 0 |
| TETRACHLOROETHENE | 6.976 | 1386.92 | 217.53 | 2.6 | 6.2 | 0.68 | 0 |
| TETRACHLOROPHENOL(2,3,4,6) | 9.168764 | 2748.848 | 273.16 | 4.762268 | 10.76 | 8.709778 | 0.35 |
| TETRACHLOROPHENOL(2,3,5,6) | -1.999987 | 0 | 0 | 4.762268 | 10.76 | 8.709778 | 0 |
| TETRAETHYL LEAD | 8.56581 | 2689.922 | 273.16 | 2.392857 | 0 | 1.095533 | 0 |
| TETRAETHYLDITHIOPYROPHOSPHATE | 11.84911 | 5454.172 | 273.16 | 1.656811 | 15.3 | 0.5753421 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TETRAETHYLENE PENTAMINE | 7.386298 | 1913.731 | 195.7494 | 0.1216321 | 15.3 | 0.15016 | 0 |
| TETRAFLUOROMETHANE | 6.882466 | 386.9427 | 272.6996 | 2.89165 | 15.3 | 1.694992 | 0 |
| TETRAHYDROFURAN | 6.995 | 1202.29 | 226.25 | 1.440628 | 17.56 | 0.4761852 | 0.604 |
| TETRALIN | 7.07055 | 1741.3 | 208.26 | 3.763707 | 15.3 | 3.635396 | 0 |
| TETRANITROMETHANE | 8.350471 | 2183.276 | 273.16 | 0.4822038 | 9.7 | 0.2058602 | 0 |
| THIOUREA | 4.247091 | 621.8834 | 273.16 | 0.8612069 | 9.7 | 0.2868102 | 0.46 |
| THIOUREA,1-(o-CHLOROPHENYL)- | 11.46513 | 5117.637 | 273.16 | 2.166816 | 9.7 | 0.898937 | 0 |
| TOLUENE | 6.954 | 1344.8 | 219.48 | 2.69 | 73.48 | 2.4 | 0 |
| TOLUENE DIAMINE(2,4) | 7.492203 | 2164.173 | 185.2996 | 1.454882 | 9.7 | 0.4821615 | 0.07 |
| TOLUENE DIISOCYANATE(2,4) | 6.912613 | 1784.378 | 191.5696 | 6.803719 | 9.7 | 51.97128 | 0 |
| TOLUENEDIAMINE(2,6) | 0 | 0 | 0 | 1.454882 | 9.7 | 0.4821615 | 0 |
| TOLUENEDIAMINE(3,4) | 7.483529 | 2089.257 | 188.9096 | 1.454882 | 9.7 | 0.4821615 | 0 |
| TOLUENESULFONYL CHLORIDE | 6.930257 | 1936.527 | 183.2096 | 2.188507 | 15.3 | 0.9161608 | 0 |
| TOLUIC ACID (para-) | 10.50106 | 4177.125 | 273.16 | 2.105137 | 17.56 | 0.8517082 | 0.81 |
| TOLUIC ALDEHYDE | 9.005018 | 2922.234 | 273.16 | 2.285832 | 17.56 | 0.9975978 | 0 |
| TOLUIDINE m | 7.454377 | 1846.317 | 200.6896 | 2.115259 | 15.3 | 0.8592852 | 0 |
| TOLUIDINE P | 7.77229 | 2317.386 | 273.16 | 1.39 | 31.1 | 0.4555512 | 0 |
| TOLUIDINE (-0) | 7.19724 | 1682.94 | 191.138 | 2.115272 | 31.1 | 0.8592948 | 0 |
| TOXAPHENE | 5.707643 | 1857.691 | 273.16 | 3.3 | 15.3 | 2.422935 | 0 |
| TRIBUTYL PHOSPHOROTRITHIOATE SSS | 6.901398 | 2987.955 | 273.16 | 4.803134 | 17.56 | 9.026857 | 0 |
| TRIBUTYL TIN ACETATE | 6.91708 | 1822.323 | 189.4796 | 5.463342 | 15.3 | 16.08485 | 0 |
| TRIBUTYLPHOSPHATE | 6.0038 | 1755.628 | 273.16 | 5.430991 | 17.56 | 15.63593 | 0 |
| TRICHLOROBENZENE 1,2,3 | 6.900254 | 1681.226 | 197.2696 | 4.445513 | 10.76 | 6.601452 | 0 |
| TRICHLOROBENZENE 1,2,4 | 7.7056 | 2242.67 | 252.836 | 3.98 | 10.76 | 4.392822 | 0.55 |
| TRICHLOROBENZENE 1,3,5 | 8.598745 | 2754.108 | 273.16 | 4.445513 | 10.76 | 6.601452 | 0 |
| TRICHLOROETHANE 1,1,1 methyl chloroform | 6.827401 | 1147.14 | 218.5387 | 2.49 | 3.5 | 0.74 | 0.39 |
| TRICHLOROETHANE 1,1,2 | 7.1921 | 1480.319 | 229.0943 | 2.17 | 3.5 | 0.74 | 0 |
| TRICHLOROETHYLENE | 6.518 | 1018.6 | 192.7 | 2.29 | 3.9 | 0.88 | 0.12 |
| TRICHLOROFLUOROMETHANE | 6.884 | 1043.004 | 236.88 | 2.53 | 10.76 | 1.235208 | 0 |
| TRICHLOROPHENOL 2,4,5 | 8.577468 | 2974.575 | 273.16 | 4.001704 | 15.3 | 4.477043 | 0 |
| TRICHLOROPHENOL 2,4,6 | 9.696309 | 3528.119 | 273.16 | 3.69 | 15.3 | 0.26 | 0 |
| TRICHLOROPROPANE 1,1,1 | 11.56902 | 3302.916 | 273.16 | 0.2066454 | 10.76 | 0.1617557 | 0.07 |
| TRICHLOROPROPANE(1,1,2) | 8.218203 | 2205.203 | 273.16 | 1.654597 | 10.76 | 0.5742285 | 0.009 |
| TRICHLOROPROPANE(1,2,2) | 11.14517 | 3282.281 | 273.16 | 1.426414 | 10.76 | 0.4702994 | 0 |
| TRICHLOROPROPANE(1,2,3) | 6.903 | 788.2 | 243.23 | 0.2066454 | 10.76 | 0.1617557 | 0 |
| TRICHLORO-1,2,2-TRIFLUOROETHANE,1,1,2- | 7.637469 | 1526.226 | 273.16 | 3.456217 | 10.76 | 2.777823 | 0 |
| TRIETHANOLAMINE | 8.287391 | 2762.499 | 175.5336 | -1.75 | 9.7 | 0.0291 | 0 |
| TRIETHYLAMINE | 6.958867 | 1271.96 | 223.262 | 2.359257 | 9.7 | 1.063793 | 0 |
| TRIETHYLENE GLYCOL DIMETHYL ETHER | 6.898169 | 1664.082 | 198.2196 | 2.429506 | 15.3 | 1.131232 | 0 |
| TRIFLUOROETHANE(1,1,1) | 3.965647 | 0 | 0 | 2.703412 | 10.76 | 1.437597 | 0 |

**TABLE C-2. COMPOUND PROPERTIES FOR ORGANIC COMPOUNDS, II**

| Compound name | $A$ | $B$ | $C$ | $\ln(OW)$ | $K_{\max}$ (mg/g·h) | $K_1$ (L/g·h) | RT HYD (s⁻¹) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TRIFLURALIN | 6.937691 | 2002.526 | 179.5996 | 5.355146 | 9.7 | 14.63195 | 0 |
| TRIISOBUTYLENE | 6.894822 | 1636.683 | 199.7396 | 5.303749 | 15.3 | 13.98851 | 0 |
| TRIISOPROPYLAMINE | 6.900255 | 1681.23 | 197.2694 | 4.965421 | 15.3 | 10.40413 | 0 |
| TRIMETHYL BENZENE, 123 | 6.880847 | 1524.055 | 206.0096 | 3.999725 | 15.3 | 4.469296 | 0 |
| TRIMETHYLBENZENE (1,3,5) | 7.07436 | 1569.22 | 209.58 | 3.999725 | 31.1 | 4.469296 | 0 |
| TRIMETHYLPENTANE 2,2,4 | 6.797857 | 1249.485 | 219.7695 | 3.567022 | 15.3 | 3.06063 | 0 |
| TRINITROTOLUENE(2,4,6) | -1.337234 | 0 | 0 | 0 | 4.4 | 0.45 | 0 |
| TRIPROPYLENE GLYCOL | 8.236003 | 2313.693 | 194.0396 | 2.126133 | 15.3 | 0.8675004 | 0 |
| UREA | 8.555151 | 2304.696 | 273.16 | -0.469833 | 9.7 | 0.0894 | 0.15 |
| URETHANE | 7.421 | 1758.21 | 205 | 0.4310978 | 9.7 | 0.1968575 | 0.51 |
| VINYL ACETATE | 7.21 | 1296.13 | 226.66 | 0.930263 | 17.56 | 0.3046745 | 0 |
| VINYL ACETYLENE | 6.790945 | 726.4801 | 251.7996 | 1.652999 | 15.3 | 0.5734261 | 0 |
| VINYL BROMIDE | 6.814487 | 998.5032 | 235.8396 | 1.066461 | 10.76 | 0.343235 | 0 |
| VINYL CHLORIDE | 6.9907 | 969.0518 | 250.5856 | 0.06 | 10.76 | 0.1422767 | 0.88 |
| VINYLIDENE CHLORIDE see 1,1dichloroethen | 6.972 | 1099.4 | 237.2 | 0 | 10.76 | 0.9039771 | 0 |
| WARFARIN | 9.979672 | 4466.33 | 273.16 | 5.387373 | 15.3 | 15.05042 | 0 |
| XYLENE | 7.940135 | 2090.317 | 273.16 | 3.15 | 40.8 | 1.8 | 0.091 |
| XYLENE(-m) | 7.009 | 1462.266 | 215.11 | 3.2 | 31.1 | 2.219942 | 0.07 |
| XYLENE(-o) | 6.998 | 1474.679 | 213.69 | 2.95 | 40.79 | 1.8 | 0.12 |
| XYLENE(-p) | 6.99 | 1453.43 | 215.31 | 3.15 | 31.1 | 2.124915 | 0 |
| XYLENOL(3,4) | 7.07919 | 1621.45 | 159.26 | 0.1 | 17.56 | 0.1473445 | 0 |
| XYLIDINE dimethylaniline | 7.461541 | 1904.87 | 197.8396 | 2.727331 | 15.3 | 1.468 | 0 |
