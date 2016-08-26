CapSim is designed to simulate contaminant transport in sediments. It was primarily developed to model contaminant transport through sediment caps for the purposes of design but it can also be used to simulate contaminant migration in uncapped sediments (e.g. for the evaluation of natural recovery) and in-situ treatment of sediments. The model is built on a foundation of sediment and cap modeling dating back to 1991 [1] and early versions were described in EPA guidance for capping in 1998 [2]. The current version is an extremely robust tool that includes capabilities for modeling contaminant transport in sediments under a wide range of conditions including
* Dynamics of multiple species with linked reactions in sediments, conventional and amended cap materials and sediment amendments
* Multiple layers of materials with widely varying physical and chemical conditions
* Diffusion/dispersion
* Bioturbation
* Groundwater upwelling and tidal (or other oscillating) flows
* Sediment consolidation
* Sediment deposition
* Linear and nonlinear sorption
* Equilibrium or non-equilibrium sorption
* Exchange at the sediment-water interface

CapSim is largely menu-driven and user can select options as needed. The model can estimate a variety of common sediment parameters or the user can override these estimates with their own inputs. The purpose of this guide is to introduce CapSim and how it to use the program.

# # CapSim Installation
First, go to the website http://www.depts.ttu.edu/ceweb/groups/reiblesgroup/ download the newest edition CapSim Exe File and set up the software. The program is available from “downloads” from the home page. You will be asked to input your name, affiliation and contact email so that the development team can keep track of who is using the software and provide information on updates. The email will not be used for any other purpose. After downloading, you can launch the self-installing file and install the program. Make sure that you are using the version of CapSim appropriate for your computer (either a 32-bit or 64-bit windows operating system version).

# # Main Menu
Upon starting the program, you will be presented with a main menu which are series of push button boxes which have the following options

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021719/ea925a12-6bae-11e6-8eaf-c67e524ce1b5.png" width="35%" height="35%"></div>

<div align="center">Figure (1) Capsim Main menu</div>
* Create or load input file – CapSim uses an input file that saves all of your simulation options. There is a sample input file available (described below)
* Load existing results – if you have a previous executed simulation you can load the exported data file and examine plots from that simulation or compare multiple simulations on one plot
* Run a batch file – this is an advanced option to allow you to run multiple simulations without intervention. Two types of batch files are available, “Separate” and “Continuous”, and examples of both are included with the program. A “Separate” batch file allows running multiple configurations of the program just as if you running them one at a time and saving the results. The “Continuous” batch file allows you to stop a simulation at a given time and then pick it up with a different set of conditions or parameters due to system changes. An example might be deposition for a period of time followed by no further deposition.
* Edit chemical/material databases – these are the databases that provide CapSim basic data for the simulations. You can use a partially populated sample database or add your own information. You can also bypass the database and put information on materials and chemicals directly into a simulation.

If you can’t find the corresponding properties for the chemicals, sediments or the auxiliary conditions in the existing database or prefer to use your own data, you may want to edit the chemical database or material database first before you create the input file. For chemical properties, you may at least need molecular weight, Kow (octanol-water partition coefficient), Dw (molecular diffusion coefficient), Koc (organic carbon partition coefficient) and Kdoc (dissolved organic carbon partition coefficient) under the same temperature. You can have data at multiple temperatures for a single contaminant if desired. These parameters can be estimated by CapSim from Kow for hydrophobic organic compounds such as PAHs or PCBs. For metals, the Kow, Koc and Kdoc are not relevant and you might leave these blank and simply specify a partition coefficient,Kd, during the simulation. For material properties, porosity, bulk density, and organic carbon fraction are needed and you can choose the form of sorption model you would like to use for that material(constant Kd, Kocfoc (for organics), Langmuir or Freundlich). You have the option of changing these for a particular simulation but the database contains default values.

