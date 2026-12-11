# Land Use Scanner exercise and assignment

SPINlab, Vrije Universiteit Amsterdam, and Object Vision

Looking into the future has fascinated mankind for ages. With the advent of computers we do not even need a crystal ball anymore to foresee how a country will look like in say 30 years time. Now, regular desktop pcs have enough computing power to help simulate future land use. All that is needed is a set of spatial data, modelling software and some thoughts on which spatial developments you expect are going to happen in the coming decades. The latter is of course the tricky part. By looking at current developments we may distil trends that are likely to continue for the coming 5 years, but looking much further is risky at best. Many uncertainties prevail: Will population growth come to a halt? Will economic development be slow? Will society prefer ecological sustainability or economic prosperity? What will be the role of the government in steering socio-economic developments?

A much favoured approach to deal with the uncertainties relating to future spatial developments is the use of scenarios. By describing several opposing views on the future we can simulate a broad range of spatial developments, thus offering a full overview on possible land-use alterations. Each individual outlook for the future will not necessarily contain the most likely prospects, but as a whole the simulations provide the bandwidth of possible land-use changes. The individual scenarios should in fact not strive to be as probable as possible, but should stir the imagination and broaden the view on the future. Important elements are: plausible unexpectedness and informational vividness (Xiang and Clarke, 2003).

> *Simulating the future has only recently become part of science.*

In this assignment you will be asked to simulate future land use in Suriname with an actual land-use model according to a specific scenario of socio-economic developments. First we will introduce the *Land Use Scanner* model that you are going to use. After this introduction you will explore the model in a hands-on exercise. When you are familiar with the model's main functions you will start the actual assignment.

## Introducing the Land Use Scanner

In this assignment we will use the *Land Use Scanner*, an integrated land-use model that has been used for various policy related research projects. Early applications include, amongst others, the simulation of future land use following different scenarios (e.g. Borsboom-van Beurden et al., 2007) and the evaluation of alternatives for a new national airport (Scholten et al., 1999). The model has been used in many outlooks on the future relating to a range of planning themes, such as: water management (Dekkers and Koomen, 2007; De Moel et al., 2011); climate change (Koomen et al., 2008); the prospects of agricultural land use in the Netherlands (Koomen et al., 2005); and the development and evaluation of regional spatial strategies (Koomen et al., 2011). Apart from these Dutch applications, the model has also been applied in several European countries (Hoymann, 2010; Te Linde et al., 2011; Schotten et al., 2001) and also in Honduras and Bangladesh. The GeoDMS framework underlying Land Use Scanner is also used in the EU-ClueScanner model that was developed for the European Commission and that now covers the 27 member states of the European Union at a 100 meter resolution (Lavalle et al., 2011). A full account of the original model is provided by Hilferink and Rietveld (1999), whereas recent applications are documented in a book by Koomen and Borsboom-van Beurden (2011). For an extensive overview of all publications which are related to *Land Use Scanner*, the reader is referred to https://spinlab.vu.nl.

The Land Use Scanner is a GIS-based model that simulates future land use. Unlike many other land-use models its objective is not to forecast the dimension of land-use change but rather to integrate and allocate future land-use claims from different sector-specific models. The model offers an integrated view on all types of land use. It deals with urban, natural and agricultural functions, distinguishing 11 land-use types. The model is grid-based and uses 4,029,750 cells of 250 by 250 meter to cover Suriname.

![Current land use in Suriname in 2023](landuse_2023.png)

*Current land use per cell, in the start year 2023.*

The model simulates future land use, based on the following main components:

- the present situation;
- estimates of future land use demand for the whole of Suriname (land-use claims); and
- suitability for a certain land use per grid cell.

The following sections describe each of these elements.

### a) Present situation

In the *Land Use Scanner* the present situation is described by:

- current (i.e. 2023) land use;
- physical maps showing the physical characteristic of the grid cells: in this model elevation, slope, soil, flood depth, clay and sand share, soil pH, organic carbon and surface water are used;
- material maps showing the location of the bauxite, gold and timber concessions and the mining scars;
- accessibility maps, these maps provide a relative measure for accessibility to several phenomena, for example to roads, rivers, towns, seaports and ferries. The accessibility measure is a function of the landuse type of a location and the slope. The population within 10 km is also included;
- policy maps showing operative (government) policies based on restrictions (yes or no); and
- distance decay maps showing, around each cell, the share of each land-use type and the amount of recent forest loss and mining scars nearby.

### b) Regional demand

