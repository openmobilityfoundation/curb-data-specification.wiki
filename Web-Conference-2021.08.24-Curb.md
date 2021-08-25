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
1. Regulation/Event/Metrics spec recap (5 min) - Michael Schnuerle, OMF
1. CDS Events API Discussion (50 min) - Harris Lummis (Automotus)
   - [Review work done so far in draft spec](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#heading=h.iuwkn44h54ou)

## **Organizers**

- Hosts: Brian Hamlin (SDOT), Harris Lummis (Automotus), Michael Schnuerle (OMF)
- Note Taker: Tomas Carranza, LADOT
- Facilitator: [Angela Giacchetti](https://github.com/agiacchetti) (OMF)
- Outreach: Brian Hamlin

## **Minutes**

- 41 Attendees 
- [Recording and chat log](https://us02web.zoom.us/rec/share/So8g6_NZxyGaYzGam5bpT3XMI7VVv4wyUZRxWj54Yr925VMirJaBxywBKRvPq628.IrXaElrqVkrh4IRM) - Passcode: s6%k8B*B
- [Main Presentation Slide Deck](https://docs.google.com/presentation/d/1gpV7Yd-Woc2EJQtUygHfH-w47BAPJpZ2lhoaKI8cMW0/edit?usp=sharing)

## **Notes**

**Action Items** 

1. New Discussion Areas
   - event_type and vehicle_states - what to add, how to structure - what can you measure + what do you want to measure
   - Endpoints for GET /events (list of events by recency, therefore RT and historic) and GET /status (current state of curb usage)
   - How are provider IDs handled? Globally unique like MDS in a file? Locally unique and managed by each agency as fleet registration happens? Does every company get 1 ID, or could company divisions (Freight, Ground, etc) have their own IDs?
   - What types of vehicle IDs are possible? License place number, unique UUID provided by provider like MDS, VINs, registration number, etc. Could be an ID that is agreed upon by city and operator.
   - Add vehicle properties - what properties need to be added? Permit number (optional and sent only in company feed)? Already have length. Class. Loading side. Back ramp. Drones deployable.
1. Add examples in doc for data sources (sensors, company feed, cam, etc) to show how optional fields can be used.
1. Clarify that policies are not active or enforced except between the start/end times listed in the policy.

**Decisions**

May need to add this to the [Architectural Decisions doc](https://github.com/openmobilityfoundation/curb-data-specification/wiki/Curb-Architectural-Decisions).

- Curb Areas can overlap. Add language, make array in Events
- Endpoint Push is too hard for this version, so everything needs to be Pull
- Sensor status should come through in this feed to make it easy for consumers (no cross checking needed) to know sensor operational status
- Mimic MDS/GBFS structure for vehicle_type and propulsion_type, starting with what's in MDS/GBFS, but defining values here in CDS, then aligning them more directly with the future MDS 2.0

**Minutes**

...