If you have a database from an old version of CapSim on your computer, you may need to delete that file before installing CapSim to avoid any complications with incompatibility.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021744/1be8ada0-6baf-11e6-95e1-fb1ba18d3aa9.png" width="35%" height="35%"></div>

<div align="center">Figure (2) Chemical database edit window</div>

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021770/41eb1b82-6baf-11e6-9028-d1ad590ca94d.png" width="35%" height="35%"></div>

<div align="center">Figure (3) Material database edit window</div>

# # A Simple CapSim Simulation Example
After you finish the database modification part, you can click on ”Create new input file” or “Input existing input file” to set up a particular simulation. If you selected “create a new file” or “load existing results” you will first be faced with a window for selection of units in which you would like to work. Click on one of the push buttons and available options can be selected.
￼￼
<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021779/4fb0e382-6baf-11e6-97e6-9a32ad0b8643.png" width="35%" height="35%"></div>
<div align="center">￼Figure (4) Capsim unit properties window</div>

Going over a simple example will give you a better understanding of what data you need and what output is expected. Click on “load existing input file” and open “input_example.cpsm”. A summary of the example simulation will appear with push button boxes on the right hand side of the screen. You may need to expand the window or move the scrollbar up or down on the right hand side to see all of the simulation inputs.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021786/5f4d62de-6baf-11e6-996e-a0f54924490b.png" width="35%" height="35%"></div>
<div align="center">Figure (5) Summary window upper part</div>
￼
## ## Contaminants and Properties

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021795/6d11a89e-6baf-11e6-9f31-3d215d550ad5.png" width="35%" height="35%"></div>
<div align="center">Figure (6) Summary window lower part</div>

The contaminants in the sediment in this example are phenanthrene, mercury and methylmercury. The reactions included are methylation, demethylation and phenanthrene decay. Here, we assume they are all first-order reactions. Note that the methylation and demethylation reactions are coupled and formation of methyl mercury reduces total mercury and vice versa. Here, the reaction rate constant subscripts represent chemical number and layer number respectively.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021801/7a718810-6baf-11e6-809a-2cbd917a819c.png" width="35%" height="35%"></div>
<div align="center">Figure (7) Reaction coefficients window</div>

To edit chemical properties click on either the first option box on the right or the second to modify reactions. To edit properties or reactions, you can click the word edit on the far left of the resulting pop up window (or delete to remove the line entirely). When entering values, make sure you pay attention to the units requested.

## ## Materials and Layers