The demand for land per land-use type for the whole of Suriname is computed from the population and a few assumptions in the file `data/Demand/LUS_Suriname_claims.xlsx`. In larger applications sector-specific models of specialized institutes, such as housing and employment models, provide these projections. They are called claim sets in the model.

### c) Local suitability

Suitability is a crucial component in the allocation of future land use. This suitability of a location (grid cell) can be interpreted as the net benefits that a land-use function derives from that specific location and are expressed in Dollars per hectare. A high suitability for a certain land-use type leads to a high probability that this land-use type gets allocated. The value of a grid cell in a suitability map can also be negative indicating that the cell is highly unsuitable for a certain land use. For every location the suitability or attractiveness for the different land-use types is described, based on a number of site specific characteristics. The factors influencing this suitability are divided in six groups:

1. current land use;
2. neighbourhood;
3. accessibility;
4. physical;
5. material;
6. policy.

The importance of each contributing factor is dependent on the scenario and weighted in a script, as will be explained in the exercise.

### d) Allocation of future land use

The demand for land is matched with the supply of suitable land, resulting in a simulated future land use for each grid cell. This process is called allocation. The *Land Use Scanner* is able to use two different descriptions of land use per cell in the allocation process:

1. a *continuous* description using heterogeneous cells to indicate the amount of land for each land-use type present at a specific location.
2. a *discrete* description using homogenous cells to indicate the single dominant land use at a particular location.

Each description of land use has its own allocation procedure. The continuous allocation uses a logit function to calculate the most probable land use at that location, whereas the discrete allocation uses a spatial optimisation procedure that is solved through a form of linear programming. Appendix 1 briefly explains these different allocation procedures.

The outcomes of the continuous model version can be interpreted as the expected proportions of land to be used for the various types of land use. The predominant land-use maps depicting these results are similar to the outcomes of the discrete allocation process.

This assignment uses the discrete allocation procedure. In the discrete allocation every cell gets a single value representing the expected land use type.

The spatial developments of a number of specific land-use types (water, other and foreign) are not simulated through the allocation module, because they are either absent or having a very confined, local appearance. These keep the land use of the current map.

The functioning of the model is summarised below.

![Figure 1: regional demand and local suitability go into the allocation, which gives the future land use](lus_schema.png)

*Figure 1.*

## Exercise: Getting to know the Land Use Scanner

To familiarize yourself with the *Land Use Scanner* model we ask you to go through this simple exercise. Read the exercise carefully!

Each time an Action of your part is required during this exercise, the symbol Ⓐ (a circled A) will be printed at the start of the paragraph. After having completed all steps you should be able to use all basic functions of the model.

### e) Getting started

