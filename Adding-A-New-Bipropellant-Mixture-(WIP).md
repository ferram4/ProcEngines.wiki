# Getting Started
First, get [Rocket Propulsion Analysis Lite](http://www.propulsion-analysis.com/RPA/download.htm#v1le); you can use the standard version trial or purchase a full license, but the Lite version is sufficient.  This program will allow you to calculate the properties that need to go in the configs for ProcEngines to function.

There is a wishlist of mixtures that we'd love to have, and even if you're dead-set on creating configs for a specific propellant combo, please check there first.  Creating these configs is a fair bit of work, and if someone has already done it (or is in the process of doing it) it's better to combine efforts rather than waste time.  If you're starting work on a propellant combo, please go there and make a comment so no one does unnecessary work.

Note that these instructions might seem overly specific, but it is for the purpose of getting consistent data.  Please follow them exactly.

# RPA Setup
Create a new engine definition and set a chamber pressure for it.  Picking 4-6 MPa as a default is a good starting point, but ultimately it doesn't matter.

Under `Propellant Specification` select "Bipropellant" at the top and add the fuel and oxidizer species for the propellant mixture that you want.  Remember to use the search tool to find the species that you want; the program can search for some common names (UDMH, RP-1) but for species with simple chemical formulas you may need to enter those (N2O4 rather than NTO).

At this point, if you know the typical O/F ratio range for this mixture enter it and jump down to **Final RPA Setup**, otherwise pick something around 2 as a starting point and continue to **Finding Ideal O/F Range**.

## Finding Ideal O/F Range
Under `Nozzle Flow Model` and `Nozzle Exit Condition` set `expansion area ratio` to a moderate number, somewhere around 10.  Check `Frozen Equilibrium Flow` and then set `freezing at the area ratio` to a small number, somewhere between 1.3 and 3.

Click `Run->Start Analysis` or click the `Start Analysis` button.  Ignore the `Chamber Performance` tab and move to `Nested Analysis`.  Check `Component Ratio` and set a start value around 0.25, an end value around 10, and a step of 0.25.  Make sure to use `O/F` as your unit.  Click `Start` at the bottom and allow the analysis to complete; once it has, plot the results for `Component Ratio`.  The graph should be a plot of Isp against O/F ratio; write down the range of O/Fs with the highest Isps, and take a relatively broad range.

Once that is completed, switch back to `Nozzle Flow Model` and change the `expansion area ratio` to a large number, around 100 or even up to 250.  Redo the `Nested Analysis` and record the new optimum O/F range.  Your true ideal range will include both of these ranges.

## Final RPA Setup
ProcEngines can calculate out the nozzle conditions under frozen equilibrium, so now we will adjust RPA so that its nozzle exit is actually the conditions when it switches to frozen equilibrium.  Under `Nozzle Flow Model` and `Nozzle Exit Condition` set `expansion area ratio` to whatever value you selected above for `freezing at the area ratio` in **Finding Ideal O/F Range** if you followed those steps, or select one from 1.3-3.  Uncheck `Frozen Equilibrium Flow`.

# Config Setup
We will use [the (currently incomplete) kerolox config](https://github.com/ferram4/ProcEngines/blob/master/GameData/ProcEngines/PropellantMixtures/Kerosene_Lox.cfg) as an example config for this:

    ProcEngBiPropMixture
    {
        name = Kerosene_Lox        //Must have no spaces; used to allow ModuleManager to edit this if needed
        title = Kerosene + Lox     //Should be descriptive and human-readable; used for displaying to player
    
        fuel = Kerosene            //Must match a Resource defined in-game; config will not be loaded otherwise
        oxidizer = LqdOxygen       //Same as above
    
        //Main O/F ratios used by kerolox engines are for 2.0-2.8   //<- this is not required, but is a helpful reminder
    
        //area ratio in the nozzle where shifting equilibrium stops and isentropic flow begins
        frozenAreaRatio = 1.3      //This will be the frozen area ratio you selected earlier for the expansion ratio
    
        chamberOFLimitLean = 2.0   //These are the lower and upper ends of the ideal O/F range mentioned earlier
        chamberOFLimitRich = 2.8
    }
Remember that all entries are case-sensitive.

TODO: complete tutorial