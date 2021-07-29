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
1. Regulation/Event/Metrics spec recap (5 min) - Michael Schnuerle, OMF
1. CDS Regulations API Discussion (40 min) - Review first draft of Regulations API
   - It includes regulations, location reference, curb zones, curb areas, and curb spaces.
   - This will be a more technical meeting, so bring your tech/product people into the room for discussions.
   - Other CDS APIs (Events, Metrics) will be reviewed in future meetings.
   - [draft document](https://docs.google.com/document/d/1UgD2fHtVyIMwNG-qXJRv-gcY7nCdYxokbMsLTs32Em4/edit#)

## **Organizers**

- Hosts: Brian Hamlin, Jacob Baskin, OMF
- Note Taker: Brian Hamlin, OMF
- Facilitator: [Angela Giacchetti](https://github.com/agiacchetti), OMF
- Outreach: [Michael Schnuerle](https://github.com/schnuerle), OMF

## **Minutes**

- 42 Attendees 
- [Recording and chat log](https://us02web.zoom.us/rec/share/i7hXAe25Fy11lXRSl096owx66Y_e-UmRAcXTnQ3z9dqEJF5YRVM7KlFdp9NGVKjb.N_yiBXSLsrUISXJa) - Passcode: !=xr.&x1
- [Main Presentation Slide Deck](https://docs.google.com/presentation/d/1o7mCzUoQT4leBRSzHGe9MyasAWm7KyccsnVLQ50X_64/edit?usp=sharing)

## **Notes**

Michael Schnuerle (OMF) led a recap on the Curb, Events, and Metrics APIs 
* Curb API has been changed from Regulations API to Curb API. There is a lot more than regulations 
* Lots of open questions in the Event and Metrics API on the shared Google doc. Please provide comments there if you can 
Michael Schnuerle (OMF) and Jacob Baskin (COORD) led discussion on CDS Curb API Review 
* Jacob has synthesized COORD, CurbLR, and other available sources to create the basis for the Curb API 
* Different geometric areas each with their own endpoint. Each will be a GeoJSON   
  * Area (optional) 
  * Zone (required) 
  * Space (optional)  
* Area 
  * Geometric definition 
  * Name 
* Zone 
  * Regulations and LRS is included here 
  * Regulation objects similar to CurbLR 
    * User Class 
    * Rule 
    * Time Span 
    * Rate 
  * Location Reference objects 
  * Outlined the requirements 
    * Always have common regulation along entire extent 
    * Never span multiple blocks 
    * Never overlap other curb zones 
    * Unique ID UUID 
    * It should NOT be possible to legally park a single vehicle in 2 zones 
      * Jacob B: This is a should and not a must because sometimes you can park in 2 separate zone   
* Space 
  * Length, width, space number, availability 
* Curb API doc has plenty of open discussion questions that we would really like feedback/comments on 
Discussion of Curb API
* Henry (Miami): Why cant a zone span multiple blocks? 
  * Jacob (COORD): Some fields wouldn’t work if it spans multiple blocks, what do you do with intersections 
  * Henry (Miami): What do you do when there are entire multi-block policies? 
  * JB(COORD): CDS is meant to be a data exchange format and not define a system architecture for how cities manage their curbs. CDS should be very easy for people to build tools to read spec and connect between cities and provides/users. Standard does not need to be the same between cities. Agnostic to how to build it. 


