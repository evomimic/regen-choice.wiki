I am (humbly) suggesting Regen Match is really about Connecting people and organizations with each other.

## Architecture Diagram

![image](https://github.com/user-attachments/assets/e3f49038-d5b4-4e51-a960-c25ff2b0cbc4)


## Architectural Elements
* _**Agent**_ a person or organization seeking a connection.
* **_Agent Properties Commons_** -- a decentralized, distributed, democratically governed social system that defines and evolves a set of _attribute types_ whose values characterize Agents. Examples could include birthdate, gender identity, specific interests, income, relationship status. See [Sharing: interest; activity; relationship](https://wiki.simongrant.org/doku.php/ch:sharing) for many other examples.
* _**Agent Data Vault**_ -- a private space which my values for _agent properties_ are stewarded. 
* _**Matchmaking Space**_ -- a venue where we discover each other via the iterative RegenMatch process. 
  * A Matchmaking Space contains a pool of standing enquiries (offers).
  * Each enquiry is originated by an agent (and belongs to the agent)
  * Each enquiry has a lifecycle (i.e., a set of states and state transitions)
  * the identity of the owning agent for an enquiry is not visible to other agents during the matching process
* _**Matchmaking System**_ -- an information system that orchestrates the connection process: storing offers, looking for and presenting candidate matches, requesting clarifications, suggesting requirements adjustments, allowing agents to propose a connection with a matched candidate, allowing agents to accept proposed connections.

Simon's Requirements:
	• answers need to be unchangeable, time-stamped -- immutable, non-forgeable, non-repudiable
	• new answers may be supplied to a question
	• at any point time, an agent can only have one answer for a criterion
	• answers to enquiries may have a time-limit
	• you never get fewer
	
	• enquiry modes:
		○ active mode: I'm actively engaging in the enquiry
		○ passive/standing mode: leave the enquiry out there for other people to find
		○ de-activated -- needn't be accessible to anyone else
		○ retired/deleted enquiry



# Assumed context:

## Arena: 
* a pool of agents (people or groups or organizations)
* some are seeking some type of relationship with others -- an employment relationship, a romantic relationship, a membership relationship (e.g., in a co-op), a business partnership? a service relationship? a hobby relationship (e.g., tennis partner, chess opponent, musician)
	• work life, personal life, social life
	• some of these relationships are asymmetrical (employer role/employee role, service provider role/service requester role) others may be symmetrical (e.g., romantic partner role).


[Canonical Enquiry (Connection) Types](https://wiki.simongrant.org/doku.php/ch:enquiry_types) -- distinguished by the types of questions being asked:
* [sharing](https://wiki.simongrant.org/doku.php/ch:sharing) including dating/relationships, interests, activities
* [collaborating](https://wiki.simongrant.org/doku.php/ch:collaborating) in business partnerships, collectives, ventures, etc.
* [living](https://wiki.simongrant.org/doku.php/ch:living) arrangements: communities, communes, co-housing projects, ecovillages, etc.
* individuals [helping](https://wiki.simongrant.org/doku.php/ch:helping) or serving other individuals, including trades and many other services
* people [joining](https://wiki.simongrant.org/doku.php/ch:joining) groups, such as clubs, associations, religious bodies 
* [employment](https://wiki.simongrant.org/doku.php/ch:employment) of people by organisations, usually paid, sometimes unpaid