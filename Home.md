The Land Use Scanner Suriname is a land use model of Suriname, made in GeoDMS. It allocates the land use of 2050 on a grid of 250 m, starting from the land use of 2023, for two scenarios: `high_population`, and `high_population_new_infrastructure`, which adds a proposed road to Brazil and a planned dam. It is used in the VU course Land Use Modeling, next to the [Land Use Scanner demo](https://github.com/ObjectVision/LandUseModelling/wiki/Land-Use-Scanner---demo-version) of the Netherlands, and comes with an [assignment](Assignment) in which students define the suitability of each land use type themselves.

The model was first built in 2012 for the development planning of the interior of Suriname (project ATN/JF-10343-SU of the Inter-American Development Bank). Chapter 4 of the book "What is the Future for Amazonia?" describes that application: the effect of a road between Paramaribo and the Brazilian border and of the TapaJai hydropower plan on land use and resources.

## Get it running

1. Install GeoDMS 17.1 or later, as described in [Module 0 of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration).
2. [Download the model as a zip file](https://github.com/ObjectVision/LUS_Suriname/archive/refs/heads/main.zip) and unzip it in a project folder, such as `D:\prj\LUS_Suriname`. All data is in the folder `data`.
3. Open `cfg/demo.dms` in the GeoDMS GUI.
4. In the TreeView, go to `Simulations/high_population/Results/Discrete/LandUse` and open the map `Model`.

The repository comes with an empty set of suitability weights, the starting point of the assignment. The result then only shows where the claims force a change, and because many cells have the same suitability the map can show artefacts such as straight lines.

## How the model works

The Land Use Scanner combines three things per scenario: the present land use, the demand for land per land use type for the whole country (the claims), and the suitability of each cell for each type. The allocation then gives each cell the land use that fits the claims and the suitabilities best. The method is explained on the [LandUseModelling wiki](https://github.com/ObjectVision/LandUseModelling/wiki); the sections below describe how this model fills it in.

| TreeView container | What it holds |
|---|---|
| `ModelParameters` | The settings of the run; `Advanced`, which the TreeView hides by default, holds StartYear, ModelYear and the allocation settings |
| `Present` | The land use of 2023 and the maps from which the suitability is made, in the groups `LandUse`, `physical`, `material`, `accessibility`, `policy` and `DistanceDecay` |
| `ScenarioComponents/Suitability` | Per scenario and land use type the suitability map, made from weighted factors |
| `ScenarioComponents/ClaimSets` | Per scenario the claims in ModelYear |
| `Simulations` | Per scenario the results of the allocation and their evaluation |
| `Classifications`, `Geography`, `Units`, `Templates` | Class lists, the grid, units and the allocation templates |

## Land use

The model has eleven land use types. Eight are endogenous: the allocation decides where they go. Water, foreign land and other stay where they are.

| Type | Endogenous |
|---|---|
| agricultural scattered (shifting cultivation) | yes |
| builtup | yes |
| agricultural large-scale | yes |
| agricultural small-scale | yes |
| agricultural wet (mainly rice) | yes |
| forest | yes |
| swamp & savanna forest | yes |
| open area | yes |
| water | no |
| foreign | no |
| other | no |

The land use of 2023 (`Present/LandUse/model`) is the land use map of 2010 (`model_2010`), updated with the 10 m land cover map of 2023 of Impact Observatory, Microsoft and Esri, with the mining scars of Amazon Mining Watch and with the paddy rice map of GlobalRice20 (2024). A cell becomes builtup where built-up area covers at least `BuiltAreaMinPercentage` of it, open area where mining scars cover at least `MiningScarMinPercentage`, and agricultural wet where paddy rice covers at least `RiceMinPercentage`; all three are in `ModelParameters/Advanced`. The land cover map does not tell the agricultural types apart, so those come from the map of 2010.

![Land use in 2023](landuse_2023.png)

The map of 2010 was made for the first version of the model, in eight steps that are the items with a `Descr` in `cfg/demo/Present/landuse.dms`. It starts from two printed maps of CELOS, an agricultural land-use map and a vegetation map, which were georeferenced and digitised as vector data and put on the grid. The layout of the paper maps (labels, hatching and outlines) leaves cells with a wrong class; these get the class that dominates within 1 km. The classes of both maps are translated to the land use types of the model by expert judgement. The agricultural map is the base and the cells it leaves empty come from the vegetation map. Cells in the areas that WWF mapped as deforested in 2000 and 2008, mainly by gold mining, become open area, and cells outside Suriname become foreign. Built-up area comes from the density of OpenStreetMap roads: a point every 3 m along residential roads and every 15 m along other roads, counted per cell and smoothed over 500 m (the roads are now those of the Geofabrik extract of December 2026). Cells of the type other that were water in at least `WaterMinOccurrence` percent of the observations of 1984 to 2021 in the JRC Global Surface Water map become water. The places that OpenStreetMap has as a city, town, village or hamlet (Geofabrik extract of December 2026) become built-up, and the cities and towns, which are taken to be larger, also the cells around them. The cells that are still other get the type that dominates within 5 km, and sea cells outside Suriname become water.

## Suitability

The suitability of a cell for a land use type is the net benefit of that use in that cell, in dollar per hectare. A high value makes it likely that the type is allocated there; a negative value means the cell is unsuitable. For each scenario and type, `ScenarioComponents/Suitability/<scenario>/<type>/total` is the sum of six components:

| Component | Factors |
|---|---|
| CurrentLanduse | A bonus for the cells where the type is now; it keeps land use in place unless other factors outweigh it |
| neighbourhood | The share of each land use type within 1 km (`pot_km1`) and 5 km (`pot_km5`), recent forest loss within 1 and 5 km, and the built-up share of the cell |
| accessibility | Travel-cost distance to major and minor rivers, major and minor roads, towns, villages, raw materials, airports, seaports and ferries, and the population within 10 km |
| physical | Slope, elevation, soil type, river flood depth, clay and sand share, soil pH, organic carbon and surface water |
| material | Gold, bauxite and timber concessions, mining scars and mining scars within 5 km |
| policy | Protected areas |

The weights are in `cfg/demo/ScenarioComponents/high_population.dms`. Each term has the form `float32(<weight>) * <factor>`, in which most factors are scaled to at most 500 dollar per hectare; a distance factor falls linearly from 500 at the source to 0. A positive weight makes the factor attractive, a negative weight unattractive. The scenario with new infrastructure (`high_population_new_infrastructure.dms`) takes the suitability of `high_population` and adds two components per type: `proposed_road`, the distance to the proposed road, and `proposed_dam`, the distance to the dam and its impact area.

In the repository every weight is 0 except that of CurrentLanduse, so that students start from an empty set.

## Claims

The claims are the area of each endogenous type in ModelYear for the whole of Suriname. `ScenarioComponents/ClaimSets` computes them from `data/Demand/LUS_Suriname_claims.xlsx`, which holds per scenario the population in StartYear and ModelYear and a few parameters:

- builtup, small-scale and wet agriculture grow with the population, builtup also with the yearly growth of the built-up area per inhabitant;
- large-scale agriculture grows with the population and a yearly intensification;
- shifting cultivation and swamp & savanna forest lose a fixed area;
- open area grows with the strip that is cleared along the proposed roads and with the forest cleared for mining;
- forest takes the rest of the land.

The sheet Explanation of the workbook gives the sources and the reasoning per parameter. The population comes from the UN World Population Prospects 2024.

## Allocation

The model has two allocation methods, explained in the appendix of the [assignment](Assignment).

- The discrete allocation gives every cell one land use type, so that the sum of the suitabilities of the allocated cells is as high as possible while every claim is met. Forest and swamp & savanna forest may deviate from their claim by `ResidualClaimMargin`, so that a solution exists. Where cells have the same suitability, the model visits them in a random order set by `RandomSeed`. The results are in `Simulations/<scenario>/Results/Discrete/LandUse`.
- The continuous allocation gives every cell a share of each type with a logit model, balanced so that the totals meet the claims. `BetaFactor` sets how sharp the pattern is, `NrOfIterations` the number of balancing iterations; `GOF/IsConverged` tells whether the totals met the claims. The results are in `Simulations/<scenario>/Results/Continuous/LandUse`. The map `Predominant` shows only the type with the largest share in each cell, so types that spread thinly over many cells hardly show on it.

The assignment uses the discrete allocation.

## Evaluation

Per scenario, `Simulations/<scenario>/Results/Evaluation` holds:

- `Total`: the area per type now, the claim, the allocated area of both methods and how far the claims are met;
- `Local`: the present and future land use per type, `GainMaps` and `LossMaps` per type, `ChangeMaps`, `DifferenceMaps`, and `DifferenceMaps_between_scenarios`, which compares the discrete results of the two scenarios.

## Data

The maps of 2023 and the suitability factors from global sources are made on the model grid by `cfg/prepare_data.dms`; [`data/SOURCES.md`](https://github.com/ObjectVision/LUS_Suriname/blob/main/data/SOURCES.md) lists them with their licences. The other data, such as the vegetation and agricultural maps, the soil map, roads and concessions, come from the first version of the model; their source is described in the configuration where they are read.