Ⓐ Install GeoDMS 17.1 or later, as described in [Module 0 of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration), [download the model as a zip file](https://github.com/ObjectVision/LUS_Suriname/archive/refs/heads/main.zip) and unzip it in a project folder, such as `D:\prj\LUS_Suriname`. All data is in the folder `data`. Then start the *Land Use Scanner* model: start the GeoDMS GUI, choose File > Open Configuration and select `cfg/demo.dms` in the project folder.

The model should now display the blank starting page of the GeoDMS GUI, with the opened configuration and the GeoDMS version in the title bar. Beneath the title bar you find:

- the menu bar with several pull down menus,
- the address bar, which shows the path of the item you select,
- a currently empty toolbar that can contain window-specific tools,
- on the left hand side a TreeView that allows you to navigate through the spatial data collection,
- in the middle a currently empty data view area (for displaying tables and maps),
- on the right hand side the Detail Pages panel that shows detailed information about the item you select, and
- at the bottom an event log with the messages of the GeoDMS, and below it a status bar that can present hints and status information.

We will concentrate on the TreeView, since that provides the easiest access to the model.

### f) Viewing spatial data

The *Land Use Scanner* contains a number of spatial data sets. These can be viewed by browsing through the TreeView.

Ⓐ 1. Start by clicking on the arrow in front of the container (directory) called "Present" and again on the arrow in front of the subsequent "LandUse" container. This container contains amongst others the data-layer `model` that describes the current land use. The small globes indicate that a map of the data-layer can now be drawn in the data-view area.

Ⓐ 2. The container `per_type` contains maps for each individual land use type. View several land-use maps by trying out all three possible ways to draw a map view:

- by double-clicking on any of the data layer names. This option allows multiple data layers to be drawn in the same map view window.
- by activating (clicking on) the data layer and then simultaneously pressing the Ctrl+M key combination. This option will open a new map view window for every data layer.
- by giving a right mouse-click on the data layer and selecting the Map View option from the appearing menu. This option will open a new map view window for every data layer.

Note that a legend appears on the right hand side with the land use type, for the layer `model`, or with an indication (yes/no) if a cell is of the selected land use type or not. A last column in this legend contains the area of each class in km² (in GeoDMS 17 the number of cells). Because the dimension of a cell is 250\*250 meters each cell equals 6.25 hectares. A right mouse-click on the layer in the legend gives a menu with the option Show Statistics, which shows some basic statistics of the layer.

The palette of a map layer can be edited with the option Edit Palette in that same menu, to change the classification and colour, but we will not spend time on that (information about this can be found in the GeoDMS documentation on https://geodms.nl).

![The GeoDMS GUI with the map of the current land use, Present/LandUse/model (GeoDMS 20.31)](gui_map.png)

3. The toolbar now contains several standard GIS-functions like:

- zoom in (by drawing a rectangle);
- zoom out (by clicking on a location in the map);
- pan (by holding the left mouse button down in the map and dragging);
- get info;
- set to full extent;
- copy visible area to clipboard; and
- toggle scalebar (show or hide it).

Ⓐ Explore these functions to familiarize yourself with their possibilities. See for a description of all tools the GeoDMS documentation on https://geodms.nl.

Ⓐ 4. The *Land Use Scanner* also contains a collection of spatial data sets that are relevant for the simulation of future land use. These sets are considered when suitability is defined.

Take 10 minutes to browse through the containers `physical`, `material`, `accessibility`, `policy` and `DistanceDecay` in the container `Present`. You will find physical maps with elevation, slope, soil conditions, flood depth, clay and sand share, soil pH, organic carbon and surface water. The material maps contain information about the gold, bauxite and timber concessions and the mining scars. The accessibility maps give a measure of the accessibility of certain phenomena, where accessibility is a combination of distance and terrain conditions, and the share of the population within 10 km. The protected areas can be found under the policy maps. The distance decay maps show the land use and the recent forest loss and mining scars in the neighbourhood of each cell. The Detail Pages show the description (Descr) of the data layer you selected, and the file `data/SOURCES.md` in the model folder lists the data from global sources.

### g) Defining suitability

Future scenarios and policy alternatives are implemented in the *Land Use Scanner* through sets of maps that reflect suitability and exogenous developments and a table with land-use claims. In the assignment that follows this exercise these scenarios will be introduced. Now we will first explore the model, starting with the way suitability is included in the model.

Ⓐ 1. Start by opening the high_population scenario. This can be found in the container `ScenarioComponents/Suitability/high_population`. Here you see, in the container `builtup`, the factors influencing the local suitability for the land-use class "builtup": `CurrentLanduse`, `neighbourhood`, `accessibility`, `physical`, `material` and `policy`. The last item in this list is the total suitability, `total`, this is the sum of all the suitabilities for this land-use class. Open the map `total` and write down the minimum and maximum value in the statistics.

Ⓐ 2. Inspect the definition of the suitability map that you opened by right-clicking on the appropriate data layer and selecting the Open in Editor option. You may also hit the Ctrl+E keys after selecting the data layer. This will open a text editor at the line of the script that defines the data layer you just opened. Note that this option will only work when you properly refer to the text editor of your choice. This reference is made in the Local machine Options, available from the Settings menu (Settings > Local machine Options). The options window has a section Configuration File Editor with a button with a folder icon, to select the program of your editor, and a button Set default parameters for editor, which fills in the parameters that the GeoDMS passes to the editor.

We recommend Notepad++ (downloadable from https://notepad-plus-plus.org/downloads), which the GeoDMS Academy uses too. The GeoDMS installation also contains a GeoDMS language extension for Visual Studio Code. For Notepad++ the appropriate line number and file name are provided to the editor by means of the parameters (`"%F" -n%L`). Make sure that the correct pathname is used to refer to the location where the editor is installed.

![The Local machine Options window, with the editor in the section Configuration File Editor](gui_local_machine_options.png)

3. All the high_population suitability maps are defined in a single compact text file with the name `high_population.dms`, in the folder `cfg/demo/ScenarioComponents`. The file looks like this:

```
// builtup
container builtup
{
  attribute<dollar_ha> CurrentLanduse (Geography/Suriname250mGrid) :=
    float32(1.0) *  (Present/LandUse/model == Classifications/LU/luModel/V/builtup
      ? value(7500, dollar_ha)
      : value(   0, dollar_ha));
  ...
  attribute<dollar_ha> accessibility (Geography/Suriname250mGrid) :=
      float32(0.0) * (max_elem(500[dollar_ha] - value(50  , dollar_ha) * Present/accessibility/River_major, 0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(50  , dollar_ha) * Present/accessibility/River_minor, 0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(10  , dollar_ha) * Present/accessibility/Road_major,  0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(50  , dollar_ha) * Present/accessibility/Road_minor,  0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(10  , dollar_ha) * Present/accessibility/Town,        0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(50  , dollar_ha) * Present/accessibility/Village,     0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value(10  , dollar_ha) * Present/accessibility/materials,   0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value( 5  , dollar_ha) * Present/accessibility/airport,     0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value( 5  , dollar_ha) * Present/accessibility/seaport,     0[dollar_ha]))
    + float32(0.0) * (max_elem(500[dollar_ha] - value( 5  , dollar_ha) * Present/accessibility/ferry,       0[dollar_ha]))
    + float32(0.0) * Present/accessibility/population_10km * 500[dollar_ha];
```

*Part of the high_population.dms suitability script: the container builtup with its CurrentLanduse and accessibility parts. The parts neighbourhood, physical, material and policy that follow have the same form, and total is the sum of the six parts.*

It contains a header and a series of text lines relating to the actual suitability of the various land-use functions. See for example the suitability script of the "builtup" land-use function in the code above.

A function's suitability is distinguished in values related to:

1) current land use;
2) neighbourhood maps (distance decay maps);
3) accessibility maps;
4) physical maps;
5) material maps; and
6) policy maps.

