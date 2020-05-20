# 2020-05-20 

## action items
* PL create wiki page for meeting nots
* PL send links to documentation about API to others
* SB finds a way for neat documentation generation in the fashion of readthedocs and sphinx
* everybody lets PL know what they need to work efficiently
* we meet 05/27 11am at FMI

## content

### Architecture
* the current layout is just one way to interact with a model and one way of visualizations
* in the future we want to implement different ones
* the architecture you build should take this into consideration!
* specifically that means:
  * The schema is just one interactable/widget that provides fields to drag / that characterizes the model
    * another one is for example the pairwise independence graph
    * another one is the details view of a model
  * the specification is just one tab to specify one type of visualization
    * another one is the PPC (posterior predictive check) tab that that i made
  * the canvas is just one container to hold visualizations of the model
    * in a sense the graph depiction is another view that shows a visualization of the graph
 * lets implement it in a way that makes rearrangement of components easy. Philipps understanding is that this sort of comes for free with react.

### business logic
 * next big step is to transfer the useful parts of the old frontend to LumenReact
   * on step of this is to implement important types and classes 
     * from Lumen:PQL.js.
     * Field (-> rename to Dimension): with name, dataType, domain, extent, varType, ..
     * FieldUsages: It is important to understand the difference to Fields. There is documentation about it. check it out :)
     * Domains
     * Model

### things to implement next (as a mental note for our wednesday meeting)
  * implement spec and vis for Posterior Predictive Checks (PPCs)
  * implement DetailsView for a Model: concise information about modeltype, number of dimensions, number of data observations, ... 