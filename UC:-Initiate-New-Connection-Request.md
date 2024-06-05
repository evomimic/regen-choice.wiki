**Description:** This use case enables a Human Agent to initiate a new Connection Request. At the conclusion of the (main flow) of this use case a Connection will have been _proposed_ and _accepted_ and the Connection Request closed. Different alternate flows leave the Connection Request in other states. 
 
**Actor:** Human Agent

**Preconditions:**
1. The initiating Actor has authenticated themselves to the system and navigated to the Regen Match Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when the Human Agent initiates the Initiate New Connection Request action from the Regen Match Home Page.
1. The system responds by presenting the _Select Connection Type dialog_ that presents the set of _Connection Types_ available within the system and prompts them to select the desired _Connection Type_. Examples of Connection Types include:
  * [sharing](https://wiki.simongrant.org/doku.php/ch:sharing) including dating/relationships, interests, activities
  * [collaborating](https://wiki.simongrant.org/doku.php/ch:collaborating) in business partnerships, collectives, ventures, etc.
  * [living](https://wiki.simongrant.org/doku.php/ch:living) arrangements: communities, communes, co-housing projects, ecovillages, etc.
  * individuals [helping](https://wiki.simongrant.org/doku.php/ch:helping) or serving other individuals, including trades and many other services
  * people [joining](https://wiki.simongrant.org/doku.php/ch:joining) groups, such as clubs, associations, religious bodies 
  * [employment](https://wiki.simongrant.org/doku.php/ch:employment) of people by organisations, usually paid, sometimes unpaid

1. The Human Agent selects the desired _Connection Type_
1. The system responds by presenting the _Roles_ defined for the specified Connection Type and prompts the agent to select the role they will be playing in this connection. 
1. The Human Agent selects the role they will be playing in this connection.
1. The system responds by presenting the _Connection Details Form_ for the selected Connection Type and Role. 
1. The Human Agent supplies values for the 
1. This use case ends.


## Alternate Flows

## Wireframes
MAP Home Page:

![image](https://github.com/evomimic/map-proto1/assets/17620758/f3b2b88a-f8ca-45b3-aeb8-aeed8278f1e8)

## Issues



# Implementation Notes



* The actions hierarchy for the Canvas Tool Bar is shown in the following figure:

![](https://github.com/evomimic/map-proto1/blob/0651866b34956d79c7a08266bb87d88465000455/images/CanasToolBar-Proto1.png)

* See [images folder](https://github.com/evomimic/map-proto1/tree/main/images) for **MAP Icon** and **DAHN Icon** images.


