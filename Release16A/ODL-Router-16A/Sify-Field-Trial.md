### Sify Field Trial

#### Customer: SIFY Field trial

start – October 2016 Deployment

location: SIFY, India

Duration of the field trial: 6 months

What will be validated: Functional and scale requirements for the Open Flow based internet gateway at the Tier-1 POP

Who can participate: Vendors who have products / solutions (switches, controllers that meet core field trial requirements) Field trial requirements will be validated based on a published acceptance test plan

#### Deployment Topology
Phase I:

![topology_1](https://github.com/onfsdn/atrium-docs/blob/master/16A/ODL/pics/sify_field_trail_topo.png)

#### Deployment Overview
Each Tier-1 POP has 1 internet gateway router and 1 route reflector providing internet connectivity to several internet provider edge routers connected on a MPLS backbone

Each Internet Gateway has to peer with
Upto 20 transit peers using eBGP

1 route reflector using iBGP

2 MPLS neighbors using LDP

Full internet feed and default route (IPv4 + IPv6) is received from transit partners

Internet routes are reflected to all Internet edge routers through Route Reflectors

Route reflectors handle control plane traffic only. Best path routing decision is done by RR using traditional BGP algorithm

The Internet Gateway and Provider Edge has to hold full RIB and FIB

#### Functional Requirement

* Support for IPv4 and IPv6 routes

* i-BGP and e-BGP

* support GTSM and MD5 authentication

* BGP route policies / route filtering BGP flow spec (optional)

* Route dampening (optional)

* Support for 4 Byte ASN

* Support for LDP processing (Phase 2 requirement)

#### Scale Requirement

* Handle control plane traffic for peering with 20 routers each of which advertise 30K routes on an average from
each transit peer (Phase 1 requirement)

* The gateway must also be able to handle conditions where a few transit peers might be advertising up-to 450K routes (Phase 1 requirement)

* The control plane must have the ability to process up-to 300 LDP tags ( Phase 2 requirement )

|Scale Requirement|
|-----------------|
| 	 |RIB	| FIB |
|----|----|-----|
| IPv4 IP Routes |	600k	| 600k |
| IPv6 IP Routes | 30k	| 30k |

##### Field Trial Participation Requirement
Ensure that your switch supports flow objectives driver for the ONOS/ODL controllers. If your product does not support flow objectives driver, plan to develop and contribute to the controller/Atrium distribution
Send your products for Phase 1 and Phase 2 validation in the lab environment (All the field trial requirements are currently validated at CNLabs, Bangalore)


Each phase will have a test report summary and findings will be presented in the Atrium project meetings
Participate in the Atrium discussions; contribute to development / bug fixes / enhancement of the code
If you have an open source solution that supports control planes other than ONOS/ODL with Quagga that you would like to make part of the field trial, present your inputs in the Atrium discussion forum for inclusion on the roadmap


Website/bugs/project status: https://github.com/onfsdn/atrium-docs/wiki
