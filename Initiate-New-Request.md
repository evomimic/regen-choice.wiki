**Description:** This use case enables an Agent to initiate a new Connection Offer of for a specific ConnectionType. At the conclusion of this use case, the Matchmaking system will have accepted the new offer and will begin looking for candidate matches (in the background).

**Actor:** Agent

**Preconditions:**

* Human Agent has established an identity and a Profile with the Regen Match System
*

**Post-conditions:**

* Agent will have a new Active Offer in the Matchmaking System
**Assumptions:**

## Main Flow

1. This use case starts when an Agent selects **_Initiate New Connection Offer**.
2. The system responds presenting a _**Select Offer Type**_ page that prompts the Agent to select from a list of available types.
3. The Agent selects an _Offer Type_
4. The system displays the **_Define Your Offer_** frame that is pre-populated with type-specific attributes. The system prompts the agent to provide:
  * attributes of the offer itself (i.e., answers for criteria associated with this OfferType)
  * requirements o

## Alternate Flows