These six segments are separately indicated under each land-use function.

Each line is a term of the form `float32(<weight>) * <factor>`, in which most factors are scaled to at most 500 dollar per hectare: a distance factor falls linearly from 500 at the source to 0. The weight is the number between the brackets after `float32`. Note that most available spatial datasets are included in the script, but apart from the one that relates to current land use all weights (the numbers after `float32(`) are set to zero. This means that the suitability of a land-use function is currently only related to present land use. This is a good start because we normally want to preserve land-use functions on their current location. Remember that we will simulate the total of current land use and additional claims on a blank map. To include the preferred locations for the future development of specific land-use functions we will however need to add values to the relevant datasets. Doing this in a structured way that is coherent with the storyline of the scenario is the objective of the upcoming assignment. For now we will only practice adjusting the script.

Please only adjust the weights, so do not for example change the other numbers in a term, such as the 500 and the 50 in `max_elem(500[dollar_ha] - value(50, dollar_ha) * Present/accessibility/River_major, 0[dollar_ha])`, which set the scale of the factor and how fast it falls with distance.

As a guideline, you can use the following values for indicating the importance of the various datasets/policies/maps:

| Importance | Value |
|---|---|
| Not important | 0.0 |
| Somewhat important | 0.5 |
| Important | 1.0 |
| Very important | 2.0 |

Of course, you are free to choose values outside these guidelines. For example, if you really want to stress the importance, you could set the value to 3.0 and see what the effect is on your simulation result. If a factor has a negative effect on the suitability you can use negative values. For example the fact that an area is protected is very important for the suitability of that land, but it diminishes the suitability. In this case you should use a negative value. The header of the script puts it as "first attractive (+), then unattractive (−)": a positive weight makes a factor attractive, a negative weight makes it unattractive.

Ⓐ Scroll down to the part of the `high_population.dms` script that relates to the function "builtup" land use, which is indicated by the comment `// builtup`. Change the weights for the accessibility to major roads, minor roads, town and airport (the lines with `Present/accessibility/Road_major`, `Road_minor`, `Town` and `airport`) from 0 to 1. Save `high_population.dms` in the editor.

Ⓐ Reopen the *Land Use Scanner* by hitting the ALT and R keys simultaneously or by going to the File dropdown menu and choosing Reopen current Configuration.

Note that reopening the *Land Use Scanner* allows the model to take your update in the suitability-script into account. You can now redraw the changed suitability map for "builtup" land use in the high population scenario. If you open the `accessibility` map you see what the accessibility factors will contribute to the total suitability for this land use type. To see the total suitability for the land use type you must open the `total` map.

Ⓐ Compare the current minimum and maximum values with the original ones that you wrote down in step 1. Have the values changed as you expected them to? Also check whether the pattern reflects that of the underlying data-layers by adding these to the map view.

### Other scenario components

Apart from suitability, scenarios are defined through their exogenous land-use developments and land-use claims.

