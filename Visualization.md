# Overview
1. A visualization consists of three components a schema, a specification and a plot so you ether need to create all three or use already existing ones (right now only the creation of specification and plots is supported)
2. Each component consists of a ReactComponent which is connected with a corresponding Redux store
3. A visualization is build by this three steps:
   1. a new [model](#model) is created if it doesn't exist jet
   2. a [specification](#specifications) is created
   3. the [plot](#plots) is created
> **_NOTE:_** Right now there are 2 points where a new visualization can be created for the Redux store: [ListModal](https://github.com/lumen-org/LumenReact/tree/master/src/components/ListModal "src/component/ListModal") and [PlotMenu](https://github.com/lumen-org/LumenReact/tree/master/src/components/PlotMenu "src/components/PlotMenu")

# Model
 
# Specifications
## Purpose
A specification is the interface between a model and a visualization. E.g. for a standardplot the specification the dimensions like x-axis and y-axis are brough in a context with the visualization parameters.

## How to create a new specification

## How to integrate a new specification into the LumenReact store
- Create a folder named like the specification under LumenReact/src/states
- Add actions, constants, and reducer like required
> **_NOTE:_**  Usually you want to create an object which stores and handles the specifications via an uuid.
- Add tests
- Integrate new created store into project
  - The different specifications are handled by the [specifications](https://github.com/lumen-org/LumenReact/blob/master/src/states/specifications/actions.js "src/states/specifications/actions.js") store. Add a [constant](https://github.com/lumen-org/LumenReact/blob/master/src/states/specification/constants.js "src/states/specification/constants.js") which defines your case and add a case to the file
  - Usually you use a specification with a matching plot, so if you did not already change it change all specifications that they recognize when your plot is called. Right now the only place is here: [PlotMenu]("https://github.com/lumen-org/LumenReact/blob/master/src/components/PlotMenu/PlotMenuContainer.js" "src/components/PlotMenu/PlotMenuContainer.js")

# Plots