### Web Conference - Curb Working Group

* Every other week Tuesday call at 9am PT / 12pm ET / 6pm CET

## Conference Call Info

**Meeting ID:** 898 5980 7668 - Passcode 320307  
https://us02web.zoom.us/j/89859807668?pwd=ZzJrbEpTNVB4WkNqNiszcmFYVzBwZz09

**One tap mobile:** +13126266799,,89859807668#,,,,*320307# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Agenda**

**Main Topics**

1. Welcome and process - Michael Schnuerle, OMF
   - [Pre-meeting survey results](https://docs.google.com/forms/d/e/1FAIpQLSdoOIFx8L-KrIOY0_vQW0L0ybuzxA0n3994PZu7iMc6saVdtQ/viewform)
1. Regulation spec discussion - Jacob Baskin, Coord
   - "Location" starting point - bounding box, existing specs

## **Organizers**

- Hosts: [Jacob Baskin](https://github.com/jacobbaskin), Coord / [Brian Hamlin](https://github.com/bhamlinSDOT), SDOT / [Michael Schnuerle](https://github.com/schnuerle), OMF
- Note Taker: [Marisa Mangan](https://github.com/marisamangan), SANDAG
- Facilitator: [Angela Giacchetti](https://github.com/agiacchetti), OMF
- Outreach: [Michael Schnuerle](https://github.com/schnuerle), OMF

## **Minutes**

- 36+ Attendees 
- [Recording](https://us02web.zoom.us/rec/share/m3e-pZ7SBibsfgApMkBF3oH56l-68GC1i3vZfgxEUofF5TV_vWA5xbgFBv0Qjsa_.q5_xvHh08bBzvG-n) Passcode: NzMpR2+3 
- [Presentation Slide Deck](https://docs.google.com/presentation/d/1_GKyEKENbwWPc1_ONrVDVBniqDCzMTlmTRP637VHFq4/edit?usp=sharing)

**Notes**

Michael Schnuelre provided a brief intro
- Short term scope - CDS development for commercial loading
- Today's call focused on regulations
- Reminder project timeline includes CDS design thru Sept 2021 with finalization occurring by end of the calendar year
- Upcoming June Curb WG meetings to focus on events and metrics specs

Curb Survey - policy use cases - 12 responses across 9 agencies and 3 companies
- Most respondents using tools to assist with curb asset management
- 80% using in-house standard or no standard at all
- 3 using CurbLR but 2 not using it now as they'd like to support for future work
- Remaining standards used - Coord, OpenStreetMap and other in-house formats
- Use cases does curb data collection support - large majority 75% - asset inventory and cataloguiing regs and measuring utilization
- 10-20% using it to optimize curb use for fairness/equity, monitor curb payments, dynamically give access to curb uses
- Curb WGSC welcomes more responses

Regulations Spec Discussion led by Jacob Baskin, Coord (Curb WGSC member)
- Way for cities to specify a loading area and applicable regulations to share with companies and public
- Goal in the greater vision is to move beyond digital asset and dynamically manage the curb space
- Reason for the kick-off survey was to look at existing spec use
- Several ways of bridging data between specs
- - Take Curb LR and maintain compatibility with it. Write data in format that's valid by new spec and considered valid by CurbLR. Field compatibility across both specs. Could be constraining to a new spec but also beneficial if CurbLR continues to be used. Survey so far doesn't show a large Curb LR compatibility need yet
- - Location - how do we talk about a given place on a curb.  CurbLR defines curb as one dimensional line. GIS practitioners may start with a polygon to account for how long curb may extend into the street. Do we have curbs be a line or an area? Advantages of using a line - any area involves a certain amount of educating guesses - how long outward does it extend. GIS buffers help account for GPS inaccuracies? Is bounding box needed in the end given this GPS inaccuracy?
- - Compatibility - Value in producing a spec you can automatically translate from one spec to another format. Write a tool that works for many - definitions compatible, adding some optional elements unique to each spec, but the result 
