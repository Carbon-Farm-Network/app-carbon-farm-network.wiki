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

### Enter and Display Agents

Agents are people and organizations (and ecological agents if needed).
![cfn-agents-demo](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/c5aea551-cce0-43e4-b592-151685db9e8c)

Agents are also displayed on a map, along with their offers and user-defined attributes of interest (such as Carbon Beneficial Certified).  They can be searched and filtered.
![cfn-map-demo](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/f7c7b37a-79e3-43ba-bae3-037298b24129)


### Enter and Display Resource Specifications

Resource Specifications are the types of resources of interest to the network.  CFN needs the different types of fiber at their stage of the supply chain, the services performed by the mills, the the types of yarn produced, and the currency used for payments.  Networks that manage manufacturing operations might want more detail, such as skills needed and equipment used in production.
![cfn-res-spec-demo](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/f86b2f8c-8dc1-4834-a5d5-73fd28e6c15d)

## Offers and Requests

For the Carbon Farm Network, as a supply chain network, the offers will be from the farms, processing mills, and transporters, who offer inputs to the network.
![cfn-offers-demo](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/032d82a8-0385-43ba-92a3-b9851a0308c5)
![cfn-offer-modal](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/66aa57ce-f386-40a3-8c6c-658a9f34c96e)


Requests will be from the designers who make up the purchasing cooperative in the network, usually yarn which they will use to produce their designs.
![cfn-requests-demo](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/c99c1e17-7c52-40e2-9f31-044d9997b87a)
![cfn-request-modal](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/d991a6d4-9260-474f-8ee3-c8cf43533837)

## Planning

A network can have more than one plan defined, which appear on a list.  CFN will usually have one plan per season, but could in the future have more if they run a later sequence of production in the year.  The list gives the ability to add a new plan, or edit or delete an existing plan.

A plan starts from the offers and requests, which are displayed initially.  Offers can be considered the potential inputs to the network, requests are the potential outputs from the network supply chain.
![cfn-plan-before](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/96195a2a-7232-45fe-95a9-de26166a9cce)

Requests can be used to create the initial demand for the plan, on the Satisfy Requests column. Or the initial demand can be created from scratch by adding items that the plan should create.  Since CFN wants to completely satisfy the designer's needs, they will start by creating the Satisfy Requests column automatically from the requests.

The requests are applied to the recipes to create an initial seasonal plan, which is spread horizontally on the page.
![cfn-plan-left](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/d7797168-fa05-4e79-ac9b-10e17cd1e4a0)
![cfn-plan-right](https://github.com/Carbon-Farm-Network/app-carbon-farm-network/assets/3776081/2e781357-d7c3-416c-9d27-51c6cf426440)

The recipes 


Some notes on the planning process and UX.  This UX is tailored specifically for CFN, and will continue to be more tailored through iterations of using it.  It should be reasonably applicable for other supply chain networks with a regular set of production steps.  It will need to be somewhat, or even completely, different for other kinds of networks.  The create-from-recipe logic will be very similar for other kinds of networks, but not exactly the same.  With enough experience, this can become more generalized.