1. The container `ScenarioComponents/Suitability/high_population_new_infrastructure` contains the extra suitability components in case new infrastructure (a road and a dam) is constructed: per land-use type `proposed_road` and `proposed_dam`. These extra suitabilities are added to the suitabilities you have defined in the container `high_population`, in the `total` of each land-use type.
2. Each land-use function demands a certain surface area. For each scenario, the demand per land-use type may vary. For example, in a scenario with higher population growth, it is presumable that more space will be needed for residential areas, thus the land-use claim (in hectares) for "builtup" will be higher. The container `ScenarioComponents/ClaimSets/high_population` contains the land-use claims for each land-use type, in `ClaimHa`. The model computes them from the population and a few assumptions in the file `data/Demand/LUS_Suriname_claims.xlsx`.

Note that in this model forest takes the land that the other land-use types do not claim, so that all land-use claims add up to the amount of land available (the current land use).

### Simulating future land use

Ⓐ 1. In the TreeView, click on Simulations > high_population. Within this container you will find a `Results` container. When you open this container, you will see three subcontainers: `Continuous`, `Discrete` and `Evaluation`. This assignment uses the discrete allocation, so the container `Discrete/LandUse` contains the result maps: `Model` with all eleven land-use types for 2050 and `Endogenous` with the eight types that the model allocates, and `per_type` with a map for each of them. The container `Continuous/LandUse` contains the hectares per cell of each endogenous type in `Endogenous`, and the map `Predominant`.

2. The container `Evaluation` contains a set of evaluation measures, which are described below:

3. Four table-containers in `Evaluation/Total`: `CurrentLanduse`, `TotalDemand`, `AllocatedLanduse_Discrete` and `DemandRealisation_Discrete`. The last one gives the share of each claim that the allocation realises. Each of them has a continuous counterpart, such as `AllocatedLanduse_Continuous`.

Ⓐ 4. Double-click on the container label `AllocatedLanduse_Discrete` and a table listing allocated land use in hectares will be drawn in the DataView.

Ⓐ Copy-Paste the contents of this table to Excel by clicking on the Copy-Paste icon now visible in the Toolbar and then selecting Edit > Paste (or CTRL+V) in Excel. Using both current and allocated land use, you can numerically see the differences between the endogenous land use in 2023 and in 2050 and calculate percentages et cetera.

- The container `Evaluation/Local` contains maps. The containers `GainMaps` and `LossMaps` contain each eight maps of the endogenous land-use types: the gain maps show the locations where a land-use type appears between 2023 and 2050, the loss maps the locations where it disappears. The container `ChangeMaps` shows both in one map per type. The containers `CurrentLanduse` and `FutureLanduse` show where each type is now and in 2050, and `DifferenceMaps` gives the difference in hectares per cell between the continuous allocation and the present. The container `DifferenceMaps_between_scenarios` compares the results of the two scenarios.

Ⓐ 5. Familiarise yourself with these evaluation measures by opening several maps, see if you understand the interpretations of the maps you open.

As soon as you draw the map of land use in 2050 (`Results/Discrete/LandUse/Model`) or use one of the evaluation measures, the model will run the scenario and calculate the results. This may take half a minute or more. After the results have been calculated, they are kept in memory and therefore opening other evaluation measures or displaying other allocated land use will go fast.

### Closing a session

Ⓐ In the menu-bar, click on File > Quit.

## Assignments: Modelling the future of Suriname

Now you are familiar with the model it is time to bring this new-found knowledge into practice. You are provided with a fully functional copy of the *Land Use Scanner* that already contains a basic reference to a socio-economic scenario. This scenario is based on the assumption that there will be a high increase in population. Scenario-specific land-use claims have been added to the model and all available spatial datasets are included in the suitability maps. There is also a variant for this scenario in which new infrastructure (a proposed road to Brazil and a planned dam) is developed. This is the high_population_new_infrastructure variant.

Background reading. For the original application of this model in 2012, with the proposed road to Brazil and the TapaJai hydropower plan, read chapter 4 of the book "What is the Future for Amazonia?": "Spatial implications of new road infrastructure for the use of land and resources in Suriname: Land Use Scanner", by Martin van der Beek, Ronnie Lassche and Mathilde Molendijk (see the reference list).

The following two alternatives can be calculated

1. High population
2. High population with new infrastructure

No weights have been added to these maps however. The land-use claims and suitability maps are combined in the allocation module and results are available from the Simulations container.

