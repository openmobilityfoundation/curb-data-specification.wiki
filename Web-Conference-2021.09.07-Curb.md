### Web Conference - Curb Working Group

* Every other week Tuesday call at 9am PT / 12pm ET / 6pm CET

## Conference Call Info

**Meeting ID:** 898 5980 7668 - Passcode 320307  
https://us02web.zoom.us/j/89859807668?pwd=ZzJrbEpTNVB4WkNqNiszcmFYVzBwZz09

**One tap mobile:** +13126266799,,89859807668#,,,,*320307# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Agenda**

**Main Topics**

1. Welcome and process (5 min) - Brian Hamlin, SDOT 
1. Regulation/Event/Metrics status (5 min) - Michael Schnuerle, OMF
1. CDS Metrics API Discussion (40 min) - Populus
   - [Review work done so far in draft spec](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#heading=h.gsqrmtuugncm)

## **Organizers**

- Hosts: Brian Hamlin (SDOT), Populus, Michael Schnuerle (OMF)
- Note Taker: Brian Hamlin
- Facilitator: [Angela Giacchetti](https://github.com/agiacchetti) (OMF)
- Outreach: Brian Hamlin

## **Minutes**

- 38 Attendees 
- [Recording and chat log](https://us02web.zoom.us/rec/share/9h0mh7flYRSkkKDVcxuw3GvchqeSiZTjbt7aNLhCFiKjzMAPq3axjPolkWNJuAYZ.GaI2HOl0ZyKOsyy5) - Password: `*E5X9a*.`
- [Main Presentation Slide Deck](https://docs.google.com/presentation/d/183FrIV7K5z9tIzs4h63auUszYHnwS_loYqV96796TUA/edit?usp=sharing)

## **Notes**

**Action Items** 

- Review GitHub Curbs API document
- Provide feedback or comment on 5 Events discussion topics 
- Thoughts on curb productivity index? 
- What part of CDS would land use data be included (if included at all)? 

**Minutes**
Working Group Process (Brian Hamlin)
* Brian welcomed the attendees and provided the group with background and an update on the Curb Working Group. 
* The CWG has moved into the implementation phase which includes the expected release of the beta version of the new Curb Data Specification (CDS) at the end of the calendar year. 
* CDS outputs will include 3 main focus areas - curbs, events, and metrics. Today’s focus is on events. 
* The next CDS meeting is scheduled for Sept 22 (Wednesday) and the topic is TBD. 
Curbs, Events, Metrics API Status (Michael Schnuerle)
* Michael provided an overview of the CDS API outputs and how they are connected. 
* Update on CDS. Architectural decisions, curbs use case document. Lists common use cases for CDS and how to implement those use cases using CDS 
* We now have a first draft of the Curbs API. It is now in GitHub and ready for everyone to review 
* 6 high level discussions about the design of Curb API, we’ve reached a consensus and these have been included in the Architectural Decisions document 
* Events API  
  * The decisions that have been made are included in arch doc 
  * 5 discussion topics need more feedback 
  * WGSC needs to create endpoints and examples in the Spec Draft document 
* Metrics API 
  * Some listed in comments will not be possible to be included in API 
  * Plan to have more discussion topics after today’s meeting 

CDS Metrics API Discussion (Jean Kao, Populus)
* Jean led the discussion on how Populus measures success at the curb. Put together ideas on what common metrics consistently pop up during conversations. 
* Many different types of curb uses and curb use case areas. Land use and location of the curb. 
  * 1st version will be access for people and access for goods.  
  * Different based on curb location. No one metric can capture everything. 
  * Successful curbs are based on how the city prioritizes that curb and if it is being used the way it is prioritized 
  * Key Metrics 
    * Total Events: total events that happen over a specific time period. (many cities don’t actually have this data) 
    * Turnover: how many events are happening per hour 
    * Average Dwell time: average amount of time a vehicle is spending at the curb. Great metric to know if the curbspace is being used as intended 
    * Occupancy percent: amount of dwell time divided by the duration. Cities want to make sure the zones are well used but they are still available when needed 
    * Curb productivity index: Interest in measuring curb productivity. Based on Fehr & Peer’s study. Measuring the number of passengers being served at the curb. Challenging to use for other types of loading because there are so many variables. Took the idea and normalized based on length and dwell time. Occupancy as a function of both time and space. Initial proposal to start the discussion. 