# Water embedded in primary energy 
Water use is assessed in terms of the water embedded in primary energy consumed at continental US power plants to generate electricity.

# Assumptions for water for primary energy 
- Using the fuel consumption (MMBTU) reported by power plants to the EIA to calculate total primary energy consumption for electricity generation (with the exception of solar and wind, which used total annual generation (MWh))
- Primary energy types for this project follow EG & KTS's classifications. The translation from reported EIA fuel types to primary energy classifications in this work are shown in the table below:

EIA Code|	EIA Definition|	This Work Classifies
---|---|---
AB|	Agricultural By-Products| Solid Biomass and RDF
ANT|	Anthracite Coal|	n/a
BFG	|Blast Furnace Gas|	Bituminous Coal
BIT	|Bituminous Coal|	Bituminous Coal
BLQ	|Black Liquor|	Solid Biomass and RDF
DFO	|Distillate Fuel Oil. Including diesel, No. 1, No. 2, and No. 4 fuel oils.|	Oil
GEO	|Geothermal|	Geothermal
JF	|Jet Fuel|	Oil
KER	|Kerosene|	Oil
LFG	|Landfill Gas|	Biogas
LIG	|Lignite Coal|	Lignite Coal
MSB	|Biogenic Municipal Solid Waste|	Solid Biomass and RDF
MSN	|Non-biogenic Municipal Solid Waste|	Solid Biomass and RDF
MWH	|Electricity used for energy storage|	n/a
NG	|Natural Gas|	Natural Gas
NUC	|Nuclear. Including Uranium, Plutonium, and Thorium.|	Uranium
OBG	|Other Biomass Gas. Including digester gas, methane, and other biomass gases.|	Biogas
OBL	|Other Biomass Liquids|	Solid Biomass and RDF
OBS	|Other Biomass Solids|	Solid Biomass and RDF
OG	|Other Gas|	Natural Gas
OTH	|Other Fuel|	Case-by-case allocation
PC	|Petroleum Coke|	Oil
PG	|Gaseous Propane|	Oil
PUR	|Purchased Steam|	Case-by-case allocation
RC	|Refined Coal|	Bituminous Coal
RFO	|Residual Fuel Oil. Including No. 5 & 6 fuel oils and bunker C fuel oil.|	Oil
SC	|Coal-based Synfuel. Including briquettes, pellets, or extrusions, which are formed by binding materials or processes that recycle materials.|	Bituminous Coal
SGC	|Coal-Derived Synthesis Gas|	Bituminous Coal
SGP	|Synthesis Gas from Petroleum Coke|	Oil
SLW	|Sludge Waste|	Solid Biomass and RDF
SUB	|Subbituminous Coal|	Subbituminous Coal
SUN	|Solar|	Solar
TDF	|Tire-derived Fuels|	Solid Biomass and RDF
WAT	|Water at a Conventional Hydroelectric Turbine and water used in Wave Buoy Hydrokinetic Technology, current Hydrokinetic Technology, Tidal Hydrokinetic Technology, and Pumping Energy for Reversible (Pumped Storage) Hydroelectric Turbines.|	Hydropower
WC	|Waste/Other Coal. Including anthracite culm, bituminous gob, fine coal, lignite waste, waste coal.|	Bituminous Coal
WDL	|Wood Waste Liquids, excluding Black Liquor. Including red liquor, sludge wood, spent sulfite liquor, and other wood-based liquids.|	Solid Biomass and RDF
WDS	Wood/Wood Waste Solids. Including paper pellets, railroad ties, utility polies, wood chips, bark, and other wood waste solids.|	Solid Biomass and RDF
WH	|Waste Heat not directly attributed to a fuel source|	Case-by-case allocation
WND	|Wind|	Wind
WO	|Waste/Other Oil. Including crude oil, liquid butane, liquid propane, naphtha, oil waste, re-refined moto oil, sludge oil, tar oil, or other petroleum-based liquid wastes.|	Oil 

- Total water use from EG & KTS for each primary energy source are applied to calculate national average water use rates for each primary energy consumed (by dividing by total annual energy consumption for electricity generation), with the exception of Oil and Natural Gas
- Water use for primary energy consumption includes the water embedded in the production, processing, transport, and conversion (excluding power plant cooling) lifecycle stages
- Calculated water use rates were then applied by fuel type to each power plant's reported primary energy consumption to the EIA
- For Oil and Natural Gas, an average water use rate was calculated using lifecycle data from EG & KTS for total energy consumption for electricity. This was done to eliminate error in accounting for system losses at the production & transport lifecycle stages. This water use rate was then applied to primary energy consumption reported to the EIA.  
- Water use rates for power plants consuming coal are specific to coal provinces as defined by EG (or regions, see [below](##coal-provinces))
- Both consumption and withdrawal are calculated using average water use rates
- Water use is also categorized by water quality (fresh, brackish, etc.) and water type (surface, ground, etc.) for each power plant
- Water use for hydropower is treated seperately (see [below](##primary-energy-water-use-for-hydroelectricity)) 
- Water use is summed across eGRID regions

# Further details on assumptions

## Coal provinces 
Coal used in electricity generation is separated regionally (by state groupings) into coal provinces that cover regions producing coal in the continental US following EG & KTS's definitions. Water use rates for each coal province and coal type (i.e., bituminous, lignite, subbituminous) from EG & KTS are used. The provinces are defined in the table below:

Province| Abbreviation in Code| States 
---|---|---
Northern Great Plains | NGP | MT, ND, WY
Appalachia/Eastern| APP | AL, eastern KY, MD, OH, PA, TN, VA, WV
Interior | INT | AR, IL, IN, KS, western KY, MO, OK
Gulf Coast | GFC | LA, MS, TX
Rocky Mountain Region | RMR | AZ, CO, NM, UT

Imported coal from countries outside the US was aggregated into a single category for each grade of coal and the average water use rate for that coal type was applied. 

Eastern and Western Kentucky coal mines were determined based on the county the coal mine was in. The following table describes the Kentucky counties found in the EIA database and the East-West classification used in this work. 

FIPS County ID| County Name| E-W Classification used in this work
---|---|---
13| Bell County| East
19| Boyd County| East
25| Breathitt County| East
51| Clay County| East
59| Daviess County| West
65| Estill County| East
71| Floyd County| East
95| Harlan County| East
107| Hopkins County| West
115| Johnson County| East
119| Knott County| East
121| Knox County| East
127| Lawrence County| East
131| Leslie County| East
133| Letcher County| East
139| Livingston County| West
149| McLean County| West
153| Magoffin County| East
159| Martin County| East
177| Muhlenberg County| West
183| Ohio County| West
193| Perry County| East
195| Pike County| East
203| Rockcastle County| East
217| Taylor County| West
225| Union County| West
233| Webster County| West
NA| Based on coal mine name, county is Daviess County, FIPS ID 59| West

## Primary energy water use for hydroelectricity
Water embedded in hydroelectric generation is not considered for water embedded in primary energy calculations. 

