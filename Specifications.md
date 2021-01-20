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
  - The different specifications are handled by the [specifications](https://github.com/lumen-org/LumenReact/blob/master/src/states/specifications/actions.js "specifications") store. Add a [constant](https://github.com/lumen-org/LumenReact/blob/master/src/states/specification/constants.js "constant") which defines your case and add a case to the file
  - Usually you use a specification with a matching plot, so if you did not already change it change all specifications that they recognize when your plot is called. Right now the only place is here: [PlotMenu]("https://github.com/lumen-org/LumenReact/blob/master/src/components/PlotMenu/PlotMenuContainer.js")