### Web Conference - Curb Working Group
 
* Every other week Tuesday call at 9am PT / 12pm ET / 6pm CET

## Conference Call Info

**Meeting ID:** 898 5980 7668 - Passcode 320307  
https://us02web.zoom.us/meeting/register/tZ0lcuCgrjwsHNyZRagmc86b12iCmWGBHfjq

**One tap mobile:** +13126266799,,89859807668#,,,,*320307# US (New York)

**Dial by phone:** +1 929 436 2866 (US) ([Find your local number](https://zoom.us/u/aeJWJsuC2b))

## **Agenda**

**Main Topics**

1. Welcome and process (10 min) - Jacob Larson, City of Omaha
1. [CDS Release Candidate](https://www.openmobilityfoundation.org/about-cds/) Launch and Recap - Angela Giacchetti (OMF)
1. CDS Approval Process Status - Michael Schnuerle (OMF)
1. How to Use GitHub - Michael Schnuerle (OMF)
1. Your questions, [feedback](https://github.com/openmobilityfoundation/curb-data-specification/pull/71) and asking for help - Michael Schnuerle (OMF)
1. Open Spec Items for Discussion - Michael Schnuerle (OMF)

## **Organizers**

- Hosts: Jacob Larson, City of Omaha
- Note Taker: Zane Clark, Automotus
- Facilitator: Michael Schnuerle (OMF)
- Outreach: Jacob Larson, City of Omaha

## **Recap**

- 41 Attendees 
- [Recording and chat log](https://us02web.zoom.us/rec/share/caUgzmhhEDThi4eYBJdrezCgvGGvGbth7CqBYhuk-NgWgUjCxfWdIuyhpnBWePgQ.F_SGXJtEeCxGj6H5) - Passcode `v%aKC^m9`
- [Main Presentation Slide Deck](https://docs.google.com/presentation/d/1V9Yi8gRMVFxyhqXbNgouyERiRqeg_V3xJ75srwz1l5A/edit?usp=sharing)

## **Notes**

### **Action Items** 

- Define `month` time enum in general information
- Create an `idling` activity
- Support no standing and no cruising. Potentially requires some new activity definitions
- On the CDS website, host a form where municipalities can ask, "How does this policy map to CDS?".

### **Minutes**

Agenda:

1. CDS Overview
2. Schedule
3. Launch + Resources
4. Open Spec Items
5. Questions

#### CDS Overview:

**Action Item**: Jacob L asked if there was an update on Passport? Michael S. said that there wasn't yet Release
candidate to the OMF Tech Council for final approval

#### Schedule:

2/22/2022 Meeting, Topics TBD

#### Launch and Resources by Angela G.

- CDS Launch Resources, links in the meeting deck
- Scope of Work: focused on commercial loading activities
- Next step for release candidate: Review w/ Tech Council
- In the meantime, the release candidate is ready for use! Review, refine, apply to pilot projects
- Resources about CDS
- Implementation Resources
    - [Github](https://github.com/openmobilityfoundation/curb-data-specification): if you only save one link, save this
      one
    - Policy Language
    - Privacy Guidance: Draft form, finalize when spec is final
    - Pilot Program Guide
- Some Links from Angela:
    - [About CDS](http://www.openmobilityfoundation.org/about-cds/)
    - [Blog](https://www.openmobilityfoundation.org/announcing-curb-data-specification-version-1-0/)
    - [Slides](https://docs.google.com/presentation/d/1XF1Z-_1uLHq5WL98kMIfg43xLRxLZ1ZpBkGnZBPV-j0/edit?usp=sharing)
    - [One pager](https://docs.google.com/document/d/1XfGKTd1fR9WOXDky1MKjAD3AQT79Sqac2xZGdELPC3w/edit?usp=sharing)
    - [Github](https://github.com/openmobilityfoundation/curb-data-specification)
    - [Policy language](https://github.com/openmobilityfoundation/governance/blob/main/technical/OMF-CDS-Policy-Language-Guidance.md)
    - [Privacy guidance](https://docs.google.com/document/d/1Mb1wpy4AFJ1MLvDpSIJsii4_1j2JC16NxNUVPI5BMNM)
    - [Pilot program guide](https://docs.google.com/document/d/117kJhXp6ldv7KHq7k9wHONHVVHw00xweaHpORVu_c10/edit?usp=sharing)

#### Open Spec Items

Michael Danko Introduction. Welcome, Michael D.!

##### Github How To by Michael S.

- Branches
    - Dev Branch: This is the branch you could contribute to
    - Release-1.0.0: Close to the main branch. A feature branch with the changes that will be merged into the main
      branch
- Issues
    - Form-like
    - Setup labels on the right
    - Pre-work for changes, another alternative for this is Discussions (below)
- Discussions
    - Free-form discussion for potential changes
    - Discussions often become issues or contributions
- Pull Requests
    - Most complicated
- Wiki
    - Meetings
    - Release Plan
    - Timeline
    - Meeting Agendas

##### Open Discussion Items

###### `max_stay` and `no_return` units and defaults

Similar to adding a `unit` to
the [Rate](https://github.com/openmobilityfoundation/curb-data-specification/tree/main/curbs#rate) object.

`max_stay` default:
> If not specified, the curb may be used under this regulation indefinitely.

`no_return` default:
> Defaults to 0.

**Action Item**: Michael D. brought up the excellent point that not all months, quarters, or years are the same
duration. How do we handle this on the backend?

- Henry E. mentioned that they often sell services on the basis of a month, so having this enum would be handy
    - calendar month
    - rolling month e.g. the 17th of one month to the 17th of another month
- **Action Item** Define month in general information
- **Action Item** Create a discussion, bring in Henry E. and Michael D. Suggest a `fixed` unit

###### Travel vs No Stopping

- Henry E. brought up the use case where we want to allow `parking`, but disallow another activity such as `idling`
  or `loading`
    - Matt D. brought up a similar use case where `parking` might be allowed, but a municipality wouldn't want a parcel
      delivery truck to use it for unloading
    - **Action Item**: Create an idling activity
    - How would we detect idling?
        - Not visually or via events api. It would have to be a feed from connected vehicles
    - Do we care about electric car idling? Or just combustion car idling?
        - Michael S. suggested that the definition of idling include the production of emissions
    - Matt D. suggested that we not rely on "embedding" activities within one another and instead enumerate the list of
      activities allowed or disallowed
    - No stopping, no standing, no cruising
        - **Action Item**: Potentially requires some new activity definitions

##### Questions on CDS

- **Action Item**Zane C.: Create a discussion around exposing violation metrics
    - use case: prioritize enforcement, inform policy definition
- Jacob L.: Work Zone Data Exchange (WZDx) alignment
- Jake from Curb ID: CDS Validation Tool
    - Similar to what Google exposes for GBFS or GTFS
    - Michael S. said it would be nice to have if an organization would expose an endpoint or an open-sourced project to
      support this
    - **Action Item** On the CDS website, host a form where municipalities can ask, "How does this policy map to CDS?".
      Initially, these tricky policy definitions could inform CDS examples. Eventually, these policies could be entered
      into Jake's proposed validation tool. 
