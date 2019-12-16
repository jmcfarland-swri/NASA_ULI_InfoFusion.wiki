Welcome to the NASA_ULI_InfoFusion wiki!

## Use Cases

This is a working list of planned use cases.

#### Load aircraft data
Load data from existing file such as Sherlock or NATS.  Each file may contain data for multiple aircraft, with features such as longitude and latitude, velocity, etc. over time.
- Input: filename of data file
- Output: DataFrame

#### Analyze a given scenario using a safety function
Using a given scenario represented in table format, apply a safety function (e.g., groundSSD), which produces results for the safety metric of each aircraft at each time point.

- Input: DataFrame containing scenario data
  - The minimum required columns that must exist in the DataFrame to compute safety using the `groundSSD` function are `callsign`,`time`, `latitude`, `longitude`, `tas`, and `heading`.
- Output:
  - **TODO**: DataFrame containing `time`, `callsign`, and `fpf` columns?  What about a dictionary {callsign:Series} where Series is indexed by time?
  - **TODO**: Other output?
  - **COMMENT FROM ERIN** I like the idea of having the output be the dictionary with {callsign:Series}. Would it then be easier to combine the results into a DataFrame from the probabilistic analysis? Also, there are currently no other output from the groundSSD function, although number of conflicts detected at a given time instant could be of interest. It is a sub-function in groundSSD that could be computed independently as its own safety metric.

#### Propagate uncertainty in safety function parameter
For a given scenario, uncertainty is considered in one of the safety function parameters (e.g., lookahead time).  Ideally, the uncertainty definition is predefined so that the user only provides the scenario.  Output may be bounds on each aircraft's safety metric over time, or perhaps a probability metric (todo: how to consider time?)

#### Deterministic NATS analysis
For deterministic runs, make it possible to easily change common simulation parameters.  User input includes the NATS input file and simulation parameters.  Output is NATS output file.

#### Deterministic NATS analysis with safety function
Execute NATS analysis and process the results with a safety function.  User input includes the NATS input file and simulation parameters.  Output is safety metric vs. time for each aircraft.

#### Uncertainty propagation with NATS analysis and safety function
Probability distribution is assigned to certain NATS simulation parameters and/or safety function parameters.  Output is safety metric bounds over time per aircraft.

 -**TODO**: what is the scope of random variables that may be considered, distribution types, etc.?  To what extent are these predefined? 

## Visualization

This section documents some possibilities being considered for visualization.

### Central GUI using bokeh server
This is the current approach.  A standalone bokeh server is implemented using this approach: https://github.com/bokeh/bokeh/blob/master/examples/howto/server_embed/standalone_embed.py.  As of now, there are no options are parameters available through the python interface that control what is displayed; instead, it acts more like a central GUI.

The drawback is that this places more demands on GUI design.  It is necessary to anticipate what types of options the user needs to be able to adjust within the interface and provide mechanisms to achieve that (e.g., dropdown menus, buttons, etc.).  This also makes it difficult to support fundamentally different types of plots, which would require more programming to handle correctly.

### `plot` methods available through API
A different approach would be provide `plot` methods through the Python API, giving the user more control.  For example, something like `plot_scenario(df)`, where `df` is a table produced by e.g. reading a NATS output file.  This functions more like a high-level programming library than a GUI, but it would still be possible to build many features into how the plots are generated.

This approach could also be integrated into command-line functionality, e.g. something like:
```
para_atm --plot-scenario NATS_output.csv
```

There are a few options for how this could be done:

#### matplotlib
Matplotlib could be used, but this may provide less interactivity than the bokeh approach currently being used.

#### bokeh with static html output
It is very simple to configure bokeh to write plots to static html pages.  This still allows for the standard bokeh interactivity such as pan/zoom, but it does not support callbacks for things like sliders.

#### bokeh embedded server
Very similarly to what we do now, we could actually have API functions that launch a bokeh server so that plots support callbacks (e.g., sliders).  This is essentially what the LaunchApp.py code does now, although it doesn't behave like an API function.  One challenge with this approach is that the resulting server creates an io loop that blocks the Python process.  Believe that it is possible to stop the io loop, but this may require adding a button and connecting it to a stop call.
 