> It is your task to simulate the future of Suriname according to a specific scenario alternative. For this assignment you are asked to:
>
> simulate land-use patterns according to one of the two scenario alternatives by *selecting and weighing* the various components of the suitability maps in order to get a plausible landuse pattern for Suriname in 2050.

## Assignment: Simulate land use according to a scenario

To generate maps related to Suriname land use in 2050 we request you to do the following:

1. All group-members should take a look at the list with available spatial data as included in the table below.

Specify the relevance of each relevant dataset on a scale from 0.5 (minor importance) to 2 (very important), as in the guideline of the exercise, with a negative value for a factor that makes a location unattractive. Non-relevant datasets should keep the value 0.

| Main group | Theme | Data | Values in scripts |
|---|---|---|---|
| Landuse | current landuse | agricultural_scattered | |
| | | builtup | |
| | | agricultural_large_scale | |
| | | agricultural_small_scale | |
| | | agricultural_wet | |
| | | forest | |
| | | swamp_savanna_forest | |
| | | open_area | |
| neighbourhood | potential 1 km | agricultural_scattered | |
| | | builtup | |
| | | agricultural_large_scale | |
| | | agricultural_small_scale | |
| | | agricultural_wet | |
| | | forest | |
| | | swamp_savanna_forest | |
| | | open_area | |
| | potential 5 km | agricultural_scattered | |
| | | builtup | |
| | | agricultural_large_scale | |
| | | agricultural_small_scale | |
| | | agricultural_wet | |
| | | forest | |
| | | swamp_savanna_forest | |
| | | open_area | |
| | forest loss | forest_loss_km1 | |
| | | forest_loss_km5 | |
| | builtup share | builtup_share | |
| accessibility | rivers | river_major | |
| | | river_minor | |
| | road | road_major | |
| | | road_minor | |
| | populated places | town | |
| | | village | |
| | | population_10km | |
| | other | materials | |
| | | airport | |
| | | seaport | |
| | | ferry | |
| physical | landscape | slope | |
| | | elevation | |
| | soiltype | soil | |
| | flooding | flood_depth | |
| | soil properties | clay_share | |
| | | sand_share | |
| | | soil_ph | |
| | | organic_carbon | |
| | surface water | surface_water_share | |
| material | minerals | gold | |
| | | bauxite | |
| | timber | timber | |
| | mining scars | mining_scars | |
| | | mining_scars_km5 | |
| policy | protected areas | protected | |
| new_infrastructure | proposed_road | accessibility (road_proposed) | |
| | proposed_dam | accessibility (dam) | |
| | | dam_impact_area | |

2. Discuss the possibly conflicting views on the relevance of the spatial datasets in your group and decide upon a joint valuation of the components that make up your suitability maps.
3. The next step is to actually adjust the suitability maps for all *individual land-use types* in your scenario. You can do this by changing the appropriate values in the suitability-script (e.g. `high_population.dms`) in the text editor. As a start you can use the values that you agreed upon in the previous step. Note that the data-layers that are important for a scenario in general are not necessarily relevant for all individual land-use types. Some data-layers will be important for urban functions others for nature etcetera.

Keep in mind that the suitability values reflect the net benefits of a certain location for a specific land-use type. This should provide a rationale (as well as limits) for your range of suitability values.

Finally, save the script and reopen the configuration (File > Reopen current Configuration, or ALT+R), because the *Land Use Scanner* has to read the script again (re-opening the map window will not run the script).

4. Take a look at the resulting suitability maps per land-use function and discuss whether these are coherent with your initial thoughts on the scenario. Results can be analysed by comparing saved bitmaps and statistics of the situation before and after you change the script.
5. Simulate future land use by running the appropriate simulation (e.g. Simulations > high_population or high_population_new_infrastructure). Check the resulting maps on consistency with the storylines of scenario, e.g. by making maps that depict the land use and the changes from the current land use. Discuss which adjustments are needed.
6. Adjust the suitability maps and rerun the model until the results correspond with your views on the scenario.
7. Summarize the results by making characteristic maps of future land use. Make use of the possibilities for creating evaluation maps that describe land use, the changes as compared to the current situation and impacts on protected areas (for example by adding the map `Present/policy/protected` to a map of the future land use).
8. Prepare a Powerpoint-presentation of 5-10 minutes with your group in which you offer your selection of relevant maps. Discuss the results in terms of: the rationale for the weights you applied to the suitability data layers, the validity of your results, possible shortcomings in the simulation process, and its general usefulness for policy-purposes.

## References

Please note that most of the listed references and additional information are available from https://spinlab.vu.nl.

