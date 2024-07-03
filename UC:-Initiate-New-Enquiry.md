**Description:** This use case enables a Human Agent to initiate a new Enquiry. At the conclusion of the (main flow) of this use case a Connection will have been _proposed_. Different alternate flows leave the Enquiry in other states. 
 
**Actor:** Requesting Agent -- the Human Agent who is specifying their perspective on the connection they seek. 

**Preconditions:**
1. The initiating Actor has authenticated themselves to the system and navigated to the Regen Match Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
1. This use case starts when the Requesting Agent selects the Initiate New Enquiry action from the _Regen Match Home Page_.
1. The system responds by presenting the _Select Enquiry Type dialog_ that presents the set of _Enquiry Types_ available within the system and prompts them to select the desired Enquiry Type_. Examples of Enquiry Types_ include:
    * [sharing](https://wiki.simongrant.org/doku.php/ch:sharing) including dating/relationships, interests, activities
    * [collaborating](https://wiki.simongrant.org/doku.php/ch:collaborating) in business partnerships, collectives, ventures, etc.
    * [living](https://wiki.simongrant.org/doku.php/ch:living) arrangements: communities, communes, co-housing projects, ecovillages, etc.
    * individuals [helping](https://wiki.simongrant.org/doku.php/ch:helping) or serving other individuals, including trades and many other services
    * people [joining](https://wiki.simongrant.org/doku.php/ch:joining) groups, such as clubs, associations, religious bodies 
    * [employment](https://wiki.simongrant.org/doku.php/ch:employment) of people by organisations, usually paid, sometimes unpaid
    * _**playing**_

3. The Requesting Agent selects the desired _Enquiry Type_
1. If only one role is defined for the selected Enquiry Type, skip to step X. Otherwise, the system responds by presenting the _Roles_ defined for the specified Enquiry Type and prompts the agent to select the role they will be playing in this connection. 
1. The Requesting Agent selects the _Role_ they will be playing in this connection. If there are some required attributes for this Enquiry Type for which the Requesting Agent has not yet provided answers, follow _Alternate Flow: Provide Required Attributes_.
1. The system responds by presenting the _Enquiry Details Form_ for the selected Enquiry Type and Role. This form contains a  _Requirements_ section that is used to specify required characteristics of the other role(s) involved in this connection. The set of possible _attribute types_ and _requirement types_ depends upon Enquiry Type_ and _Role_. A given Enquiry Type_ / _Role_ combination may **require** that values be supplied for some _attributes_ or _requirements_. Other values may be **optional**. 
1. The Requesting Agent supplies values for _requirements_ and Submits the form. 
1. The system then searches for other requests and determines whether they are _Matches_ or _Possibles_ and presents the results on the _Candidate Matching Form_. Matches are shown as `Matches` (count). If there are any Possibles, the Candidate Matching Form also presents a rank-ordered list of questions with a count of the number of Candidate Matches that are potential matches if that question is answered. This form offers the option to proceed to _View Matches and Propose Connection_ or .
1. The Requesting Agent selects their desire option.
1. If the Requesting Agent selected _Answer More Questions_ include Use Case: Answer Questions. Otherwise (agent selected _View Matches and Propose Connection_), the system presents the _View Candidate Matches Form_. 
1. This use case ends.


## Alternate Flows

### Alternate Flow: Provide Required Attributes
The system will update the Requesting Agent's profile with values for any attributes not previously stored

## Wireframes

###Regen Match Home Page:

### Select Enquiry Type dialog

### Enquiry Details Form

### View Candidate Matches Form

## Issues



# Implementation Notes



* The actions hierarchy for the Canvas Tool Bar is shown in the following figure:

![](https://github.com/evomimic/map-proto1/blob/0651866b34956d79c7a08266bb87d88465000455/images/CanasToolBar-Proto1.png)

* See [images folder](https://github.com/evomimic/map-proto1/tree/main/images) for **MAP Icon** and **DAHN Icon** images.


