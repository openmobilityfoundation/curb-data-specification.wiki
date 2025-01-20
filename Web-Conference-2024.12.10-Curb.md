### CDS Working Group 

* **Monthly** on Tuesday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZ0lcuCgrjwsHNyZRagmc86b12iCmWGBHfjq
   * _One tap mobile_: +13126266799,,89859807668#,,,,*320307# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-curb)** for emails and calendar invites

## **Agenda**

**CDS Event API - Payment Methods**

* Welcome (5 mins) 
* Announcements (15 mins)
   * [OMF Summit Recap](https://www.openmobilityfoundation.org/5-key-takeaways-2024-omf-summit/)
   * 2025 Conferences
   * CDS [1.0.1 Patch](https://github.com/openmobilityfoundation/curb-data-specification/milestone/6)
   * CDS [Curb Objects](https://github.com/openmobilityfoundation/curb-data-specification/pull/126) Update
* Presentation: TBD (10 mins)
* Event Payment Methods - #[157](https://github.com/openmobilityfoundation/curb-data-specification/issues/157) (20 mins) 
* Your Curb Plans and Goals for 2025 (10 mins)

## **Organizers**

- Hosts: Kenya Wheeler, SFMTA
- Note Taker: Brian Hamlin, SDOT
- Facilitator: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF

## Action Items and Decisions

1. Let OMF know what conferences you will be attending
1. Provide comments of latest branch of [Curb Objects](https://github.com/openmobilityfoundation/curb-data-specification/pull/126)
1. Open github discussion re: OGC (Open Geospatial Consortium)
1. Create list of potential payment options and a list of use cases for payment methods on github [#157](https://github.com/openmobilityfoundation/curb-data-specification/issues/157)
1. Adjust the next Jan 7 WG meeting to not overlap with TRB


## Minutes

- 41 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/1e0nrw4fK80vCEhC8BS1h1FOer-dProFAJaAQsOr_NHA/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/z1H-z7zbMWP-fTkwCyysWqUcNCzMnBj3MscLINQnkbWujiMwcDR-HqxVBk61Kmoy.nwaDI8RqVgBHP1Iz) - Password `QGM0&&Mx`

### Notes

#### Curb Working Group Intro and Announcements
 - Michael Schnuerle (MS) - OMF opened the meeting up by welcoming everyone and led the background on CDS
 - Angela Giacchetti (AG) – OMF gave a rousing recap on the November OMF Summit in LA, detailing 5 key takeaways and how much fun everyone had
 - MS highlighted that in 2025 OMF staff plan to attend TRB, CoMotion, and IPMI. 
 - MS detailed the 1.0.1 patch release which primarily clarifies and cleans up types (no new functionality)
 - MS gave update on Curb Objects which is now pushed to development branch. This will be included in eventual 1.1 release. Big thanks to CurbIQ for all their hard work! MS encourages WG members to leave comments on Curb Objects in github
 - Edwin van den belt (EVB) asked if OGC was taken into account for describing how CDS/Curb Objects are written. MS recommends EB to create an issue on github for WG to discuss OGC.



### Event Payment Methods – Matt Davis (MD) Populus
 - MD led discussion on adding a payment method field to CDS Events #157
 - CDS currently has no way of indicating payment method information. There is a need for cities and companies to know how a curb user paid for a curb event. Similar to how MDS does it.
 - MS noted that he would prefer CDS to be more aligned with MDS but would like input on how cities are describing these events now
 - Hernan Mejia (HM) likes the idea of separating the payment (cash, credit/debit) and the payment method (meter, pay station, app) Jacob Malleau (JM) noted that should include QR code as well. 
 - Kevin White (KW) recommended WG reference SFMTA public API for meter revenue transactions
 - MS would like a list of potential options and a list of use cases for this type of information




### Curb Plans and Goals for 2025
 - Felix Mark – Inrix – Continuing to work with SFMTA to digitize entirety of San Francisco
 - Jacob Malleau – CurbIQ – continue working on SMART grant projects. Would like dedicated WG sessions for lessons learned
 - Em Burnett – OMF – Continue to finalize white papers on OMF collab
 - David Von Stroh – CS - In Philly we will be looking at developing a CDS version that includes the entire right-of-way, so at some point we might have discussion in this forum of how that CDS+ branch would sit in relationship to the standard CDS
 - Kevin White – Walker – working with Minneapolis to CDSify their asset management program and work with freight operators to understand how they want to use tools
 - AGH – OMF – Grow CDS SIGNIFICANTLY in EU. Cityfi will be extension of OMF in EU
 - Kenya Wheeler – SFMTA – creating digital twin of all San Francisco. Doing occupancy pilot with Automotus



### Wrap Up
 - Next meeting will be adjusted so it won't be after the holidays on January 7 to not overlap with TRB. Be on the lookout! Now scheduled for Jan 28.