Borsboom-van Beurden, J.A.M., Bakema, A. and Tijbosch, H. (2007) A land-use modelling system for environmental impact assessment; Recent applications of the LUMOS toolbox. Chapter 16 in: Koomen, E., Stillwell, J., Bakema, A. and Scholten, H.J. (eds.), Modelling land-use change; progress and applications. Springer, Dordrecht, pp. 281–296.

Dekkers, J.E.C. and Koomen, E. (2007) Land-use simulation for water management: application of the Land Use Scanner model in two large-scale scenario-studies. Chapter 20 in: Koomen, E., Stillwell, J., Bakema, A. and Scholten, H.J. (eds.), Modelling land-use change; progress and applications. Springer, Dordrecht, pp. 355–373.

De Moel, H., Aerts, J.C.J.H. and Koomen, E. (2011) Development of flood exposure in the Netherlands during the 20th and 21st century. Global Environmental Change 21 (2): 620–627.

De Nijs, T., Crommentuijn, L., Farjon, H., Leneman, H., Ligtvoet, W., De Niet, R. and Schotten, K. (2002) Vier scenario's van het Landgebruik in 2030, Achtergrondrapport bij de Nationale Natuurverkenning 2, RIVM rapport 408764 003, RIVM, Bilthoven.

Hoymann, J. (2010) Spatial allocation of future residential land use in the Elbe River Basin, Environment and Planning B: Planning and Design 37(5): 911–928.

Hilferink, M. and Rietveld, P. (1999) Land Use Scanner: An integrated GIS based model for long term projections of land use in urban and rural areas. Journal of Geographical Systems 1(2): 155–177.

Koomen, E., Kuhlman, T., Groen, J. and Bouwman, A. (2005) Simulating the future of agricultural land use in the Netherlands. Tijdschrift voor Economische en Sociale Geografie 96 (2): 218–224.

Koomen, E., Loonen, W. and Hilferink, M. (2008) Climate-change adaptations in land-use planning; a scenario-based approach. In: Bernard, L., Friis-Christensen, A. and Pundt, H. (eds.), The European Information Society; Taking Geoinformation Science One Step Further. Springer, Berlin, pp. 261–282.

Koomen, E., Koekoek, A. and Dijk, E. (2011) Simulating land-use change in a regional planning context. Applied Spatial Analysis and Policy 4 (4): 223–247. doi: 10.1007/s12061-010-9053-5.

Koomen, E and Borsboom-van Beurden, J. (2011) Land-use modelling in planning practice. GeoJournal Library Vol. 101, Springer, Dordrecht.

Lavalle, C., Baranzelli, C., Batista e Silva, F., Mubareka, S., Rocha Gomes, C., Koomen, E. and Hilferink, M. (2011) A High Resolution Land use/cover Modelling Framework for Europe: introducing the EU-ClueScanner100 model. In: Murgante, B., Gervasi, O., Iglesias, A., Taniar, D., Apduhan, B.O. (eds.) Computational Science and Its Applications, ICCSA 2011, Part I, Lecture Notes in Computer Science vol. 6782, Springer-Verlag Berlin Heidelberg, pp: 60–75.

Loonen, W. and Koomen, E. (2009) Calibration and validation of the Land Use Scanner allocation algorithms, PBL publication number 550026002, Netherlands Environmental Assessment Agency (PBL), Bilthoven.

Scholten, H.J., Van de Velde, R., Rietveld, P. and Hilferink, M. (1999), Spatial information infrastructure for scenario planning: the development of a land use planner for Holland, In: Stillwell, J., S. Geertman, S. Openshaw (eds.), Geographical Information and Planning: 112–134, Springer-Verlag, Berlin.

Schotten, C.G.J., Heunks, C., Wagtendonk, A.J., Buurman, J.J.G, De Zeeuw, C.J., Kramer, H. and Boersma, W.T. (2001) Simulating Europe in the 21st century. NRSP-2 report 00-22. BCRS, Delft.

Te Linde, A.H., Bubeck, P., Dekkers, J.E.C., de Moel, H., Aerts, J.C.J.H. (2011) Future flood risk estimates along the river Rhine. Natural Hazards and Earth System Sciences 11: 459–473.

Van der Beek, M., Lassche, R. and Molendijk, M. Spatial implications of new road infrastructure for the use of land and resources in Suriname: Land Use Scanner. Chapter 4 in: What is the Future for Amazonia?

Xiang, W.N. and Clarke, K.C. (2003) *The use of scenarios in land-use planning*, Environment and Planning B 30: 885–909.


