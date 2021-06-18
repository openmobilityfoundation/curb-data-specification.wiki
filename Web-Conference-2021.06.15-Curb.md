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
- [Recording and chat log](https://us02web.zoom.us/rec/share/uIb3rw1-g9sP92oN8xwOB0b18mGsR8JEkGGp_Hj6CVe2RsiRYDUhgC28OB6D-ps.1nEXKzmXNl4qD4Fc) - Passcode: OuH38y4?
- [Presentation Slide Deck](https://docs.google.com/presentation/d/1HnkiKCkw6qQCX1QihkYGCypzWG8cXKGVEoaxUzwPNp4/edit?usp=sharing)

## **Notes**

Michael Schnuerle (OMF) provided a brief introduction and detailed the working group process
* OMF Vision 
* Implementation phase background 
* Short-term scope – CDS focusing on commercial loading activities 
* Today’s call will be focused on CDS Events spec 
* Upcoming meeting will be on June 30 (Weds) meeting will recap Events and begin discussion on Metrics specification 

Curb Policy Use Case:  Kenya Wheeler (SFMTA, WGSC member) discussed how SFMTA is using the curb digitally and how CDS could help improve their workflow 
* Lack of loading space creates safety hazards 
* Mismatch between curb allocation and how people get around. 90% of curb space is dedicated to storage of vehicles. This does not align wit SF’s goals 
* New curb management strategy created an updated curb hierarchy which prioritizes active uses of the curb 
* Shared Spaces Program allowed SF to test new prioritization model 
* Would like to use CDS to help with SFMTA to develop a holistic curb asset data model 
    -This will also include public facing tools and APIs to interact with curb data 

Regulations Spec Recap:  Michael Schnuerle (OMF) led the recap from last weeks Regulation Spec discussion 
* CDS will be  starting out with a polygon definition of curb areas 
* Use of linear references will be optional but strongly encouraged. Being optional will allow more to participate  
* CDS will use UUIDs to uniquely identify all areas 
* Drafting of CDS will take place in a working Google doc [here](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#heading=h.ppohp66pxixv). It will eventually be moved to Github for a more formal review 
    -Everyone should review [this document](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#heading=h.ppohp66pxixv)before the next meeting! 
* Geometry graphic shown. Jacob Baskin (COORD, WGSC member) suggests calling curb Curb Zone 
* Marie Maxham (E&A) recommends that the regulations and areas should definitely be separate  
* Michael recommends that comments on Google doc should be provided by end of June or by July 13th meeting at latest