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
1. If only one role is defined for the selected Enquiry Type, skip to step 6. Otherwise, the system responds by presenting the _Roles_ defined for the specified Enquiry Type and prompts the agent to select the role they will be playing in this connection. 
1. The Requesting Agent selects the _Role_ they will be playing in this connection. 
1. The system responds by presenting the _Enquiry Details Form_ for the selected Enquiry Type and Role. This form contains a  _Requirements_ section that is used to specify required characteristics of the other role(s) involved in this connection. The set of possible _attribute types_ and _requirement types_ depends upon _Enquiry Type_ and _Role_. A given _Enquiry Type_ / _Role_ combination may **require** that values be supplied for some _attributes_ or _requirements_. Other values may be **optional**. 
1. The Requesting Agent supplies values for _requirements_ and Submits the form. 
1. The system then searches for _open enquiries_ and determines whether they are _Matches_ or _Possibles_ and presents the results on the _Candidate Matching Form_. Matches are shown as `Matches` (count). If there are any Possibles, the Candidate Matching Form also presents a rank-ordered list of questions with a count of the number of Candidate Matches that are potential matches if that question is answered. This form offers the option to proceed to _View Matches and Propose Connection_ or .
1. The Requesting Agent selects their desire option.
1. If the Requesting Agent selected _Answer More Questions_ include Use Case: Answer Questions. Otherwise (agent selected _View Matches and Propose Connection_), the system presents the _View Candidate Matches Form_. 
1. This use case ends.


## Alternate Flows

### Alternate Flow: Provide Required Attributes
The system will update the Requesting Agent's profile with values for any attributes not previously stored

## Wireframes

For each of the following, provide an image that illustrates what information is displayed and what actions/options are being offered.

### Regen Match Home Page:
* Starting page for newcomers: https://www.simongrant.org/CHOICES/userinterface/registration.html
* Then: https://www.simongrant.org/CHOICES/userinterface/user-preferences.html
* then as below

### Select Enquiry Type dialog
* For returning users: https://www.simongrant.org/CHOICES/userinterface/enquiry-types.html

Interface provides outline info on the different type of enquiry, and how many the user currently has of each type. 
User chooses which type of enquiry they want to 

### Enquiries of a particular type
* https://www.simongrant.org/CHOICES/userinterface/enquiries-of-type.html

### Enquiry Details Form (single enquiry)
* For a new enquiry:
    * first  https://www.simongrant.org/CHOICES/userinterface/enquiry-basics.html
    * then https://www.simongrant.org/CHOICES/userinterface/enquiry-location.html

### View Candidate Matches Form

## Issues



# Implementation Notes



* The actions hierarchy for the Canvas Tool Bar is shown in the following figure:

!![image](https://github.com/user-attachments/assets/40dbccbd-2ce4-45d8-8dfd-5563fe1f5e9a)

![image](https://github.com/user-attachments/assets/f1097e5f-fe09-47b2-b4ac-fb24d927d3c3)


