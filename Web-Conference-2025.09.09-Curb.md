### CDS Working Group 

* **Monthly** on Tuesday at 9am PT, 12pm ET, 5/6pm CET - _open to the public_
* **Zoom Registration and Join Link:** https://us02web.zoom.us/meeting/register/tZ0lcuCgrjwsHNyZRagmc86b12iCmWGBHfjq
   * _One tap mobile_: +13126266799,,89859807668#,,,,*320307# US (New York) 
* **Signup to the [Mailing List](https://groups.google.com/a/openmobilityfoundation.org/g/wg-curb)** for emails and calendar invites

## **Agenda**

<img src="https://i.imgur.com/TfV95Vw.png" width="150" align="right" padding-left="15px" />

**CDS 1.1 Release Candidate Review** - [Milestone](https://github.com/openmobilityfoundation/curb-data-specification/milestone/4) - [Release Draft](https://github.com/openmobilityfoundation/curb-data-specification/pull/200) - [all changes](https://github.com/openmobilityfoundation/curb-data-specification/pull/200/files) - [browsable dev branch](https://github.com/openmobilityfoundation/curb-data-specification/tree/release-1.1.0) 

_The new version of CDS is ready to go through the OMF's approval process, and adds curb objects, enforcement data and metrics, payment method details, real-time activity tracking, connecting to external data sources, more vehicle properties, computer vision fields, curb color schemes, and lots of other new details and features._

* Welcome (5 mins) 
* Announcements (5 mins)
* CDS 1.1 Release Candidate Review (45 mins) 

## **Organizers**

- Hosts: Michael Schnuerle, OMF
- Note Taker: Michael Schnuerle, OMF
- Facilitator: Michael Schnuerle, OMF
- Outreach: Michael Schnuerle, OMF

## Action Items and Decisions

- Review the [CDS 1.1 Release Draft](https://github.com/openmobilityfoundation/curb-data-specification/pull/200)
- Vendors and Operators: start building your tools and services to the CDS 1.1 spec
- Cities: Look on how to update your contracts and RFPs to require the use of CDS 1.1 

## Minutes

- 48 Attendees
- [OMF Slides](https://docs.google.com/presentation/d/13spr_kkYr9egCNnsuYGV7phrv9O3R8JHu2_9c6jFs_M/edit?usp=sharing)
- [Recording](https://us02web.zoom.us/rec/share/_y7n3X8l_hwB13H5moGYsBtxn3TBBpLJBBJrieHT5BQ7hbcsf0vZCIQlGgaLcQ8H.d8tE8R7F_xfGxG8-) - Password `HJI%q2++`

### Notes

#### Release Candidate Review

- Thank you to the MDS member steering committee, and USDOT OMF SMART Grant Collaborative cities and vendors
- Over 170 individual commits for the release so far on GitHub

#### Feature overview

- See slides and recording for details of overview

#### Feature details and questions

- Curb Objects
- Enforcement
- Payment Methods
- Real time push Events
- External References

- Policy Color
   - How many combos are around? Fields are optional. Pulled from Seattle to start and other cities too to cover 99% of what's out there. Colors are not defined, each city can define their own. Not a finite combination of colors. 
- Vehicle Properties
- (Michael having internet connection issues...)
- Computer Vision - edge detection, so need confidence levels. One confidence level for plates, most other vehicle fields get a level. Vehicle properties will be broken out into their own Vehicle objects in a future breaking release, like 2.0.
- Curb Polylines

#### Chat

* 00:05:16	Steph Piperno:	Steph Piperno (she/her), Denver Regional Council of Governments
* 00:05:38	Michael Schnuerle (OMF):	Meeting Agenda and links for today: https://github.com/openmobilityfoundation/curb-data-specification/wiki/Web-Conference-2025.09.09-Curb
* 00:05:40	Brian Hamlin (Seattle DOT):	Reacted to "Meeting Agenda and l..." with 👋🏻
* 00:05:55	Prithvi Deore (SCAG):	Prithvi Deore (she/her), Southern California Association of Governments (SCAG)
* 00:07:46	Aylene McCallum (OMF):	Registration details for OMF Members attending CoMotionLA 2025 will be sent later today
* 00:07:51	Michael Schnuerle (OMF):	https://github.com/openmobilityfoundation/curb-data-specification/wiki/Release-1.1.0
* 00:08:17	Aylene McCallum (OMF):	As a reminder, all OMF Commercial Members receive two complimentary tickets to CoMotionLA
* 00:08:41	Aylene McCallum (OMF):	And all public agencies are able to register for CoMotionLA for free (not just OMF members)
* 00:09:06	Jerad Weiner (San Francisco Public Works):	Reacted to "And all public agenc..." with 🙌
* 00:10:29	Brian Hamlin (Seattle DOT):	Reacted to "Prithvi Deore (she/h..." with 👋🏻
* 00:10:52	Andrew Glass Hastings (OMF):	The OMF Summit will be integrated into CoMotion LA this year - one engaging event Nov 12-13. The OMF Summit Track will highlight many MDS & CDS current and future use-cases, will include discussions with OMF city leadership, professional development opportunities and a super fun walking tour! Hope you will join us!
* 00:10:55	Johan Høgåsen-Hallesby (Beta Mobility):	👋 Johan Høgåsen-Hallesby, Beta Mobility (Oslo/Copenhagen). Been working with both national and city regulation, particularly interested in making CDS relevant and implemented in a European context.
* 00:11:33	Andrew Glass Hastings (OMF):	Reacted to "👋 Johan Høgåsen-Hal..." with 👋
* 00:11:36	Aylene McCallum (OMF):	Reacted to "👋 Johan Høgåsen-Hal..." with ❤️
* 00:12:06	Brian Hamlin (Seattle DOT):	Reacted to "👋 Johan Høgåsen-Hal..." with 👋🏻
* 00:32:49	Lars Ove Kvalbein, City of Bergen, Norway:	This is truly mind-blowing fantastic new features! I just can't wait to test this out!
* 00:32:58	Emily Lindsey, DRCOG:	Reacted to "This is truly mind-b..." with 🎉
* 00:32:58	Max Holperin:	Reacted to "This is truly mind-b..." with 👍
* 00:33:01	Brian Hamlin (Seattle DOT):	Reacted to "This is truly mind-b..." with 💯
* 00:33:09	Johan Høgåsen-Hallesby (Beta Mobility):	Reacted to "This is truly mind-b..." with ❤️
* 00:33:25	John Lundstrom:	I will be putting that EV session data to work in Minneapolis!
* 00:33:32	Aylene McCallum (OMF):	Replying to "This is truly mind-b..."

* This is due to the amazing engagement of our members and the broader OMF / digital infrastructure community.  THANK YOU!
* 00:33:35	Brian Hamlin (Seattle DOT):	Reacted to "I will be putting th..." with ❤️
* 00:33:45	Johan Høgåsen-Hallesby (Beta Mobility):	Reacted to "This is due to the a..." with 👍
* 00:34:51	Max Holperin:	I wonder how many combos of colors/patterns are around. Is each associated with a specific policy?
* 00:35:40	Max Holperin:	Does the municipality choose those policy links, or is it pre-defined in CDS?
* 00:35:56	John Lundstrom:	Reacted to 👋 Johan Høgåsen-Hal... with "❤️"
* 00:35:56	John Lundstrom:	Reacted to 👋 Johan Høgåsen-Hal... with "👋"
* 00:35:57	John Lundstrom:	Reacted to 👋 Johan Høgåsen-Hal... with "👋🏻"
* 00:36:00	John Lundstrom:	Reacted to This is truly mind-b... with "🎉"
* 00:36:00	John Lundstrom:	Reacted to This is truly mind-b... with "👍"
* 00:36:00	John Lundstrom:	Reacted to This is truly mind-b... with "💯"
* 00:36:01	John Lundstrom:	Reacted to This is truly mind-b... with "❤️"
* 00:36:01	Leo Burnett (OMF):	Reacted to "I will be putting th..." with ❤️
* 00:36:16	Andrew Glass Hastings (OMF):	One note about the Curb Collaborative - Michael mentioned at the top of the call that many of these CDS changes came directly from the real-world experience of the Curb Collab cities’ implementation of CDS. This is an incredibly valuable feedback loop to make the spec better!

* We want to build on this momentum and convene the next Curb Collaborative cohort of cities - this time international - from US, Canada and Europe. The Collab will be a forum for cities to share and learn with each other in virtual and in-person meetings as they digitize their curbs using CDS. 

* If you or your city/agency/MPO are interested in learning more about the next Curb Collaborative please send me a note at Andrew@openmobilityfoundation.org
* 00:37:15	Max Holperin:	👍
* 00:37:46	Johan Høgåsen-Hallesby (Beta Mobility):	Reacted to "One note about the C..." with 👍
* 00:38:13	Graham Rossmore (LADOT Parking):	did Michael cut out?
* 00:43:58	Chad Agate (Autolane):	Dropping for my next meeting, I’ll look for the recording later.  Nice work y'all.
* 00:52:01	Brian Hamlin (Seattle DOT):	Michael is the real MVP here. Makes everything look very easy but it's a lot of work
* 00:52:22	Michael Schwartz (INRIX):	Reacted to "Michael is the real ..." with ❤️
* 00:52:28	Johan Høgåsen-Hallesby (Beta Mobility):	Re: The question on use-cases. Particularly excited about the addition of ‘Curb Objects’. 

* Context: We’re currently running an AI-model on time series of aerial photos identifying stranded assets in public space (i.e. parked boat trailer on a public road). Mapping the known and expected objects next to the “unwanted” ones will make for an interesting analysis.
* 00:52:31	Aylene McCallum (OMF):	Reacted to "Michael is the real ..." with ❤️
* 00:52:40	Michael Schnuerle (OMF):	Reacted to "Re: The question on ..." with 🎉
* 00:52:46	Michael Schnuerle (OMF):	Reacted to "Michael is the real ..." with 🫣
* 00:52:50	Johan Høgåsen-Hallesby (Beta Mobility):	Reacted to "Michael is the real ..." with ❤️
* 00:52:53	Michael Schnuerle (OMF):	Reacted to "did Michael cut out?" with 👍
* 00:53:05	Lars Ove Kvalbein, City of Bergen, Norway:	Reacted to "Re: The question o..." with 👏
* 00:53:20	Aylene McCallum (OMF):	We just want to love on you Michael
* 00:53:22	Kenya Wheeler, SFMTA:	Here, here! Thank you Michael for all your efforts behind the scenes in marshaling comments at the Working Group and especially on GitHub into context for CDS 1.1!
* 00:53:26	Brian Hamlin (Seattle DOT):	Going beyond CDS 1.1 - a lot of the cities now have momentum of using the spec and testing it out. I imagine we 'll have lots of solid updates in the future!
* 00:53:27	Jerad Weiner (San Francisco Public Works):	Thank you!
* 00:53:32	Johan Høgåsen-Hallesby (Beta Mobility):	Thank you!
* 00:53:35	Kenya Wheeler, SFMTA:	Reacted to "Going beyond CDS 1.1…" with 👍🏾
* 00:53:37	Brian Hamlin (Seattle DOT):	Reacted to "Re: The question on ..." with 👏
* 00:53:40	Michael Schwartz (INRIX):	Thanks!
* 00:53:41	Kenya Wheeler, SFMTA:	Reacted to "Re: The question on …" with 🎉
* 00:53:51	Nate Deshmukh Towery:	Congrats!
* 00:54:14	John Lundstrom:	Reacted to Re: The question on ... with "👏"
* 00:54:14	John Lundstrom:	Reacted to Re: The question on ... with "🎉"
* 00:54:15	Kenya Wheeler, SFMTA:	Reacted to "Michael is the real …" with ❤️
* 00:54:19	Prithvi Deore (SCAG):	Thank you!
