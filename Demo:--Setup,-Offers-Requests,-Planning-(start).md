# Carbon Farm Network Demo

This first demo (December 2023) includes network setup, offers and requests, and the start of seasonal planning, which is development in progress.

Work to do from this point (a rough list):
* Complete the planning function, including saving the plan, add/edit/delete individual commitments on the plan, supply-driven vs demand-driven capability, flagging of shortages, and other features to be discovered in use
* Complete user-maintainable recipes
* Record actual economic events against the plan, which will allow plan vs actual comparisons and reporting.
* Record economic events outside the production plan, such as fee and donation events.
* Network accounting, reporting, inventory
* A number of features incomplete or left behind, like complete configuration by each network, handling subsequent years, UX and UI improvements based on user feedback, authentication and authorization, and some technical debt

## Setup

### Facets

Facets allow user configuration of categorization of agents and resource specifications.  In this case, CFN has a Carbon Beneficial certification that is important for the source farms.

### Enter and Display Agents

Agents are people and organizations (and ecological agents if needed).  In the future, agents can be related to each other through user-defined roles, but for now we just support organizational roles in the network.


### Enter and Display Resource Specifications

Resource Specifications are the types of resources of interest to the network.

### Enter and Display Recipes

Recipes allow easy planning of repeatable production and exchange patterns.  


## Offers and Requests

For the Carbon Farm Network, as a supply chain network, the offers will be from the farms, processing mills, and transporters, who offer inputs to the network.



Requests will be from the designers who make up the purchasing cooperative in the network, usually yarn which they will use to produce their designs.



## Planning

A network can have more than one plan.  CFN will usually have one plan per yearly season, but could in the future have more if they run a later sequence of production in the year.


Planning starts from the recipes, offers, and requests.  Offers and requests are displayed initially.  Requests can be used to create the initial demand for the season.

The requests are applied to the recipes to create an initial seasonal plan.



Some notes on the planning process and UX.  This UX is tailored specifically for CFN, and will continue to be more tailored through iterations of using it.  It should be reasonably applicable for other supply chain networks with a regular set of production steps.  It will need to be somewhat, or even completely, different for other kinds of networks.  The create-from-recipe logic will be very similar for other kinds of networks, but not exactly the same.  With enough experience, this can become more generalized.

