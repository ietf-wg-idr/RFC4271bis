# Welcome!

This repo contains the IDR working group's effort to produce a Full Standard document for BGP, replacing RFC4271. [John Scudder](mailto:jgs@hpe.com) is the current editor for the project.

## Goals, Background, WG Discussion

- [Presentation at IETF-123](https://datatracker.ietf.org/meeting/123/materials/slides-123-idr-making-bgp-an-internet-standard-rfc4271bis-00)
- [Presentation at IETF-124](https://datatracker.ietf.org/meeting/124/materials/slides-124-idr-rfc4271bis-update-00)
- [Presentation at IETF-126](https://datatracker.ietf.org/meeting/126/materials/slides-126-idr-revised-slides-for-rfc4271bis-01-00)
- [Presentation at October 26, 2026 interim](https://datatracker.ietf.org/meeting/interim-2026-idr-03/materials/slides-interim-2026-idr-03-sessa-14-rfc4271bis-update-00.pdf)
- [Presentation at IETF-127](https://datatracker.ietf.org/meeting/127/materials/slides-127-idr-sessa-1-1-rfc4271bis-update-01.pdf)

The slides and other WG materials provide full context, but at a high level our goal is to meet the requirements from BCP 9 for Full Standard (see the IETF-123 slides), with as little scope creep as we can manage. That having been said, some creep has been hard to avoid. Major factors include:

- It's not possible to get approval for a Full Standard that doesn't include IPv6 support. This means merging RFCs 2545, 4760, and 5492 into the base spec. (This was discussed at IETF-127, see the linked slide deck above.)
- It's desirable to also integrate RFC 6793 (Four-Byte AS). This was also discussed at IETF-127. 
- It's desirable to set the stage, if possible, to allow future generations to remove support for obsolete features (such as Two-Byte ASes). 
- It's at least highly desirable, if not mandatory, to update the finite state machine to incorporate the various state machine updates that have been done in other RFCs, such as 4724.

### Ground Rules and Guidelines

We DO want to:
- incorporate only stable, deployed specs
- be selective in what we incorporate
- improve readability and usefulness of the spec(s)
- fix points that are wrong and remove material that is not implemented

We DON'T want to:
- make significant normative changes
- relitigate old decisions
- invent new technology

The normal WG process is the appropriate way to change old decisions and invent new things.

## How to Help

We are currently managing our work through the Issues. Ways to contribute:

### Suggest

- Is something missing? Open an issue!
- If your issue requires you to reference a section, please list both the section number *and the document version*, and/or reference it by section title, and/or by anchor.
  
### Contribute 

- Claim an issue to work on. Use the "assign yourself" link to claim it. Please also add a comment indicating you're claiming it. If possible, include a guesstimate for your timeline.
- Please use one pull request per issue.
- In your PR, please include a changelog entry, following the pattern established in the document.

### Review

- Review the issues and comment as needed. Some of the issues need more WG input to move forward.
- If you aren't able to contribute a PR, but are willing to be a reviewer, add a comment volunteering as a reviewer. 

### Advise

- If you have suggestions about how I can manage our GitHub based workflow better, contact me at [jgs@hpe.com](mailto:jgs@hpe.com).
