# Glossary
To make sure that we are all on the same page this glossary provides a summary for the different important terms for this project.

### DMP
Differential Marginal Plot; a kind of plot that takes two models and plots the difference between their margins
### Dimension
A series of data values; given by the model
### Facets
Different settings that the user can adjust; for a better understanding of the model; triggers changes in the plot
### Models
A model is a machine learning model learnt in the backend for a specific set of data; consists of different dimensions. (Two models could possess the same dimensions if they were learnt on the same data)
### PCI Graph
pairwise conditionally independent graph; future feature; displays all dimensions as nodes linked with weighted edges according to their Pearson correlation
### Plots
one specific visual representation of a model with the given specifications
### Specification
interface between a model and a visualization; here, the dimensions are brought in a context with the visualization parameters like x-axis, y-axis, ...
### Schema
visual UI representation of a model (conveniently called "Schema" there)
### View
visual representation of a redux store (e.g., Schema) 
### VisualizationManagement
overview of the visual representations of a model, collection of pointers to different stores

equivalent to the backend visualization object; contains all logical dependent units like: visualizationId, plotId, modelId
### 