The example system contains three layers, namely, 10.0 cm of sand, 2.0cm of activated carbon and 10.0 m of sediment from top to bottom. There is also a layer for depositing sediment (in the length and time units- in this case 0.1 cm per year). Layers are defined by first selecting the materials to be used from the materials database (you can only add pure materials or mixtures that have already been defined in the materials database although you can edit their properties here or at layer definition. Note that if you want to have layers of the same material with different physical properties (e.g. a depositing sediment layer that has a porosity of 0.8 and a consolidated sediment layer that has a porosity of 0.5) you should define the two different sediment types in the solids database and give them names that you can use to distinguish between them (e.g. surface sediment and consolidated sediment).

If you change the material properties or add materials, the sorption pop up box will automatically appear allowing you to change both the type and parameter values for sorption in each material. Otherwise you can click on the sorption properties or layer properties to edit either. Layers are laid out top to bottom using the materials that you have defined. The thickness of the layers, dispersivity and dissolved organic matter can be different in each layer. The dispersivity is a difficult parameter to estimate but it is essentially the scale of heterogeneities in the layer. In general you should consider something on the order of the particle size in a layer or something that scales with the layer thickness. For thin layers such as a reactive core mat, the entire layer thickness (1 cm) might be used as a conservative approximation. Note that dispersivity is only a parameter that is relevant with an advective component. The tortuosity correction also appears in the layer definition. This is the ratio of the flow length to the straight line length through the layer and two models are recommended. The Boudreau model is recommended for consolidated materials such as sediment and the Millington and Quirk is recommended for granular materials like sand. Either can be selected by editing a particular layer and clicking on the appropriate push button.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021807/873c5142-6baf-11e6-892c-aefaa4b9b798.png" width="35%" height="35%"></div>
<div align="center">Figure (8) Layer properties window</div>

## ## System Properties (advection, bioturbation and consolidation)

The example system is assumed to have neither advection flow nor consolidation of the underlying sediment. You can click on System parameters to select an upwelling (positive) or downwelling (negative) groundwater flow or oscillating (tidal) flow. Both can be selected for a flow with a mean and oscillatory component. The oscillatory flow is specified by selecting a maximum amplitude and a period. Note that this is the flow in the sediment resulting from tidal or other oscillations, note the tide itself. In a coastal area, there are typically two tidal cycles every 24 hours 50 minutes so the period would be 0.00014 per year. A typical maximum amplitude of a tidal oscillation in the surficial sediments might be 1 cm/day (365 cm/yr). Other oscillating flows such as periodic flood events can be simulated by using a longer “tidal” period. Other options include changing the depth or intensity of bioturbation and whether consolidation will occur. Consolidation results in an effective upwelling velocity due to porewater expression and is modeled by a maximum depth of consolidation and time scale.
￼
<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021816/944ed3a0-6baf-11e6-8ea8-888492072a92.png" width="35%" height="35%"></div>
￼<div align="center">Figure (9) System properties window</div>


## ## Auxiliary Conditions (boundary and initial conditions)

The boundary and initial conditions (concentrations or fluxes) is set with the auxiliary condition button and conditions are set for each layer. Concentration profiles within a layer can be linear or a constant. More complicated initial concentration profiles can be set up by adding additional layers. In the example, there is an initial concentration in the porewater for phenanthrene in the sediment layer and for mercury there is an initial solid concentration.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021819/9f5e9794-6baf-11e6-849e-80025a184708.png" width="35%" height="35%"></div>
<div align="center">Figure (10) Auxiliary conditions window</div>

When providing initial or boundary concentration data, the truly dissolved porewater concentration (typically that measured by passive partitioning samplers), which defines thermodynamic partitioning is expected as input. This concentration can also be estimated by the ratio of the solid concentration divided by the organic carbon based partition coefficient and fraction organic carbon for a hydrophobic organic compound. If there is significant dissolved organic carbon (DOC) or other suspended complexes, the DOC concentration and KDOC can be input or estimated using the built-in estimates. Often the available concentration might be that from the extraction of porewater (either directly or by centrifugation) and the total contaminant concentration rather than the truly dissolved concentration might be measured. In this case the input concentration should be the measured concentration and the
￼
DOC concentration should be set to 0 (since it is already included in the measured contaminant concentration).

## ## Simulation Conditions (run duration and numerical discretization)

Solver options allow the user to set the simulation duration in the time units that were selected. This option also allows the user to set discretization and numerical solver options. The default options are very stable and likely to lead to a result with minimal numerical errors. It may, however, require a long time to run in some simulations, particularly with a combination of thin and thick layers, rapid tidal oscillations, multiple species and reaction and nonlinear sorption or reaction. CapSim is written in PYTHON, which is not designed for speed. This has been improved a little bit by importing Numpy module and calling some optimized Fortran or C codes in Python. The model run times can be shortened by use of manually defined discretization options but note that model instability may result. The fastest solutions to generate are those that are run with a uniform number of grid cells in each layer and use of the fastest layer to set the time step. If you have a multi-core processor you can also run multiple independent simulations at the same time since PYTHON is not designed to use multi-core processors, which need the information to be passed effectively. However, these could be tried in the future edition.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021826/acdaf26e-6baf-11e6-841f-69c6b4d03bf9.png" width="35%" height="35%"></div>
<div align="center">Figure (11) Solver options window</div>

## ## File Options and Execution
The final input screen is the “Edit File Options” button and this allows you to name files. By default the name is not changed and your results will write over your previous results unless you change the name. The completion of inputs is noted by pushing the Ok button and then run simulation. The example application will take approximately 5 minute to run as a result of the multiple coupled reactions.

## ## Output

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021832/b822a3a6-6baf-11e6-8d23-38373fe17053.png" width="35%" height="35%"></div>
<div align="center">Figure (12) File options input window</div>

The completion of model execution leads to an output which by default is the concentration profile of the first contaminant as a function of position at different times. In the example simulation case, phenanthrene is showing depletion from the surface of the sediment over time and migration into the overlying layers. The y axis extends to -5 cm after 50 years due to the deposition of 0.1 cm/yr in this problem. The plotted concentration is the freely available (or truly dissolved) concentration if that were what was input in the auxiliary condition tab. You can also show “Total Concentration” which is the sum of the truly dissolved and colloidal organic carbon bound contaminant concentration as well. Note that if you used a total concentration as the contaminant concentration in the auxiliary conditions and set the dissolved organic carbon to 0, the concentration is already the total concentration. Note that there is a subtle difference between these two cases. If you input truly dissolved concentration and the dissolved organic carbon in each layer, the dissolved organic carbon is not assumed to diffuse but remains as defined in each layer (but any advection will transport both DOC associated and truly dissolved contaminant). DOC molecules are relatively large and typically have much lower diffusion coefficients than a dissolved contaminant. If you input total concentration and set DOC =0, however, the DOC associated contaminant is assumed to diffuse just as if it were the dissolved contaminant (as well as be transported by advection).
When you plot time profiles, you have the option of plotting 0 relative to the initial sediment-water interface or the sediment-water interface at any time. Click time profile and choose “New benthic surface” and depth of interest of 0.

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021842/c3df9c08-6baf-11e6-9fd7-d31c6cf02abf.png" width="35%" height="35%"></div>
￼<div align="center">Figure (13) Time-profile based on initial benthic surface</div>

<div align="center"><img src="https://cloud.githubusercontent.com/assets/16285173/18021849/d3aba942-6baf-11e6-8e4e-12496f911d51.png" width="35%" height="35%"></div>
<div align="center">Figure (14) Time-profile based on new benthic surface</div>

You may be surprised to see an oscillation back and forth. This is the result of the deposition layer. Deposition is modeled as a discrete layer being added when the deposition is large enough to add another grid. Due to the slow deposition (0.1 cm/yr) and grid size of about 0.3 cm, a new layer is added every third year causing the fluctuations that are observed. In reality the concentration at the sediment- water interface cannot be predicted by the model anyway since it is controlled by processes in the overlying water. If you wish to see concentration within the surface layer, choose the middle of the bioturbation layer (in this case 2.5 cm in the 5 cm bioturbation layer). After “Update figure” the result is
￼
a relatively smooth prediction of the concentration in the middle of the biologically active zone that doesn’t reflect the oscillations at the surface.

You can also view other plots if desired. For example you can click on the plot chemical push button and select one of the other contaminants. Note that you need to push the update figure button to see the result.
If you see things that you wish to change in the simulation, push “Modify System”. If you are happy with the simulation, you should export the result and a popup window will allow you to choose a name and location. In general use the default location which is the output subdirectory in the CapSim directory. This data can be brought back to the same plot and compared to other files using the Main Menu option “Load Existing Results”. The plot options are the same as in the output screen except you can import multiple result files and plot them all together.

1. Thoma, G.J., Danny D. Reible, Kalliat T. Valsaraj, and Louis J. Thibodeaux, Efficiency of Capping Contaminated Bed Sediments in Situ Mathematics of Diffusion-Adsorption in the Capping Layer. Environ. Sci. Technol., 1993. 27(12): p. 2412-2419.
2. Palermo, M., et al., Guidance for insitu subaqueous capping of contaminated sediments. EPA 9056B966004, 1998.