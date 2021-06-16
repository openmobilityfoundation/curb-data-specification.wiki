### Web Conference - Curb Working Group

* Every other week Tuesday call at 9am PT / 12pm ET / 6pm CET

## Conference Call Info

**Meeting ID:** 898 5980 7668 - Passcode 320307  
https://us02web.zoom.us/j/89859807668?pwd=ZzJrbEpTNVB4WkNqNiszcmFYVzBwZz09

**One tap mobile:** +13126266799,,89859807668#,,,,*320307# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Agenda**

**Main Topics**

1. Welcome and process (5 min) - Michael Schnuerle, OMF
1. Curb policy use case (10 min) - Kenya Wheeler, SFMTA
1. Regulation spec recap (5 min) - Michael Schnuerle, OMF
   - [draft document](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#): polygon areas, linear referencing decisions, spec creation
1. Events spec discussion (40 min) - Harris Lummis, Automotus
   - Data included in each event
   - Data sources possible
   - Pull vs Push API setup

## **Organizers**

- Hosts: [Kenya Wheeler](https://github.com/kenyaw), SFMTA / Harris Lummis, Automotus / [Michael Schnuerle](https://github.com/schnuerle), OMF
- Note Taker: [Brian Hamlin](https://github.com/bhamlinSDOT)
- Facilitator: [Angela Giacchetti](https://github.com/agiacchetti), OMF
- Outreach: [Michael Schnuerle](https://github.com/schnuerle), OMF

## **Minutes**

- 41 Attendees 
- [Recording](https://us02web.zoom.us/rec/share/uIb3rw1-g9sP92oN8xwOB0b18mGsR8JEkGGp_Hj6CVe2RsiRYDUhgC28OB6D-ps.1nEXKzmXNl4qD4Fc) - Passcode: OuH38y4?
- [Presentation Slide Deck](https://docs.google.com/presentation/d/1HnkiKCkw6qQCX1QihkYGCypzWG8cXKGVEoaxUzwPNp4/edit?usp=sharing)

**Notes**

...

**Chat Log**

00:05:11	Mary Catherine Snyder:	Good morning!

00:13:46	Michael Schnuerle (OMF):	Curb Data Specification home page: https://github.com/openmobilityfoundation/curb-data-specification/wiki

00:14:53	Michael Schnuerle (OMF):	Agenda for today’s meeting: https://github.com/openmobilityfoundation/curb-data-specification/wiki/Web-Conference-2021.06.15-Curb

00:27:07	Brian Hamlin (SDOT):	CDS Discussion: https://github.com/openmobilityfoundation/curb-data-specification/discussions

00:32:18	Brian Hamlin (SDOT):	Graphic is really helpful to break down the concepts.

00:33:00	Kevin Kelley (APS):	Do area geographies overlap, and how does that affect event reporting?

00:33:26	Marie Maxham (E&A):	Regulations and areas should definitely be separate.

00:36:56	Michael Schnuerle (OMF):	Thanks Marie, please leave that idea in the document. This is the way I’m leaning too but we want to make sure it still meets people’s use cases and needs.

00:39:04	Michael Schnuerle (OMF):	Kevin, geographies could overlap, especially areas. But we could declare that Curb Areas and Spaces are not allowed to overlap.

00:39:49	James Graham (DDOT):	For small roads, simple XY coordinates might make deriving the side of the road difficult.  Or does one of these IDs mean it's linked to a particular side when parked?

00:40:28	Mary Catherine Snyder-SDOT:	Street (Name and From-To) and Side of street might be helpful? Or a blockface ID?

00:40:57	Jacob Baskin:	Mary Catherine I think the assumption is that this would reference the curb areas spec which would have all that info

00:42:16	Mary Catherine Snyder-SDOT:	Do you also need to manage that vehicles "loading" are a wide varieties of lengths - Semis, box trucks, Prius, etc. So the "Curb" area occupancy can vary and might be challenging to measure?

00:48:51	Mary Catherine Snyder-SDOT:	thanks Harris! The project we have with US DOE PNNL is trying to predict with the occupancy of how much length of space is available and what kind of vehicles (at a general level) might fit if they are looking for space available

00:51:04	Mary Catherine Snyder-SDOT:	That's fine! I haven't been as close attention as I should be to scope in / out.

00:56:55	Jacob Baskin:	It is not clear to me that push is less complex for implementers — you have to manage fanout and retries

00:57:23	Jacob Baskin:	and registration/service discovery as Harris is discussing

00:58:05	Ryan Measel (Fantasmo):	Push makes the most sense for a base mode because it would be difficult for the database (city) to track all devices to pull.

00:58:46	Jack Reilly:	Is there a proposal to put forth both options: Push for real-time use-cases and pull for analytical, historical use-cases?

00:59:02	Ryan Measel (Fantasmo):	agreed with Jack

00:59:03	Kenya Wheeler, SFMTA:	Our IT staff have some concerns about agency infrastructure required for a PUSH API. While the latency would be great, it does mean a more storage and data management load on staff.

00:59:27	Kenya Wheeler, SFMTA:	(Not as much of a problem for SF, more of a resource issue. But this could be an issue for smaller agencies)

01:01:36	Ryan Measel (Fantasmo):	To support both, I would advocate for a simplified pull which is just “give me all events over the last X seconds”

01:01:53	Mary Catherine Snyder-SDOT:	Sorry, I've got to go. I'm hoping my day isn't full of "fanouts and retries" but it is already one of those weeks …

01:03:40	Brian Hamlin (SDOT):	Thanks everybody! Great discussion

01:03:43	Angela Giacchetti (OMF):	Thanks, all!

