# Water used for electricity generation
Water use is assesed in terms of the physical water used during power plant operation to generate electricity. The majority of this water is used for theromoelectric power plant cooling, but also includes water used in hydroelectric generation. 

# Assumptions for water used for electricity generation
- Used 860 Associations to combine power plant boilers with generators and cooling systems (generator-level analysis)
- Water use for hydropower is treated seperately (see [below](##water-use-for-hydroelectricity)) 
- Fuels for each generator are redefined from EIA classifications as described in the table below:
			
EIA Code|	EIA Definition|	Proxy for this work|	Code
---|---|---|---
LFG|    Landfill Gas|	Gaseous Biomass|	BMG
OBG|	Other Biomass Gas. Including digester gas, methane, and other biomass gases.|	Gaseous Biomass|	BMG
AB|	Agricultural By-Products|	Non-gaseous Biomass|	BM
BLQ|	Black Liquor|	Non-gaseous Biomass|	BM
MSB|	Biogenic Municipal Solid Waste|	Non-gaseous Biomass|	BM
MSN|	Non-biogenic Municipal Solid Waste|	Non-gaseous Biomass|	BM
OBL|	Other Biomass Liquids|	Non-gaseous Biomass|	BM
OBS|	Other Biomass Solids|	Non-gaseous Biomass|	BM
SLW|	Sludge Waste|	Non-gaseous Biomass|	BM
TDF|	Tire-derived Fuels|	Non-gaseous Biomass|	BM
WDL|	Wood Waste Liquids, excluding Black Liquor. Including red liquor, sludge wood, spent sulfite liquor, and other wood-based liquids.|	Non-gaseous Biomass|	BM
WDS|	Wood/Wood Waste Solids. Including paper pellets, railroad ties, utility polies, wood chips, bark, and other wood waste solids.|	Non-gaseous Biomass|	BM
BIT|	Bituminous Coal|	Non-gaseous Fossil|	FSL
DFO|	Distillate Fuel Oil. Including diesel, No. 1, No. 2, and No. 4 fuel oils.|	Non-gaseous Fossil|	FSL
JF|	Jet Fuel|	Non-gaseous Fossil|	FSL
KER|	Kerosene|	Non-gaseous Fossil|	FSL
LIG|	Lignite Coal|	Non-gaseous Fossil|	FSL
PC|	Petroleum Coke|	Non-gaseous Fossil|	FSL
RC|	Refined Coal|	Non-gaseous Fossil|	FSL
RFO|	Residual Fuel Oil. Including No. 5 & 6 fuel oils and bunker C fuel oil.|	Non-gaseous Fossil|	FSL
SC|	Coal-based Synfuel. Including briquettes, pellets, or extrusions, which are formed by binding materials or processes that recycle materials.|	Non-gaseous Fossil|	FSL
SUB|	Subbituminous Coal|	Non-gaseous Fossil|	FSL
WC|	Waste/Other Coal. Including anthracite culm, bituminous gob, fine coal, lignite waste, waste coal.|	Non-gaseous Fossil|	FSL
WO|	Waste/Other Oil. Including crude oil, liquid butane, liquid propane, naphtha, oil waste, re-refined moto oil, sludge oil, tar oil, or other petroleum-based liquid wastes.|	Non-gaseous Fossil|	FSL
GEO|	Geothermal|	Geothermal|	GEO
BFG|	Blast Furnace Gas|	Gaseous Fossil|	FSLG
NG|	Natural Gas|	Gaseous Fossil|	FSLG
PG|	Gaseous Propane|	Gaseous Fossil|	FSLG
SGC|	Coal-Derived Synthesis Gas|	Gaseous Fossil|	FSLG
SGP|	Synthesis Gas from Petroleum Coke|	Gaseous Fossil|	FSLG
OG|	Other Gas|	Gaseous Fossil|	FSLG
NUC|	Nuclear. Including Uranium, Plutonium, and Thorium.|	Nuclear|	NUC
SUN|	Solar|	Solar|	SUN
WAT|	Water at a Conventional Hydroelectric Turbine and water used in Wave Buoy Hydrokinetic Technology, current Hydrokinetic Technology, Tidal Hydrokinetic Technology, and Pumping Energy for Reversible (Pumped Storage) Hydroelectric Turbines.|	Hydro|	WAT
WND|	Wind|	Wind|	WND
ANT|	Anthracite Coal|	n/a|	
MWH|	Electricity used for energy storage|	n/a|	
OTH|	Other Fuel| Other|		OTH
PUR|	Purchased Steam	|Other|	OTH
WH|	Waste Heat not directly attributed to a fuel source| Other|	OTH

- Prime movers for each generator are redefined from EIA classifications as described in the table below:

EIA Code|	EIA Definition|	Proxy for this work|	Code
---|---|---|---
CA|	Combined-Cycle -- Steam Part|	Combined Cycle|	CC
CS|	Combined-Cycle Single-Shaft Combustion Turbine and Steam Turbine share of single generator|	Combined Cycle|	CC
CT|	Combined-Cycle Combustion Turbine Part|	Combined Cycle|	CC
BA|	Energy Storage, Battery|	Energy Storage|	ES
CE|	Energy Storage, Compressed Air|	Energy Storage|	ES
CP|	Energy Storage, Concentrated Solar Power|	Energy Storage|	ES
ES|	Energy Storage, Other (Specify on Schedule 9, Comments)|	Energy Storage	ES
FW|	Energy Storage, Flywheel|	Energy Storage|	ES
PS|	Energy Storage, Reversible Hydraulic Turbine (Pumped Storage)|	Energy Storage|	ES
GT|	Combustion (Gas) Turbine. Including Jet Engine design|	Combustion Turbine|	GT
IC|	Internal Combustion (diesel, piston, reciprocating) Engine|	Combustion Turbine|	GT
HA|	Hydrokinetic, Axial Flow Turbine|	Hydrokinetic|	HK
HB|	Hydrokinetic, Wave Buoy	|Hydrokinetic|	HK
HK|	Hydrokinetic, Other	|Hydrokinetic|	HK
HY|	Hydraulic Turbine. Including turbines associated with delivery of water by pipeline.|	Hydraulic|	HY
PV|	Photovoltaic|	Photovoltaic|	PV
BT|	Turbines Used in a Binary Cycle. Including those used for geothermal applications.| Binary Turbine|	BT
ST|	Steam Turbine. Including Nuclear, Geothermal, and Solar Steam (does not include Combined Cycle).|	Steam Turbine|	ST
WT|	Wind Turbine, Onshore	|Wind Turbine|	WT
WS|	Wind Turbine, Offshore|	Wind Turbine|	WT
FC|	Fuel Cell| Energy Storage| ES		
OT|	Other| Other|		OT

- Cooling systems types are simplified from EIA classifications as described in the table below:

EIA Code|	EIA Definition|	Proxy for this work|	Code
---|---|---|---
DC|	        Dry (air) cooling System|	Dry cooling|	DC
H|	        Hybrid (non-specified)|	Hybrid|	HB
HRC|	        Hybrid: recirculating cooling pond(s) or canal(s) with dry cooling|	Hybrid|	HB
HRF|	        Hybrid: recirculating with forced draft cooling tower(s) with dry cooling|	Hybrid|	HB
HRI|	        Hybrid: recirculating with induced draft cooling tower(s) with dry cooling|	Hybrid|	HB
HT|	        Helper Tower|	Recirculating|	RC
O|	        Once through (non-specified)|	Once through|	ON
O + R|	        Once through (non-specified) and Recirculating (non-specified)|	n/a	|
OC|	        Once through with Cooling Ponds|	Pond|	PN
ON|	        Once through without cooling pond(s) or canal(s)|	Once through|	ON
OT|	        Other - Specify in Footnote	| Other| OT	
R|	        Recirculating (non-specified)|	Recirculating|	RC
RC|	        Recirculating with Cooling Ponds|	Pond|	PN
RF|	        Recirculating with Forced Draft Cooling Tower|	Recirculating|	RC
RI|	        Recirculating with Induced Draft Cooling Tower|	Recirculating|	RC
RN|	        Recirculating with Natural Draft Cooling Tower|	Recirculating|	RC

- Each generator is assigned a "fuel-prime mover-cooling system-CHP status" code. Cooling water rates are assigned based on these codes using values from [Peer et al. (2016)](https://par.nsf.gov/servlets/purl/10025859), [Macknick et al. (2012)](http://iopscience.iop.org/article/10.1088/1748-9326/7/4/045802/meta), and water use rates from EG and KTS. Assumptions for water use rates are summarized in the table below: 
Code (F-PM-CS-CHP)|	Cooling Rate Assumption
---|---
BM-GT-NA-N|	No cooling required
BM-ST-DC-N|	10% of recirculaing (tower) rate
BM-ST-DC-Y|	10% of recirculaing (tower) rate
BM-ST-ON-N|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-ON-Y|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-PN-N|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-PN-Y|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-RC-N|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-RC-Y|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-NA-N|	Water use rates from EG & KTS for Solid Biomass & RDF
BM-ST-NA-Y|	Water use rates from EG & KTS for Solid Biomass & RDF
BMG-CC-DC-N|	10% of Peer et al. (2016) rates for Natural Gas CC tower cooled
BMG-CC-ON-Y|	Peer et al. (2016) rates for Natural Gas CC, no CHP
BMG-CC-RC-N|	Peer et al. (2016) rates for Natural Gas CC
BMG-CC-RC-Y|	Peer et al. (2016) rates for Natural Gas CC
BMG-CC-NA-N|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
BMG-CC-NA-Y|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
BMG-ES-NA-N|	No cooling required
BMG-ES-NA-Y|	No cooling required
BMG-GT-NA-N|	No cooling required
BMG-GT-NA-Y|	No cooling required
BMG-OT-NA-Y|	Water use rates from EG & KTS for Biogas
BMG-ST-ON-N|	Water use rates from EG & KTS for Biogas
BMG-ST-ON-Y|	Water use rates from EG & KTS for Biogas
BMG-ST-RC-N|	Water use rates from EG & KTS for Biogas
BMG-ST-NA-N|	Water use rates from EG & KTS for Biogas
BMG-ST-NA-Y|	Water use rates from EG & KTS for Biogas
FSL-CC-DC-N|	10% of Peer et al. (2016) rates for Natural Gas CC tower cooled
FSL-CC-DC-Y|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-HB-N|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-HB-Y|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-ON-N|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-ON-Y|	Peer et al. (2016) rates for Natural Gas CC, no CHP
FSL-CC-PN-N|	Peer et al. (2016) rates for Natural Gas CC, recirculating pond
FSL-CC-RC-N|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-RC-Y|	Peer et al. (2016) rates for Natural Gas CC
FSL-CC-NA-N|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
FSL-CC-NA-Y|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
FSL-CS-RC-N|	Peer et al. (2016) rates for Natural Gas CS
FSL-CS-NA-N|	Peer et al. (2016) rates for Natural Gas CS
FSL-GT-NA-N|	No cooling required
FSL-GT-NA-Y|	No cooling required
FSL-OT-NA-Y|	Peer et al. (2016) rates for Coal, assume ON cooling
FSL-ST-DC-N|	10% of Peer et al. (2016) rates for Coal recirculating tower cooled
FSL-ST-DC-Y|	10% of Peer et al. (2016) rates for Coal recirculating tower cooled
FSL-ST-ON-N|	Peer et al. (2016) rates for Coal
FSL-ST-ON-Y|	Peer et al. (2016) rates for Coal
FSL-ST-PN-N|	Peer et al. (2016) rates for Coal, recirculating ponds
FSL-ST-PN-Y|	Peer et al. (2016) rates for Coal, recirculating ponds no CHP
FSL-ST-RC-N|	Peer et al. (2016) rates for Coal
FSL-ST-RC-Y|	Peer et al. (2016) rates for Coal
FSL-ST-NA-N|	Peer et al. (2016) rates for Coal, assume ON cooling
FSL-ST-NA-Y|	Peer et al. (2016) rates for Coal, assume ON cooling
FSLG-CC-DC-N|	10% of Peer et al. (2016) rates for Natural Gas CC tower cooled
FSLG-CC-DC-Y|	10% of Peer et al. (2016) rates for Natural Gas CC tower cooled
FSLG-CC-HB-N|	Peer et al. (2016) rates for Natural Gas CC
FSLG-CC-HB-Y|	Peer et al. (2016) rates for Natural Gas CC
FSLG-CC-ON-N|	Peer et al. (2016) rates for Natural Gas CC
FSLG-CC-ON-Y|	Peer et al. (2016) rates for Natural Gas CC, no CHP
FSLG-CC-PN-N|	Peer et al. (2016) rates for Natural Gas CC, recirculating pond
FSLG-CC-PN-Y|	Peer et al. (2016) rates for Natural Gas CC, recirculating pond no CHP
FSLG-CC-RC-N|	Peer et al. (2016) rates for Natural Gas CC
FSLG-CC-RC-Y|	Peer et al. (2016) rates for Natural Gas CC
FSLG-CC-NA-N|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
FSLG-CC-NA-Y|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
FSLG-CS-DC-N|	10% of Peer et al. (2016) rates for Natural Gas CS tower cooled
FSLG-CS-RC-N|	Peer et al. (2016) rates for Natural Gas 
FSLG-CS-NA-N|	Peer et al. (2016) rates for Natural Gas CS. Assume RC cooling system
FSLG-CS-NA-Y|	Peer et al. (2016) rates for Natural Gas CS. Assume RC cooling system
FSLG-ES-NA-N|	No cooling required
FSLG-ES-NA-Y|	No cooling required
FSLG-GT-NA-N|	No cooling required
FSLG-GT-NA-Y|	No cooling required
FSLG-OT-NA-N|	Assume no cooling system required
FSLG-OT-NA-Y|	Assume no cooling system required
FSLG-ST-DC-N|	10% of Peer et al. (2016) rates for Natural Gas ST tower cooled
FSLG-ST-DC-Y|	10% of Peer et al. (2016) rates for Natural Gas ST tower cooled
FSLG-ST-ON-N|	Peer et al. (2016) rates for Natural Gas
FSLG-ST-ON-Y|	Peer et al. (2016) rates for Natural Gas, no CHP
FSLG-ST-PN-N|	Peer et al. (2016) rates for Natural Gas, recirculating ponds
FSLG-ST-RC-N|	Peer et al. (2016) rates for Natural Gas (natural draft)
FSLG-ST-RC-Y|	Peer et al. (2016) rates for Natural Gas (natural draft), no CHP
FSLG-ST-NA-N|	Peer et al. (2016) rates for Natural Gas. Assume ON cooling system
FSLG-ST-NA-Y|	Peer et al. (2016) rates for Natural Gas. Assume ON cooling system
GEO-BT-NA-N|	Water use rates from EG & KTS for Geothermal binary turbine wet cooled
GEO-ST-NA-N|	Water use rates from EG & KTS for Geothermal wet cooled 
GEO-ST-NA-Y|	Water use rates from EG & KTS for Geothermal wet cooled 
NUC-ST-NA-N|	Assume once through cooling system. Peer et al (2016) water use rates for nuclear
OTH-CC-ON-N|	Peer et al. (2016) rates for Natural Gas CC
OTH-CC-ON-Y|	Peer et al. (2016) rates for Natural Gas CC, no CHP
OTH-CC-RC-N|	Peer et al. (2016) rates for Natural Gas CC
OTH-CC-RC-Y|	Peer et al. (2016) rates for Natural Gas CC
OTH-CC-NA-N|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
OTH-CC-NA-Y|	Peer et al. (2016) rates for Natural Gas CC (apply CC rate, even for GT part with NA cooling)
OTH-GT-NA-N|	No cooling required
OTH-GT-NA-Y|	No cooling required
OTH-OT-NA-N|	Assume no cooling system required
OTH-OT-NA-Y|	Assume no cooling system required
OTH-ST-ON-N|	Peer et al. (2016) water use rates for Natural Gas
OTH-ST-ON-Y|	Peer et al. (2016) water use rates for Natural Gas, no CHP
OTH-ST-PN-N|	Peer et al. (2016) water use rates for Natural Gas, recirculating ponds
OTH-ST-RC-Y|	Peer et al. (2016) rates for Natural Gas (natural draft), no CHP
OTH-ST-NA-N|	Peer et al (2016) water use rates for natural gas. Assume once through cooling system. 
OTH-ST-NA-Y|	Peer et al (2016) water use rates for natural gas. Assume once through cooling system. 
SUN-CC-NA-N|	Macknick value
SUN-ES-NA-N|	No cooling required
SUN-PV-NA-N|	No cooling required
SUN-PV-NA-Y|	No cooling required
SUN-ST-NA-N|	Macknick value
WAT-ES-NA-N|	No cooling required
WAT-HY-NA-N|	No cooling required
WAT-HY-NA-Y|	No cooling required
WND-WT-NA-N|	No cooling required
WND-WT-NA-Y|	No cooling required
NA-ES-NA-N|	No cooling required
NA-GT-NA-N|	No cooling required
NA-ST-NA-N|	Assume no cooling system required
NA-ST-NA-Y|	Assume no cooling system required

- Used 860 Cooling system info to determine cooling water quality and type. Classified as follows in this work:

Water quality codes from EIA form 860
EIA Code|	EIA Definition|	Proxy for this work|	Code
---|---|---|---
SW|	Surface Water (ex: river, canal, bay)|	Surface Water|	SW
GW|	Ground Water (ex: aquifer, well)|	Groundwater|	GW
PD|	Plant Discharge Water (ex: wastewater treatment plant discharge)|	Recycled Water|	PD
			
Water Type codes from EIA form 860			
EIA Code|	EIA Definition|	Proxy for this work|	Code
---|---|---|---
BR|	Brackish Water|	Brackish Water|	BR
FR|	Fresh Water	Freshwater|	FR
BE|	Reclaimed Water (ex: treated wastewater effluent)|	Freshwater|	FR
SA|	Saline Water|	Saline Water|	SA 

## Water use for hydroelectricity 
Water consumption and withdrawal rates for hydroelectricity were calculated by eGRID region following the methodology outlined by EG in [Grubert (2016)](https://www.sciencedirect.com/science/article/pii/S0309170816302184). Water evaporation from reservoirs is calculated using a Penman-Monteith model aggregated by statistically determined centroids for each region. This approach assumes:
- Evaporation from hydroelectric generation is presented net of the evapotranspiration that would be expected from landcover in the absence of the reservoir. 
- For reservoirs defined by the US Army Corps of Engineers as having primary purpose of hydroelectric generation, all water consumption is allocated to power production 
- For other reservoirs generating hydroelectricity but with a different primary purpose, no water consumption is allocated to power production 
