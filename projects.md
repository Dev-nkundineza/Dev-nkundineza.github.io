---
layout: default
title: Projects
permalink: /projects/
---

## Projects (In details)

<!-- Replace the sample poster image in each project section with your own poster. The reusable template is in `assets/projects/project-poster-template.svg`; update the image path if you save your poster under a different name. -->

The following projects investigated the lived user experiences in the real-world interactions, challenges and unsafe workarounds that could potentially create security breach or privacy violations.  

## Shortcomings of Mobile Money confirmation practices

<!-- ![Project poster template with spaces for a title, research question, methods, results, and key takeaway](/assets/projects/project-poster-template.svg) -->

**Description:** Mobile Money (MoMo) is a peer-to-peer payment system commonly used in Rwanda to pay for goods and services, unlike other digital payment used in other parts of the World, MoMo does not require internet, QR code or Point-of-sales terminal on merchant side. Instead, it uses USSD short codes (ex: \*182\*1\*1#) supported on both smartphones and feature phones (still common in Rwanda). Normally, a customer interact with a text-based menu interface to initiate a transaction via USSD codes, customer verifies merchant's registered name and confirms a transaction using PIN (5 unmasked numbers). In the intended design, both customer and merchants receive a notification (text message) after a successful transaction as a proof of payment. In the observed practice, merchants often rely on customer's *untrusted* device to confirm payments. The study aim to understand how merchants confirm payments in real transactions, reasons for their practices, security and privacy concerns, and we assessed their perspectives on the redesigned payment workflow that addresses identified concerns.   

**Methods:** I interviewed 30 merchants in Kigali ( Capital city of Rwanda) and outside Kigali, I analyzed qualitative data by inductive thematic analysis.

**Results:** Summarize the main findings or outcomes.

**Links:** [Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/adewusi), [MoMo Merchants-Terms and Conditions](https://www.mtn.co.rw/wp-content/uploads/2023/08/22022021-MOMOPAY-TIER2-TCS-EXECUTION-VERSION.pdf).

<hr>

## User experiences in navigating government and e-government services in Rwanda

<!-- ![Project poster template with spaces for a title, research question, methods, results, and key takeaway](/assets/projects/project-poster-template.svg) -->

**Description:** This study investigated how users experience services in ecosystem of channels (online and offline) and intermediaries (official and unofficial). These services when viewed in isolation ignore the larger context, which is integral to users' experience of the service. Further, when services are evaluated through the specific implementation technology, it becomes difficult to compare service evolution over time. The study introduces a technology-neutral ecosystem framework designed to evaluate government and e-government services independent of the specific implementation technology. The conceptual framework models service delivery as a broader ecosystem made up of three core actors (Service, Channels, Intermediaries) and five evaluation dimensions (Accessibility, Availability, Usability, Afforsability, and Trustworthiness).

> Definition of terms:
>
> **Service**: The core interaction with a government agency to produce an outcome or benefit (which may combine digital and physical steps)
>
**Channel**: The pathways through which users access the service, such as in-person offices, telephone/USSD, or online web portals.
>
**Intermediaries**: People or agencies who assist users in navigating those channels—ranging from general facilitators (like Irembo agents, internet café staff, or "fixers") to specialized professionals (accountants, lawyers, notaries) and auxiliary services (photographers, couriers, banks).

*Note*: The use of intermediaries (agents) is a common used model in Rwanda especially for banks, government services, and telecom companies to distribute their services where they get commissions on the services they provide on behalf of the service provider.



**Methods:** We used qualitative case study approach to evaluate the utility of the framework over four representative government services. 

I interviewed 53 stakerholders in e-government services ecosystem includes:

> Rwanda National Police (group discussion)
>
> Ministry of work and Labour (MIFOTRA), Chief Digital Officer
>
> Tax service professionals, Private personnel
>
>Irembo agents, 
>
>services users (In a follow-up study).

**Analysis:** I analyzed and coded the interview transcripts and observations along the framework's five technology-independent dimensions.  

**Results:** [Over all insights] When people use government services, they rarely experience a digital portal by itself. Even when a form lives online, real-world access often runs through agents, phone calls, paper copies, or a trip down the road. Looking closely at HCI, privacy, and security through that full ecosystem brings three practical realities to light:

□ **Availability**: Participants reported frequent internet/connection drops causing crowds to gather and long queues, alongside limited operating hours when staff juggle multiple duties, provider-to-user shortages, and disruptions to supporting tools like photocopiers and passport photo services. At the same time, some noted that busy agents can be easy to revisit or substitute though low awareness of USSD, phone calls, or agent chat limited their use, especially in rural areas, and missing/incorrect system identification records or data inconsistencies blocked access.

□ **Accessibility**: 

□ **Affordability**: Participants weighed waiting time against travel time/distance, opening hours, and deadline. Local agents and online portals reduced wasted trips (with service fees around $1 or less), while extra scanning/printing costs or small businesses lacking professional accountants and turning to non-specialist agents shaped cost.



**Links:**  [Paper](https://dl.acm.org/doi/epdf/10.1145/3757232.3757264), [Rwanda's GovTech Award](https://www.techreviewafrica.com/news/3884/rwandas-irembogov-wins-2026-govtech-prize-for-best-government-service) , [Irembo platform](https://irembo.gov.rw/).