## Appendix 1 *Land Use Scanner* Background

The *Land Use Scanner* employs two approaches to simulate the probability that a certain location is chosen for a specific land use. These two approaches, continuous and discrete, are described below in different paragraphs. An extensive discussion on both allocation approaches and a comparison of their performance is provided in a report by Loonen and Koomen (2009).

A crucial variable for both approaches is the suitability $s_{cj}$ for land use of type j in grid cell c. This suitability can be interpreted to represent the net benefits (benefits minus costs) of land-use type j in cell c. The higher the benefits (suitability) for land-use type j, the higher the probability that the cell will be used for this type. The economic rationale that motivates this choice behaviour resembles the actual functioning of the land market. The model is furthermore constrained by two conditions: the overall demand for the land-use functions which is given in the initial claims and the total amount of land which is available for each function.

### Continuous allocation

The original, continuous model employs a logit-type approach, derived from discrete choice theory. Nobel prize winner McFadden has made important contributions to this approach of modelling choices between mutually exclusive alternatives. In this theory, the probability that an individual selects a certain alternative is dependent on the utility of that specific alternative, in relation to the total utility of all alternatives. This probability is, given its definition, expressed as a value between 0 and 1, but it will never reach these extremes. When translated into land use, this approach explains the probability of a certain type of land use at a certain location, based on the utility of that location for that specific type of use, in relation to the total utility of all possible uses. The utility of a location is in our case expressed as the suitability for a certain use. In combination with the constraints related to demand for land and the amount of available land per cell the following doubly constrained logit-model can be formulated:

$$M_{cj} = a_j \cdot b_c \cdot e^{\beta \cdot s_{cj}}$$

In which:

$M_{cj}$ is the expected amount of land in cell c that will be used for land-use type j.

$a_j$ is the demand balancing factor that ensures that the total amount of allocated land for land-use type j equals the sector-specific claim.

$b_c$ is the supply balancing factor that makes sure the total amount of allocated land in cell c does not exceed the amount of land that is available for that particular cell.

$\beta$ is a parameter that allows for the tuning of the model. A high value for $\beta$ makes the suitability more important in the allocation and will lead to a more varied land-use pattern, strongly following the suitability pattern. A low value will produce a more homogenous land-use pattern, with similar shares of each type in every cell.

$e$ is the base for natural logarithms (=2.71828).

$s_{cj}$ is the suitability of cell c for land-use type j, based on its physical properties, operative policies and neighbourhood relations.

The outcomes of the model are thus based on various external model results, a probability approach and many operational choices of the model user. The results should therefore not be interpreted as an exact prediction for a particular location but rather as a probable spatial pattern of land-use change.

### Discrete allocation

The discrete allocation approach allocates equal units of land (cells) to those land-use types that have the highest suitability, taking into account the regional land-use demand. This discrete allocation problem is solved through a form of linear programming. The solution of which is considered optimal when the sum of all suitability values corresponding to the allocated land use is maximal.

This allocation is subject to the following constraints:

- the amount of land allocated to a cell cannot be negative;
- in total only the area of one cell can be allocated to a cell;
- the total amount of land allocated to a specific land-use type in a region should be between the minimum and maximum claim for that region.

Mathematically, we can formulate the allocation problem as:

$$\max_{X} \sum_{cj} S_{cj} X_{cj}$$

subject to:

$$X_{cj} \geq 0 \quad \text{for each } c \text{ and } j;$$

$$\sum_{j} X_{cj} = 1 \quad \text{for each } c;$$

$$L_{jr} \leq \sum_{c} X_{cj} \leq H_{jr} \quad \text{for each } j \text{ and } r \text{ for which claims are specified;}$$

in which:

$X_{cj}$ is the amount of land allocated to cell $c$ to be used for land-use type $j$;

$S_{cj}$ is the suitability of cell $c$ for land-use type $j$;

$L_{jr}$ is the minimum claim for land-use type $j$ in region $r$; and

$H_{jr}$ is the maximum claim for land-use type $j$ in region $r$.

The regions for which the claims are specified may partially overlap, but for each land-use type $j$, a grid cell $c$ can only be related to one pair of minimum and maximum claims. Since all of these constraints relate $X_{cj}$ to one minimum claim, one maximum claim (which cannot both be binding) and one grid cell with a capacity of one cell, it follows that if all minimum and maximum claims are integers and feasible solutions exist, the set of optimal solutions is not empty and cornered by basic solutions in which each $X_{cj}$ is either 0 or 1.
