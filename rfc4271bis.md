---
title: "A Border Gateway Protocol 4 (BGP-4)"
abbrev: BGP-4
docname: draft-ietf-idr-bgp4-rfc4271bis-09
category: std
date: 2026

obsoletes: 4271, 4486, 4760, 5492, 6286, 6608, 6793, 8212, 9072, 9687
updates: 7606, 7607, 9774

stand_alone: yes
pi: 
  toc: yes
  tocdepth: 4
  sortrefs: yes
  symrefs: yes
  comments: yes
  
ipr: trust200902
submissiontype: IETF
area: "rtg"
wg: idr
keyword: 
  - BGP-4
  - routing
venue:
  group: "IDR"
  type: "Working Group"
  mail: "idr@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/idr/"
  github: "ietf-wg-idr/RFC4271bis"

author:
 -
    name: Yakov Rekhter
    organization: Retired
    email: yakov@juniper.net
 -
    name: Tony Li
    organization: HPE
    email: tony.li@tony.li
 -
    name: Susan Hares
    organization: Huawei
    email: skh@ndzh.com
 -
    name: John Scudder
    organization: HPE
    email: jgs@hpe.com
    role: editor

normative: 
  RFC793: 
  RFC2119: 
  RFC2385: 
  RFC8126: 
  RFC8174: 

informative: 
  RFC904:
  RFC1092:
  RFC1093:
  RFC1267:
  RFC1771:
  RFC1772:
  RFC1930:
  RFC1997:
  RFC2439:
  RFC2474:
  RFC2858:
  RFC2918:
  RFC3562:
  RFC4271:
  RFC4272:
  RFC4456:
  RFC4486:
  RFC4724:
  RFC4760:
  RFC5004:
  RFC5065:
  RFC5492:
  RFC6286:
  RFC6514:
  RFC6793:
  RFC7117:
  RFC7432:
  RFC7606:
  RFC7607:
  RFC7705:
  RFC7947:
  RFC7964:
  RFC8212:
  RFC8538:
  RFC8654:
  RFC8950:
  RFC9003:
  RFC9072:
  RFC9687:
  RFC9774:
  RFC9871:
  I-D.ietf-idr-bgp-issues:
  IANA.address-family-numbers:

  IS10747:
    title: "Information Processing Systems - Telecommunications and Information Exchange between Systems - Protocol for Exchange of Inter-domain Routeing Information among Intermediate Systems to Support Forwarding of ISO 8473 PDUs"
    date: 1993
    author:
      - 
        org: ISO/IEC IS10747

--- abstract
This document discusses the Border Gateway Protocol (BGP), which is
an inter-Autonomous System routing protocol.

The primary function of a BGP-speaking system is to exchange network
reachability information with other BGP systems.  This network
reachability information includes information on the list of
Autonomous Systems (ASes) that reachability information traverses.
This information is sufficient for constructing a graph of AS
connectivity for this reachability from which routing loops may be
pruned and policy decisions may be enforced at the AS level.

BGP-4 provides a set of mechanisms for exchanging various types of
network layer routing information (NLRI), identified by Address Family
Identifier and Subsequent Address Family Identifier (AFI and SAFI, or
jointly, AFI/SAFI), and associated path attributes. The route-selection
and forwarding behavior described in this document applies to address
families whose NLRI represent IP address prefixes. Other
AFI/SAFI-specific NLRI definitions may specify additional or different
semantics.

This document obsoletes RFC 4271 and many other RFCs. It updates RFC
7607 and RFC 9774 by subsuming their functionality as relates to RFC
4271. It updates RFC 7606 by subsuming its functionality as relates to
RFC 4271 and RFC 4760.

--- middle

# Introduction

The Border Gateway Protocol (BGP) is an inter-Autonomous System
routing protocol. This version of BGP, BGP-4, was first documented
in {{RFC1771}}, which was superseded by {{RFC4271}}, which in 
turn is obsoleted by this document.

The primary function of a BGP-speaking system is to exchange network
reachability information with other BGP systems.  This network
reachability information includes information on the list of
Autonomous Systems (ASes) that reachability information traverses.
This information is sufficient for constructing a graph of AS
connectivity for this reachability from which routing loops may be
pruned and policy decisions may be enforced at the AS level.

BGP-4 provides a set of mechanisms for exchanging various types of
network layer routing information (NLRI), identified by Address Family
Identifier and Subsequent Address Family Identifier (AFI and SAFI, or
jointly, AFI/SAFI), and associated path attributes. The route-selection
and forwarding behavior described in this document applies to address
families whose NLRI represent IP address prefixes. Other
AFI/SAFI-specific NLRI definitions may specify additional or different
semantics.

Routing information exchanged via the procedures documented here supports
only the destination-based forwarding paradigm, which assumes that a router
forwards a packet based solely on the destination address carried in the IP
header of the packet.  This, in turn, reflects the set of policy decisions
that can (and cannot) be enforced using BGP.  BGP can support only those
policies conforming to the destination-based forwarding paradigm.
<!-- xxx while true, the above paragraph is of its time. As I dimly recall,
 in its pre-BGP days the IDR WG was interested in all kinds of policy 
 routing thingies that came to naught; "IDPR" for instance. I think this
 paragraph is probably a disclaimer that says "BGP doesn't do everything,
 and that's OK" as a way of not getting the then-IDR drama stuck to it.
 That drama is long gone, perhaps we don't need this para any more. -->

This document also assumes a hop-by-hop forwarding paradigm. When other
forwarding paradigms are used (notably, tunneling or source routing),
some requirements intended to ensure consistent route selection by all
routers in an autonomous system can be relaxed.

This document describes BGP in terms of AFI/SAFI-specific reachability
information and the MP_REACH_NLRI and MP_UNREACH_NLRI attributes. The
original IPv4 unicast encoding specified by RFC 4271 remains supported
for interoperability and is described in {{nlrilegacy}}.

## Definition of Commonly Used Terms {#definitions}

This section provides definitions for terms that have a specific
meaning to the BGP protocol and that are used throughout the text.

Adj-RIB-In:
  : The Adj-RIBs-In contain unprocessed routing information that 
    has been advertised to the local BGP speaker by its peers.

Adj-RIB-Out: 
  : The Adj-RIBs-Out contain the routes for advertisement to specific 
    peers by means of the local speaker's UPDATE messages.
    
AFI:
  : Address Family Identifier. Often used
    in conjunction with SAFI (q.v.) as "AFI/SAFI", which collectively
    are, in effect, the type code that defines an NLRI encoding.

Autonomous System (AS): 
  : The classic definition of an Autonomous System is a set of routers
    under a single technical administration, using an interior gateway
    protocol (IGP) and common metrics to determine how to route
    packets within the AS, and using an inter-AS routing protocol to
    determine how to route packets to other ASes.  Since this classic
    definition was developed, it has become common for a single AS to
    use several IGPs and, sometimes, several sets of metrics within an
    AS.  The use of the term Autonomous System stresses the fact that,
    even when multiple IGPs and metrics are used, the administration
    of an AS appears to other ASes to have a single coherent interior
    routing plan, and presents a consistent picture of the
    destinations that are reachable through it.
    
Best Path (or Bestpath):
  : The route selected by the Phase 2 Decision Process for a
    given NLRI and installed into the Loc-RIB.

BGP Identifier:
  : A 4-octet, unsigned, non-zero integer that should be unique within 
    an AS.  The value of the BGP Identifier for a BGP speaker is
    determined on startup and is the same for every local interface and
    every BGP peer.

BGP speaker:
  : A router that implements BGP.

EBGP: 
  : External BGP (BGP connection between external peers).

Export Policy:
  : A local policy to be applied in selecting the information contained
    in the Adj-RIBs-Out. As described in {{rib}}, the Adj-RIBs-Out
    contain information that has been selected for advertisement to other
    BGP speakers.

External peer:
  : Peer that is in a different Autonomous System than the local
    system.

IBGP:
  : Internal BGP (BGP connection between internal peers).

Internal peer:
  : Peer that is in the same Autonomous System as the local system.

IGP:
  : Interior Gateway Protocol - a routing protocol used to exchange
    routing information among routers within a single Autonomous
    System.

Import Policy:
  : A local policy to be applied to the information contained in the
    Adj-RIBs-In. As described in {{rib}}, the Adj-RIBs-In contain
    information learned from other BGP speakers, and the application of
    the Import Policy results in the routes that will be considered in
    the Decision Process by the local BGP speaker.
    
IP Address:
  : An Internet Protocol Version 4 (IPv4) or Internet Protocol 
    Version 6 (IPv6) address. Where a specific version of the Internet
    Protocol is intended, it will be indicated as "IPv4" or "IPv6".

IP Address Prefix:
  : A prefix as described in {{nlri}}, representing an IP address or
    contiguous range of IP addresses.
    
Key:
  : Some NLRI types, for example the MAC/IP advertisement route defined 
    in {{RFC7432}}, contain fields that participate in route identity,
    and ancillary fields that do not. Such documents sometimes refer to
    the former category of fields as the "prefix", but a more accurate
    description is "key". For the NLRI types defined in this document,
    all of the NLRI participates in route identity, and therefore the key
    is the same as the NLRI.

Legacy IPv4 Encoding:
  : Although this protocol can encode information about many different
    address families, IPv4 (uniquely among all address families) has two
    encodings available. The encoding specified in {{nlrilegacy}}, which
    places IPv4 prefixes in the Withdrawn Routes or Network Layer 
    Reachability Information fields of the UPDATE message, is referred
    to as the "legacy IPv4 encoding". Its use is discouraged; 
    the preferred encoding is that specified in {{mpreach}} and 
    {{mpunreach}}.
   
Loc-RIB:
  : The Loc-RIB contains the routes that have been selected by the
    local BGP speaker's Decision Process.

MP_REACH_NLRI:
  : Path attribute defined in {{mpreach}} to allow NLRI of any AFI/SAFI
    to be announced, as well as next hops of any AFI/SAFI.
    
MP_UNREACH_NLRI:
  : Path attribute defined in {{mpunreach}} to allow NLRI of any 
    AFI/SAFI to be withdrawn.
    
NLRI:
  : Network Layer Reachability Information. The AFI/SAFI identify
    the encoding and semantics of the NLRI (unless the legacy encoding
    is in use, in which case the encoding and semantics are fixed and
    can only represent IPv4 unicast routing information). All NLRI types
    defined in this document are prefixes (q.v.), but in general NLRI
    types can be defined with any structure, including one where there
    is no inherent prefix relationship between different NLRI. NLRI
    additionally participate in route identity, as described under Key.
    
  : NLRI are compared according to their keys. Two NLRI are
    considered distinct from one another only if their keys do not
    match.
    
  : Although the term "Network Layer Reachability Information" 
    originated in the context of network-layer routing, some AFI/SAFI
    (for example, {{RFC7432}}) define NLRI that carry information beyond
    traditional network-layer reachability. The term "NLRI" is retained
    for historical reasons.
    
Prefix:
  : An address prefix as defined in {{nlri}}. A prefix can be an 
    IP Address Prefix, or a prefix of some other address family. Some
    documents that define new NLRI types refer to them as "prefixes" for
    historical reasons, even when they do not exhibit prefix
    relationships (see also "Key", "NLRI").

Recognized:
  : A path attribute, or other message type or part identified by a type
    code, is said to be "recognized" if the local implementation
    contains support for processing it according to its type code.
    
Route:
  : In the context of the BGP protocol, a unit of information that pairs
    an NLRI with an associated set of path attributes. In other
    contexts, particularly when discussing the Routing Table and other
    routing protocols, "route" is used in its ordinary routing sense.
    
  : BGP route identity is determined by the key contained in the NLRI. 
    In the address families defined by this document, the NLRI is an IP
    address prefix that identifies a set of destinations, and the path
    attributes describe a path to those destinations.
    
Routing Table:
  : A database of routing information used by the local system for 
    packet forwarding (or for construction of the forwarding table) and
    for next-hop resolution. The Routing Table may contain routes
    learned from directly connected networks, static configuration, IGP
    protocols, BGP, and other sources. Whether the BGP best path for a
    destination is installed in the Routing Table, and whether it
    overrides a route to the same destination installed by another
    source, is a matter of local policy and is not specified in this
    document. 
     
RIB:
  : Routing Information Base.
  
SAFI:
  : Subsequent Address Family Identifier. 
    Often used in conjunction with AFI (q.v.) as "AFI/SAFI", which
    collectively are, in effect, the type code that defines an NLRI
    encoding.

Unrecognized:
  : See Recognized.
    
##  Specification of Requirements

{::boilerplate bcp14-tagged}

# Roadmap

<!-- xxx this section is known to be unfinished. -->

This document is the keystone in the Internet Standard TBD_STD_NUMBER,
but that Internet Standard includes other documents as well. The reader
should consider all documents that are part of that standard to be
required parts of a useful BGP implementation.

Beyond that, the BGP protocol is made up of both this base
specification, and a multitude of other specifications that extend and
modify it. In the nature of things, the set of documents the reader
needs to consult to have a complete picture of the protocol will change
over time, but at time of writing the documents mentioned here were 
important to be aware of.

The reader should also consult the "updated by" metadata, available at
time of writing at this document's IETF Datatracker page.

## Core Protocol

At the time of writing, this document captured all the protocol
mechanics considered essential to a basic, usable BGP implementation.
However, because the document set that is considered core will change
over time, readers should consult TBD_STD_NUMBER for the current list of
those documents that form part of the standard.

## Extensions

Many extensions have been standardized. Some are referenced from 
this document, where they interact with this specification in ways that
the reader should be alerted of. This is not a complete listing of BGP
extensions even at time of writing.

{{RFC8654}}:
  : This document extends BGP to provides message sizes of up to
    65,535 bytes, increased from the 4,096 bytes specified here. 
    Although it is considered optional for purposes of the core 
    protocol, some other extensions either strongly advise, or require,
    its use.

# Summary of Operation

The Border Gateway Protocol (BGP) is an inter-Autonomous System
routing protocol.  It is built on experience gained with EGP (as
defined in {{?RFC904}}) and EGP usage in the NSFNET Backbone (as
described in {{?RFC1092}} and {{?RFC1093}}).  For more BGP-related
information, see {{?RFC1772}}, {{?RFC1930}}, {{?RFC1997}}, and {{?RFC2858}}.
This edition of the BGP-4 specification builds on its predecessor,
{{RFC4271}}, and incorporates vital extensions that are necessary for
operation in the current Internet.
<!-- xxx the "more bgp-related information" list is dated and 
 incomplete. -->

The primary function of a BGP-speaking system is to exchange network
reachability information with other BGP systems.  This network
reachability information includes information on the list of
Autonomous Systems (ASes) that reachability information traverses.
This information is sufficient for constructing a graph of AS
connectivity, from which routing loops may be pruned, and, at the AS
level, some policy decisions may be enforced.

The basic unit of routing information exchanged by BGP is a route. A
route consists of NLRI together with an associated set of path
attributes. The NLRI identify the destinations to which the route
applies, while the path attributes describe characteristics of the
route.

Route identity is determined by the route's key. In some NLRI formats,
only a subset of the NLRI participates in route identity. For the
AFI/SAFI defined in this document, the entire NLRI participates in route
identity and is therefore the key. Because these AFI/SAFI encode
destination sets as IP prefixes, relationships among their NLRI are
hierarchical, with less-specific prefixes containing more-specific
prefixes.

In the context of this document, we assume that a BGP speaker
advertises to its peers only those routes that it uses itself (in
this context, a BGP speaker is said to "use" a BGP route if it is the
most-preferred BGP route and is used in forwarding).  All other cases
are outside the scope of this document.

The functionality documented in this specification supports the
destination-based forwarding paradigm, which assumes that a router forwards
a packet based solely on the destination address carried in the IP header of
the packet. BGP as documented herein can support any policy conforming to
the destination-based forwarding paradigm. Some policies cannot be supported
by the destination-based forwarding paradigm, and thus require techniques
such as source routing (a.k.a. explicit routing) to be enforced. Many
extensions to BGP exist, which may enable such policies. These extensions
are beyond the scope of this document.

This document uses the term 'Autonomous System' (AS) throughout.  The
classic definition of an Autonomous System is a set of routers under
a single technical administration, using an interior gateway protocol
(IGP) and common metrics to determine how to route packets within the
AS, and using an inter-AS routing protocol to determine how to route
packets to other ASes.  Since this classic definition was developed,
it has become common for a single AS to use several IGPs and,
sometimes, several sets of metrics within an AS.  The use of the term
Autonomous System stresses the fact that, even when multiple IGPs and
metrics are used, the administration of an AS appears to other ASes
to have a single coherent interior routing plan and presents a
consistent picture of the destinations that are reachable through it.

BGP uses TCP {{!RFC793}} as its transport protocol.  <!-- This eliminates the
need to implement explicit update fragmentation, retransmission,
acknowledgement, and sequencing. -->  BGP listens on TCP port 179.  The
error notification mechanism used in BGP assumes that TCP supports a
"graceful" close (i.e., that all outstanding data will be delivered
before the connection is closed).

A TCP connection is formed between two systems.  They exchange
messages to open and confirm the connection parameters.

The initial data flow (sometimes called "initial convergence") 
is the portion of the BGP routing table that is
allowed by the export policy, called the Adj-Ribs-Out (see {{rib}}).
Following the initial convergence, an "End-of-RIB" (EoR) indication
is sent, to signal that convergence has completed. 

Incremental updates are sent as the routing tables change.  <!-- BGP does
not require a periodic refresh of the routing table. -->  To allow local
policy changes to have the correct effect without resetting any BGP
connections, a BGP speaker SHOULD either (a) retain the current
version of the routes advertised to it by all of its peers for the
duration of the connection, or (b) make use of the Route Refresh
extension {{?RFC2918}}.
<!-- xxx this might be the place to mention state compression -->

Messages are sent periodically to ensure that the
connection is live.  If the session is otherwise quiet, the KEEPALIVE
message is used.  NOTIFICATION messages are sent in response to fatal
errors or special conditions.  If a connection encounters a fatal error
condition, a NOTIFICATION message is sent, and the connection is closed.
For error conditions classified as non-fatal, less extreme mitigations
are applied.

A peer in a different AS is referred to as an external peer, while a
peer in the same AS is referred to as an internal peer.  Internal BGP
and external BGP are commonly abbreviated as IBGP and EBGP.

If a particular AS has multiple BGP speakers and is providing transit
service for other ASes, then care must be taken to ensure a
consistent view of routing within the AS.  A consistent view of the
interior routes of the AS is provided by the IGP used within the AS.
For the purpose of this document, it is assumed that a consistent
view of the routes exterior to the AS is provided by having all BGP
speakers within the AS maintain IBGP with each other.
<!-- xxx this is not quite correct even in the case of classic ibgp
 mesh - a purely internal router doesn't need to peer with any other
 internal router, just with external routers. -->
<!-- xxx this might be where to talk about hop-by-hop vs. tunneled
 correctness requirements -->

This document specifies the base behavior of the BGP protocol.  This
behavior can be, and is, modified by extension specifications.  When
the protocol is extended, the new behavior is fully documented in the
extension specifications.

##  Routes: Advertisement and Storage {#routes_adv_store}

A route is a unit of information that pairs an NLRI with an associated
set of path attributes. Each NLRI includes a key and may include
ancillary information that does not participate in route identity. When
route identity is determined, only the key is considered. Some NLRI
types define a hierarchy among NLRI values; others do not.

In the address families defined by this document, the entire NLRI
participates in route identity and is therefore the key. The NLRI is an
IP address prefix identifying a set of destinations, and the path
attributes describe a path to those destinations. Relationships among 
these NLRI are hierarchical: a less-specific prefix identifies a 
superset of the destinations identified by a more-specific prefix.

Routes are advertised between BGP speakers in UPDATE messages.
Multiple routes that have the same path attributes can be advertised
in a single UPDATE message.

Routes are stored in the Routing Information Bases (RIBs): namely, the
Adj-RIBs-In, the Loc-RIB, the Candidate-RIB-Out, and the Adj-RIBs-Out,
as described in {{rib}}.

If a BGP speaker chooses to re-advertise a route learned from a peer, it
may modify its path attributes before advertising the resulting route to
another peer.

BGP provides three mechanisms by which a speaker can indicate that a
previously advertised route is no longer available for use:

{: style="format %c)"}

* the NLRI of a previously advertised route can be explicitly 
  withdrawn using the MP_UNREACH_NLRI attribute or its equivalent legacy
  procedure ({{nlrilegacy}}), thus marking the associated route as no
  longer available for use,

* a replacement route with the same NLRI can be advertised, or
<!-- xxx s/same/matching/ -->

* the BGP speaker connection can be closed, which implicitly
   removes all routes the pair of speakers had advertised to each
   other from service.
   <!-- xxx modified by GR -->

Changing the attribute(s) of a route is accomplished by advertising a
replacement route.  The replacement route carries new (changed)
attributes and has the same NLRI as the original route.
<!-- xxx s/same/matching/ --> 

## Routing Information Base {#rib}

The Routing Information Base (RIB) within a BGP speaker consists of
four distinct parts:

{:ribparts: counter="ribparts" style="format %c)"}

{: ribparts}

* Adj-RIBs-In: 
   The pre-policy Adj-RIBs-In store routing information received from
   peers before application of import policy. Their contents represent
   routes that are available to Phase 1.
   
   The post-policy Adj-RIBs-In store routing information after it has
   been processed by Phase 1. Their contents represent routes that are
   available as input to Phase 2 of the Decision Process.
   
   Collectively, these are referred to as the Adj-RIBs-In. 
   
   Where the distinction is not required for clarity, "pre-policy" and
   "post-policy" are omitted. References to updating the Adj-RIB-In
   generally concern the pre-policy view, while references to routes
   available for selection generally concern the post-policy view.

* Loc-RIB: 
   The Loc-RIB contains the routes selected by the local BGP speaker's
   Decision Process from the routing information contained in its
   Adj-RIBs-In, with local policy applied as part of the selection.
   These routes are available for installation into the Routing Table
   and for consideration as candidates for advertisement. The next-hop
   information associated with each route is required to be resolvable
   as described in {{nexthoprules}}.

* Candidate-RIB-Out:
   Candidate-RIB-Out is the collection of routes selected for
   consideration for advertisement to peers, before peer-specific export
   policy is applied. It can be populated from the Routing Table, from
   the Loc-RIB, or from other sources, depending on the implementation's
   route-processing model.

* Adj-RIBs-Out: 
   Each Adj-RIB-Out stores information the local BGP speaker selected
   for advertisement to a given peer.  The routing information stored in
   the Adj-RIBs-Out will be carried in the local BGP speaker's UPDATE
   messages and advertised to its peers.
{: ribparts}

Although the conceptual model distinguishes between Adj-RIBs-In,
Loc-RIB, Candidate-RIB-Out, and Adj-RIBs-Out, this does not require
implementations to maintain separate copies of routing information for
each conceptual database. The choice of implementation is not
constrained by the protocol.

<!-- xxx possibly add a forward reference to the conceptual model subsection
 or at least its diagrams. -->

# Protocol Invariants {#invariants}

The following requirements apply throughout this specification.

## Autonomous System Numbers {#own-asn}

Each BGP speaker belongs to an Autonomous System (AS) and SHALL be
configured with an Autonomous System number.
<!-- xxx this is probably a place to mention AS transition 
mechanisms where the speaker has more than one AS -->

The configured Autonomous System number MUST NOT be 0.
 
Unless explicitly specified otherwise, any occurrence of an Autonomous
System number (or any of its synonyms) in this specification refers to
an Autonomous System number other than 0.

## AS_TRANS {#astrans}

The value AS_TRANS is used in backward compatibility procedures
involving 2-octet Autonomous System number encodings. IANA has
registered the value 23456 for AS_TRANS in its registry "Autonomous System
(AS) Numbers".
<!-- xxx xref -->

<!-- other candidates:

 "its IP address"
 version number
 max message size <- I like this one
 bgp identifier
-->

# Message Formats {#msgformat}

This section describes message formats used by BGP.

BGP messages are sent over TCP connections.  A message is processed only
after it is entirely received.  The maximum message size is 4,096 octets
(although {{RFC8654}}, if used, increases the maximum for message types
other than OPEN and KEEPALIVE).  All implementations are required to
support this maximum message size.  The smallest message that may be
sent consists of a BGP header without a data portion (19 octets).

All multi-octet fields are in network byte order.

##  Message Header Format

Each message has a fixed-size header.  There may or may not be a data
portion following the header, depending on the message type.  The
layout of the fields is shown below:

~~~~ aasvg
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                                                               +
|                                                               |
+                                                               +
|                           Marker                              |
+                                                               +
|                                                               |
+-------------------------------+---------------+---------------+
|          Length               |      Type     |
+-------------------------------+---------------+
~~~~
{: title="Message Header Format"}

Marker:
  : This 16-octet field is included for compatibility; it MUST be
    set to all ones.

Length:
  : This 2-octet unsigned integer indicates the total length of the
    message, including the header in octets.  Thus, it allows one
    to locate the (Marker field of the) next message in the TCP
    stream.  The value of the Length field MUST always be at least
    19 and no greater than 4,096, and MAY be further constrained,
    depending on the message type.  "Padding" of extra data after
    the message is not allowed.  Therefore, the Length field MUST
    have the smallest value required, given the rest of the
    message. ({{RFC8654}}, if used, increases the maximum for 
    message types other than OPEN and KEEPALIVE.)

Type:
  : This 1-octet unsigned integer indicates the type code of the
    message.  This document defines the following type codes:

  : 1. OPEN
    2. UPDATE
    3. NOTIFICATION
    4. KEEPALIVE

  : {{RFC2918}} defines one more type code, ROUTE-REFRESH.


##  OPEN Message Format {#openfmt}

After a TCP connection is established, the first message sent by each
side is an OPEN message.  If the OPEN message is acceptable, a
KEEPALIVE message confirming the OPEN is sent back.

In addition to the fixed-size BGP header, the OPEN message contains
the following fields:

~~~~ aasvg
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+
|    Version    |
+---------------+-+-+-+-+-+-+-+-+
|  My Legacy Autonomous System  |
+-------------------------------+
|           Hold Time           |
+-------------------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         BGP Identifier                        |
+---------------+-----------------------------------------------+
| Opt Parm Len  |
+---------------+-----------------------------------------------+
|                                                               |
|             Optional Parameters (variable)                    |
|                                                               |
+---------------------------------------------------------------+
~~~~
{: title="OPEN Message Format (non-extended variant)"}

Version:
  : This 1-octet unsigned integer indicates the protocol version
    number of the message.  The current BGP version number is 4.

My Legacy Autonomous System:
  : This is a 2-octet unsigned integer present for backward 
    compatibility with older editions of the protocol. If the Autonomous
    System number of the sender can be represented in 16 bits (in other
    words, if its value is 65,535 or less), that value is placed in this
    field. Otherwise (if the value is greater than 65,535), the value
    AS_TRANS ({{astrans}}) is placed in this field. This field is
    ignored on receipt; the actual value of the sender's Autonomous
    System number is found in the "4-octet AS number capability"
    ({{as4byte}}). An exception applies when backward compatibility
    procedures are in use with a peer that does not support 4-octet AS
    numbers; see {{as2byteopen}} for details. The value MUST NOT be 0.

Hold Time:
  : This 2-octet unsigned integer indicates the number of seconds
    the sender proposes for the value of the Hold Timer.  Upon
    receipt of an OPEN message, a BGP speaker MUST calculate the
    value of the Hold Timer by using the smaller of its configured
    Hold Time and the Hold Time received in the OPEN message.  The
    Hold Time MUST be either zero or at least three seconds.  An
    implementation MAY reject connections on the basis of the Hold
    Time.  The calculated value indicates the maximum number of
    seconds that may elapse between the receipt of successive
    KEEPALIVE and/or UPDATE messages from the sender.

BGP Identifier:
   : This 4-octet unsigned integer indicates the BGP Identifier of
     the sender.  A given BGP speaker sets the value of its BGP
     Identifier to a valid BGP Identifier. The value of the BGP
     Identifier is determined upon startup and is the same for every
     local interface and BGP peer.

Optional Parameters Length:
  : This 1-octet unsigned integer indicates the total length of the
    Optional Parameters field in octets.  If the value of this
    field is zero, no Optional Parameters are present. If the 
    length of the parameters to be encoded exceeds 255 octets, the 
    extended variant ({{openfmt-ext}}) is used instead.

Optional Parameters:
  : This field contains a list of optional parameters, in which
    each parameter is encoded as a <Parameter Type, Parameter
    Length, Parameter Value> triplet. If the length of the 
    parameters to be encoded exceeds 255 octets, the extended
    variant ({{openfmt-ext}}) is used instead.

~~~~ aasvg
     0                   1
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-...
    |  Parm. Type   | Parm. Length  |  Parameter Value (variable)
    +---------------+---------------+-------...
~~~~
{: title="Optional Parameters (non-extended variant)"}

  > Parameter Type is a one octet field that unambiguously identifies 
  individual parameters.  Parameter Length is a one octet field that
  contains the length of the Parameter Value field in octets.  Parameter
  Value is a variable-length field that is interpreted according to the
  value of the Parameter Type field. If the length of the parameters to
  be encoded exceeds 255 octets, the extended variant ({{openfmt-ext}}) is
  used instead.

The minimum length of the OPEN message is 29 octets (including the
message header).

### OPEN Message Format (Extended Variant) {#openfmt-ext}

This version of the OPEN message is identical to that defined above,
except for its encoding of the optional parameters. To preserve backward
compatibility, the non-extended format ({{openfmt}}) SHOULD be used except
when the length of the parameters to be encoded exceeds 255 octets, when
this format MUST be used. Configuration MAY override this to force the
extended format to be used in all cases; this might be used, for
example, to test that a peer supports this specification. In any case,
an implementation MUST accept an OPEN message that uses the encoding of
this section even if the length of the Optional Parameters is 255
or less.

This encoding permits transmission of larger sets of Optional
Parameters, including Capabilities ({{capabilities}}), than can be represented
using the non-extended OPEN message encoding. 

~~~~ aasvg
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+
|    Version    |
+---------------+-+-+-+-+-+-+-+-+
|  My Legacy Autonomous System  |
+-------------------------------+
|           Hold Time           |
+-------------------------------+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         BGP Identifier                        |
+---------------+---------------+-------------------------------+
|Non-Ext OP Len.|Non-Ext OP Type|  Extended Opt. Parm. Length   |
+---------------+---------------+-------------------------------+
|                                                               |
|             Optional Parameters (variable)                    |
|                                                               |
+---------------------------------------------------------------+
~~~~
{: title="OPEN Message Format (extended variant)" #ext-open}

Only the fields that differ from those of the non-extended variant
are defined below.

Non-Extended Optional Parameters Length ("Non-Ext OP Len"):
  : This 1-octet unsigned integer MUST be set to 255. Its value 
    MUST be ignored on receipt once the use of the extended format 
    is determined positively by inspection of the Non-Extended 
    Optional Parameters Type (Non-Ext OP Type) field.

Non-Extended Optional Parameters Type ("Non-Ext OP Type"):
  : The 1-octet field following the Non-Ext OP Len (which would 
    be the first Optional Parameter Type field in the non-extended
    format and is called "Non-Ext OP Type" in the figure above) MUST be
    set to 255 on transmission. On receipt, a value of 255 for this
    field is the indication that the extended format is in use.
    
Extended Optional Parameters Length ("Extended Opt. Parm. Length"):
  : This 2-octet unsigned integer indicates the total length of 
    the Optional Parameters field in octets. If the value of this field
    is zero, no Optional Parameters are present.

Optional Parameters:
  : This field contains a list of optional parameters, in which
    each parameter is encoded as a <Parameter Type, Parameter
    Length, Parameter Value> triplet. The rules for encoding Optional 
    Parameters are unchanged with respect to those above, except that 
    the Parameter Length field is extended to be a two-octet 
    unsigned integer.

~~~~ aasvg
     0                   1                   2
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Parm. Type   |        Parameter Length       |
    +---------------+-------------------------------+
    |                                               |
    |            Parameter Value (variable)         |
    |                                               |
    +-----------------------------------------------+
~~~~
{: title="Optional Parameters (extended variant)"}

In parsing an OPEN message, if the one-octet Optional Parameters Length
field (labeled "Non-Ext OP Len." in {{ext-open}}) is non-zero, a BGP
speaker MUST use the value of the octet following the one-octet Optional
Parameters Length field (labeled "Non-Ext OP Type" in {{ext-open}}) to
determine both the encoding of the Optional Parameters length and the
size of the Parameter Length field of individual Optional Parameters. If
the value of the "Non-Ext OP Type" field is 255, then the encoding
described in this subsection is used for the Optional Parameters length.
Otherwise, the encoding defined in {{openfmt}} is used.

### Capabilities Optional Parameter (Parameter Type 2) {#capabilities}

A BGP speaker's OPEN message MUST include the Capabilities Optional
Parameter, listing the capabilities supported by the speaker. The only
exception to this requirement is if the peer does not support
Capabilities. This exception is discussed further in {{capbackcompat}}.

A BGP speaker determines the capabilities supported by its peer by
examining the list of capabilities present in the Capabilities
Optional Parameter carried by the OPEN message that the speaker
receives from the peer.

A BGP speaker that supports a particular capability may use this
capability with its peer after the speaker determines (as described
above) that the peer supports this capability.  Simply put, a given
capability can be used on a peering if that capability has been
advertised by both peers.  If either peer has not advertised it, the
capability cannot be used. If the capability has been advertised by
both peers, it is said to have been "exchanged" or "negotiated".

#### Capabilities Format

This optional parameter of type 2  contains one or more triples
<Capability Code, Capability Length, Capability Value>, where each
triple is encoded as shown below:

~~~~ aasvg
          +-----------------------------+
          | Capability Code (1 octet)   |
          +-----------------------------+
          | Capability Length (1 octet) |
          +-----------------------------+
          |                             |
          | Capability Value (variable) |
          |                             |
          +-----------------------------+
~~~~
{: title="Capability"}

The use and meaning of these fields are as follows:

Capability Code:
  : Capability Code is a 1-octet unsigned integer that unambiguously 
    identifies individual capabilities.

Capability Length:
  : Capability Length is a 1-octet unsigned integer that contains 
    the length of the Capability Value field in octets. 

Capability Value:
  : Capability Value is a variable-length field that is interpreted
    according to the value of the Capability Code field.

BGP speakers SHOULD NOT include more than one instance of a
capability with the same Capability Code, Capability Length, and
Capability Value.  Note, however, that processing of multiple
instances of such capability does not require special handling, as
additional instances do not change the meaning of the announced
capability; thus, a BGP speaker MUST be prepared to accept such
multiple instances.

BGP speakers MAY include more than one instance of a capability (as
identified by the Capability Code) with non-zero Capability Length
field, but with different Capability Value and either the same or
different Capability Length.  Processing of these capability
instances is specific to the Capability Code and MUST be described in
the document specifying the capability.

The Capabilities Optional Parameter (OPEN Optional Parameter Type 2)
MUST only be included in the OPEN message once.  If the BGP speaker
wishes to include multiple capabilities in the OPEN message, it
MUST do so as discussed above -- by listing all those capabilities
as TLVs within a single Capabilities Optional Parameter.  However,
for backward compatibility, a BGP speaker SHOULD be prepared to receive
an OPEN message that contains multiple Capabilities Optional
Parameters, each of which contains one or more capabilities TLVs.
The set of capabilities is processed in the same way in either case,
whether it is enumerated within a single Capabilities Optional Parameter
of the OPEN message or split across multiple Capabilities Optional
Parameters. 

#### 4-octet AS Number Capability {#as4byte}

This capability, also called the "Support for 4-octet AS number"
capability, has been assigned type code 65 by IANA. Its value is the
Autonomous System number of the sender, encoded as a 4-octet unsigned 
integer. Its value MUST NOT be 0.

This capability MUST be sent with the OPEN, unless the peer does not
support capabilities ({{capbackcompat}}).

#### Multiprotocol Extensions Capability {#mpbgpcap}

This capability, also called the "Multiprotocol Extensions for BGP-4"
capability, or "MP-BGP" capability, has been assigned type code 1 by
IANA.

This capability SHOULD be sent with the OPEN, unless the peer does not
support capabilities ({{capbackcompat}}), or the peering is
configured to use only the legacy NLRI encoding ({{nlrilegacy}}).

The fields in the Capabilities Optional Parameter are set as follows.
The Capability Code field is set to 1 (which indicates Multiprotocol
Extensions capabilities).  The Capability Length field is set to 4. The
Capability Value field is defined as:

~~~~ aasvg
                     0       7      15      23      31
                     +-------+-------+-------+-------+
                     |      AFI      | Res.  | SAFI  |
                     +-------+-------+-------+-------+
~~~~
{: title="Multiprotocol Extensions Capability"}

   The use and meaning of these fields are as follows:

AFI:
 : Address Family Identifier (16 bit), encoded the same way as
   in {{mpreach}}. AFI 1 denotes IPv4 and AFI 2 denotes IPv6. 

Res.:
 : Reserved (8 bit) field.  MUST be set to 0 by the sender
   and ignored by the receiver.

SAFI:
 : Subsequent Address Family Identifier (8 bit), encoded the
   same way as in {{mpreach}}. SAFI 1 denotes unicast routing
   information and SAFI 2 denotes multicast routing information.


A speaker that supports multiple <AFI, SAFI> tuples includes them as
multiple Capabilities.

To have <!-- a bi-directional --> an exchange of routing information for a
particular <AFI, SAFI> between a pair of BGP speakers, each such speaker
MUST advertise to the other the capability to support that particular
<AFI, SAFI>.

The capability defined in this section operates at AFI/SAFI granularity.
It does not provide a mechanism to advertise support for individual NLRI
types or other subtype encodings that may be defined within a particular
AFI/SAFI. As a result, a BGP speaker may receive NLRI types that it does
not support even though it has advertised support for that AFI/SAFI.
(Further discussion, including example cases, can be found in 
{{typednlri}}.)

##  UPDATE Message Format {#updatefmt}

UPDATE messages are used to transfer routing information between BGP
peers.  The information in the UPDATE message can be used to construct a
graph that describes the relationships of the various Autonomous
Systems.  By applying rules discussed below, routing information loops
can be detected and removed from inter-AS routing. 

An UPDATE message is used to advertise routes that share common path
attributes to a peer, or to withdraw multiple routes from service (see
{{routes_adv_store}}).

Routes are advertised using the MP_REACH_NLRI attribute ({{mpreach}})
and withdrawn using the MP_UNREACH_NLRI attribute ({{mpunreach}}).

An UPDATE message MUST NOT simultaneously advertise and withdraw routes.
However, in order to preserve backward compatibility, an implementation
SHOULD still be prepared to receive an UPDATE message that
simultaneously advertises and withdraws routes, as discussed in
{{robustness}}.

For IPv4 unicast routes, a legacy encoding is also available for
backward compatibility. The following description applies when the
legacy encoding is not in use. The legacy encoding is documented in
{{nlrilegacy}}, including discussion of how the two encodings are
distinguished and parsed.
<!-- xxx consider "description in this section" rather than
 "following description" -->

The UPDATE message consists of the fixed-size BGP header followed by the
legacy Withdrawn Routes Length field which MUST contain zeroes, and a
set of path attributes, as shown below:

~~~~ aasvg
+-----------------------------------------------------+
|   Legacy Withdrawn Routes Length, MBZ (2 octets)    |
+-----------------------------------------------------+
|   Total Path Attribute Length (2 octets)            |
+-----------------------------------------------------+
|   Path Attributes (variable)                        |
+-----------------------------------------------------+
~~~~
{: title="UPDATE message format"}

Legacy Withdrawn Routes Length:
  : This 2-octet field MUST be zero (MBZ) on transmission and
    ignored on receipt when this encoding is used. In the legacy IPv4
    encoding, the field can have a non-zero value ({{nlrilegacyupdate}}).

Total Path Attribute Length:
  : This 2-octet unsigned integer indicates the total length of 
    the Path Attributes field in octets. 

Path Attributes:
  : A variable-length sequence of path attributes is present in
   every UPDATE message.  Each path attribute is a triple
   &lt;attribute type, attribute length, attribute value&gt; of variable
   length.
   
  : The Path Attributes field carries information associated with the 
    advertised routes.

  : Attribute Type is a two-octet field that consists of the
   Attribute Flags octet, followed by the Attribute Type Code
   octet.

~~~~ aasvg
     0                   1
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    |  Attr. Flags  |Attr. Type Code|
    +---------------+---------------+
~~~~
{: title="Attribute Type"}

<!-- [rfced] this text should be indented under path attributes -->

> The high-order bit (bit 0) of the Attribute Flags octet is the
Optional bit.  The attributes ORIGIN, AS_PATH, NEXT_HOP, LOCAL_PREF, 
and ATOMIC_AGGREGATE have their Optional bit set to 0. (The reasons
for this choice are historical; the bit setting must be carried 
forward to preserve backward compatibility.)

> The second high-order bit (bit 1) of the Attribute Flags octet
is the Transitive bit.  It defines whether an optional
attribute is transitive (if set to 1) or non-transitive (if set
to 0).

> The third high-order bit (bit 2) of the Attribute Flags octet
is the Partial bit.  It defines whether the information
contained in the optional transitive attribute is partial (if
set to 1) or complete (if set to 0).  For the attributes
ORIGIN, AS_PATH, NEXT_HOP, LOCAL_PREF, and ATOMIC_AGGREGATE,
and for optional non-transitive attributes, the Partial bit
MUST be set to 0.

> The fourth high-order bit (bit 3) of the Attribute Flags octet
is the Extended Length bit.  It defines whether the Attribute
Length is one octet (if set to 0) or two octets (if set to 1).

> The fifth high-order bit of the Attribute Flags is deprecated. 
It MUST be zero when sent and MUST be ignored when received. 

> The lower-order three bits of the Attribute Flags octet are
unused.  They MUST be zero when sent and MUST be ignored when
received. 

> The Attribute Type Code octet contains the Attribute Type Code.
Attribute types specified in this document, their formats and uses, are
discussed in {{pathattributes}}.
<!-- xxx consider rewriting "contains the Attribute Type Code" as
 "indicates the attribute's type." -->

> If the Extended Length bit of the Attribute Flags octet is set
to 0, the third octet of the Path Attribute contains the length
of the attribute data in octets.

> If the Extended Length bit of the Attribute Flags octet is set
to 1, the third and fourth octets of the path attribute contain
the length of the attribute data in octets.

> The remaining octets of the Path Attribute represent the
attribute value and are interpreted according to the Attribute
Flags and the Attribute Type Code. 

The minimum length of the UPDATE message is 23 octets -- 19 octets for
the fixed header + 2 octets for the legacy Withdrawn Routes Length field
+ 2 octets for the Total Path Attribute Length.

An MP_REACH_NLRI attribute advertises one or more NLRI. Each route
advertised by the UPDATE message is formed by pairing one of the
advertised NLRI with the same set of accompanying path attributes.

An UPDATE message can withdraw multiple routes from service by listing
their NLRI in the MP_UNREACH_NLRI attribute.

#### Receiver Robustness {#robustness}

Although implementations are required to obey the restrictions on
combining route advertisements and withdrawals, and on mixing the
legacy and MP-BGP NLRI encodings specified in this document, older
implementations might transmit UPDATE messages that violate these
restrictions.

When such an UPDATE message is received, each route advertisement and
withdrawal contained in the UPDATE message SHOULD be processed
independently, regardless of encoding.

If an UPDATE message advertises a route whose NLRI matches the NLRI of a
route it withdraws, the advertisement takes precedence and the
withdrawal is ignored.

These combinations remain non-conforming encodings and the assumptions
in {{nlrisyntax_locating}} remain valid for purposes of error recovery.

### End-of-RIB Marker {#eor}

The End-of-RIB marker, or EoR, indicates completion of the initial
routing update for a particular <AFI, SAFI>.

An UPDATE message that neither advertises nor withdraws NLRI is used
by a BGP speaker to indicate to its peer that it has completed its
initial routing update for a given <AFI, SAFI>. It is an UPDATE message
that contains only an MP_UNREACH_NLRI attribute ({{mpunreach}}) for the
indicated <AFI, SAFI>, with an empty NLRI list.

(If the legacy IPv4 unicast procedures ({{nlrilegacy}}) are in use, it
is an UPDATE message of minimum length.)

The End-of-RIB Marker MUST be sent at the end of the initial routing
update for a given <AFI, SAFI>.

Even though transmission of the End-of-RIB Marker is mandatory, some
older implementations may not do so. Therefore, an implementation
SHOULD NOT indefinitely defer processing that is awaiting receipt of
an EoR. An implementation MAY use implementation-specific
mechanisms, such as timers, to ensure that such processing eventually
proceeds. ({{RFC8538}}, if used, makes a timer of this nature 
mandatory.)

## KEEPALIVE Message Format {#keepalivefmt}

BGP does not use any TCP-based, keep-alive mechanism to determine if
peers are reachable.  Instead, a Hold Timer is used.  It is restarted
upon successful receipt of a BGP message.

KEEPALIVE messages are used to prevent expiration of a peer's Hold Timer
during periods when no other messages are being transmitted. A BGP
speaker MAY omit transmission of KEEPALIVE messages if other messages
are transmitted frequently enough to prevent expiration of the peer's
Hold Timer.

If no other message has been sent for one third of the Hold Time
interval, a KEEPALIVE message SHOULD be sent.  KEEPALIVE messages MUST
NOT be scheduled for transmission more frequently than one per second
prior to the application of jitter.  An implementation MAY adjust the
rate at which it sends KEEPALIVE messages as a function of the Hold Time
interval.

If the negotiated Hold Time interval is zero, then periodic KEEPALIVE
messages MUST NOT be sent.

A KEEPALIVE message consists of only the message header and has a length
of 19 octets.

## NOTIFICATION Message Format {#notifyfmt}

A NOTIFICATION message is sent when a fatal error condition is detected.
The BGP connection is closed immediately after it is sent.

In addition to the fixed-size BGP header, the NOTIFICATION message
contains the following fields:

~~~~ aasvg
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Error code    | Error subcode |     Data (variable )          |
+---------------+---------------+-------------------------------+
~~~~
{: title="NOTIFICATION Message Format"}
<!-- the extra space before the close paren above is to keep aasvg from rendering a spurious line -->

Error Code:
  : This 1-octet unsigned integer indicates the type of
   NOTIFICATION.  The following Error Codes are defined 
   by this document. The authoritative list is maintained
   by IANA, see {{iana}}:

| Error Code|      Symbolic Name           |   Reference    |
|-----------|------------------------------|----------------|
|  1        | Message Header Error         |   {{msgheadererr}}  |
|  2        | OPEN Message Error           |   {{openmsgerr}}  |
|  3        | UPDATE Message Error         |   {{updatemsgerr}}  |
|  4        | Hold Timer Expired           |   {{holdtimerexperr}}  |
|  5        | Finite State Machine Error   |   {{fsmerr}}  |
|  6        | Cease                        |   {{ceaseerr}}  |
{: title="NOTIFICATION Error Codes"}

Error subcode:
  : This 1-octet unsigned integer provides more specific
   information about the nature of the reported error.  Each Error
   Code may have one or more Error Subcodes associated with it.
   If no appropriate Error Subcode is defined, then a zero
   (Unspecific) value is used for the Error Subcode field.
   The following subcodes are defined by this document. The authoritative
   list is maintained by IANA, see {{iana}}:

Message Header Error subcodes:

| Value | Name                            |
|-------|---------------------------------|
| 0     | Unspecific                      |
| 1     | Connection Not Synchronized     |
| 2     | Bad Message Length              |
| 3     | Bad Message Type                |
{: title="Message Header Error subcodes"}
<!-- XXX maybe adding the title makes the above titletext redundant -->

OPEN Message Error subcodes:

| Value | Name                            |
|-------|---------------------------------|
| 0     | Unspecific                      |
| 1     | Unsupported Version Number      |
| 2     | Bad Peer AS                     |
| 3     | Bad BGP Identifier              |
| 4     | Unsupported Optional Parameter  |
| 5     | [Deprecated - see {{RFC4271}} Appendix A]   |
| 6     | Unacceptable Hold Time          |
| 7     | Required Capability Not Received |
{: title="OPEN Message Error subcodes"}

UPDATE Message Error subcodes:

| Value | Name                            |
|-------|---------------------------------|
| 0     | Unspecific                      |
| 1     | Malformed Attribute List        |
| 2     | Unrecognized Well-known Attribute (deprecated)|
| 3     | Missing Well-known Attribute (deprecated)     |
| 4     | Attribute Flags Error (deprecated)            |
| 5     | Attribute Length Error (deprecated)           |
| 6     | Invalid ORIGIN Attribute (deprecated)         |
| 7     | [Deprecated - see {{RFC4271}} Appendix A]   |
| 8     | Invalid NEXT_HOP Attribute (deprecated)       |
| 9     | Optional Attribute Error (deprecated)         |
| 10    | Invalid Network Field           |
| 11    | Malformed AS_PATH (deprecated)                |
{: title="UPDATE Message Error subcodes"}

Subcodes 2-6, 8, 9, and 11 were defined by RFC 4271 but are no longer
generated by the error handling procedures specified in this document.

Finite State Machine Error Subcodes:

| Value | Name                                            |
|-------|-------------------------------------------------|
| 0     | Unspecified Error                               |
| 1     | Receive Unexpected Message in OpenSent State    |
| 2     | Receive Unexpected Message in OpenConfirm State |
| 3     | Receive Unexpected Message in Established State |
{: title="Finite State Machine Error Subcodes"}

Cease Error Subcodes:

| Value | Name                                            |
|-------|-------------------------------------------------|
| 1     | Maximum Number of Prefixes Reached              |
| 2     | Administrative Shutdown                         |
| 3     | Peer De-configured                              |
| 4     | Administrative Reset                            |
| 5     | Connection Rejected                             |
| 6     | Other Configuration Change                      |
| 7     | Connection Collision Resolution                 |
| 8     | Out of Resources                                |
{: title="Cease Error Subcodes"}

Data:
  : This variable-length field is used to diagnose the reason for
   the NOTIFICATION.  The contents of the Data field depend upon
   the Error Code and Error Subcode.  See {{errorhandling}} for more
   details.

  : Note that the length of the Data field can be determined from
   the message Length field by the formula:

            Message Length = 21 + Data Length

The minimum length of the NOTIFICATION message is 21 octets
(including message header).

# Network Layer Reachability Information (NLRI) Encoding {#nlri}

For the AFI/SAFI specified in this document, Network Layer Reachability
information is encoded as one or more 2-tuples of the form <length,
prefix>, whose fields are described below:

~~~~ aasvg
                       +---------------------------+
                       |   Length (1 octet)        |
                       +---------------------------+
                       |   Prefix (variable)       |
                       +---------------------------+
~~~~
{: title="NLRI" #nlriencoding}

The use and meaning of these fields are as follows:

* Length:
   The Length field indicates the length, in bits, of the address
   prefix.  A length of zero indicates a prefix that matches all 
   (as specified by the address family) addresses, with the Prefix 
   field absent.

* Prefix:
   The Prefix field contains an address prefix followed by enough
   trailing bits to make the end of the field fall on an octet boundary.
   Note that the value of trailing bits is irrelevant. Trailing bits
   MUST be set to zero on transmission and MUST be disregarded on
   receipt.
   <!-- xxx the "irrelevant" sentence is redundant. cut it. -->
   
These 2-tuples are sometimes referred to as "prefixes". When used this
way, "prefix" means the entire 2-tuple, both the Length field and the
Prefix field. If solely the Prefix field is intended, that will be 
stated explicitly.

## IPv4 NLRI Encoding {#ipv4}

In the case of IPv4 NLRI (AFI/SAFI of 1/1 or 1/2), legal values for
Length range between 0 and 32.

## IPv6 NLRI Encoding {#ipv6}

In the case of IPv6 NLRI (AFI/SAFI of 2/1 or 2/2), legal values for
Length range between 0 and 128.

## Other NLRI Encodings {#othernlri}

Other AFI/SAFI may define NLRI encodings that do not use the
<length, prefix> representation described above. The encoding and
semantics of the NLRI are defined by the corresponding AFI/SAFI
specification.

AFI/SAFI not specified in this document may define NLRI with arbitrary
structure, including structures that do not exhibit prefix
relationships.

In the context of this document, route identity is determined by the key
associated with the NLRI. Future AFI/SAFI definitions are expected to
specify how route identity is determined for the NLRI they define.

For extensible NLRI formats that define subtypes within a single
AFI/SAFI, it is desirable that the information needed to determine route
identity remain recognizable even to implementations that do not support
every subtype. An example of this approach can be found in {{RFC9871}},
where route identity can be determined independently of
route-type-specific extensions.

# Path Attributes {#pathattributes}

This section discusses the path attributes of the UPDATE message.

BGP implementations MUST recognize ORIGIN, AS_PATH, NEXT_HOP, 
LOCAL_PREF, ATOMIC_AGGREGATE, MP_REACH_NLRI, and MP_UNREACH_NLRI.

In addition to the attributes described in this document, a route MAY
include one or more optional attributes.  It is not required or expected
that all BGP implementations support all optional attributes. The
handling of an unrecognized optional attribute is determined by the
setting of the Transitive bit in the attribute flags octet.  Routes with
unrecognized optional transitive attributes SHOULD be accepted.  If a
route with an unrecognized optional transitive attribute is accepted and
passed to other BGP peers, then the unrecognized optional transitive
attribute of that route MUST be passed to other BGP peers with the
Partial bit in the Attribute Flags octet set to 1.  If a route with a
recognized, optional transitive attribute is accepted and passed
to other BGP peers and the Partial bit in the Attribute Flags octet is
set to 1 by some previous AS, it MUST NOT be set back to 0 by the
current AS.  Unrecognized optional non-transitive attributes MUST be
quietly ignored and not passed to other BGP peers.
<!-- xxx "by some previous AS" isn't quite accurate. It could have been
 a router within our own AS. Perhaps, "... if the attribute was received
 with its Partial bit set to 1" or similar. -->

Optional transitive attributes MAY be attached to the route by the
originator or by any other BGP speaker in the path.  The rules for
attaching optional non-transitive attributes will depend on the nature
of the specific attribute.  The specification of each optional
non-transitive attribute is expected to define such rules (the
description of the MULTI_EXIT_DISC attribute gives an example). All
optional attributes (both transitive and non-transitive) MAY be updated
(if appropriate) by BGP speakers in the path.

The sender of an UPDATE message SHOULD order path attributes within
the UPDATE message in ascending order of attribute type, except that
the MP_REACH_NLRI or MP_UNREACH_NLRI, if present, MUST be first.  The
receiver of an UPDATE message MUST be prepared to handle path
attributes within UPDATE messages that are out of order.
<!-- xxx there's some grammatical oopsie above. Better to delete
 "within UPDATE messages" -->

The same attribute (attribute with the same type) MUST NOT appear more
than once within the Path Attributes field of a particular UPDATE
message. 

## Path Attribute Usage

The usage of each BGP path attribute is described in the following
subsections. Refer to {{paerrs}} for details regarding error handling
when processing path attributes.

### MP_REACH_NLRI (Type Code 14) {#mpreach}

The Multiprotocol Reachable NLRI, or MP_REACH_NLRI, attribute is an
optional non-transitive attribute whose length is variable. It is used
to advertise one or more NLRI and their corresponding next-hop
information when the legacy encoding ({{nlrilegacy}}) is not in use.
  
The attribute is encoded as shown below:

~~~~ aasvg
        +---------------------------------------------------------+
        | Address Family Identifier (2 octets)                    |
        +---------------------------------------------------------+
        | Subsequent Address Family Identifier (1 octet)          |
        +---------------------------------------------------------+
        | Length of Next Hop Network Address (1 octet)  ^  a.k.a. |
        +---------------------------------------------- |  Next   |
        | Network Address of Next Hop (variable)        v  Hop    |
        +---------------------------------------------------------+
        | Reserved (1 octet)                                      |
        +---------------------------------------------------------+
        | Network Layer Reachability Information (variable)       |
        +---------------------------------------------------------+
~~~~
{: title="MP_REACH_NLRI" #mpreach_encoding}

The use and meaning of these fields are as follows:

Address Family Identifier (AFI):
  : This field in combination with the Subsequent Address Family
     Identifier field identifies the set of Network Layer protocols to
     which the address carried in the Next Hop field must belong, the
     way in which the address of the next hop is encoded, and the
     semantics of the Network Layer Reachability Information that
     follows.  If the Next Hop is allowed to be from more than one
     Network Layer protocol, the encoding of the Next Hop MUST provide a
     way to determine its Network Layer protocol. 

  : Presently defined values for the Address Family Identifier field
     are specified in the IANA's Address Family Numbers registry
     {{IANA.address-family-numbers}}.
   
Subsequent Address Family Identifier (SAFI):
   : This field in combination with the Address Family Identifier
     field identifies the set of Network Layer protocols to which the
     address carried in the Next Hop must belong, the way in which the
     address of the next hop is encoded, and the semantics of the
     Network Layer Reachability Information that follows.  If the Next
     Hop is allowed to be from more than one Network Layer protocol, the
     encoding of the Next Hop MUST provide a way to determine its
     Network Layer protocol.
     
     <!-- xxx it would be nice to factor out the redundant text from 
      afi and safi -->

Length of Next Hop Network Address:
   : A 1-octet field whose value expresses the length of the "Network
     Address of Next Hop" field, measured in octets. Collectively, this
     field and the next are also called the "Next Hop field."

Network Address of Next Hop:
   : A variable-length field that contains the Network Address of the next
     router on the path to the destination system.  The Network Layer
     protocol associated with the Network Address of the Next Hop is
     identified by a combination of <AFI, SAFI> carried in the
     attribute. Collectively, this field and the previous are also
     called the "Next Hop field."

Reserved:
   : A 1-octet field that MUST be set to 0, and MUST be ignored
     upon receipt.

Network Layer Reachability Information (NLRI):
   : A variable-length field that contains the NLRI being advertised.
     The semantics of the NLRI are identified by the <AFI, SAFI>
     combination carried in the attribute.

   : When the Subsequent Address Family Identifier (SAFI) field is set to
     1 or 2, the Network Layer Reachability Information field contains a
     sequence of NLRI encoded as specified in {{nlri}}. When the SAFI
     field is set to any other value, the NLRI encoding is dependent on
     the specification of that SAFI. In general, the encoding is
     dependent on the concatenation of AFI and SAFI, such that the same
     SAFI can have different encodings for different AFIs.
  
The next-hop information carried in the MP_REACH_NLRI attribute defines
the Network Layer address of the router that SHOULD be used to reach the
destinations identified by the advertised NLRI.  Rules for constructing
this information are supplied in {{nexthoprules}}.

An UPDATE message that carries the MP_REACH_NLRI attribute MUST NOT
carry the NEXT_HOP attribute. If such a message contains the NEXT_HOP
attribute, the BGP speaker that receives the message MUST ignore the
NEXT_HOP attribute. 

An UPDATE message that carries the MP_REACH_NLRI attribute MUST NOT
carry the MP_UNREACH_NLRI attribute. An UPDATE message that carries the
MP_REACH_NLRI attribute MUST NOT have a non-empty legacy encoding
({{nlrilegacy}}). See also {{robustness}}.

MP_REACH_NLRI MUST be the first path attribute to be encoded in any
UPDATE message in which it is present.

#### Rules For Next Hop Information {#nexthoprules}

These rules apply to constructing either the Next Hop field of the
MP_REACH_NLRI attribute, or the NEXT_HOP attribute of the legacy
encoding. The term "NH" in this section means either the Next Hop
field, or the NEXT_HOP attribute, depending on the context in which the
rules are being used.

These rules apply only to AFI/SAFI that carry next-hop information.
Other AFI/SAFI specifications might define NLRI that do not require or
carry next-hop information.

1. When sending a message to an internal peer, if the route is not
   locally originated, the BGP speaker SHOULD NOT modify the NH unless
   it has been explicitly configured to announce its own address as the
   NH.  When announcing a locally-originated route to an internal peer,
   the BGP speaker SHOULD use the interface address of the router
   through which the announced network is reachable for the speaker as
   the NH.  If the route is directly connected to the speaker, or if the
   interface address of the router through which the announced network
   is reachable for the speaker is the internal peer's address, then the
   BGP speaker SHOULD use its own address for the next hop (the address
   of the interface that is used to reach the peer).
   <!-- xxx probably "for the NH" -->

2. When sending a message to an external peer, X, and the peer is
   one network layer hop away from the speaker:

   - If the route being announced was learned from an internal
     peer or is locally originated, the BGP speaker can use an interface
     address of the internal peer router (or the internal router)
     through which the announced network is reachable for the speaker
     for the NH, provided that peer X shares a common subnet with this
     address.  This is a form of "third-party" NH.

   - Otherwise, if the route being announced was learned from an
     external peer, the speaker can use an address of any adjacent
     router (known from the received NH) that the speaker itself uses
     for local route calculation in the NH, provided that peer X shares
     a common subnet with this address.  This is a second form of
     "third-party" NH.

   - Otherwise, if the external peer to which the route is being
     advertised shares a common subnet with one of the interfaces of the
     announcing BGP speaker, the speaker MAY use the address associated
     with such an interface in the NH. This is known as a "first-party"
     NH.

   - By default (if none of the above conditions apply), the BGP
     speaker SHOULD use the address of the interface that the speaker
     uses to establish the BGP connection to peer X in the NH.

3. When sending a message to an external peer X, and the peer is
   multiple network layer hops away from the speaker (a.k.a. "multihop
   EBGP"):

   - The speaker MAY be configured to propagate the NH.
     In this case, when advertising a route that the speaker learned
     from one of its peers, the NH of the advertised route is exactly
     the same as the NH of the learned route (the speaker does not
     modify the NH).

   - By default, the BGP speaker SHOULD use the address of the
     interface that the speaker uses to establish the BGP connection to
     peer X in the NH.

Normally, the NH is chosen such that the shortest available path will be
taken.  A BGP speaker MUST be able to support disabling the
advertisement of third-party NHs in order to handle environments where
third-party next hops may not be directly reachable.

A route originated by a BGP speaker SHALL NOT be advertised to a peer
using an address of that peer as NH.  A BGP speaker SHALL NOT install a
route with itself as the NH.

The NH is used by the BGP speaker to determine the actual outbound
interface and immediate next-hop address used to forward transit packets
to the associated destinations.

The immediate next-hop address is determined by performing a recursive
route lookup operation for the address in the NH, using the contents of
the Routing Table, selecting one entry if multiple entries of equal cost
exist.  The Routing Table entry that resolves the address in the NH will
always specify the outbound interface.  If the entry specifies an
attached subnet, but does not specify a next-hop address, then the
address in the NH SHOULD be used as the immediate next-hop address.  If
the entry also specifies the next-hop address, this address SHOULD be
used as the immediate next-hop address for packet forwarding.
<!-- xxx "one entry if multiple" contradicts current practice w.r.t.
 ECMP. Leaving this alone for now, though; pulling ECMP into scope is
 a slippery slope. -->

### MP_UNREACH_NLRI (Type Code 15) {#mpunreach}

The Multiprotocol Unreachable NLRI, or MP_UNREACH_NLRI, attribute is an
optional non-transitive attribute whose length is variable. It is used
to withdraw one or more routes when the legacy encoding ({{nlrilegacy}})
is not in use.

The attribute is encoded as shown below:

~~~~ aasvg
        +---------------------------------------------------------+
        | Address Family Identifier (2 octets)                    |
        +---------------------------------------------------------+
        | Subsequent Address Family Identifier (1 octet)          |
        +---------------------------------------------------------+
        | Withdrawn Routes (variable)                             |
        +---------------------------------------------------------+
~~~~
{: title="MP_UNREACH_NLRI" #mpunreach_encoding}

The use and meaning of these fields are as follows:

Address Family Identifier (AFI): 
: This field in combination with the Subsequent Address Family
 Identifier field identifies the semantics of Withdrawn Routes 
 Network Layer Reachability Information carried in the attribute.

 : Presently defined values for the Address Family Identifier
 field are specified in the IANA's Address Family Numbers
 registry {{IANA.address-family-numbers}}.

Subsequent Address Family Identifier (SAFI):
: This field in combination with the Address Family Identifier
 field identifies the semantics of Withdrawn Routes Network
 Layer Reachability Information carried in the attribute.
 <!-- xxx why aren't we also referencing the iana safi reg? -->

Withdrawn Routes Network Layer Reachability Information:
 : A variable-length field that contains the NLRI being withdrawn.
   The semantics of the NLRI are identified by the <AFI, SAFI>
   combination carried in the attribute.

 : When the Subsequent Address Family Identifier (SAFI) field 
   is set to 1 or 2, the Withdrawn Routes field contains a sequence of
   NLRI encoded as specified in {{nlri}}. When the SAFI field is set to
   any other value, the NLRI encoding is dependent on the specification
   of that SAFI. In general, the encoding is dependent on the
   concatenation of AFI and SAFI, such that the same SAFI can have
   different encodings for different AFIs.

An UPDATE message that carries the MP_UNREACH_NLRI attribute is not
required to carry any other path attributes.

An UPDATE message that carries the MP_UNREACH_NLRI attribute MUST NOT
carry the MP_REACH_NLRI attribute. An UPDATE message that carries the
MP_UNREACH_NLRI attribute MUST NOT have a non-empty legacy encoding
({{nlrilegacy}}). See also {{robustness}}.

MP_UNREACH_NLRI MUST be the first path attribute encoded in any
UPDATE message in which it is present.

### ORIGIN (Type Code 1) {#origin}

ORIGIN is an attribute whose Optional bit is 0, Transitive bit is 1, and
Partial bit is 0.  The data octet can assume the following values:

|Value  |    Meaning                                          |
|-------|-----------------------------------------------------|
|  0    |  IGP - Network Layer Reachability Information is interior to the originating AS                  |
|  1    |  EGP - see note below  |
|  2    |  INCOMPLETE - Network Layer Reachability Information learned by some other means            |
| 3-255 |  MUST NOT be sent |
{: #origin_values title="ORIGIN Values"}
 
Note: EGP was originally defined as "Network Layer Reachability
Information learned via the EGP protocol {{RFC904}}." EGP is classified
as "Historic" and has not been in use in the Internet for many years.
Therefore, this value now has no semantics other than "the value between
IGP and INCOMPLETE." More discussion can be found in {{origin_notes}}.
 
ORIGIN MUST be included with every update that advertises a
route.  The ORIGIN attribute is generated by the speaker that originates
the associated routing information.  <!-- Its value SHOULD NOT be changed by
any other speaker. -->

An ORIGIN value not equal to one of the values defined above MUST NOT be
sent.

### AS_PATH (Type Code 2) {#aspath}

AS_PATH is an attribute whose Optional bit is 0, Transitive bit is 1,
and Partial bit is 0. It is composed of a sequence of AS path segments. 
Each AS path segment is represented by a triple <path segment type, path
segment length, path segment value>.

The path segment type is a 1-octet length field with the following
values defined by this document (additional values are defined in
{{RFC5065}}):

|Value  |  Segment Type                                       |
|-------|-----------------------------------------------------|
| 1 (deprecated)    |    AS_SET (deprecated): unordered set of ASes a route in the UPDATE message has traversed                     |
| 2     |    AS_SEQUENCE: ordered set of ASes a route in the UPDATE message has traversed                 |
{: #aspath_segtypes title="AS_PATH Segment Type Values"}

The path segment length is a 1-octet length field, containing the number
of ASes (not the number of octets) in the path segment value field.

The path segment value field contains one or more AS numbers, each
encoded as a 4-octet length field. (Unless backward compatibility
procedures are in use; see {{as2byte}} for details.)

AS_PATH MUST be included with every update that advertises a route. 
This attribute identifies the autonomous systems through which the route
has passed.  The components of this list can be AS_SETs or AS_SEQUENCEs.
(Other segments and behaviors are added by {{RFC5065}}, if used.) 

When a BGP speaker propagates a route it learned from another BGP
speaker's UPDATE message, it modifies the route's AS_PATH attribute
based on the location of the BGP speaker to which the route will be
sent:

{: style="format %c)"}

* When a given BGP speaker advertises the route to an internal peer, the advertising speaker SHALL NOT modify the AS_PATH attribute associated with the route.

* When a given BGP speaker advertises the route to an external peer, the advertising speaker updates the AS_PATH attribute as follows:

  1. if the first path segment of the AS_PATH is of type
   AS_SEQUENCE, the local system prepends its own AS number as
   the last element of the sequence (put it in the leftmost
   position with respect to the position of octets in the
   protocol message).  If the act of prepending will cause an
   overflow in the AS_PATH segment (i.e., more than 255 ASes),
   it MUST prepend a new segment of type AS_SEQUENCE and
   prepend its own AS number to this new segment.
  2. if the first path segment of the AS_PATH is of type AS_SET,
   the local system prepends a new path segment of type
   AS_SEQUENCE to the AS_PATH, including its own AS number in
   that segment.
  3. if the AS_PATH is empty, the local system creates a path
   segment of type AS_SEQUENCE, places its own AS into that
   segment, and places that segment into the AS_PATH.

When a BGP speaker originates a route then:

{: style="format %c)"}

* the originating speaker includes its own AS number in a path
   segment, of type AS_SEQUENCE, in the AS_PATH attribute of any
   UPDATE message sent to an external peer.  In this case, the AS
   number of the originating speaker's autonomous system will be
   the only entry in the path segment, and this path segment will be
   the only segment in the AS_PATH attribute.

* the originating speaker includes an empty AS_PATH attribute in
   any UPDATE message sent to an internal peer.  (An empty AS_PATH
   attribute is one whose length field contains the value zero).

Whenever the modification of the AS_PATH attribute calls for
including or prepending the AS number of the local system, the local
system MAY include/prepend more than one instance of its own AS
number in the AS_PATH attribute.  This is controlled via local
configuration. A common use of this feature is to influence route
selection in other autonomous systems by increasing the apparent
AS path length; see {{phase2tiebreak}}.

The AS number 0 MUST NOT be added to the AS_PATH; see {{own-asn}}. The
advertised AS_PATH MUST NOT contain an AS_SET unless AS_SET propagation 
has been enabled by local configuration.

###  NEXT_HOP (Type Code 3)

The NEXT_HOP attribute is only used with the legacy IPv4 encoding;
see {{legacynexthop}}.

###  MULTI_EXIT_DISC (MED) (Type Code 4) {#med}

The MULTI_EXIT_DISC is an optional non-transitive attribute that is a
four-octet unsigned integer.  It may be used on external (inter-AS)
links to discriminate among multiple exit points to reach the same
neighboring AS.  The value of the MULTI_EXIT_DISC attribute is a
four-octet unsigned number, called a metric.  All other factors being
equal, the exit point with the lower metric is preferred.  If received
over EBGP, the MULTI_EXIT_DISC attribute MAY be propagated over IBGP to
other BGP speakers within the same AS (see also {{phase2tiebreak}}). The
MULTI_EXIT_DISC attribute received from a neighboring AS MUST NOT be
propagated to other neighboring ASes. ({{RFC5065}}, if used, modifies
this.)

A BGP speaker MUST implement a mechanism (based on local
configuration) that allows the MULTI_EXIT_DISC attribute to be
removed from a route.  If a BGP speaker is configured to remove the
MULTI_EXIT_DISC attribute from a route, then this removal MUST be
done prior to determining the degree of preference of the route and
prior to performing route selection (Decision Process phases 1 and
2).

An implementation MAY also (based on local configuration) alter the
value of the MULTI_EXIT_DISC attribute received over EBGP.  If a BGP
speaker is configured to alter the value of the MULTI_EXIT_DISC
attribute received over EBGP, then altering the value MUST be done
prior to determining the degree of preference of the route and prior
to performing route selection (Decision Process phases 1 and 2).  See
{{phase2tiebreak}} for necessary restrictions on this.

Considerations for the deployment of this attribute are given in
{{RFC7964}}.

###  LOCAL_PREF (Type Code 5) {#localpref}

LOCAL_PREF is an attribute whose Optional bit is 0, Transitive bit is 1,
and Partial bit is 0. It is a four-octet unsigned integer. A BGP speaker
uses it to inform its internal peers of the advertising speaker's degree
of preference for an advertised route.

LOCAL_PREF SHALL be included in every UPDATE message that advertises a
route that a given BGP speaker sends to its internal peers. 
A BGP speaker SHALL calculate the degree of preference for each external
route based on the locally-configured policy, and include the degree of
preference when advertising a route to its internal peers.  The higher
degree of preference MUST be preferred. A BGP speaker uses the degree of
preference learned via LOCAL_PREF in its Decision Process (see
{{phase1}}).

A BGP speaker MUST NOT include this attribute in UPDATE messages it
sends to external peers, except in the case of BGP Confederations
{{?RFC5065}}.  

### ATOMIC_AGGREGATE (Type Code 6) {#atomic}

<!-- xxx Aggregation behavior is currently specified both here and
in "Aggregating Routing Information". Consider restructuring so
that normative aggregation requirements appear in only one place. -->

ATOMIC_AGGREGATE is an attribute whose Optional bit is 0, Transitive bit
is 1, and Partial bit is 0. It is of length 0.

When a BGP speaker aggregates several routes for the purpose of
advertisement to a particular peer, the AS_PATH of the aggregated route
might exclude some of the AS numbers present in the constituent routes.

If an aggregate excludes at least some of the AS numbers present in the
AS_PATH of the routes that are aggregated, the aggregated route, when
advertised to the peer, SHOULD <!-- consider upgrading to MUST -->
include the ATOMIC_AGGREGATE attribute.

A BGP speaker that receives a route with the ATOMIC_AGGREGATE
attribute SHOULD NOT remove the attribute when propagating the route
to other speakers. <!-- same here -->

A BGP speaker that receives a route with the ATOMIC_AGGREGATE
attribute MUST NOT de-aggregate that route. That is, the speaker
MUST NOT create more-specific NLRI (as defined in {{overlap}})
from the route.

A BGP speaker that receives a route with the ATOMIC_AGGREGATE
attribute needs to be aware of the fact that the actual path to
destinations, as specified in the NLRI of the route, while having the
loop-free property, may not be the path specified in the AS_PATH
attribute of the route.

###  AGGREGATOR (Type Code 7) {#aggregator}

AGGREGATOR is an optional transitive attribute of length 8. It contains
the last AS number that formed the aggregate route (encoded as 4
octets), followed by the BGP Identifier of the BGP speaker that formed
the aggregate route (encoded as 4 octets).

Its use is further detailed in {{aggregating}}.  When a BGP speaker adds
the AGGREGATOR attribute, it SHALL contain its own AS number and BGP
Identifier.

(The format of this attribute is different if backward compatibility
procedures are in use; see {{as2byte}} for details.)

# BGP Error Handling {#errorhandling}

This section describes actions to be taken when errors are detected
while processing BGP messages. In states other than Established,
any error is treated as fatal. In Established state, some errors 
are treated as non-fatal; this is discussed in more detail in
{{updatemsgerr}}.

## Fatal Error Handling {#fatalerrors}

When any of the conditions described here are detected, for any Message
Header error, or an error in any message type other than the UPDATE
message, a NOTIFICATION message, with the indicated Error Code, Error
Subcode, and Data fields, is sent, and the BGP connection is closed
(unless it is explicitly stated that no NOTIFICATION message is to be
sent and the BGP connection is not to be closed).  If no Error Subcode
is specified, then a zero MUST be used. For errors affecting the UPDATE
message, see further details in {{updatemsgerr}}.

The phrase "the BGP connection is closed" means the TCP connection has
been closed, the associated Adj-RIB-In has been cleared, and all
resources for that BGP connection have been deallocated. ({{RFC4724}}
and {{RFC8538}}, if used, modify this.)

When the routes learned over the connection are removed from the
Adj-RIB-In, the Decision Process is run as described in {{decision}}.
The resulting changes to the Loc-RIB and Adj-RIBs-Out are then processed
according to the normal Decision Process procedures. 

Unless specified explicitly, the Data field of the NOTIFICATION
message that is sent to indicate an error is empty.

## Message Header Error Handling {#msgheadererr}

All errors detected while processing the Message Header MUST be
indicated by sending the NOTIFICATION message with the Error Code
Message Header Error.  The Error Subcode elaborates on the specific
nature of the error.

The expected value of the Marker field of the message header is all
ones.  If the Marker field of the message header is not as expected,
then a synchronization error has occurred and the Error Subcode MUST
be set to Connection Not Synchronized.

If at least one of the following is true:

- if the Length field of the message header is less than 19 or
  greater than 4,096 (the upper limit is increased by {{RFC8654}}, if
  used), or

- if the Length field of an OPEN message is less than the minimum
  length of the OPEN message, or

- if the Length field of an UPDATE message is less than the
  minimum length of the UPDATE message, or

- if the Length field of a KEEPALIVE message is not equal to 19,
  or

- if the Length field of a NOTIFICATION message is less than the
  minimum length of the NOTIFICATION message,
  <!-- xxx - or, if the Length field of a message specified in another
   document and supported by the BGP speaker is less than its 
   specified minimum length. -->
  <!-- xxx also, does anyone REALLY send a NOTIFICATION in response
   to a NOTIFICATION? How? make that an xref to the
   NOTIFICATION Message Error Handling section -->
   
then the Error Subcode MUST be set to Bad Message Length.  The Data
field MUST contain the erroneous Length field.

If the Type field of the message header is not recognized, then the
Error Subcode MUST be set to Bad Message Type.  The Data field MUST
contain the erroneous Type field.

## OPEN Message Error Handling {#openmsgerr}

All errors detected while processing the OPEN message MUST be
indicated by sending the NOTIFICATION message with the Error Code
OPEN Message Error.  The Error Subcode elaborates on the specific
nature of the error.

If the version number in the Version field of the received OPEN
message is not supported, then the Error Subcode MUST be set to
Unsupported Version Number.  The Data field is a 2-octet unsigned
integer, which indicates the largest, locally-supported version
number less than the version the remote BGP peer bid (as indicated in
the received OPEN message), or if the smallest, locally-supported
version number is greater than the version the remote BGP peer bid,
then the smallest, locally-supported version number.

If the Autonomous System field of the OPEN message is unacceptable, then
the Error Subcode MUST be set to Bad Peer AS.  Autonomous System number
0 is unacceptable. Beyond this requirement, the determination of
acceptable Autonomous System numbers is outside the scope of this
protocol.

If the Hold Time field of the OPEN message is unacceptable, then the
Error Subcode MUST be set to Unacceptable Hold Time.  An
implementation MUST reject Hold Time values of one or two seconds.
An implementation MAY reject any proposed Hold Time.  An
implementation that accepts a Hold Time MUST use the negotiated value
for the Hold Time.

If the BGP Identifier field of the OPEN message is zero, or if it
is the same as the BGP Identifier of the local BGP speaker and the
message is from an internal peer, then the Error Subcode is set to
"Bad BGP Identifier".

If one of the Optional Parameters in the OPEN message is not
recognized, then the Error Subcode MUST be set to Unsupported
Optional Parameter. Note that a peer that does not support the
extended OPEN format defined in this specification ({{openfmt-ext}}) would
send such an error in response to receipt of an OPEN message that uses
the extended format.

If an Optional Parameter with type code 255 is encountered in any
position other than that depicted as "Non-Ext OP Type" in {{ext-open}}
it MUST be treated as an unrecognized Optional Parameter and handled per
the above paragraph.

If one of the Optional Parameters in the OPEN message is recognized,
but is malformed, then the Error Subcode MUST be set to 0
(Unspecific).

### Capabilities Optional Parameter Error Handling {#caperror}

If the BGP speaker is configured to require support for a certain
capability, and determines that its peer doesn't support this
capability, the speaker MAY terminate peering. If it does so, then the
Error Subcode MUST be set to 7 (Required Capability Not Received). The
Data field in the NOTIFICATION message MUST list the set of required
capabilities that were missing.  Each such capability is encoded in the
same way as it would be encoded in the OPEN message.

The decision to send the message and terminate the peering is local to
the speaker.  If terminated, such peering SHOULD NOT be re-established
automatically.

For example, a BGP speaker may need to terminate peering if it
established peering to exchange IPv6 routes and determines that its peer
does not support Multiprotocol Extensions for BGP-4 {{RFC4760}}.
<!-- xxx the xref to 4760 is out of date - it should be an internal
 section ref -->

If the BGP speaker receives from its peer a capability that it does not
itself support or recognize, it MUST ignore that capability.  In
particular, a NOTIFICATION message MUST NOT be generated and the BGP
session MUST NOT be terminated in response to reception of a capability
that is not supported by the local speaker. 

##  UPDATE Message Error Handling {#updatemsgerr}

Because resets of sessions that have reached Established state and
exchanged many routes can be costly to recover from and have far-reaching
impact, other error-handling approaches are used when feasible; these are
detailed below.

An implementation MAY offer a configuration option to disable this more
lenient error-handling and revert to the reset behavior that was
specified in {{RFC4271}}. If such a configuration option is offered, it
MUST be disabled by default (i.e. the behavior specified below must be
enabled by default). Furthermore, if offered, it is suggested that its
scope be limited (for example, to a given AFI/SAFI or a given session)
by default.

### Error-Handling Approaches {#errapproaches}

In this document, we refer to three different approaches to handle path
attribute errors.  They are as follows (listed in order, from the one with
the "strongest" action to the one with the "weakest" action). Actions
other than "session reset" apply only to errors found in an UPDATE
message.

- Session reset: A fatal error. A NOTIFICATION is sent and the session
terminated, as described in {{fatalerrors}}.

- Treat-as-withdraw: In this approach, the UPDATE message containing the
path attribute in question MUST be treated as though all contained
routes had been withdrawn just as if they had been explicitly withdrawn
({{mpunreach}}, {{nlrilegacyupdate}}), thus causing them to be
removed from the Adj-RIB-In according to the procedures of
{{updatemsg}}. For this approach to be used, the NLRI need to be
successfully parsed; this is discussed in more detail in {{nlrisyntax}}.

- Attribute discard: In this approach, the malformed path attribute MUST
be discarded and the UPDATE message continues to be processed. This
approach MUST NOT be used except in the case of an attribute that has no
effect on route selection or installation.

When multiple attribute errors exist in an UPDATE message, the approach
with the strongest action MUST be used.

### Path Attribute Length Fields

There are two error cases in which the Total Attribute Length value can
conflict with the enclosed path attributes, which themselves carry
length values:

- In the first case, the length of the last encountered path attribute
would cause the Total Attribute Length to be exceeded when parsing the
enclosed path attributes.

- In the second case, fewer than three octets remain (or fewer than four
octets, if the Attribute Flags field has the Extended Length bit set)
when beginning to parse the attribute.  That is, this case exists if
there remains unconsumed data in the path attributes but yet
insufficient data to encode a single minimum- sized path attribute.

In either of these cases, an error condition exists and the 
"treat-as-withdraw" approach MUST be used (unless some other, more
severe error is encountered dictating a stronger approach), and the
Total Attribute Length MUST be relied upon to enable the beginning of
the NLRI field to be located.

For all path attributes other than those specified as having an
attribute length that may be zero, it SHALL be considered a syntax error <!-- xxx is this needed? as clear as possible? -->
for the attribute to have a length of zero.  Of the path attributes
considered in this specification, only AS_PATH and ATOMIC_AGGREGATE can
validly have an attribute length of zero.

### Parsing of Network Layer Reachability Information (NLRI) Fields {#nlrisyntax}

#### Locating NLRI {#nlrisyntax_locating}

Determination of the NLRI carried in an UPDATE message containing a
malformed attribute relies on properties specified elsewhere in this
document:

- If present, the MP_REACH_NLRI or MP_UNREACH_NLRI attribute is encoded
as the first path attribute in the UPDATE message. (See {{mpreach}} and
{{mpunreach}}.)
 
- An UPDATE message does not simultaneously carry more than one of the
following: a non-empty Withdrawn Routes field, a non-empty Network Layer
Reachability Information field, an MP_REACH_NLRI attribute, or an
MP_UNREACH_NLRI attribute. (See {{mpreach}}, {{mpunreach}}, and
{{nlrilegacy}}.)
 
If the legacy IPv4 encoding is used, the NLRI field for the IPv4
unicast address family is carried immediately following all the
attributes in an UPDATE message.  When such an UPDATE message is
received, the location of the NLRI field can be determined using the
Message Length, Withdrawn Route Length, and Total Attribute Length (when
they are consistent) carried in the message instead of relying on the
length of individual attributes in the message.

(See also {{robustness}}.)

#### Missing NLRI {#nlrisyntax_missing}

{{eor}} specifies an End-of-RIB message (EoR) that can be encoded as an
UPDATE message that contains only an MP_UNREACH_NLRI attribute that
encodes no NLRI (it can also be a completely empty UPDATE message in the
case of the legacy IPv4 encoding).  In all other well-specified cases,
an UPDATE message either carries only withdrawn routes or it advertises
reachable routes.

Thus, if an UPDATE message is encountered that does contain path
attributes other than MP_UNREACH_NLRI and doesn't encode any reachable
NLRI, we cannot be confident that the NLRI have been successfully
parsed. For this reason, if any path attribute errors are encountered in
such an UPDATE message and if any encountered error specifies an
error-handling approach other than "attribute discard", then the
"session reset" approach MUST be used.

#### Syntactic Correctness of NLRI Fields {#nlrisyntax_correctness}

The NLRI field or Withdrawn Routes field of the legacy encoding SHALL be
considered "syntactically incorrect" if either of the following is true:

- The length of any of the included NLRI is greater than 32.

- When parsing NLRI contained in the field, the length of the last NLRI
found exceeds the amount of unconsumed data remaining in the field.

Similarly, an MP_REACH_NLRI or MP_UNREACH_NLRI attribute 
SHALL be considered to be incorrect if any of the following are true:

- The length of any of the included NLRI is inconsistent with the given
AFI/SAFI (for example, if an IPv4 NLRI has a length greater than 32 or
an IPv6 NLRI has a length greater than 128).

- When parsing NLRI contained in the attribute, the length of the last
NLRI found exceeds the amount of unconsumed data remaining in the
attribute.

- The attribute flags of the MP_REACH_NLRI or MP_UNREACH_NLRI
attribute are inconsistent with those specified in {{mpreach}}
and {{mpunreach}}.

- The length of the MP_UNREACH_NLRI attribute is less than 3, or the
length of the MP_REACH_NLRI attribute is less than 5.

#### Typed NLRI {#typednlri}

Certain AFI/SAFI, for example, MCAST-VPN {{RFC6514}}, MCAST-VPLS
{{RFC7117}}, EVPN {{RFC7432}}, and CAR {{RFC9871}} have NLRI that are
typed. Since supported NLRI type values are not expressed in the
Multiprotocol Extensions Capability ({{mpbgpcap}}), it is possible for a
BGP speaker to advertise support for a given AFI/SAFI while still not
supporting a particular NLRI type defined within that AFI/SAFI.

A BGP speaker advertising support for an AFI/SAFI that defines typed
NLRI MUST handle routes with unrecognized NLRI types within that
AFI/SAFI by discarding those routes, unless the relevant specification
for that AFI/SAFI specifies otherwise.

Related considerations can be found in {{othernlri}}.

### Rules for Processing UPDATE Messages

An error for which a session reset is specified MUST be indicated by
sending the NOTIFICATION message with the Error Code UPDATE Message
Error.  The error subcode elaborates on the specific nature of the
error.

Error checking of an UPDATE message begins by examining the path
attributes.  If the Withdrawn Routes Length or Total Attribute Length is
too large (i.e., if Withdrawn Routes Length + Total Attribute Length +
23 exceeds the message Length), the "session reset" approach is used.
The Error Subcode MUST be set to Malformed Attribute List.

If the value of either the Optional or Transitive bits in the Attribute
Flags conflicts with their specified values, then the attribute MUST be
treated as malformed and the "treat-as-withdraw" approach used, unless
the specification for the attribute mandates different handling for
incorrect Attribute Flags.
<!-- xxx this is a sudden transition - we were talking about the
 header, now we're talking about the attributes -->

If any attribute is received with its Optional bit clear, but is not
recognized, the "treat-as-withdraw" approach MUST be used.

Type-specific error handling procedures for attributes specified in this
document are given in {{paerrs}}. If an optional attribute is
recognized, then the error handling specified for that attribute must be
performed.

If the MP_REACH_NLRI attribute or the MP_UNREACH_NLRI ({{mpreach}},
{{mpunreach}}) attribute appears more than once in the UPDATE message,
then a NOTIFICATION message MUST be sent with the Error Subcode
"Malformed Attribute List".  If any other attribute (whether recognized
or unrecognized) appears more than once in an UPDATE message, then all
the occurrences of the attribute other than the first one SHALL be
discarded and the UPDATE message will continue to be processed.

Any NLRI carried in the UPDATE message is checked for syntactic correctness
per {{nlrisyntax}}.  If syntactic incorrectness is found, then a
NOTIFICATION message MUST be sent with the Error Subcode Invalid Network
Field. 

If an advertised NLRI is semantically incorrect (e.g., an unexpected
multicast IP address), an error SHOULD be logged locally, and the NLRI
SHOULD be ignored.

An UPDATE message that contains correct path attributes, but no NLRI,
SHALL be treated as a valid UPDATE message.

### Error-Handling Procedures for Path Attributes {#paerrs}

The following subsections elaborate on the conditions for error-checking
various path attributes and specify what approach(es) should be used to
handle malformations.  It is possible that implementations may apply
other error checks not contemplated here. If so, the error handling
approach given here should generally be applied.

#### MP_REACH_NLRI Error Handling

If the Length of Next Hop Network Address field of the MP_REACH_NLRI
attribute is inconsistent with that which was expected, the attribute is
considered malformed. Since the Next Hop field precedes the NLRI field
in the attribute, it will not be possible to reliably locate the NLRI;
thus, the "session reset" approach MUST be used.

"That which was expected", while somewhat vague, is intended to
encompass the Next Hop field encoding specified for the AFI/SAFI and is
potentially modified by any extensions in use. For example, if
{{RFC8950}} is in use with AFI/SAFI 1/1, then the Next Hop field would
have to have a length of 4, 16, or 32.

{{nlrisyntax_locating}} and {{nlrisyntax_correctness}} provide further
discussion of the handling of this attribute. 

#### MP_UNREACH_NLRI Error Handling

{{nlrisyntax_locating}} and {{nlrisyntax_correctness}} discuss the
handling of this attribute.

#### ORIGIN Error Handling
<!-- RFCEd: I wanted to just call this subsection "ORIGIN", similarly for
 the other subsections. But that appeared to give the tooling 
 fits; apparently it doesn't like duplicate section titles? It's OK
 to leave it as it is now, but it would be nicer (IMO) if there were
 a way to revert to the terser title. It's contextualized by the 
 parent section, after all. -->

The attribute is considered malformed if its length is not 1 or if it
has an undefined value.

An UPDATE message with a malformed ORIGIN attribute, or with a missing
ORIGIN attribute, SHALL be handled using the approach of
"treat-as-withdraw".

#### AS_PATH Error Handling

An AS_PATH is considered malformed if an unrecognized segment type is
encountered or if it contains a malformed segment.  A segment is
considered malformed if any of the following are true:

- There is an overrun where the Path Segment Length field of the last
segment encountered would cause the Attribute Length to be exceeded.

- There is an underrun where after the last successfully parsed segment
there is only a single octet remaining (that is, there is not enough
unconsumed data to provide even an empty segment header).

- It has a Path Segment Length field of zero.

An UPDATE message with a malformed AS_PATH attribute, or with a missing
AS_PATH attribute, SHALL be handled using the approach of 
"treat-as-withdraw". <!-- but bgpsec changes this -->

The following are semantic, rather than syntactic, errors. The
"treat-as-withdraw" approach MUST be used for them except in the
exception cases noted:

- The AS_PATH contains AS 0 in any position.

- The AS_PATH contains an AS_SET, unless acceptance of AS_SETs has
  been enabled by local configuration.

- The UPDATE message is received from an external peer, and the
  leftmost AS in the AS_PATH attribute is not equal to the autonomous
  system number of the peer that sent the message. This check MAY be
  disabled by configuration. If this check is performed and fails, the
  strategy of "session reset" MAY be used. ({{RFC7947}}, if used, 
  provides a use case for disabling this check.)

#### MULTI_EXIT_DISC (MED) Error Handling

The attribute is considered malformed if its length is not 4.

An UPDATE message with a malformed MULTI_EXIT_DISC attribute SHALL be
handled using the approach of "treat-as-withdraw".

#### LOCAL_PREF Error Handling

If the attribute is received from an external neighbor, it SHALL be
discarded using the approach of "attribute discard". ({{RFC5065}}, if
used, modifies this.)

If the attribute is received from an internal neighbor, it SHALL be
considered malformed if its length is not equal to 4.  If malformed, the
UPDATE message SHALL be handled using the approach of "treat-as-
withdraw".

#### ATOMIC_AGGREGATE Error Handling

The attribute SHALL be considered malformed if its length is not 0.

An UPDATE message with a malformed ATOMIC_AGGREGATE attribute SHALL be
handled using the approach of "attribute discard".

#### AGGREGATOR Error Handling

The AGGREGATOR attribute SHALL be considered malformed if any of the
following applies:

- Its length is not 6 (when the 4-octet AS Number Capability has not
been exchanged with the peer).

- Its length is not 8 (when the 4-octet AS Number Capability has been
exchanged with the peer).
<!-- xxx should the above two be written in terms of backward compat
 procedures instead? -->
 
- The AS number it conveys is equal to 0.

An UPDATE message with a malformed AGGREGATOR attribute SHALL be handled
using the approach of "attribute discard".

## NOTIFICATION Message Error Handling

If a peer sends a NOTIFICATION message, and the receiver of the
message detects an error in that message, the receiver cannot use a
NOTIFICATION message to report this error back to the peer.  Any such
error (e.g., an unrecognized Error Code or Error Subcode) SHOULD be
noticed, logged locally, and brought to the attention of the
administration of the peer.  The means to do this, however, lies
outside the scope of this document.

##  Hold Timer Expired Error Handling {#holdtimerexperr}

If a system does not receive at least one BGP message within the period
specified in the Hold Time field of the OPEN message, then the
NOTIFICATION message with the Hold Timer Expired Error Code is sent and
the BGP connection is closed.
<!-- xxx it's not exactly "within the period specified in the OPEN",
 though, is it? It's the negotiated period, which is min(both OPENs) -->

## Send Hold Timer Expired Error Handling {#sendholdtimerexperr}

If the SendHoldTimer ({{timers}}) expires, then a NOTIFICATION message
with the "Send Hold Timer Expired" Error Code MAY be sent and the BGP
connection MUST be closed. Additionally, an error MUST be logged in the
local system, indicating the "Send Hold Timer Expired" Error Code.

The subcode for NOTIFICATION message "Send Hold Timer Expired" is set
to 0 and is not used; no additional data is to be appended to the end
of a "Send Hold Timer Expired" NOTIFICATION message.

## Finite State Machine Error Handling {#fsmerr}

<!-- need a variable for AS_SET support -->

If a BGP speaker receives an unexpected message (e.g., 
KEEPALIVE/UPDATE/ROUTE-REFRESH message) on a session in OpenSent state,
it MUST send to the neighbor a NOTIFICATION message with the Error Code
Finite State Machine Error and the Error Subcode "Receive Unexpected
Message in OpenSent State".  The Data field is a 1-octet, unsigned
integer that indicates the type of the unexpected message.

If a BGP speaker receives an unexpected message (e.g., 
OPEN/UPDATE/ROUTE-REFRESH message) on a session in OpenConfirm state, it
MUST send a NOTIFICATION message with the Error Code Finite State
Machine Error and the Error Subcode "Receive Unexpected Message in
OpenConfirm State" to the neighbor.  The Data field is a 1-octet,
unsigned integer that indicates the type of the unexpected message.

If a BGP speaker receives an unexpected message (e.g., OPEN message)
on a session in Established State, it MUST send to the neighbor a
NOTIFICATION message with the Error Code Finite State Machine Error
and the Error Subcode "Receive Unexpected Message in Established
State".  The Data field is a 1-octet, unsigned integer that indicates
the type of the unexpected message.

Any other error detected by the BGP Finite State Machine (e.g., receipt of
an unexpected event) is indicated by sending the NOTIFICATION message
with the Error Code Finite State Machine Error and the Error Subcode 
"Unspecified Error". 

## Cease {#ceaseerr}

### Sending a Cease

In the absence of any of the conditions that are indicated in this
section, a BGP peer MAY choose, at any given time, to close its BGP
connection by sending the NOTIFICATION message with the Error Code Cease
and no subcode.  However, if a condition indicated by this section does
exist, the relevant subcode SHOULD be used.

A BGP speaker MAY support the ability to impose a locally-configured
upper bound on the number of NLRI the speaker is willing to accept from
a neighbor.  When the upper bound is reached, the speaker, under control
of local configuration, either (a) rejects routes whose NLRI are not
already present in the Adj-RIB-In associated with the neighbor (while
maintaining the BGP connection with the neighbor), or (b) terminates the
BGP connection with the neighbor. If the BGP speaker decides to
terminate its BGP connection with a neighbor because the number of NLRI
received from the neighbor exceeds the locally-configured upper bound,
then the speaker MUST send the neighbor a NOTIFICATION message with the
Error Code Cease and the Error Subcode "Maximum Number of Prefixes
Reached".  The speaker MAY log this locally.  The message MAY include
the AFI/SAFI and the upper bound in the "Data" field, as shown in
{{maxprefix}}, where the meaning and use of the <AFI, SAFI> tuple is the
same as defined elsewhere in this document.

~~~~ aasvg
    +-------------------------------+
    | AFI (2 octets)                |
    +-------------------------------+
    | SAFI (1 octet)                |
    +-------------------------------+
    | Prefix upper bound (4 octets) |
    +-------------------------------+
~~~~
{: #maxprefix}

If a BGP speaker decides to administratively shut down its peering with
a neighbor, then the speaker SHOULD send a NOTIFICATION message with the
Error Code Cease and the Error Subcode "Administrative Shutdown". If used,
{{RFC9003}} specifies additional information in the Data field.

If a BGP speaker decides to de-configure a peer, then the speaker SHOULD
send a NOTIFICATION message with the Error Code Cease and the Error
Subcode "Peer De-configured".

If a BGP speaker decides to administratively reset the peering with a
neighbor, then the speaker SHOULD send a NOTIFICATION message with the
Error Code Cease and the Error Subcode "Administrative Reset". If used,
{{RFC9003}} specifies additional information in the Data field.

If a BGP speaker decides to disallow a BGP connection (e.g., the peer is
not configured locally) after the speaker accepts a transport protocol
connection, then the BGP speaker SHOULD send a NOTIFICATION message with
the Error Code Cease and the Error Subcode "Connection Rejected".

If a BGP speaker decides to administratively reset the peering with a
neighbor due to a configuration change other than the ones described
above, then the speaker SHOULD send a NOTIFICATION message with the
Error Code Cease and the Error Subcode "Other Configuration Change".

If a BGP speaker decides to send a NOTIFICATION message with the Error
Code Cease as a result of the collision resolution procedure (as
described in {{collision}}), then the subcode SHOULD be set to
"Connection Collision Resolution".

If a BGP speaker runs out of resources (e.g., memory) and decides to
reset a session, then the speaker MAY send a NOTIFICATION message with
the Error Code Cease and the Error Subcode "Out of Resources".

### Receiving a Cease

It is RECOMMENDED that a BGP speaker behave as though the
DampPeerOscillations attribute ({{fsm}}) were true for this peer when
re-trying a BGP connection after the speaker receives a Cease
NOTIFICATION message with a subcode of "Administrative Shutdown",
"Peer De-configured", "Connection Rejected", or "Out of Resources".
An implementation SHOULD impose an upper bound on the number of
consecutive automatic retries.  Once this bound is reached, the
implementation would stop re-trying any BGP connections until some
administrative intervention, i.e., set the AllowAutomaticStart
attribute ({{fsm}}) to FALSE.
<!-- xxx this para is generally awkwardly phrased; also, I question 
 if the i.e. should be e.g. -->

## BGP Connection Collision Detection {#collision}

If a pair of BGP speakers try to establish a BGP connection with each
other simultaneously, then two parallel connections will be formed.
If the source IP address used by one of these connections is the same
as the destination IP address used by the other, and the destination
IP address used by the first connection is the same as the source IP
address used by the other, a connection collision has occurred.  In the
event of connection collision, one of the connections MUST be closed.

Based on the value of the BGP Identifier, a convention is established
for detecting which BGP connection is to be preserved when a
collision occurs.  The convention is to compare the BGP Identifiers
of the peers involved in the collision and to retain only the
connection initiated by the BGP speaker with the higher-valued BGP
Identifier.

Upon receipt of an OPEN message, the local system MUST examine all of
its connections that are in the OpenConfirm state.  A BGP speaker MAY
also examine connections in an OpenSent state if it knows the BGP
Identifier of the peer by means outside of the protocol.  If, among
these connections, there is a connection to a remote BGP speaker
whose BGP Identifier equals the one in the OPEN message, and this
connection collides with the connection over which the OPEN message
is received, then the local system performs the following collision
resolution procedure:

1. The BGP Identifier of the local system is compared to the BGP
   Identifier of the remote system (as specified in the OPEN
   message).  Comparing BGP Identifiers is done by converting them
   to host byte order and treating them as 4-octet unsigned
   integers.

2. If the value of the local BGP Identifier is less than the
   remote one, the local system closes the BGP connection that
   already exists (the one that is already in the OpenConfirm
   state), and accepts the BGP connection initiated by the remote
   system.
   
3. In the case of an external BGP connection, if the BGP Identifiers 
   of the peers involved in the connection collision are identical, 
   then the connection initiated by the BGP speaker with the larger 
   AS number is preserved. (If {{RFC5065}} is in use, a session 
   between one member autonomous system and another member autonomous
   system is not considered "external" for this purpose.)

4. Otherwise, the local system closes the newly created BGP
   connection (the one associated with the newly received OPEN
   message), and continues to use the existing one (the one that
   is already in the OpenConfirm state).

Unless allowed via configuration, a connection collision with an
existing BGP connection that is in the Established state causes
closing of the newly created connection. ({{RFC4724}}, if used,
modifies this.)

Note that a connection collision cannot be detected with connections
that are in Idle, Connect, or Active states.

Closing the BGP connection (that results from the collision
resolution procedure) is accomplished by sending the NOTIFICATION
message with the Error Code Cease.

# BGP Version Negotiation

BGP speakers MAY negotiate the version of the protocol by making
multiple attempts at opening a BGP connection, starting with the
highest version number each BGP speaker supports.  If an open attempt
fails with an Error Code, OPEN Message Error, and an Error Subcode,
Unsupported Version Number, then the BGP speaker has available the
version number it tried, the version number its peer tried, the
version number passed by its peer in the NOTIFICATION message, and
the version numbers it supports.  If the two peers do support one or
more common versions, then this will allow them to rapidly determine
the highest common version.  In order to support BGP version
negotiation, future versions of BGP MUST retain the format of the
OPEN and NOTIFICATION messages.

# BGP Finite State Machine (FSM) {#fsm}

The data structures and FSM described in this document are conceptual
and do not have to be implemented precisely as described here, as
long as the implementations support the described functionality and
they exhibit the same externally visible behavior.

This section specifies the BGP operation in terms of a Finite State
Machine (FSM).  The section falls into two parts:

1. Description of Events for the State machine ({{fsmevents}})
2. Description of the FSM ({{fsmdescr}})

Session attributes required (mandatory) for each connection are:

1. State
2. ConnectRetryCounter
3. ConnectRetryTimer
4. ConnectRetryTime
5. HoldTimer
6. HoldTime
7. KeepaliveTimer
8. KeepaliveTime

The state session attribute indicates the current state of the BGP
FSM.  The ConnectRetryCounter indicates the number of times a BGP
peer has tried to establish a peer session.

The mandatory session attributes related to timers are described in {{timers}}.
Each timer has a "timer" and a "time" (the initial value).

The optional Session attributes are listed below.  These optional session attributes may be supported, either per connection or per local system:

 1. AcceptConnectionsUnconfiguredPeers
 2. AllowAutomaticStart
 3. AllowAutomaticStop
 4. CollisionDetectEstablishedState
 5. DampPeerOscillations
 6. DelayOpen
 7. DelayOpenTime
 8. DelayOpenTimer
 9. IdleHoldTime
10. IdleHoldTimer
11. PassiveTcpEstablishment
12. SendNOTIFICATIONwithoutOPEN
13. TrackTcpState
14. SendHoldTimer
15. SendHoldTime

The optional session attributes support different features of the BGP functionality that have implications for the BGP FSM state transitions.  Two groups of the session attributes which relate to timers are:

   > group 1: DelayOpen, DelayOpenTime, DelayOpenTimer

   > group 2: DampPeerOscillations, IdleHoldTime, IdleHoldTimer

The first parameter (DelayOpen, DampPeerOscillations) is an optional
session attribute that indicates that the Timer function is active.  The
"Time" value specifies the initial value for the "Timer"
(DelayOpenTime, IdleHoldTime).  The "Timer" specifies the actual
timer.

Please refer to {{optionalevents}} for an explanation of the interaction
between these optional session attributes and the events signaled to the
state machine.  {{optsessattrs}} also provides a short overview of the
different types of optional session attributes (flags or timers).

Several optional extensions modify portions of the FSM behavior;
notably, Graceful Restart ({{RFC4724}}, {{RFC8538}}).

## Events for the BGP FSM {#fsmevents}

###  Optional Events Linked to Optional Session Attributes {#optionalevents}

The Inputs to the BGP FSM are events.  Events can either be mandatory
or optional.  Some optional events are linked to optional session
attributes.  Optional session attributes enable several groups of FSM
functionality.

The linkage between FSM functionality, events, and the optional
session attributes are described below.

#### Group 1: Automatic Administrative Events (Start/Stop)

Optional Session Attributes: 
   : AllowAutomaticStart,
     AllowAutomaticStop,
     DampPeerOscillations,
     IdleHoldTime, IdleHoldTimer

Option 1:    AllowAutomaticStart

Description: 
   : A BGP peer connection can be started and stopped
   by administrative control.  This administrative
   control can either be manual, based on operator
   intervention, or under the control of logic that
   is specific to a BGP implementation.  The term
   "automatic" refers to a start being issued to the
   BGP peer connection FSM when such logic determines
   that the BGP peer connection should be restarted.
   The AllowAutomaticStart session attribute specifies that
   this BGP connection supports automatic starting of
   the BGP connection.

   : If the BGP implementation supports
   AllowAutomaticStart, the peer may be repeatedly
   restarted.  Three other options control the rate
   at which the automatic restart occurs:
   DampPeerOscillations, IdleHoldTime, and the
   IdleHoldTimer.

   : The DampPeerOscillations option specifies that the
   implementation engages additional logic to damp
   the oscillations of BGP peers in the face of
   sequences of automatic start and automatic stop.
   IdleHoldTime specifies the length of time the BGP
   peer is held in the Idle state prior to allowing
   the next automatic restart.  The IdleHoldTimer is
   the timer that holds the peer in Idle state.

   : An example of DampPeerOscillations logic is an
   increase of the IdleHoldTime value if a BGP peer
   oscillates connectivity (connected/disconnected)
   repeatedly within a time period.  To engage this
   logic, a peer could connect and disconnect 10
   times within 5 minutes.  The IdleHoldTime value
   would be reset from 0 to 120 seconds.

Values:      TRUE or FALSE

Option 2:    AllowAutomaticStop

Description: 
   : This BGP peer session optional session attribute indicates
    that the BGP connection allows "automatic"
    stopping of the BGP connection.  An "automatic"
    stop is defined as a stop under the control of
    implementation-specific logic.  The
    implementation-specific logic is outside the scope
    of this specification.

Values:      TRUE or FALSE

Option 3:    DampPeerOscillations

Description: 
   : The DampPeerOscillations optional session
    attribute indicates that the BGP connection is
    using logic that damps BGP peer oscillations in
    the Idle State.

Value:       TRUE or FALSE

Option 4:    IdleHoldTime

Description: 
   : The IdleHoldTime is the value that is set in the
     IdleHoldTimer.

Values:      Time in seconds

Option 5:    IdleHoldTimer

Description: 
   : The IdleHoldTimer aids in controlling BGP peer
     oscillation.  The IdleHoldTimer is used to keep
     the BGP peer in Idle for a particular duration.
     The IdleHoldTimer_Expires event is described in
     {{timerevents}}.

Values:      Time in seconds

#### Group 2: Unconfigured Peers

Optional Session Attributes: 
   : AcceptConnectionsUnconfiguredPeers

Option 1:    AcceptConnectionsUnconfiguredPeers

Description: 
   : The BGP FSM optionally allows the acceptance of
     BGP peer connections from neighbors that are not
     pre-configured.  The
     "AcceptConnectionsUnconfiguredPeers" optional
     session attribute allows the FSM to support the
     state transitions that allow the implementation to
     accept or reject these unconfigured peers.

   : The AcceptConnectionsUnconfiguredPeers has
     security implications.  Please refer to the BGP
     Vulnerabilities document {{?RFC4272}} for details.

Value:       True or False

#### Group 3: TCP processing

Optional Session Attributes: 
   : PassiveTcpEstablishment, TrackTcpState

Option 1:    PassiveTcpEstablishment

Description: 
   : This option indicates that the BGP FSM will
     passively wait for the remote BGP peer to
     establish the BGP TCP connection.

value:       TRUE or FALSE

Option 2:    TrackTcpState

Description: 
   : The BGP FSM normally tracks the end result of a
   TCP connection attempt rather than individual TCP
   messages.  Optionally, the BGP FSM can support
   additional interaction with the TCP connection
   negotiation.  The interaction with the TCP events
   may increase the amount of logging the BGP peer
   connection requires and the number of BGP FSM
   changes.

Value:       TRUE or FALSE

#### Group 4:  BGP Message Processing

Optional Session Attributes: 
  : DelayOpen, DelayOpenTime,
   DelayOpenTimer,
   SendNOTIFICATIONwithoutOPEN,
   CollisionDetectEstablishedState

Option 1:     DelayOpen

Description: 
   : The DelayOpen optional session attribute allows
  implementations to be configured to delay sending
  an OPEN message for a specific time period
  (DelayOpenTime).  The delay allows the remote BGP
  Peer time to send the first OPEN message.

Value:       TRUE or FALSE

Option 2:    DelayOpenTime

Description: 
   : The DelayOpenTime is the initial value set in the DelayOpenTimer.

Value:       Time in seconds

Option 3:    DelayOpenTimer

Description: 
   : The DelayOpenTimer optional session attribute is
   used to delay the sending of an OPEN message on a
   connection.  The DelayOpenTimer_Expires event
   (Event 12) is described in {{timerevents}}.

Value:       Time in seconds

Option 4:    SendNOTIFICATIONwithoutOPEN

Description: 
   : The SendNOTIFICATIONwithoutOPEN allows a peer to
   send a NOTIFICATION without first sending an OPEN
   message.  Without this optional session attribute,
   the BGP connection assumes that an OPEN message
   must be sent by a peer prior to the peer sending a
   NOTIFICATION message.

Value:       True or False

Option 5:    CollisionDetectEstablishedState

Description: 
   : Normally, a Detect Collision (see {{collision}})
   will be ignored in the Established state.  This
   optional session attribute indicates that this BGP
   connection processes collisions in the Established
   state.

Value:       True or False

Note: The optional session attributes clarify the BGP FSM
description for existing features of BGP implementations.
The optional session attributes may be pre-defined for an
implementation and not readable via management interfaces
for existing correct implementations.  
<!-- xxx I removed the sentence that mentioned "as newer
 BGP MIBs" etc to close Issue #190. It's not clear to me
 that the rest of the note has much currency either, but
 we can address this when we do the FSM scrub. -->

### Administrative Events

An administrative event is an event in which the operator interface
and BGP Policy engine signal the BGP-finite state machine to start or
stop the BGP state machine.  The basic start and stop indications are
augmented by optional session attributes that signal a certain
type of start or stop mechanism to the BGP FSM.  An example of this
combination is Event 5, AutomaticStart_with_PassiveTcpEstablishment.
With this event, the BGP implementation signals to the BGP FSM that
the implementation is using an Automatic Start with the option to use
a Passive TCP Establishment.  The Passive TCP establishment signals
that this BGP FSM will wait for the remote side to start the TCP
establishment.

Note that only Event 1 (ManualStart) and Event 2 (ManualStop) are
mandatory administrative events.  All other administrative events are
optional (Events 3-8).  Each event below has a name, definition, status
(mandatory or optional), and an "Optional Session Attribute Status"
field that lists the optional session attributes required to be set for
that event to occur.  When generating Event 1 through Event 8 for the
BGP FSM, an implementation MUST verify the conditions listed in that
event's Optional Session Attribute Status field before generating the
event.  If any of these conditions are not satisfied, then the local
system should log an FSM error.

The settings of optional session attributes may be implicit in some
implementations, and therefore may not be set explicitly by an
external operator action.  {{fsmimpldep}} describes these implicit
settings of the optional session attributes.  The administrative
states described below may also be implicit in some implementations
and not directly configurable by an external operator.

#### Event 1: ManualStart

Definition: 
   : Local system administrator manually starts the peer
   connection.

Status:     Mandatory

Optional Session Attribute Status:     
   : The PassiveTcpEstablishment session attribute SHOULD be set to FALSE.

#### Event 2: ManualStop

Definition: 
  : Local system administrator manually stops the peer connection.

Status:     Mandatory

Optional Session Attribute Status:     
  : No interaction with any optional session attributes.

#### Event 3: AutomaticStart

Definition: 
  : Local system automatically starts the BGP connection.

Status:     Optional, depending on local system

Optional Session Attribute Status:     
  : 1. The AllowAutomaticStart session attribute SHOULD be set to TRUE if this event occurs.
    2. If the PassiveTcpEstablishment optional session attribute is supported, it SHOULD be set to FALSE.
    3. If the DampPeerOscillations is supported, it SHOULD be set to FALSE when this event occurs.

#### Event 4: ManualStart_with_PassiveTcpEstablishment

Definition: 
   : Local system administrator manually starts the peer
    connection, but has PassiveTcpEstablishment
    enabled.  The PassiveTcpEstablishment optional session 
    attribute indicates that the peer will listen prior
    to establishing the connection.

Status:     Optional, depending on local system

Optional Session Attribute Status:     
 : 1. The PassiveTcpEstablishment session attribute SHOULD be
      set to TRUE if this event occurs.
   2. The DampPeerOscillations session attribute SHOULD be set
      to FALSE when this event occurs.

#### Event 5: AutomaticStart_with_PassiveTcpEstablishment

Definition: 
   : Local system automatically starts the BGP
    connection with the PassiveTcpEstablishment
    enabled.  The PassiveTcpEstablishment optional session
    attribute indicates that the peer will listen prior
    to establishing a connection.

Status:     Optional, depending on local system

Optional Session Attribute Status:     
   : 1. The AllowAutomaticStart session attribute SHOULD be set
      to TRUE.
     2. The PassiveTcpEstablishment session attribute SHOULD be
      set to TRUE.
     3. If the DampPeerOscillations session attribute is
      supported, the DampPeerOscillations SHOULD be
      set to FALSE.

#### Event 6: AutomaticStart_with_DampPeerOscillations

Definition: 
   : Local system automatically starts the BGP peer
    connection with peer oscillation damping enabled.
    The exact method of damping persistent peer
    oscillations is determined by the implementation
    and is outside the scope of this document.

Status:     Optional, depending on local system.

Optional Session Attribute Status:
   : 1. The AllowAutomaticStart session attribute SHOULD be set
      to TRUE.
     2. The DampPeerOscillations session attribute SHOULD be set
      to TRUE.
     3. The PassiveTcpEstablishment session attribute SHOULD be
      set to FALSE.

#### Event 7: AutomaticStart_with_DampPeerOscillations_and_PassiveTcpEstablishment

Definition: 
   : Local system automatically starts the BGP peer
    connection with peer oscillation damping enabled
    and PassiveTcpEstablishment enabled.  The exact
    method of damping persistent peer oscillations is
    determined by the implementation and is outside the
    scope of this document.

Status:     Optional, depending on local system

Optional Session Attributes Status:
   : 1. The AllowAutomaticStart session attribute SHOULD be set
      to TRUE.
     2. The DampPeerOscillations session attribute SHOULD be set
      to TRUE.
     3. The PassiveTcpEstablishment session attribute SHOULD be
      set to TRUE.

#### Event 8: AutomaticStop

Definition: 
   : Local system automatically stops the BGP connection.

   : An example of an automatic stop event is exceeding
    the number of prefixes for a given peer and the
    local system automatically disconnecting the peer.

Status:     Optional, depending on local system

Optional Session Attribute Status:
   : 1. The AllowAutomaticStop session attribute SHOULD be TRUE.

### Timer Events {#timerevents}

#### Event 9: ConnectRetryTimer_Expires

Definition: 
   : An event generated when the ConnectRetryTimer expires.

Status:     Mandatory

#### Event 10: HoldTimer_Expires

Definition: 
   : An event generated when the HoldTimer expires.

Status:     Mandatory

#### Event 11: KeepaliveTimer_Expires

Definition: 
   : An event generated when the KeepaliveTimer expires.

Status:     Mandatory

#### Event 12: DelayOpenTimer_Expires

Definition: 
   : An event generated when the DelayOpenTimer expires.

Status:     Optional

Optional Session Attribute Status:
 : If this event occurs,
 : 1. DelayOpen session attribute SHOULD be set to TRUE,
   2. DelayOpenTime session attribute SHOULD be supported,
   3. DelayOpenTimer SHOULD be supported.

#### Event 13: IdleHoldTimer_Expires

Definition: 
   : An event generated when the IdleHoldTimer expires,
    indicating that the BGP connection has completed
    waiting for the back-off period to prevent BGP peer
    oscillation.

   : The IdleHoldTimer is only used when the persistent
    peer oscillation damping function is enabled by
    setting the DampPeerOscillations optional session attribute
    to TRUE.

   : Implementations not implementing the persistent
    peer oscillation damping function may not have the
    IdleHoldTimer.

Status:     Optional

Optional Session Attribute Status:
   : If this event occurs:
   : 1. DampPeerOscillations session attribute SHOULD be set to
       TRUE.
     2. IdleHoldTimer SHOULD have just expired.

###  TCP Connection-Based Events

#### Event 14: TcpConnection_Valid

Definition: 
   : Event indicating the local system reception of a
    TCP connection request with a valid source IP
    address, TCP port, destination IP address, and TCP
    Port.  The definition of invalid source and invalid
    destination IP address is determined by the
    implementation.

   : BGP's destination port SHOULD be port 179, as
    defined by IANA.

   : TCP connection request is denoted by the local
    system receiving a TCP SYN.

Status:     Optional

Optional Session Attribute Status:
   : 1. The TrackTcpState session attribute SHOULD be set to
       TRUE if this event occurs.

#### Event 15: Tcp_CR_Invalid

Definition: 
   : Event indicating the local system reception of a
    TCP connection request with either an invalid
    source address or port number, or an invalid
    destination address or port number.

   : BGP destination port number SHOULD be 179, as
    defined by IANA.

   : A TCP connection request occurs when the local
    system receives a TCP SYN.

Status:     Optional

Optional Session Attribute Status:
   : 1. The TrackTcpState session attribute should be set to
       TRUE if this event occurs.

#### Event 16: Tcp_CR_Acked

Definition: 
   : Event indicating the local system's request to
    establish a TCP connection to the remote peer.

   : The local system's TCP connection sent a TCP SYN,
    received a TCP SYN/ACK message, and sent a TCP ACK.

Status:     Mandatory

#### Event 17: TcpConnectionConfirmed

Definition: 
   : Event indicating that the local system has received
    a confirmation that the TCP connection has been
    established by the remote site.

   : The remote peer's TCP engine sent a TCP SYN.  The
    local peer's TCP engine sent a SYN, ACK message and
    now has received a final ACK.

Status:     Mandatory

#### Event 18: TcpConnectionFails

Definition: 
   : Event indicating that the local system has received
    a TCP connection failure notice.

   : The remote BGP peer's TCP machine could have sent a
    FIN.  The local peer would respond with a FIN-ACK.
    Another possibility is that the local peer
    indicated a timeout in the TCP connection and
    downed the connection.

Status:     Mandatory

###  BGP Message-Based Events

#### Event 19: BGPOpen

Definition: 
   : An event is generated when a valid OPEN message has been received.

Status:     Mandatory

Optional Session Attribute Status:
   : 1. The DelayOpen optional session attribute SHOULD be set
       to FALSE.
     2. The DelayOpenTimer SHOULD NOT be running.

#### Event 20: BGPOpen with DelayOpenTimer running

Definition: 
   : An event is generated when a valid OPEN message has
    been received for a peer that has a successfully
    established transport connection and is currently
    delaying the sending of a BGP open message.

Status:     Optional

Optional Session Attribute Status:
   : 1. The DelayOpen session attribute SHOULD be set to TRUE.
     2. The DelayOpenTimer SHOULD be running.

#### Event 21: BGPHeaderErr

Definition: 
   : An event is generated when a received BGP message
    header is not valid.

Status:     Mandatory

#### Event 22: BGPOpenMsgErr

Definition: 
   : An event is generated when an OPEN message has been
    received with errors.

Status:     Mandatory

#### Event 23: OpenCollisionDump

Definition: 
   : An event generated administratively when a
    connection collision has been detected while
    processing an incoming OPEN message and this
    connection has been selected to be disconnected.
    See {{collision}} for more information on collision
    detection.

   : Event 23 is an administrative action generated by
    implementation logic that determines whether this
    connection needs to be dropped per the rules in
    {{collision}}.  This event may occur if the FSM is
    implemented as two linked state machines.

Status:     Optional

Optional Session Attribute Status:
   : If the state machine is to process this event in
    the Established state,
   : 1. CollisionDetectEstablishedState optional session 
       attribute SHOULD be set to TRUE.

   : Please note: The OpenCollisionDump event can occur
    in Idle, Connect, Active, OpenSent, and OpenConfirm
    without any optional session attributes being set.

#### Event 24: NotifMsgVerErr

Definition: 
   : An event is generated when a NOTIFICATION message
    with "version error" is received.

Status:     Mandatory

#### Event 25: NotifMsg

Definition: 
   : An event is generated when a NOTIFICATION message
    is received and the error code is anything but
    "version error".

Status:     Mandatory

#### Event 26: KeepAliveMsg

Definition: 
   : An event is generated when a KEEPALIVE message is
    received.

Status:     Mandatory

#### Event 27: UpdateMsg

Definition: 
   : An event is generated when a valid UPDATE message
    is received.

Status:     Mandatory

#### Event 28: UpdateMsgErr

Definition: 
  : An event is generated when an invalid UPDATE
    message is received.

Status:     Mandatory


#### Event 29: SendHoldTimer_Expires
  
Definition:
  : An event generated when the SendHoldTimer
    expires.
  
Status: Optional

##  Description of FSM {#fsmdescr}

###  FSM Definition

BGP MUST maintain a separate FSM for each configured peer.  Each BGP
peer paired in a potential connection will attempt to connect to the
other, unless configured to remain in the idle state, or configured
to remain passive.  For the purpose of this discussion, the active or
connecting side of the TCP connection (the side of a TCP connection
sending the first TCP SYN packet) is called outgoing.  The passive or
listening side (the sender of the first SYN/ACK) is called an
incoming connection.  (See {{activepassive}} for information on the
terms active and passive used below.)

A BGP implementation SHOULD listen for incoming TCP connections on port
179. It SHOULD attempt to establish outgoing TCP connections to its
peers using destination port 179.  For each incoming connection, a state
machine MUST be instantiated. There exists a period in which the
identity of the peer on the other end of an incoming connection is
known, but the BGP identifier is not known.  During this time, both an
incoming and outgoing connection may exist for the same configured
peering.  This is referred to as a connection collision (see
{{collision}}).

A BGP implementation will have, at most, one FSM for each configured
peering, plus one FSM for each incoming TCP connection for which the
peer has not yet been identified.  Each FSM corresponds to exactly
one TCP connection.

There may be more than one connection between a pair of peers if the
connections are configured to use a different pair of IP addresses.
This is referred to as multiple "configured peerings" to the same
peer.

#### Terms "active" and "passive" {#activepassive}

The terms active and passive have been in the Internet operator's
vocabulary for almost a decade and have proven useful.  The words
active and passive have slightly different meanings when applied to a
TCP connection or a peer.  There is only one active side and one
passive side to any one TCP connection, per the definition above and
the state machine below.  When a BGP speaker is configured as active,
it may end up on either the active or passive side of the connection
that eventually gets established.  Once the TCP connection is
completed, it doesn't matter which end was active and which was
passive.  The only difference is in which side of the TCP connection
has port number 179.

####  FSM and Collision Detection

There is one FSM per BGP connection.  When the connection collision
occurs prior to determining what peer a connection is associated
with, there may be two connections for one peer.  After the
connection collision is resolved (see {{collision}}), the FSM for the
connection that is closed SHOULD be disposed.

####  FSM and Optional Session Attributes {#optsessattrs}

Optional Session Attributes specify either attributes that act as
flags (TRUE or FALSE) or optional timers.  For optional session attributes
that act as flags, if the optional session attribute can be set to
TRUE on the system, the corresponding BGP FSM actions must be
supported.  For example, if the following options can be set in a BGP
implementation: AutoStart and PassiveTcpEstablishment, then Events 3,
4 and 5 must be supported.  If an Optional Session attribute cannot
be set to TRUE, the events supporting that set of options do not have
to be supported.

Each of the optional timers (DelayOpenTimer and IdleHoldTimer) has a
group of session attributes that are:

- flag indicating support,
- Time set in Timer
- Timer.

The two optional timers show this format:

~~~~
DelayOpenTimer: DelayOpen, DelayOpenTime, DelayOpenTimer
IdleHoldTimer:  DampPeerOscillations, IdleHoldTime,
                IdleHoldTimer
~~~~

If the flag indicating support for an optional timer (DelayOpen or
DampPeerOscillations) cannot be set to TRUE, the timers and events
supporting that option do not have to be supported.

####  FSM Event Numbers

The Event numbers (1-28) utilized in this state machine description
aid in specifying the behavior of the BGP state machine.
Implementations MAY use these numbers to provide network management
information.  The exact form of an FSM or the FSM events are specific
to each implementation.

#### FSM Actions that are Implementation Dependent {#fsmimpldep}

At certain points, the BGP FSM specifies that BGP initialization will
occur or that BGP resources will be deleted.  The initialization of
the BGP FSM and the associated resources depend on the policy portion
of the BGP implementation.  The details of these actions are outside
the scope of the FSM document.

###  Finite State Machine

#### Idle state:

Initially, the BGP peer FSM is in the Idle state.  Hereafter, the
BGP peer FSM will be shortened to BGP FSM.

In this state, BGP FSM refuses all incoming BGP connections for this peer.  No resources are allocated to the peer.  In response to a ManualStart event (Event 1) or an AutomaticStart event (Event 3), the local system:

- initializes all BGP resources for the peer connection ({{RFC4724}}, if used,
  modifies this),

- sets ConnectRetryCounter to zero,

- starts the ConnectRetryTimer with the initial value,

- initiates a TCP connection to the other BGP peer,

- listens for a connection that may be initiated by the remote
  BGP peer, and

- changes its state to Connect.

The ManualStop event (Event 2) and AutomaticStop (Event 8) event
are ignored in the Idle state.

In response to a ManualStart_with_PassiveTcpEstablishment event (Event 4) or AutomaticStart_with_PassiveTcpEstablishment event (Event 5), the local system:

- initializes all BGP resources,

- sets the ConnectRetryCounter to zero,

- starts the ConnectRetryTimer with the initial value,

- listens for a connection that may be initiated by the remote
  peer, and

- changes its state to Active.

The exact value of the ConnectRetryTimer is a local matter, but it
SHOULD be sufficiently large to allow TCP initialization.

If the DampPeerOscillations session attribute is set to TRUE, the following three additional events may occur within the Idle state:

- AutomaticStart_with_DampPeerOscillations (Event 6),

- AutomaticStart_with_DampPeerOscillations_and_
  PassiveTcpEstablishment (Event 7),

- IdleHoldTimer_Expires (Event 13).

Upon receiving these 3 events, the local system will use these
events to prevent peer oscillations.  The method of preventing
persistent peer oscillation is outside the scope of this document.

Any other event (Events 9-12, 15-28) received in the Idle state
does not cause change in the state of the local system.

#### Connect State:

In this state, BGP FSM is waiting for the TCP connection to be
completed.

The start events (Events 1, 3-7) are ignored in the Connect state.

In response to a ManualStop event (Event 2), the local system:

- drops the TCP connection,

- releases all BGP resources,

- sets ConnectRetryCounter to zero,

- stops the ConnectRetryTimer and sets ConnectRetryTimer to
ero, and

- changes its state to Idle.

In response to the ConnectRetryTimer_Expires event (Event 9), the local system:

- drops the TCP connection,

- restarts the ConnectRetryTimer,

- stops the DelayOpenTimer and resets the timer to zero,

- initiates a TCP connection to the other BGP peer,

- continues to listen for a connection that may be initiated by the remote BGP peer, and

- stays in the Connect state.

If the DelayOpenTimer_Expires event (Event 12) occurs in the Connect state, the local system:

- sends an OPEN message to its peer,

- sets the HoldTimer to a large value, and

- changes its state to OpenSent.

If the BGP FSM receives a TcpConnection_Valid event (Event 14),
the TCP connection is processed, and the connection remains in the
Connect state.

If the BGP FSM receives a Tcp_CR_Invalid event (Event 15), the
local system rejects the TCP connection, and the connection
remains in the Connect state.

If the TCP connection succeeds (Event 16 or Event 17), the local system checks the DelayOpen session attribute prior to processing.  If the DelayOpen session attribute is set to TRUE, the local system:

- stops the ConnectRetryTimer (if running) and sets the
  ConnectRetryTimer to zero,

- sets the DelayOpenTimer to the initial value, and

- stays in the Connect state.

If the DelayOpen session attribute is set to FALSE, the local system:

- stops the ConnectRetryTimer (if running) and sets the
ConnectRetryTimer to zero,

- completes BGP initialization

- sends an OPEN message to its peer,

- sets the HoldTimer to a large value, and

- changes its state to OpenSent.

A HoldTimer value of 4 minutes is suggested.

If the TCP connection fails (Event 18), the local system checks the DelayOpenTimer.  If the DelayOpenTimer is running, the local system:

- restarts the ConnectRetryTimer with the initial value,

- stops the DelayOpenTimer and resets its value to zero,

- continues to listen for a connection that may be initiated by
the remote BGP peer, and

- changes its state to Active.

If the DelayOpenTimer is not running, the local system:

- stops the ConnectRetryTimer to zero,

- drops the TCP connection,

- releases all BGP resources, and

- changes its state to Idle.

If an OPEN message is received while the DelayOpenTimer is running (Event 20), the local system:

- stops the ConnectRetryTimer (if running) and sets the
  ConnectRetryTimer to zero,

- completes the BGP initialization,

- stops and clears the DelayOpenTimer (sets the value to zero),

- sends an OPEN message,

- sends a KEEPALIVE message,

- if the HoldTimer initial value is non-zero,

     - starts the KeepaliveTimer with the initial value and

     - resets the HoldTimer to the negotiated value,

  else, if the HoldTimer initial value is zero,

     - resets the KeepaliveTimer and

     - resets the HoldTimer value to zero,

- and changes its state to OpenConfirm.

If the value of the autonomous system field is the same as the
local Autonomous System number, set the connection status to an
internal connection; otherwise it will be "external".

If BGP message header checking (Event 21) or OPEN message checking detects an error (Event 22) (see {{openmsgerr}}), the local system:

- (optionally) If the SendNOTIFICATIONwithoutOPEN session attribute is
set to TRUE, then the local system first sends a NOTIFICATION
message with the appropriate error code, and then

- stops the ConnectRetryTimer (if running) and sets the
ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If a NOTIFICATION message is received with a version error (Event 24), the local system checks the DelayOpenTimer.  If the DelayOpenTimer is running, the local system:

- stops the ConnectRetryTimer (if running) and sets the
  ConnectRetryTimer to zero,

- stops and resets the DelayOpenTimer (sets to zero),

- releases all BGP resources,

- drops the TCP connection, and

- changes its state to Idle.

If the DelayOpenTimer is not running, the local system:

- stops the ConnectRetryTimer and sets the ConnectRetryTimer to
zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- performs peer oscillation damping if the DampPeerOscillations
session attribute is set to True, and

- changes its state to Idle.

In response to any other events (Events 8, 10-11, 13, 19, 23, 25-28), the local system:

- if the ConnectRetryTimer is running, stops and resets the
ConnectRetryTimer (sets to zero),

- if the DelayOpenTimer is running, stops and resets the
DelayOpenTimer (sets to zero),

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- performs peer oscillation damping if the DampPeerOscillations
session attribute is set to True, and

- changes its state to Idle.

#### Active State:

In this state, BGP FSM is trying to acquire a peer by listening
for, and accepting, a TCP connection.

The start events (Events 1, 3-7) are ignored in the Active state.

In response to a ManualStop event (Event 2), the local system:

- If the DelayOpenTimer is running and the
  SendNOTIFICATIONwithoutOPEN session attribute is set, the
  local system sends a NOTIFICATION with a Cease,

- releases all BGP resources including stopping the
  DelayOpenTimer

- drops the TCP connection,

- sets ConnectRetryCounter to zero,

- stops the ConnectRetryTimer and sets the ConnectRetryTimer to
  zero, and

- changes its state to Idle.

In response to a ConnectRetryTimer_Expires event (Event 9), the
local system:

- restarts the ConnectRetryTimer (with initial value),

- initiates a TCP connection to the other BGP peer,

- continues to listen for a TCP connection that may be initiated
  by a remote BGP peer, and

- changes its state to Connect.

If the local system receives a DelayOpenTimer_Expires event (Event
12), the local system:

- sets the ConnectRetryTimer to zero,

- stops and clears the DelayOpenTimer (set to zero),

- completes the BGP initialization,

- sends the OPEN message to its remote peer,

- sets its hold timer to a large value, and

- changes its state to OpenSent.

A HoldTimer value of 4 minutes is also suggested for this state
transition.

If the local system receives a TcpConnection_Valid event (Event
14), the local system processes the TCP connection flags and stays
in the Active state.

If the local system receives a Tcp_CR_Invalid event (Event 15),
the local system rejects the TCP connection and stays in the
Active State.

In response to the success of a TCP connection (Event 16 or Event
17), the local system checks the DelayOpen optional session attribute
prior to processing.

If the DelayOpen session attribute is set to TRUE, the local system:

- stops the ConnectRetryTimer and sets the ConnectRetryTimer
 to zero,

- sets the DelayOpenTimer to the initial value
 (DelayOpenTime), and

- stays in the Active state.

If the DelayOpen session attribute is set to FALSE, the local system:

- sets the ConnectRetryTimer to zero,

- completes the BGP initialization,

- sends the OPEN message to its peer,

- sets its HoldTimer to a large value, and

- changes its state to OpenSent.

A HoldTimer value of 4 minutes is suggested as a "large value" for
the HoldTimer.

If the local system receives a TcpConnectionFails event (Event 18), the local system:

- restarts the ConnectRetryTimer (with the initial value),

- stops and clears the DelayOpenTimer (sets the value to zero),

- releases all BGP resource,

- increments the ConnectRetryCounter by 1,

- optionally performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If an OPEN message is received and the DelayOpenTimer is running (Event 20), the local system:

- stops the ConnectRetryTimer (if running) and sets the
  ConnectRetryTimer to zero,

- stops and clears the DelayOpenTimer (sets to zero),

- completes the BGP initialization,

- sends an OPEN message,

- sends a KEEPALIVE message,

- if the HoldTimer value is non-zero,

    - starts the KeepaliveTimer to initial value,

    - resets the HoldTimer to the negotiated value,

  else if the HoldTimer is zero

    - resets the KeepaliveTimer (set to zero),

    - resets the HoldTimer to zero, and

- changes its state to OpenConfirm.

If the value of the autonomous system field is the same as the
local Autonomous System number, set the connection status to an
internal connection; otherwise it will be external.

If BGP message header checking (Event 21) or OPEN message checking
detects an error (Event 22) (see {{openmsgerr}}), the local system:

   - (optionally) sends a NOTIFICATION message with the appropriate
     error code if the SendNOTIFICATIONwithoutOPEN session attribute is set
     to TRUE,

  - sets the ConnectRetryTimer to zero,

  - releases all BGP resources,

  - drops the TCP connection,

  - increments the ConnectRetryCounter by 1,

  - (optionally) performs peer oscillation damping if the
    DampPeerOscillations session attribute is set to TRUE, and

  - changes its state to Idle.

If a NOTIFICATION message is received with a version error (Event
24), the local system checks the DelayOpenTimer.  If the
DelayOpenTimer is running, the local system:

  - stops the ConnectRetryTimer (if running) and sets the
    ConnectRetryTimer to zero,

  - stops and resets the DelayOpenTimer (sets to zero),

  - releases all BGP resources,

  - drops the TCP connection, and

  - changes its state to Idle.

If the DelayOpenTimer is not running, the local system:

  - sets the ConnectRetryTimer to zero,

  - releases all BGP resources,

  - drops the TCP connection,

  - increments the ConnectRetryCounter by 1,

  - (optionally) performs peer oscillation damping if the
    DampPeerOscillations session attribute is set to TRUE, and

  - changes its state to Idle.

In response to any other event (Events 8, 10-11, 13, 19, 23,
25-28), the local system:

  - sets the ConnectRetryTimer to zero,

  - releases all BGP resources,

  - drops the TCP connection,

  - increments the ConnectRetryCounter by one,

  - (optionally) performs peer oscillation damping if the
    DampPeerOscillations session attribute is set to TRUE, and

  - changes its state to Idle.

#### OpenSent:

In this state, BGP FSM waits for an OPEN message from its peer.

The start events (Events 1, 3-7) are ignored in the OpenSent
state.

If a ManualStop event (Event 2) is issued in the OpenSent state,
the local system:

- sends the NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- sets the ConnectRetryCounter to zero, and

- changes its state to Idle.

If an AutomaticStop event (Event 8) is issued in the OpenSent
state, the local system:

- sends the NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all the BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the HoldTimer_Expires (Event 10), the local system:

- sends a NOTIFICATION message with the error code Hold Timer
  Expired,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If a TcpConnection_Valid (Event 14), Tcp_CR_Acked (Event 16), or a
TcpConnectionConfirmed event (Event 17) is received, a second TCP
connection may be in progress.  This second TCP connection is
tracked per Connection Collision processing ({{collision}}) until an
OPEN message is received.

A TCP Connection Request for an Invalid port (Tcp_CR_Invalid
(Event 15)) is ignored.

If a TcpConnectionFails event (Event 18) is received, the local
system:

- closes the BGP connection,

- restarts the ConnectRetryTimer,

- continues to listen for a connection that may be initiated by
  the remote BGP peer, and

- changes its state to Active.

When an OPEN message is received, all fields are checked for
correctness.  If there are no errors in the OPEN message (Event
19), the local system:

- resets the DelayOpenTimer to zero,

- sets the BGP ConnectRetryTimer to zero,

- sends a KEEPALIVE message, and

- sets a KeepaliveTimer (via the text below)

- sets the HoldTimer according to the negotiated value (see
  {{openfmt}}),

- changes its state to OpenConfirm.

If the negotiated hold time value is zero, then the HoldTimer and
KeepaliveTimer are not started.  If the value of the Autonomous
System field is the same as the local Autonomous System number,
then the connection is an "internal" connection; otherwise, it is
an "external" connection.  (This will impact UPDATE processing as
described below.)

If the BGP message header checking (Event 21) or OPEN message
checking detects an error (Event 22)(see {{openmsgerr}}), the local
system:

- sends a NOTIFICATION message with the appropriate error code,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is TRUE, and

- changes its state to Idle.

Collision detection mechanisms ({{collision}}) need to be applied
when a valid BGP OPEN message is received (Event 19 or Event 20).
Please refer to {{collision}} for the details of the comparison.  A
CollisionDetectDump event occurs when the BGP implementation
determines, by means outside the scope of this document, that a
connection collision has occurred.

If a connection in the OpenSent state is determined to be the
connection that must be closed, an OpenCollisionDump (Event 23) is
signaled to the state machine.  If such an event is received in
the OpenSent state, the local system:

- sends a NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If a NOTIFICATION message is received with a version error (Event
24), the local system:

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection, and

- changes its state to Idle.

In response to any other event (Events 9, 11-13, 20, 25-28), the
local system:

- sends the NOTIFICATION with the Error Code Finite State
  Machine Error,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

#### OpenConfirm State:

In this state, BGP waits for a KEEPALIVE or NOTIFICATION message.

Any start event (Events 1, 3-7) is ignored in the OpenConfirm
state.

In response to a ManualStop event (Event 2) initiated by the
operator, the local system:

- sends the NOTIFICATION message with a Cease,

- releases all BGP resources,

- drops the TCP connection,

- sets the ConnectRetryCounter to zero,

- sets the ConnectRetryTimer to zero, and

- changes its state to Idle.

In response to the AutomaticStop event initiated by the system
(Event 8), the local system:

- sends the NOTIFICATION message with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the HoldTimer_Expires event (Event 10) occurs before a
KEEPALIVE message is received, the local system:

- sends the NOTIFICATION message with the Error Code Hold Timer
  Expired,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the local system receives a KeepaliveTimer_Expires event (Event
11), the local system:

- sends a KEEPALIVE message,

- restarts the KeepaliveTimer, and

- remains in the OpenConfirm state.

In the event of a TcpConnection_Valid event (Event 14), or the
success of a TCP connection (Event 16 or Event 17) while in
OpenConfirm, the local system needs to track the second
connection.

If a TCP connection is attempted with an invalid port (Event 15),
the local system will ignore the second connection attempt.

If the local system receives a TcpConnectionFails event (Event 18)
from the underlying TCP or a NOTIFICATION message (Event 25), the
local system:

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the local system receives a NOTIFICATION message with a version
error (NotifMsgVerErr (Event 24)), the local system:

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection, and

- changes its state to Idle.

If the local system receives a valid OPEN message (BGPOpen (Event
19)), the collision detect function is processed per {{collision}}.
If this connection is to be dropped due to connection collision,
the local system:

- sends a NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection (send TCP FIN),

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If an OPEN message is received, all fields are checked for
correctness.  If the BGP message header checking (BGPHeaderErr
(Event 21)) or OPEN message checking detects an error (see {{openmsgerr}})
(BGPOpenMsgErr (Event 22)), the local system:

- sends a NOTIFICATION message with the appropriate error code,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If, during the processing of another OPEN message, the BGP
implementation determines, by a means outside the scope of this
document, that a connection collision has occurred and this
connection is to be closed, the local system will issue an
OpenCollisionDump event (Event 23).  When the local system
receives an OpenCollisionDump event (Event 23), the local system:

- sends a NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the local system receives a KEEPALIVE message (KeepAliveMsg
(Event 26)), the local system:

- restarts its HoldTimer, if the negotiated HoldTime value is
  non-zero, and

- starts the SendHoldTimer if the SendHoldTime and the
  negotiated HoldTime are both non-zero, and

- changes its state to Established.

In response to any other event (Events 9, 12-13, 20, 27-28), the
local system:

- sends a NOTIFICATION with a code of Finite State Machine
  Error,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

#### Established State:

In the Established state, the BGP FSM can exchange UPDATE,
NOTIFICATION, and KEEPALIVE messages with its peer.

Any Start event (Events 1, 3-7) is ignored in the Established
state.

In response to a ManualStop event (initiated by an operator)
(Event 2), the local system:

- sends the NOTIFICATION message with a Cease,

- sets the ConnectRetryTimer to zero,

- deletes all routes associated with this connection,

- releases BGP resources,

- drops the TCP connection,

- sets the ConnectRetryCounter to zero, and

- changes its state to Idle.

In response to an AutomaticStop event (Event 8), the local system:

- sends a NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero

- deletes all routes associated with this connection,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

One reason for an AutomaticStop event is: A BGP receives an UPDATE
messages with a number of prefixes for a given peer such that the
total prefixes received exceeds the maximum number of prefixes
configured.  The local system automatically disconnects the peer.

If the HoldTimer_Expires event occurs (Event 10), the local
system:

- deletes all routes associated with this connection,

- sends a NOTIFICATION message with the Error Code Hold Timer
  Expired,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

If the KeepaliveTimer_Expires event occurs (Event 11), the local
system:

- sends a KEEPALIVE message, and

- restarts its KeepaliveTimer, unless the negotiated HoldTime
  value is zero.

Each time the local system sends a KEEPALIVE or UPDATE message, it
restarts its KeepaliveTimer, unless the negotiated HoldTime value
is zero.

If the SendHoldTimer_Expires (Event 29) occurs, the local system:
  
-  (optionally) sends a NOTIFICATION message with the BGP Error
   Code "Send Hold Timer Expired" if the local system can
   determine that doing so will not delay the following actions
   in this paragraph,
  
-  logs an error message in the local system with the BGP Error
   Code "Send Hold Timer Expired",
  
-  releases all BGP resources,
  
-  sets the ConnectRetryTimer to zero,
  
-  drops the TCP connection,
  
-  increments the ConnectRetryCounter by 1,
  
-  (optionally) performs peer oscillation damping if the
   DampPeerOscillations session attribute is set to TRUE, and
  
-  changes its state to Idle.
  
Each time the local system sends a BGP message, it restarts the
SendHoldTimer unless the SendHoldTime value is zero or the
negotiated HoldTime value is zero, in which case the
SendHoldTimer is stopped.
  
The SendHoldTimer is stopped following any transition out of
the Established state as part of the "release all BGP
resources" action.

A TcpConnection_Valid (Event 14), received for a valid port, will
cause the second connection to be tracked.

An invalid TCP connection (Tcp_CR_Invalid event (Event 15)) will
be ignored.

In response to an indication that the TCP connection is
successfully established (Event 16 or Event 17), the second
connection SHALL be tracked until it sends an OPEN message. 
({{RFC4724}}, if used, modifies this.)

If a valid OPEN message (BGPOpen (Event 19)) is received, and if
the CollisionDetectEstablishedState optional session attribute is TRUE,
the OPEN message will be checked to see if it collides ({{collision}})
with any other connection.  If the BGP implementation
determines that this connection needs to be terminated, it will
process an OpenCollisionDump event (Event 23).  If this connection
needs to be terminated, the local system:

- sends a NOTIFICATION with a Cease,

- sets the ConnectRetryTimer to zero,

- deletes all routes associated with this connection,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations is set to TRUE, and

- changes its state to Idle.

If the local system receives a NOTIFICATION message (Event 24 or
Event 25) or a TcpConnectionFails (Event 18) from the underlying
TCP, the local system ({{RFC4724}}, if used, modifies this):

- sets the ConnectRetryTimer to zero,

- deletes all routes associated with this connection,

- releases all the BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- changes its state to Idle.

If the local system receives a KEEPALIVE message (Event 26), the
local system:

- restarts its HoldTimer, if the negotiated HoldTime value is
  non-zero, and

- remains in the Established state.

If the local system receives an UPDATE message (Event 27), the
local system:

- processes the message,

- restarts its HoldTimer, if the negotiated HoldTime value is
  non-zero, and

- remains in the Established state.

If the local system receives an UPDATE message, and the UPDATE
message error handling procedure (see {{updatemsgerr}}) detects an
error (Event 28), the local system: 
<!-- xxx this is wrong now that we've integrated rfc 7606 -->

- sends a NOTIFICATION message with an Update error,

- sets the ConnectRetryTimer to zero,

- deletes all routes associated with this connection,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

In response to any other event (Events 9, 12-13, 20-22), the local
system:

- sends a NOTIFICATION message with the Error Code Finite State
  Machine Error,

- deletes all routes associated with this connection,

- sets the ConnectRetryTimer to zero,

- releases all BGP resources,

- drops the TCP connection,

- increments the ConnectRetryCounter by 1,

- (optionally) performs peer oscillation damping if the
  DampPeerOscillations session attribute is set to TRUE, and

- changes its state to Idle.

# BGP Route Processing

## Conceptual Route Processing Model

BGP route processing encompasses the receipt of routing information,
route selection and installation, and the subsequent selection and
advertisement of routes to peers. This process involves the logical
databases introduced in {{routes_adv_store}}.

This section provides a non-normative overview of route processing. The
subsequent sections specify the detailed protocol requirements.

### Input Stage {#conceptual_input}

An UPDATE message received from a peer is decoded and validated, and its
routing information is placed in the pre-policy Adj-RIB-In.

<!-- xxx any xref for this part of the process? -->

In Phase 1, import policy is applied, including calculation of the
degree of preference, as described in {{phase1}}. Other import-policy
operations can include modification of path attributes and route
filtering. Routes that remain eligible after import policy processing
are placed in the post-policy Adj-RIB-In. 

Phase 2 of the Decision Process ({{phase2}}) considers the routes in all
post-policy Adj-RIBs-In. For each distinct NLRI, it selects the best
eligible route, if any, for installation in the Loc-RIB.

The Loc-RIB provides its selected routes, also called "best paths," to
the Routing Table. Other routing protocols and sources, including IGPs,
static configuration, and directly connected networks, also provide
routing information to the Routing Table.

The Routing Table selects routes for forwarding according to
implementation-specific procedures. One common approach assigns
configurable preferences to routes according to their source protocol. A
route selected for forwarding is sometimes called an active route.

The Routing Table is used to populate the Forwarding Information Base
(FIB) with information derived from its active routes. Some
implementations do not maintain a FIB distinct from the Routing Table.

~~~~ aasvg
      + - - - - - - - - - - - - - - - - - - - - - - - +
      |                 Adj-RIB-In                    |
                        
      | +------------+               +-------------+  |
peer -->| Pre-Policy +--> Phase 1 -->| Post-Policy +-----+
      | | Adj-RIB-In |    Policy     | Adj-RIB-In  |  |  |
        +------------+               +-------------+     |
      |                                               |
      + - - - - - - - - - - - - - - - - - - - - - - - +  |
                                                         |
                      +----------------------------------+
                      |
                      v
                .---------.
peer - - - --> |           |
               |           |
peer - - - --> |  Phase 2  |    +-----------------------+
               |   Route   +--->|        Loc-Rib        |
   ...         | Selection |    | (contains best paths) |
               |           |    +-----------+-----------+
peer - - - --> |           |                |
                '---------'                 v
                                       +---------+
                                       | Routing | <----- Other routing
                                       |  Table  | <----- protocols
                                       +----+----+        ...
                                            |
                                            v
                                     +-------------+
                                     |  Forwarding |
                                     | Information | 
                                     |     Base    |
                                     +-------------+
                              
Note: The dashed arrows above represent additional instances of the
Pre-Policy Adj-RIB-In -> Phase 1 Policy -> Post-Policy Adj-RIB-In
pipeline.
~~~~
{: title="Conceptual Input Stage"}

### Candidate Selection Process {#conceptual_candidate}

This stage determines which routes become candidates for advertisement
to BGP peers and places them in Candidate-RIB-Out. The sources and
selection procedures differ among implementations, as illustrated by the
two models below.

This specification does not prescribe how this selection is implemented,
and other models besides those illustrated are possible.

#### Routing Table Centered

In this model, the Candidate-RIB-Out is populated from the active routes
selected by the Routing Table. There is no direct flow from the Loc-RIB
to the Candidate-RIB-Out.

When an active route originates from a protocol other than BGP, it
becomes a candidate for origination into BGP, subject to export policy.

The Candidate Selection Process performs no additional route selection,
since that selection has already occurred in the Routing Table.

#### Protocol Centered

In this model, the Candidate Selection Process considers the best BGP
routes, found in the Loc-RIB, together with routes from other protocols
selected for redistribution into BGP.

When multiple candidate routes exist for a given destination, the
Candidate Selection Process selects among them. This selection is
conceptually similar to the inter-protocol selection performed by the
Routing Table, but it need not produce the same results.

Routes selected by this process are placed in Candidate-RIB-Out. The
origination of routes from other protocols into BGP is primarily
controlled by redistribution configuration, although export policy can
also affect which routes are ultimately advertised.

In this model, advertisement selection and forwarding selection are not
necessarily coupled. Consequently, advertised reachability and actual
forwarding behavior can differ. Implementations should take this
possibility into consideration.

### Output Stage

The Candidate-RIB-Out contains the routes selected for consideration for
advertisement to peers.

For each Adj-RIB-Out, Phase 3 of the Decision Process ({{phase3}})
applies the relevant export policy and determines which routes are to be
advertised. Routes originated into BGP from other protocols acquire the
necessary BGP path attributes, and existing BGP routes undergo any
required attribute modifications. The resulting routes are placed in the
corresponding Adj-RIBs-Out.

When an Adj-RIB-Out changes, the Update-Send process ({{updatesend}})
generates UPDATE messages to communicate the resulting advertisements
and withdrawals to the peer.

~~~~ aasvg

                +------------+    .-------.
                |            |   |         +---> Adj-RIB-Out
 .---------.    |            |   |         |
| Candidate |   | Candidate- |   | Phase 3 +---> Adj-RIB-Out
| Selection +-->| RIB-Out    +-->| Export  |
|  Process  |   |            |   | Policy  |     ...
 '---------'    |            |   |         | 
                |            |   |         +---> Adj-RIB-Out
                +------------+    '-------'
                
For simplicity, this diagram does not show the Update-Send process
after the Adj-RIB-Out.
~~~~
{: title="Conceptual Output Stage (simplified)"}

## UPDATE Message Handling {#updatemsg}

An UPDATE message may be received only in the Established state.
Receiving an UPDATE message in any other state is an error.  When an
UPDATE message is received, each field is checked for validity, as
specified in {{updatemsgerr}}.

If an optional non-transitive attribute is unrecognized, it is quietly
discarded.  If an optional transitive attribute is unrecognized, the
Partial bit in the attribute flags is set to 1, and the attribute is
retained for propagation to other BGP speakers.

If an optional attribute is recognized and has a valid value, then,
depending on the type of the optional attribute, it is processed
locally, retained, and updated, if necessary, for possible propagation
to other BGP speakers.

If the UPDATE message withdraws one or more routes, the previously
advertised routes identified by the NLRI being withdrawn SHALL be
removed from the Adj-RIB-In.  

If the UPDATE message advertises one or more routes, the Adj-RIB-In will
be updated as follows: if the NLRI of a new route matches the NLRI of a
route associated with the same BGP session that is currently stored in
the Adj-RIB-In, then the new route SHALL replace the older route in the
Adj-RIB-In, thus implicitly withdrawing the older route from service.
Otherwise, if the Adj-RIB-In has no such older route, the new route
SHALL be placed in the Adj-RIB-In.
<!-- xxx "associated with the same BGP session". If we say Adj-RIB-In
 is per-session (and maybe we need to make this clearer if so), then 
 these words are redundant. If wanted, the reader could still get a 
 gentle reminder through something like "... associated with the session's
 Adj-RIB-In" -->

Once the BGP speaker updates the pre-policy Adj-RIB-In, the speaker
SHALL run its Decision Process.

##  Decision Process {#decision}

The Decision Process selects routes for subsequent advertisement by
applying local policy to
the routes stored in its Adj-RIBs-In.  The output of the Decision
<!-- xxx this is close to needing a clarifying rewrite for pre-
 and post- -->
Process is the set of routes that will be advertised to peers; the
selected routes will be stored in the local speaker's Adj-RIBs-Out,
according to policy.
<!-- xxx "for subsequent advertisement". First, it's not guaranteed
 they'll be advertised. Second, they aren't only used as input to 
 the Adj-RIB-Out (advertisement) but also to the Routing Table -> FIB -->
<!-- xxx I think the whole para needs a rewrite. -->
<!-- xxx Well, I guess taken in total, the Decision Process *does*
 do that, actually. But that's just *an* output, there's at least 
 one other output, which is export to the Routing Table. 
 ("selection of routes to be used locally by the speaker") -->

The BGP Decision Process described here is conceptual, and does not
have to be implemented precisely as described, as long as the
implementations support the described functionality and they exhibit
the same externally visible behavior.

The selection process is formalized by defining a function that takes
the attributes of a given route as an argument and returns either (a)
a non-negative integer denoting the degree of preference for the
route, or (b) a value denoting that this route is ineligible to be
installed in Loc-RIB and will be excluded from the next phase of
route selection.

**Important**: The function that calculates the degree of preference for
a given route SHALL NOT use any of the following as its inputs: the
existence of other routes, the non-existence of other routes, or the
path attributes of other routes.  

Route selection then consists of the
individual application of the degree of preference function to each
route, followed by the choice of the one with the highest
degree of preference.

The Decision Process operates on routes contained in the Adj-RIBs-In,
and is responsible for:

- selection of routes to be used locally by the speaker
<!-- xxx alternatively, installed in the Routing Table. In any
 case, "used locally" is a little vague. -->

- selection of routes to be advertised to other BGP peers

- route aggregation

Routes contained in an Adj-RIB-In associated with an EBGP peer
SHALL NOT be considered eligible in the Decision Process if no
explicit Import Policy has been applied.

The Decision Process takes place in three distinct phases, each
triggered by a different event:

{: style="format %c)"}

* Phase 1 ({{phase1}}) is responsible for calculating the degree of preference
   for each route received from a peer.

* Phase 2 ({{phase2}}) is invoked on completion of phase 1.  It is 
  responsible for choosing the best route out of all those available for
  each distinct NLRI, and for installing each chosen route into the
  Loc-RIB. 
  <!-- xxx implicit but not said, the selection is run across all
   the Adj-RIBs-In -->
  
  The route chosen for installation into the Loc-RIB is sometimes
  referred to as the "best path" for that NLRI.

* Phase 3 ({{phase3}}) is invoked after the Loc-RIB has been modified.  It is
   responsible for disseminating routes in the Loc-RIB to each peer,
   according to local policy. Route aggregation can optionally be
   performed within this phase.
   
<!-- xxx we forgot (?) to say when we update the Routing Table -->

### Phase 1: Calculation of Degree of Preference {#phase1}

<!-- xxx should we cover import policy here? -->

The Phase 1 decision function is invoked whenever the local BGP speaker
receives, from a peer, an UPDATE message that advertises or withdraws
routes.
<!-- xxx where else would it receive the UPDATE from? -->

The Phase 1 decision function is a separate process, which completes
when it has no further work to do.

The Phase 1 decision function locks an Adj-RIB-In prior to operating
on any route contained within it, and unlocks it after operating on
all routes affected by the UPDATE message.

For each route advertised in the UPDATE message, the local BGP speaker
determines a degree of preference as follows:

> If the route is learned from an internal peer, either the value of
the LOCAL_PREF attribute is taken as the degree of preference, or
the local system computes the degree of preference of the route
based on preconfigured policy information.  Note that the latter
may result in formation of persistent routing loops.

> If the route is learned from an external peer, then the local BGP
speaker computes the degree of preference based on preconfigured
policy information.  If the return value indicates the route is
ineligible, the route MUST NOT serve as an input to the next phase
of route selection; otherwise, the return value MUST be used as
the LOCAL_PREF value in any propagation of the route into IBGP.
<!-- xxx I question whether this is really the set of operations
 done by current implementations. I guess it might be, but it
 sounds very state-of-the-art 1993 to me. -->

> The exact nature of this policy information and the computation
involved is a local matter.

###  Phase 2: Route Selection {#phase2}

The Phase 2 decision function is invoked on completion of Phase 1.
The Phase 2 function is a separate process, which completes when it
has no further work to do.  The Phase 2 process considers all routes
that are eligible in the Adj-RIBs-In.

The Phase 2 decision function is blocked from running while the Phase
3 decision function is in process.  The Phase 2 function locks all
Adj-RIBs-In prior to commencing its function, and unlocks them on
completion.

If the next-hop information associated with a route ({{nexthoprules}})
is not resolvable, or would become unresolvable if the route were
installed in the Routing Table, the route MUST be excluded from the
Phase 2 decision function.
<!-- xxx here's the first mention of the routing table. Also, the
 "or would ... if" language is gloriously vague. 
 No, really, it's the very first occurrence of the string "routing
 table" in the document. It just appears without fanfare or 
 definition. -->
 (Resolvability is detailed in the following subsection.)

If the AS_PATH attribute of a BGP route contains an AS loop, the BGP
route should be excluded from the Phase 2 decision function.  AS loop
detection is done by scanning the full AS path (as specified in the
AS_PATH attribute), and checking that the autonomous system number of
<!-- xxx represented, not specified -->
the local system does not appear in the AS path.  Operations of a BGP
speaker that is configured to accept routes with its own autonomous
system number in the AS path are outside the scope of this document.
{{RFC7705}}, if used, documents variations on this procedure.

It is critical that BGP speakers within an AS do not make conflicting
decisions regarding route selection that would cause forwarding loops
to occur.
<!-- xxx say something about hop-by-hop here? -->

For each distinct NLRI for which a route exists in the Adj-RIBs-In, the
local BGP speaker identifies the route that:
<!-- xxx s/a route exists/one or more routes exist/ 
 although I suppose "a route" isn't wrong. It doesn't say "one and
 only one" after all. -->

{: style="format %c)"}

* has the highest degree of preference of any route for that NLRI, or

* is the only route, or

* is selected as a result of the Phase 2 tie breaking rules
   specified in {{phase2tiebreak}}.
<!-- xxx this is basically where the first block in my diagram 
 appears, the one I called "Loc-RIB (In)". I don't think any 
 change in nomenclature is needed here. -->

The local speaker SHALL then install that route in the Loc-RIB,
replacing any route for that NLRI that is currently being
held in the Loc-RIB.  When the new BGP route is installed in the
Routing Table, care must be taken to ensure that existing routes for
<!-- xxx when did the spec tell me the route was supposed to go
 from the RIB to the routing table? -->
the same NLRI that are now considered invalid are removed from
the Routing Table.  Whether the new BGP route replaces an existing
non-BGP route in the Routing Table depends on the policy configured
on the BGP speaker.
<!-- xxx OK this is just wrong from the point of view of the model
 we've been working with. It would be right if it said "replaces ...
 in the FIB" -->
<!-- xxx this ^ led to a fun dive into the history of "Routing 
 Table" and "FIB" in BGP and the IETF document set. There has been
 significant back-and-forth even within the BGP track alone. I
 don't think there is any world in which the above statement makes
 sense, though. The closest would be "Whether the new BGP route 
 becomes the active route in the Routing Table" but then that
 introduces "active route", another non-defined term. -->
<!-- xxx ecmp -->

The local speaker MUST determine the immediate next-hop address from the
next-hop information associated with the selected route (see
{{nexthoprules}}). If either the immediate next-hop address or the IGP
cost to the selected route's next hop changes (where the next hop is
resolved through an IGP route), Phase 2 Route Selection MUST be
performed again.
<!-- xxx that last sentence is IGP tracking and is a very small number
 of words to specify a very large amount of implementation complexity.
 Just saying. -->

Notice that even though BGP routes do not have to be installed in the
Routing Table with the immediate next-hop(s), implementations MUST take
<!-- xxx I guess that is saying that you can ask the Routing Table to
 perform the recursion. As one does. -->
care that, before any packets are forwarded along a BGP route, its
associated next-hop {{nexthoprules}} address is resolved to the
immediate (directly connected) next-hop address, and that this address
(or multiple addresses) is finally used for actual packet forwarding.
<!-- xxx this whole paragraph is a little weird. If an implementation
 *doesn't* "take care that", it just won't work. There's no need for
 the spec to say that. -->

<!-- xxx the overloading of "next-hop" is causing pain here. I think
 it may be necessary to introduce a distinguished term that means "the 
 next hop as defined in {{nexthoprules}}". I strongly dislike "NH" for
 this purpose; it was OK in that subsection because it's well-contained
 but I don't want it to spread throughout the document. Noted for later
 work. -->
<!-- xxx on rereading it doesn't seem so bad, and is pretty well 
 contained to just this subsection (so far). Maybe I'm just getting
 jaded though. -->

Unresolvable routes SHALL be removed from the Loc-RIB and the routing
table.  However, corresponding unresolvable routes SHOULD be kept in
the Adj-RIBs-In (in case they become resolvable).
<!-- xxx "routing table" should be uppercased, I suppose. Also, isn't
 removing them from the routing table a natural consequence of removing
 them from the Loc-RIB? So doesn't need to be said? If we're going to
 enumerate all the natural consequences then we'd also need to list the
 Ribs-Out. -->

####  Route Resolvability Condition

As indicated in {{phase2}}, unresolvable routes are excluded from the
Phase 2 decision process.  This ensures that only valid routes are
installed in the Loc-RIB and Routing Table.

The route resolvability condition is as follows for AFI/SAFI
defined in this document:

1. A route Rte1, referencing only the intermediate network
   address, is considered resolvable if the Routing Table contains
   at least one resolvable route Rte2 that matches Rte1's
   intermediate network address and is not recursively resolved
   (directly or indirectly) through Rte1.  If multiple matching
   routes are available, only the longest matching route is
   considered. 

2. Routes referencing interfaces (with or without intermediate
   addresses) are considered resolvable if the referenced interface is
   capable of forwarding traffic for the relevant Network Layer
   protocol.
   
<!-- xxx add "any route not satisfying these conditions is considered
 unresolvable"? -->

BGP routes do not refer to interfaces, but can be resolved through
the routes in the Routing Table that can be of both types (those that
specify interfaces or those that do not).  IGP routes and routes to
directly connected networks are expected to specify the outbound
interface.  Static routes can specify the outbound interface, the
intermediate address, or both.
<!-- xxx I'm not at all sure this paragraph is staying in BGP's 
 lane when it talks about what IGPs, static, etc, "are expected" to
 do. -->

Note that a BGP route is considered unresolvable in a situation where
the BGP speaker's Routing Table contains no route matching the BGP
route's next-hop information ({{nexthoprules}}).  Mutually recursive
routes (routes resolving each other or themselves) also fail the
resolvability check.
<!-- xxx "note that" is unnecessarily wordy. -->
<!-- xxx the "mutually recursive" sentence is redundant with point 1
 a few paragraphs up. -->
<!-- xxx and so is the "contains no route matching" sentence. This
 whole paragraph is a reiteration of condition (1). Either we 
 should cut it, or make it clear it's a restatement, maybe something
 as blatant as "to restate the requirements of condition (1), above,"
 in place of the "note that" -->

It is also important that implementations do not consider
routes that would become unresolvable if they were installed in the
Routing Table, even if their next-hop information is resolvable using
the current contents of the Routing Table (an example of such routes
would be mutually recursive routes).  This check ensures that a BGP
speaker does not install routes in the Routing Table that will be
removed and not used by the speaker.  Therefore, in addition to local
Routing Table stability, this check also improves behavior of the
protocol in the network.
<!-- xxx I'm pretty sure this is also restatement. I also remember
 fixing the bug that led to it being written, so, maybe it's better
 to leave some of the redundancy in? -->

Whenever a BGP speaker identifies a route that fails the
resolvability check because of mutual recursion, an error message
SHOULD be logged.

####  Breaking Ties (Phase 2) {#phase2tiebreak}

In its Adj-RIBs-In, a BGP speaker may have several routes with
matching NLRI and the same degree of preference.  The local
speaker can select only one of these routes for inclusion in the
associated Loc-RIB.  The local speaker considers all routes with the
same degrees of preference, both those received from internal peers,
and those received from external peers.
<!-- xxx ecmp -->

The following tie-breaking procedure assumes that, for each candidate
route, all the BGP speakers within an autonomous system can ascertain
the cost of a path (interior distance) to the next hop ({{nexthoprules}}) 
of the route, and follow the same route selection algorithm.
<!-- xxx this is a place where the hop-by-hop correctness assumption
 is closest to the surface. -->
<!-- xxx it's not so much that the procedure assumes that. It's that
 the correctness of the protocol depends on it. -->

The tie-breaking algorithm begins by considering all equally
preferable routes for the same NLRI, and then selects routes to
be removed from consideration.  The algorithm terminates as soon as
only one route remains in consideration.  The criteria MUST be
applied in the order specified.

Several of the criteria are described using pseudo-code.  Note that
the pseudo-code shown was chosen for clarity, not efficiency.  It is
not intended to specify any particular implementation.  BGP
implementations MAY use any algorithm that produces the same results
as those described here.

{:tiebreak: counter="tiebreak" style="format %c)"}

{: tiebreak}

* Remove from consideration all routes that are not tied for
   having the smallest number of AS numbers present in their AS_PATH
   attributes.  This number is sometimes called the "AS path length". 
   Note that when counting this number, an AS_SET counts as 1, no matter
   how many ASes are in the set.
<!-- xxx "smallest number of AS numbers" is a little off, actually.
 Consider an AS Path like (1, 2, 1). Practitioners would agree that 
 has path length 3. But it only contains AS numbers 1 and 2. It would
 be pleasant to find more precise wording not amenable to this error. -->

* Remove from consideration all routes that are not tied for
   having the lowest Origin number in their Origin attribute.

* Remove from consideration routes with less-preferred
   MULTI_EXIT_DISC attributes.  MULTI_EXIT_DISC is only comparable
   between routes learned from the same neighboring AS (the
   neighboring AS is determined from the AS_PATH attribute).
   Routes that do not have the MULTI_EXIT_DISC attribute are
   considered to have the lowest possible MULTI_EXIT_DISC value.

> This is also described in the following procedure:
<!-- RFCEd: I wasn't sure how to get the indent right for the above. It's part of the previous paragraph, shouldn't get a new bullet, should get the same indent. Same for the later paragraphs that I've crudely indented. -->

~~~~
    for m = all routes still under consideration
        for n = all routes still under consideration
            if (neighborAS(m) == neighborAS(n)) and (MED(n) < MED(m))
                remove route m from consideration
~~~~

> In the pseudo-code above, MED(n) is a function that returns the
value of route n's MULTI_EXIT_DISC attribute.  If route n has
no MULTI_EXIT_DISC attribute, the function returns the lowest
possible MULTI_EXIT_DISC value (i.e., 0).

> Similarly, neighborAS(n) is a function that returns the
neighbor AS from which the route was received.  If the route is
learned via IBGP, and the other IBGP speaker didn't originate
the route, it is the neighbor AS from which the other IBGP
speaker learned the route.  If the AS_PATH attribute
is either empty or begins with an AS_SET, it is the local AS.
<!-- xxx instead of "didn't originate" it would be more 
 precise to say "and the AS_PATH is non-empty and doesn't
 begin with an AS_SET". -->

> If a MULTI_EXIT_DISC attribute is removed before re-advertising
a route into IBGP, then comparison based on the received EBGP
MULTI_EXIT_DISC attribute MAY still be performed.  If an
implementation chooses to remove MULTI_EXIT_DISC, then the
optional comparison on MULTI_EXIT_DISC, if performed, MUST be
performed only among EBGP-learned routes.  The best EBGP-
learned route may then be compared with IBGP-learned routes
after the removal of the MULTI_EXIT_DISC attribute.  If
MULTI_EXIT_DISC is removed from a subset of EBGP-learned
routes, and the selected "best" EBGP-learned route will not
have MULTI_EXIT_DISC removed, then the MULTI_EXIT_DISC must be
used in the comparison with IBGP-learned routes.  For IBGP-
learned routes, the MULTI_EXIT_DISC MUST be used in route
comparisons that reach this step in the Decision Process.
Including the MULTI_EXIT_DISC of an EBGP-learned route in the
comparison with an IBGP-learned route, then removing the
MULTI_EXIT_DISC attribute, and advertising the route has been
proven to cause route loops.

> An implementation MAY provide a configuration option to consider
MULTI_EXIT_DISC to be comparable regardless of the neighboring AS from
which the route was learned. If enabled, the pseudo-code function
neighborAS(n) always returns the same value. If present, this option
MUST NOT be enabled by default.

* If at least one of the candidate routes was received via EBGP,
   remove from consideration all routes that were not received via
   EBGP.
{: tiebreak}

* Remove from consideration any routes with less-preferred
   interior cost.  The interior cost of a route is determined by
   calculating the metric to next hop ({{nexthoprules}}) for the 
   route using the Routing Table.  If the route's next hop
   ({{nexthoprules}}) is reachable, but no cost can be determined, that
   route should remain in consideration, i.e. it is not considered to be
   less-preferred. (Some implementations may choose to render this issue
   moot by ensuring a cost can always be determined, by applying a
   default value for routes that otherwise would have no cost. The
   details of such a strategy are beyond the scope of this document.)
{: tiebreak}
<!-- xxx nit: metric to *the* next hop -->

> This is also described in the following procedure.

~~~~
      for m = all routes still under consideration
          for n = all routes still under consideration
              if (cost(n) can be determined and cost(m) can be determined)
                  if (cost(n) is lower than cost(m))
                      remove m from consideration
~~~~

> In the pseudo-code above, cost(n) is a function that returns
   the cost of the path (interior distance) to the next hop of the route.

* Remove from consideration all routes other than the route that
  was advertised by the BGP speaker with the lowest BGP Identifier
  value. If a route carries the ORIGINATOR_ID attribute ({{RFC4456}}),
  it should be treated as the BGP Identifier of the BGP speaker that has
  advertised the route. ({{RFC5004}}, if used, modifies this rule.)

* Prefer a route with the shorter CLUSTER_LIST ({{RFC4456}}) length.
  The CLUSTER_LIST length is zero if a route does not carry the
  CLUSTER_LIST attribute.
  
* Prefer the route received from the lowest peer address.
<!-- xxx nit: "... from the peer with the lowest address" although even
 that is not quite right; it's the peering session whose remote address
 is lowest. And what do we do if one peer is IPv4 and one peer is IPv6,
 do we need to define a sorting order? What do current implementations do? 
 Issue #274. -->
{: tiebreak}

###  Phase 3: Route Dissemination {#phase3}

The Phase 3 decision function is invoked on completion of Phase 2, or
when any of the following events occur:

{: style="format %c)"}

* when routes in the Loc-RIB to local destinations have changed

* when locally generated routes learned by means outside of BGP
   have changed
<!-- both of the above would become when routes in the candidate-rib-out have changed -->

* when a new BGP speaker connection has been established

The Phase 3 function is a separate process that completes when it has
no further work to do.  The Phase 3 Routing Decision function is
blocked from running while the Phase 2 decision function is in
process.

All routes in the Loc-RIB are processed into Adj-RIBs-Out according to
configured policy.  This policy MAY exclude a route in the Loc-RIB from
<!-- xxx this is where the candidate-rib-out would be inserted -->
being installed in a particular Adj-RIB-Out.  A route SHALL NOT be
installed in the Adj-Rib-Out unless traffic to the destination
identified by the route can be forwarded appropriately using the route's
next-hop information ({{nexthoprules}}).  If a route to a particular
<!-- xxx the above sentence looks almost identical to the resolvability
 condition. -->
<!-- xxx possibly what this is actually trying to do (not well) is 
 impose a condition *analogous to* the resolvability condition, as a 
 post-hoc way of telling people who've implemented the protocol-centered
 model that they are not supposed to advertise routes that will lead
 to forwarding loops. -->
destination is excluded from a particular Adj-RIB-Out, and if a route to
that destination had previously been advertised from that Adj-RIB-Out,
the previously advertised route in that Adj-RIB-Out MUST be withdrawn
from service by means of an UPDATE message (see {{updatesend}}).

Routes SHALL NOT be added to an Adj-RIB-Out associated with an EBGP peer
if no explicit Export Policy has been applied.

Route aggregation techniques (see {{aggregating}}) may optionally be
applied.

Any local policy that results in routes being added to an Adj-RIB-Out
without also being added to the local BGP speaker's forwarding table
is outside the scope of this document.
<!-- xxx two weird things here - first, it talks about "local policy"
 doing this, but it's not just local policy (though that's a thing),
 it's also architecture (protocol-centered). Second, now we're talking
 about the forwarding table instead of the routing table. -->

When the updating of the Adj-RIBs-Out and the Routing Table is
complete, the local BGP speaker runs the Update-Send process of {{updatesend}}.

### Overlapping Routes {#overlap}

For the AFI/SAFI defined in this document, overlap occurs when the
destination sets identified by two NLRI intersect. As described in
{{routes_adv_store}}, these NLRI form a hierarchy based on prefix
containment: a less-specific prefix identifies a superset of the
destinations identified by a more-specific prefix. Consequently,
overlap always exhibits a subset relationship.

This relationship effectively decomposes less specific routes into two
parts:

- a set of destinations described only by the less specific route,
  and

- a set of destinations described by the overlap of the less
  specific and the more specific routes

The set of destinations described by the overlap represents a portion
of the less specific route that remains available, but is not currently
in use.  If a more specific route is later withdrawn, the set of
destinations described by the overlap will still be reachable using the
less specific route.

<!-- If a BGP speaker receives overlapping routes, the Decision Process
MUST consider both routes based on the configured acceptance policy.
If both a less and a more specific route are accepted, then the
Decision Process MUST install, in Loc-RIB, either both the less and
the more specific routes or aggregate the two routes and install, in
Loc-RIB, the aggregated route, provided that the routes have matching
next hop ({{nexthoprules}}) information. -->
<!-- xxx this is clear, but I am relatively certain it's not implemented
 by anyone. I've raised Issue #214 and started a list conversation 
 proposing to delete it. -->

If a BGP speaker chooses to aggregate, then it SHOULD <!-- MUST? --> add the
ATOMIC_AGGREGATE attribute to the route.  <!-- This attribute is now
primarily informational.  With the elimination of IP routing
protocols that do not support classless routing, and the elimination
of router and host implementations that do not support classless
routing, there is no longer a need to de-aggregate. -->  Routes SHOULD
NOT be de-aggregated.  In particular, a route that carries the
ATOMIC_AGGREGATE attribute MUST NOT be de-aggregated.  That is, the
NLRI of this route cannot be made more specific.  Forwarding along such a
route does not guarantee that IP packets will actually traverse only
ASes listed in the AS_PATH attribute of the route.

##  Update-Send Process {#updatesend}

The Update-Send process is responsible for advertising UPDATE
messages to all peers.  It distributes the routes chosen
by the Decision Process to other BGP speakers, which may be located
in either the same autonomous system or a neighboring autonomous
system.

When a BGP speaker receives an UPDATE message from an internal peer,
the receiving BGP speaker SHALL NOT re-distribute the routing
information contained in that UPDATE message to other internal peers
(unless the speaker acts as a BGP Route Reflector {{RFC4456}}).

As part of Phase 3 of the route selection process, the BGP speaker has
updated its Adj-RIBs-Out.  All newly installed routes and all routes
removed from the Adj-RIBs-Out for which there is no replacement route
SHALL be communicated to peers by means of one or more UPDATE
messages.
<!-- xxx this paragraph glosses over some subtleties that implementations
 deal with, largely summarized as "state compression". The actual 
 requirement is something more like "do whatever update operations
 have to be done in order to make the neighbor's adj-rib-in match
 our adj-rib-out." I guess if we make the simplifying assumption that
 the update-send process runs to completion (peer is fully synchronized)
 before Phase 3 can run again, then maybe this works, although I don't
 *think* the spec imposes that constraint. If that constraint doesn't
 exist, then consider the example where route A is installed in the
 adj-rib-out, and advertised to the peer. Later, route A is removed
 from the adj-rib-out. Before the withdrawal can be formed, the 
 adj-rib-out is updated yet again, and A is re-added. One might
 naively consider A to be "newly added" and in need of advertisement.
 In point of fact, it doesn't have to be advertised. 
 
 This is basically what the next paragraph is saying, in fact, but 
 if read without knowing the subtext, the two paragraphs appear to be
 in conflict. (And one is a MUST and the other "only" a SHOULD.) -->

A BGP speaker SHOULD NOT advertise a given BGP route from
its Adj-RIB-Out if it would produce an UPDATE message containing the
same BGP route as was previously advertised.

Any Loc-RIB routes that are no longer eligible for use SHALL be removed.
<!-- xxx this doesn't say removed from *what*. -->
Changes to the reachable destinations within its own autonomous system
SHALL also be advertised in an UPDATE message.
<!-- xxx what does this mean?!? Issue #215 -->
<!-- xxx at minimum the "changes" sentence is a different topic than the
 "shall be removed" sentence so should be a different paragraph. But I
 think it also needs to be expanded in light of the architectural discussion. -->

If, due to the limits on the maximum size of an UPDATE message (see
{{msgformat}}), a single route doesn't fit into the message, the BGP
speaker MUST NOT advertise the route to its peers and MAY choose to log
an error locally.  If the affected route has previously been advertised,
that route MUST be withdrawn.
<!-- xxx should be "route for that NLRI" or some such, not "the affected
 route", per se-->

###  Controlling Routing Traffic Overhead

BGP includes several mechanisms that can reduce the volume of routing
information exchanged between speakers and the processing required to
handle it. These mechanisms include rate limiting of route
advertisements and route aggregation.

#### Frequency of Route Advertisement {#mrai}

The parameter MinRouteAdvertisementIntervalTimer determines the
minimum amount of time that must elapse between the advertisement
and/or withdrawal of routes for a given NLRI by a BGP
speaker to a peer.  This rate limiting procedure applies on 
the basis of each distinct NLRI, although the value of
MinRouteAdvertisementIntervalTimer is set on a per BGP peer basis.

Two UPDATE messages sent by a BGP speaker to a peer that advertise or
withdraw routes for a given NLRI MUST be separated by at least
MinRouteAdvertisementIntervalTimer.  An implementation MUST also provide
an upper bound on the interval.
<!-- xxx what does that last sentence mean? -->

Since fast convergence is needed within an autonomous system, either
(a) the MinRouteAdvertisementIntervalTimer used for internal peers
SHOULD be shorter than the MinRouteAdvertisementIntervalTimer used
for external peers, or (b) the procedure described in this section
SHOULD NOT apply to routes sent to internal peers.
<!-- xxx possibly over-legalistic but (b) conflicts with the previous
 paragraph. -->

This procedure does not limit the rate of route selection, but only
the rate of route advertisement.  If new routes are selected multiple
times while awaiting the expiration of
MinRouteAdvertisementIntervalTimer, the last route selected SHALL be
advertised at the end of MinRouteAdvertisementIntervalTimer, and the 
intermediate selections SHALL NOT be advertised.
<!-- xxx this is state compression. it also relates back to my long
 comment on the previous subsection. -->

####  Frequency of Route Origination {#freqoforigination}

The parameter MinASOriginationIntervalTimer determines the minimum
amount of time that must elapse between successive advertisements of
changes originating within the advertising BGP speaker's autonomous
system.
<!-- xxx i wonder if anyone implements this -->

### Aggregating Routing Information {#aggregating}

Aggregation is the process of combining the characteristics of
several different routes in such a way that a single route can be
advertised.  Aggregation can occur as part of the Decision Process to
reduce the amount of routing information that will be placed in the
Adj-RIBs-Out.

Aggregation reduces the amount of information that a BGP speaker must
store and exchange with other BGP speakers. Routes can be aggregated by
combining the destination sets identified by their NLRI and by deriving
path attributes for the resulting route according to the following
procedure. For the AFI/SAFI defined in this document, aggregation
combines the destination sets identified by multiple NLRI into a
less-specific IP prefix. The path attributes of the aggregated route are
then derived according to the rules below.

Routes that have different MULTI_EXIT_DISC attributes SHALL NOT be
aggregated.

Path attributes that have different type codes cannot be aggregated
together.  Path attributes of the same type code may be aggregated,
according to the following rules:

Next hop:
   : When aggregating routes that have different next hop information 
     ({{nexthoprules}}), the next hop of the aggregated route
     SHALL identify an interface on the BGP speaker that performs
     the aggregation.

ORIGIN attribute:
   : If at least one route among routes that are aggregated has
     ORIGIN with the value INCOMPLETE, then the aggregated route
     MUST have the ORIGIN attribute with the value INCOMPLETE.
     Otherwise, if at least one route among routes that are
     aggregated has ORIGIN with the value EGP, then the aggregated
     route MUST have the ORIGIN attribute with the value EGP.  In
     all other cases, the value of the ORIGIN attribute of the
     aggregated route is IGP.

AS_PATH attribute:
   : If routes to be aggregated have identical AS_PATH attributes,
     then the aggregated route has the same AS_PATH attribute as
     each individual route.
     
     Otherwise, for the purpose of aggregating AS_PATH attributes, we
     model each AS within the AS_PATH attribute as an element
     <segment-type, AS-number>, where "segment-type" identifies the type
     of path segment the AS belongs to (e.g., AS_SEQUENCE, AS_SET), and
     "AS-number" identifies the AS number. An aggregated AS_PATH
     attribute can be formed as follows:

   : - determine the longest leading sequence of elements of type
     AS_SEQUENCE common to all the AS_PATH attributes of the routes to
     be aggregated. Make this sequence the leading sequence of the
     aggregated AS_PATH attribute.

     - encode the resulting sequence of elements into AS_PATH segments.
     Consecutive elements having the same segment type are encoded
     within the same AS_PATH segment, provided that the resulting
     segment would not contain more than 255 AS numbers.

     - Attach the ATOMIC_AGGREGATE path attribute to the aggregated
     route.

     Except in the identical AS_PATH case described in the first
     paragraph, the aggregation procedure will not consume all
     elements. This is why the ATOMIC_AGGREGATE attribute is attached.
     
     Optionally, the resulting AS_PATH MAY be truncated further. 
     Details of when and how to do so are beyond the scope of this
     specification. 
     
     {{RFC9774}} refers to the style of aggregation 
     described above as "brief". It also defines a variant known as 
     "consistent brief" which further truncates the AS_PATH under
     some circumstances.
     
ATOMIC_AGGREGATE:
   : If at least one of the routes to be aggregated has
     ATOMIC_AGGREGATE path attribute, then the aggregated route
     SHALL have this attribute as well.

AGGREGATOR:
   : Any AGGREGATOR attributes from the routes to be aggregated MUST
     NOT be included in the aggregated route.  The BGP speaker
     performing the route aggregation MAY attach a new AGGREGATOR
     attribute (see {{aggregator}}).

##  Route Selection Criteria

Generally, additional rules for comparing routes among several
alternatives are outside the scope of this document.  There are two
exceptions:

- If the local AS appears in the AS path of the new route being
  considered, then that new route cannot be viewed as better than
  any other route (provided that the speaker is configured to
  accept such routes).  If such a route were ever used, a routing
  loop could result.
<!-- xxx why isn't this part of the decision process? -->

- In order to achieve a successful distributed operation, only
  routes with a likelihood of stability can be chosen.  Thus, an
  AS SHOULD avoid using unstable routes, and it SHOULD NOT make
  rapid, spontaneous changes to its choice of route.  Quantifying
  the terms "unstable" and "rapid" (from the previous sentence)
  will require experience, but the principle is clear.  Routes
  that are unstable can be "penalized" (e.g., by using the
  procedures described in {{?RFC2439}}).
<!-- xxx "will require experience". OK, we've had 20 years of 
 experience, I think we have to rewrite this now. -->

## Originating BGP routes

<!-- xxx this is an obvious target for revision. I'm imagining this
 to be the place where the "getting between input and output" 
 part of my sketch comes into its own. -->

A BGP speaker may originate BGP routes by injecting routing
information acquired by some other means (e.g., via an IGP) into BGP.
A BGP speaker that originates BGP routes assigns the degree of
preference (e.g., according to local configuration) to these routes
by passing them through the Decision Process (see {{decision}}).
<!-- xxx except the decision process isn't written that way; phase 1
 says it runs "whenever the local BGP speaker receives, from a peer, an
 UPDATE message" -->
These routes MAY also be distributed to other BGP speakers within the
local AS as part of the update process (see {{updatesend}}).  The
<!-- xxx s/update/Update-Send/ -->
decision of whether to distribute non-BGP acquired routes within an
AS via BGP depends on the environment within the AS (e.g., type of
IGP) and SHOULD be controlled via configuration.

# BGP Timers {#timers}

<!-- xxx a lot of this is defaults. I wonder if the "protocol
 invariants" section (about which I'm still not sure) could be 
 protocol invariants + defaults. Or something. Maybe it should
 collect all the configurable values. Maybe I'm borrowing 
 trouble. -->

BGP employs five timers: ConnectRetryTimer (see {{fsm}}), HoldTimer
(see {{openfmt}}), KeepaliveTimer (see {{fsm}}),
MinASOriginationIntervalTimer (see {{freqoforigination}}), and
MinRouteAdvertisementIntervalTimer (see {{mrai}}).
<!-- xxx perhaps five mandatory timers, and perhaps "has" instead of
 "employs". -->

Three optional timers MAY be supported: DelayOpenTimer, IdleHoldTimer
and SendHoldTimer.  {{fsm}} describes their use.

ConnectRetryTime is a mandatory FSM attribute that stores the initial
value for the ConnectRetryTimer.  The suggested default value for the
ConnectRetryTime is 120 seconds.

HoldTime is a mandatory FSM attribute that stores the initial value
for the HoldTimer.  The suggested default value for the HoldTime is
90 seconds.

During some portions of the state machine (see {{fsm}}), the
HoldTimer is set to a large value.  The suggested default for this
large value is 4 minutes.

SendHoldTime is an FSM attribute that stores the initial value for
the SendHoldTimer.  If SendHoldTime is non-zero, then it MUST be
greater than the value of HoldTime. The default value of SendHoldTime
SHOULD be the greater of:

   *  8 minutes or

   *  2 times the negotiated HoldTime

The KeepaliveTime is a mandatory FSM attribute that stores the
initial value for the KeepaliveTimer.  The suggested default value
for the KeepaliveTime is 1/3 of the HoldTime.

The suggested default value for the MinASOriginationIntervalTimer is
15 seconds.

The suggested default value for the
MinRouteAdvertisementIntervalTimer on EBGP connections is 30 seconds.

The suggested default value for the
MinRouteAdvertisementIntervalTimer on IBGP connections is 5 seconds.

An implementation of BGP MUST allow the HoldTimer to be configurable
on a per-peer basis, and MAY allow the other timers to be
configurable.

To minimize the likelihood that the distribution of BGP messages by a
given BGP speaker will contain peaks, jitter SHOULD be applied to the
timers associated with MinASOriginationIntervalTimer, KeepaliveTimer,
MinRouteAdvertisementIntervalTimer, and ConnectRetryTimer.  A given
BGP speaker MAY apply the same jitter to each of these quantities,
regardless of the destinations to which the updates are being sent;
that is, jitter need not be configured on a per-peer basis.

The suggested default amount of jitter SHALL be determined by
multiplying the base value of the appropriate timer by a random
factor, which is uniformly distributed in the range from 0.75 to 1.0.
A new random value SHOULD be picked each time the timer is set.  The
range of the jitter's random value MAY be configurable.

# Backward Compatibility {#backcompat}

This version of the BGP specification integrates many other past
specifications, which were themselves introduced as extensions to the
former base protocol specification, {{RFC4271}}. The main body of the
specification documents the expected behavior of current implementations.
However, other behaviors are needed to remain compatible with older
implementations. The subsections below provide the necessary details.

## Capabilities Advertisement {#capbackcompat}

Capabilities advertisement was not a mandatory element of {{RFC4271}}.
A BGP speaker determines that its peer doesn't support capabilities
advertisement if, in response to an OPEN message that carries the
Capabilities Optional Parameter, the speaker receives a NOTIFICATION
message with the Error Subcode set to Unsupported Optional Parameter.
In this case, the speaker MAY attempt to
re-establish a BGP connection with the peer without sending to the
peer the Capabilities Optional Parameter, if doing so would not 
conflict with the speaker's configuration. (In practice, this will
seldom be the case.)

Note that the Required Capability Not Received OPEN message error 
subcode was formerly known as the Unsupported Capability subcode.
This document revises its name. Its semantics remain unchanged.

## Two-Octet Autonomous System Numbers {#as2byte}

The previous edition of this specification ({{RFC4271}}) defined
Autonomous System numbers as 2-octet entities; this is why the "My
Legacy Autonomous System" field of the OPEN message is only 16 bits and
a capability is used to carry the speaker's actual Autonomous System
number, an encoding adopted from {{RFC6793}}. 

RFC 6793 refers to a BGP speaker that natively supports the 4-octet AS
encoding and procedures adopted by this document as a "NEW speaker", and
one that only supports the 2-octet encoding and procedures as an "OLD
speaker". It refers to an AS number whose value can be represented in 16
bits (in other words, whose value is 65,535 or less) as a "mappable" AS
number. Finally, it refers to all other AS numbers (those whose values
are greater than 65,535) as "non-mappable." These terms are used below.

An OLD speaker is any speaker that does not advertise the 4-octet AS
Number Capability {{as4byte}}. A NEW speaker is any speaker that does
advertise it.
<!-- xxx need parens around xref -->

An implementation of this specification MUST choose one of the following
options. Either it must use the procedures specified below
({{as2byte-procedures}}) when interoperating with OLD BGP speakers, or
if it does not provide such backward compatibility support, then it
must terminate a peering attempt from an OLD BGP speaker according to
the procedures of {{caperror}}, including the "4-octet AS number
capability" in the data portion.

### Interaction between NEW and OLD BGP Speakers {#as2byte-procedures}

#### Peer AS Number {#as2byteopen}

The OLD peer's autonomous system number is found in the My Legacy
Autonomous System field of the OPEN received from the OLD peer. 

<!-- xxx I wonder if we should point out that, if our local ASN is
 > 65535, the peer will have to configure our ASN as AS_TRANS? -->

#### AS4_PATH Attribute {#as4path} {#as4path}

The AS4_PATH attribute is an optional transitive attribute with type
code 17. Its usage is described below.
<!-- xxx first of all, there's a spurious anchor (that renders).
 Second, for the attributes, move to the new convention of putting 
 the type code in parens in the heading. -->

#### AS4_AGGREGATOR Attribute {#as4agg}

The AS4_AGGREGATOR attribute is an optional transitive attribute with
type code 18. Its usage is described below.

#### Generating Updates

When communicating with an OLD BGP speaker, a NEW BGP speaker MUST send
the AS path information in the AS_PATH attribute encoded with two-octet
AS numbers.  The NEW BGP speaker MUST also send the AS path information
in the AS4_PATH attribute (encoded with four-octet AS numbers), except
for the case where all of the AS path information is composed of
mappable four-octet AS numbers only.  In this case, the NEW BGP speaker
MUST NOT send the AS4_PATH attribute.

In the AS_PATH attribute encoded with two-octet AS numbers, non-mappable
four-octet AS numbers are represented by the reserved two-octet AS
number, AS_TRANS.  This will preserve the path length property of the AS
path information and also help in updating the AS path information
received on a NEW BGP speaker from an OLD BGP speaker, as explained in
the next section.

The NEW BGP speaker constructs the AS4_PATH attribute from the AS path
information.  Whenever the AS path information contains the
AS_CONFED_SEQUENCE or AS_CONFED_SET path segment, the NEW BGP speaker
MUST exclude such path segments from the AS4_PATH attribute being
constructed.

The AS4_PATH attribute, being optional transitive, will be carried
across a series of OLD BGP speakers without modification and will help
preserve the non-mappable four-octet AS numbers in the AS path
information.

Similarly, if the NEW BGP speaker has to send the AGGREGATOR attribute,
and if the aggregating Autonomous System's AS number is a non-mappable
four-octet AS number, then the speaker MUST use the AS4_AGGREGATOR
attribute and set the AS number field in the existing AGGREGATOR
attribute to the reserved AS number, AS_TRANS.  Note that if the AS
<!-- xxx s/Note that if/If/ -->
number is mappable, then the AS4_AGGREGATOR attribute MUST NOT be sent.

#### Processing Received Updates

When a NEW BGP speaker receives an update from an OLD BGP speaker, it
MUST be prepared to receive the AS4_PATH attribute along with the
existing AS_PATH attribute.  If the AS4_PATH attribute is also received,
both of the attributes will be used to construct the exact AS path
information, and therefore the information carried by both of the
attributes will be considered for AS path loop detection.

Note that a route may have traversed a series of Autonomous Systems with
two-octet AS numbers and OLD BGP speakers only.  In that case, if the
route carries the AS4_PATH attribute, this attribute would have remained
unmodified since the route left the last NEW BGP speaker.  The trailing
AS path information (representing Autonomous Systems with two-octet AS
numbers and OLD BGP speakers only) is contained only in the current
AS_PATH attribute (encoded in the leading part of the AS_PATH
attribute).

Under certain conditions, it may not be possible to reconstruct all of
the AS path information from the AS_PATH and the AS4_PATH attributes of
a route.  This occurs, for example, when two or more routes that carry
the AS4_PATH attribute are aggregated by an OLD BGP speaker, and the
AS4_PATH attribute of at least one of these routes carries at least one
four-octet AS number (as opposed to a two-octet AS number that is
encoded in 4 octets).  Depending on the implementation, either the
AS4_PATH attribute would be lost during route aggregation, or both the
AS_PATH attribute and the AS4_PATH attribute would contain valid,
partial information that cannot be combined seamlessly, resulting in
incomplete AS path information in these cases.

A NEW BGP speaker MUST also be prepared to receive the AS4_AGGREGATOR
attribute along with the AGGREGATOR attribute from an OLD BGP speaker. 
When both of the attributes are received, if the AS number in the
AGGREGATOR attribute is not AS_TRANS, then:

-  the AS4_AGGREGATOR attribute and the AS4_PATH attribute SHALL
   be ignored,

-  the AGGREGATOR attribute SHALL be taken as the information
   about the aggregating node, and

-  the AS_PATH attribute SHALL be taken as the AS path
   information.

Otherwise,

-  the AGGREGATOR attribute SHALL be ignored,

-  the AS4_AGGREGATOR attribute SHALL be taken as the information
   about the aggregating node, and

-  the AS path information would need to be constructed, as in all
   other cases.

In order to construct the AS path information, it is necessary to
first calculate the number of AS numbers in the AS_PATH and AS4_PATH
attributes using the method specified in {{phase2tiebreak}}
and in {{RFC5065}} for route selection.

If the number of AS numbers in the AS_PATH attribute is less than the
number of AS numbers in the AS4_PATH attribute, then the AS4_PATH
attribute SHALL be ignored, and the AS_PATH attribute SHALL be taken
as the AS path information.

If the number of AS numbers in the AS_PATH attribute is larger than
or equal to the number of AS numbers in the AS4_PATH attribute, then
the AS path information SHALL be constructed by taking as many AS
numbers and path segments as necessary from the leading part of the
AS_PATH attribute, and then prepending them to the AS4_PATH attribute
so that the AS path information has a number of AS numbers identical
to that of the AS_PATH attribute.  Note that a valid
AS_CONFED_SEQUENCE or AS_CONFED_SET path segment SHALL be prepended
if it is either the leading path segment or is adjacent to a path
segment that is prepended.

### Error handling

#### AS4_PATH Error Handling

A malformed AS4_PATH MUST be handled using the "attribute discard"
approach.

The AS4_PATH attribute MUST NOT be carried in an UPDATE message between
NEW BGP speakers.  A NEW BGP speaker that receives the AS4_PATH
attribute attribute in an UPDATE message from another NEW BGP speaker
MUST discard the path attribute and continue processing the UPDATE
message.  This case SHOULD be logged locally for analysis.

In addition, the path segment types AS_CONFED_SEQUENCE and AS_CONFED_SET
{{RFC5065}} MUST NOT be carried in the AS4_PATH attribute of an UPDATE
message.  A NEW BGP speaker that receives these path segment types in
the AS4_PATH attribute of an UPDATE message from an OLD BGP speaker MUST
discard these path segments, adjust the relevant attribute fields
accordingly, and continue processing the UPDATE message.  This case
SHOULD be logged locally for analysis.

The AS4_PATH attribute in an UPDATE message SHALL be considered
malformed under the following conditions:

-  the attribute length is not a multiple of two or is too small
   (i.e., less than 6) for the attribute to carry at least one AS
   number, or

-  the path segment length in the attribute is either zero or is
   inconsistent with the attribute length, or

-  the path segment type in the attribute is not one of the types
   defined: AS_SEQUENCE, AS_SET, AS_CONFED_SEQUENCE, and
   AS_CONFED_SET.
   
#### AS4_AGGREGATOR Error Handling

A malformed AS4_AGGREGATOR MUST be handled using the "attribute discard"
approach.

The AS4_AGGREGATOR attribute MUST NOT be carried in an UPDATE message
between NEW BGP speakers.  A NEW BGP speaker that receives the
AS4_AGGREGATOR attribute in an UPDATE message from another NEW BGP
speaker MUST discard the path attribute and continue processing the
UPDATE message.  This case SHOULD be logged locally for analysis.

The AS4_AGGREGATOR attribute in an UPDATE message SHALL be considered
malformed if the attribute length is not 8.

## Legacy IPv4 Route Encoding {#nlrilegacy}

### Distinguishing Legacy from Non-Legacy UPDATEs

This document defines two encodings for AFI/SAFI 1/1 routing
information: the preferred MP-BGP encoding and the legacy IPv4
encoding.

In the preferred encoding, NLRI are carried in the MP_REACH_NLRI and
MP_UNREACH_NLRI path attributes, and the first field following the
common header is the legacy Withdrawn Routes Length field; in this
encoding its value is required to be zero (MBZ). In the legacy encoding,
NLRI are carried directly in the Withdrawn Routes and Network Layer
Reachability Information fields of the UPDATE message, and the first
field following the common header is Withdrawn Routes Length.

A conforming UPDATE message uses exactly one of these encodings.
Receivers SHOULD nevertheless be prepared to receive UPDATE messages
that violate this restriction, as described in {{robustness}}.

### Legacy UPDATE Message Format {#nlrilegacyupdate}

This encoding can be used to announce and withdraw routes of AFI/SAFI
1/1 (only). If it is used in an UPDATE, then the MP_REACH_NLRI and
MP_UNREACH_NLRI MUST NOT be present in that UPDATE.

The UPDATE message always includes the fixed-size BGP
header, and also includes other fields, as shown below (note,
some of the shown fields may not be present in every UPDATE message):

~~~~ aasvg
+-----------------------------------------------------+
|   Withdrawn Routes Length (2 octets)                |
+-----------------------------------------------------+
|   Withdrawn Routes (variable)                       |
+-----------------------------------------------------+
|   Total Path Attribute Length (2 octets)            |
+-----------------------------------------------------+
|   Path Attributes (variable)                        |
+-----------------------------------------------------+
|   Network Layer Reachability Information (variable) |
+-----------------------------------------------------+
~~~~
{: title="UPDATE message format"}

Withdrawn Routes Length:
  : This 2-octet unsigned integer indicates the total length of
   the Withdrawn Routes field in octets.  Its value allows the
   length of the Network Layer Reachability Information field to
   be determined, as specified below. 

  : A value of 0 indicates that no routes are being withdrawn from
   service, and that the Withdrawn Routes field is not present in
   this UPDATE message.

Withdrawn Routes:
  : This is a variable-length field that contains a list of IPv4
   address prefixes for the routes that are being withdrawn from
   service.  Each IPv4 address prefix is encoded as specified in
   {{ipv4}}.
   
Total Path Attribute Length:
  : As specified in {{updatefmt}}.
  
Path Attributes:
  : As specified in {{updatefmt}}.

Network Layer Reachability Information:
   : This variable-length field contains a list of IPv4 address
   prefixes, encoded as specified in {{ipv4}}.  The length, in octets,
   of the Network Layer Reachability Information is not encoded
   explicitly, but can be calculated as:

~~~~
   UPDATE message Length - 23 - Total Path Attributes Length
   - Withdrawn Routes Length
~~~~
{: title="NLRI Length Calculation"}

   > where UPDATE message Length is the value encoded in the fixed-size
BGP header, Total Path Attribute Length, and Withdrawn
Routes Length are the values encoded in the variable part of
the UPDATE message, and 23 is a combined length of the fixed-size
BGP header, the Total Path Attribute Length field, and the
Withdrawn Routes Length field.

   > Reachability information is encoded as a list of IPv4
address prefixes for the routes that are being made available for
service.  Each IPv4 address prefix is encoded as described above
under {{ipv4}}.

The minimum length of the UPDATE message is 23 octets -- 19 octets
for the fixed header + 2 octets for the Withdrawn Routes Length + 2
octets for the Total Path Attribute Length (the value of Withdrawn
Routes Length is 0 and the value of Total Path Attribute Length is
0).

As {{updatefmt}} specifies, "An UPDATE message MUST NOT simultaneously
advertise and withdraw routes". The implication is that an UPDATE using
this encoding that has a nonzero Withdrawn Routes Length MUST NOT
include any Network Layer Reachability Information, and an UPDATE that
includes Network Layer Reachability Information MUST have Withdrawn
Routes Length of zero. (Both of these can be empty, however, as
discussed in {{eor}}.)

When an UPDATE message using the legacy encoding only withdraws routes,
the message will not include path attributes or Network Layer
Reachability Information. When an UPDATE message only advertises routes,
the Withdrawn Routes field will not be present (Withdrawn Routes Length
will be equal to 0).

(See also {{robustness}}.)

### Legacy NEXT_HOP Attribute {#legacynexthop}
<!-- xxx put the type code up top -->
NEXT_HOP (Type Code 3):
: NEXT_HOP is an attribute whose Optional bit is set to 0, whose
Transitive bit is set to 1, and whose Partial bit is set to 0. It MUST
NOT be included with any update, unless the legacy encoding is in use.
If the legacy encoding is in use, the NEXT_HOP MUST be included with
every update that advertises a route. It defines the IPv4 address of the
router that SHOULD be used as the next hop to the destinations listed in
the Network Layer Reachability Information field of the UPDATE message.
The NEXT_HOP attribute is calculated by following the rules given in
{{nexthoprules}}.

#### NEXT_HOP Error Handling

The attribute is considered malformed if its length is not 4.

If the NEXT_HOP attribute field is syntactically incorrect (does not
represent a valid IPv4 host address), the attribute MUST be treated as
malformed.

An UPDATE message with a malformed NEXT_HOP attribute SHALL be handled
using the approach of "treat-as-withdraw". If the NEXT_HOP attribute
is missing, and if the UPDATE message uses the IPv4 legacy encoding, then
the update SHALL use the "treat-as-withdraw" approach.

The IPv4 address in the NEXT_HOP MUST meet the following criteria to be
considered semantically correct:

{: style="format %c)"}

* It MUST NOT be the IPv4 address of the receiving speaker.

* In the case of EBGP, where the sender and receiver are one
   IP hop away from each other, either the IPv4 address in the
   NEXT_HOP MUST be the sender's IPv4 address that is used to
   establish the BGP connection, or the interface associated with
   the NEXT_HOP IPv4 address MUST share a common subnet with the
   receiving BGP speaker.

If the NEXT_HOP attribute is semantically incorrect, the error SHOULD be
logged, and the "treat-as-withdraw" approach used.


--- back

# Acknowledgements

This document is closely based on RFC 4271. 

(Further acknowledgements to be supplied.)

## Acknowledgements Section of RFC 4271

RFC 4271 contained the following acknowledgements:

This document was originally published as {{?RFC1267}} in October 1991,
jointly authored by Kirk Lougheed and Yakov Rekhter.

We would like to express our thanks to Guy Almes, Len Bosack, and
Jeffrey C. Honig for their contributions to the earlier version
(BGP-1) of this document.

We would like to specially acknowledge numerous contributions by
Dennis Ferguson to the earlier version of this document.

We would like to explicitly thank Bob Braden for the review of the
earlier version (BGP-2) of this document, and for his constructive
and valuable comments.

We would also like to thank Bob Hinden, Director for Routing of the
Internet Engineering Steering Group, and the team of reviewers he
assembled to review the earlier version (BGP-2) of this document.
This team, consisting of Deborah Estrin, Milo Medin, John Moy, Radia
Perlman, Martha Steenstrup, Mike St. Johns, and Paul Tsuchiya, acted
with a strong combination of toughness, professionalism, and
courtesy.

Certain sections of the document borrowed heavily from IDRP
[IS10747], which is the OSI counterpart of BGP.  For this, credit
should be given to the ANSI X3S3.3 group chaired by Lyman Chapin and
to Charles Kunzinger, who was the IDRP editor within that group.

We would also like to thank Benjamin Abarbanel, Enke Chen, Edward
Crabbe, Mike Craren, Vincent Gillet, Eric Gray, Jeffrey Haas, Dimitry
Haskin, Stephen Kent, John Krawczyk, David LeRoy, Dan Massey,
Jonathan Natale, Dan Pei, Mathew Richardson, John Scudder, John
Stewart III, Dave Thaler, Paul Traina, Russ White, Curtis Villamizar,
and Alex Zinin for their comments.

We would like to specially acknowledge Andrew Lange for his help in
preparing the final version of this document.

Finally, we would like to thank all the members of the IDR Working
Group for their ideas and the support they have given to this
document.

## Acknowledgements in relationship to RFC 4486

{{RFC4486}} was authored by Enke Chen and Vincent Gillet. Its
contents have been subsumed in this document.

RFC 4486 contains the following acknowledgments:

The authors would like to thank Yakov Rekhter, Pedro Marques, Andrew
Lange, and Don Goodspeed for their review and suggestions.

## Acknowledgements in relationship to RFC 4760

{{RFC4760}} was authored by Tony Bates, Ravi Chandra, Dave Katz, and
Yakov Rekhter. Its contents have been subsumed in this document.

RFC 4760 contains the following acknowledgments:

The authors would like to thank members of the IDR Working Group for
their review and comments.

## Acknowledgements in relationship to RFC 5492

{{RFC5492}} was authored by John Scudder and Ravi Chandra. Its contents
have been subsumed in this document.

RFC 5492 contains the following acknowledgments:

The authors would like to thank members of the IDR Working Group and the
IESG and its Directorates for their review and comments.

## Acknowledgements in relationship to RFC 6286

{{RFC6286}} was authored by Enke Chen and Jenny Yuan. Its contents have
been subsumed in this document.

RFC 6286 contains the following acknowledgments:

The authors would like to thank members of the IDR Working Group for
discussions on the "IPv6-only Network" related issues that inspired this
document.

## Acknowledgements in relationship to RFC 6793

{{RFC6793}} was authored by Enke Chen and Quaizar Vohra. Its contents 
have been subsumed in this document.

RFC 6793 contains the following acknowledgments:

The authors would like to thank Yakov Rekhter, Chaitanya Kodeboyina,
and Jeffrey Haas for the numerous discussions that went into the
making of this document.

The authors would also like to thank members of the IDR Working Group
for their review and comments.

## Acknowledgements in relationship to RFC 7606

{{RFC7606}} was authored by Enke Chen, John Scudder, Pradosh Mohapatra,
and Keyur Patel. Its contents have been partially subsumed in this document.

RFC 7606 contains the following acknowledgments:

The authors wish to thank Juan Alcaide, Deniz Bahadir, Ron Bonica,
Mach Chen, Andy Davidson, Bruno Decraene, Stephen Farrell, Rex
Fernando, Jeff Haas, Chris Hall, Joel Halpern, Dong Jie, Akira Kato,
Miya Kohno, Warren Kumari, Tony Li, Alton Lo, Shin Miyakawa, Tamas
Mondal, Jonathan Oddy, Tony Przygienda, Robert Raszuk, Yakov Rekhter,
Eric Rosen, Shyam Sethuram, Rob Shakir, Naiming Shen, Adam Simpson,
Ananth Suryanarayana, Kaliraj Vairavakkalai, Lili Wang, and Ondrej
Zajicek for their observations and discussion of this topic and
review of this document.

## Acknowledgements in relationship to RFC 7607

{{RFC7607}} was authored by Warren Kumari, Randy Bush, Heather Schiller,
and Keyur Patel. Its contents have been partially subsumed in this
document.

RFC 7607 contains the following acknowledgments:

The authors wish to thank Elwyn Davies, Enke Chen, Brian Dickson, Bruno
Decraene, Robert Raszuk, Jakob Heitz, Danny McPherson, Chris Morrow,
iLya, John Scudder, Jeff Tantsura, Daniel Ginsburg, and Susan Hares. 
Apologies to those we may have missed; it was not intentional.

## Acknowledgements in relationship to RFC 8212

{{?RFC8212}} was authored by Jared Mauch, Job Snijders, and Greg Hankins.
Its content were subsumed in this document.

RFC 8212 contained the following acknowledgements:

The following people contributed to successful deployment of the
solution described in RFC8212: Jakob Heitz & Ondrej Filip.

The authors would like to thank the following people for their
comments, support and review: Shane Amante, Christopher Morrow,
Robert Raszuk, Greg Skinner, Adam Chappell, Sriram Kotikalapudi,
Brian Dickson, Jeffrey Haas, John Heasley, Ignas Bagdonas, Donald
Smith, Alvaro Retana, John Scudder, and Dale Worley.

## Acknowledgements in relationship to RFC 9072

{{RFC9072}} was authored by Enke Chen and John Scudder. Its contents were 
subsumed in this document.

RFC 9072 contained the following acknowledgments:

The authors would like to thank Yakov Rekhter and Srihari Sangli for
discussing various options to enlarge the Optional Parameters field. We
would also like to thank Matthew Bocci, Bruno Decraene, John Heasley,
Jakob Heitz, Christer Holmberg, Pradosh Mohapatra, Keyur Patel, and
Hannes Gredler for their valuable comments.

## Acknowledgements in relationship to RFC 9687

{{?RFC9687}} was authored by Job Snijders, Ben Cartwright-Cox, and Yingzhen Qu.
Its content were subsumed in this document.

RFC 9687 contained the following acknowledgements:

The authors would like to thank William McCall, Theo de Raadt, John
Heasley, Nick Hilliard, Jeffrey Haas, Tom Petch, Susan Hares, Keyur
Patel, Ben Maddison, Claudio Jeker, and John Scudder for their
helpful review of this document.

## Acknowledgements in relationship to RFC 9774

{{?RFC9774}} was authored by Warren Kumari, Kotikalapudi Sriram, Lilia
Hannachi, and Jeffrey Haas. Its contents have been partially subsumed in
this document.

RFC 9774 contained the following acknowledgements:

The authors would like to thank Alvaro Retana, John Scudder, Ketan
Talaulikar, Keyur Patel, Susan Hares, Claudio Jeker, Nick Hilliard,
Robert Raszuk, John Heasley, Job Snijders, Jared Mauch, Jakob Heitz,
Tony Przygienda, Douglas Montgomery, Randy Bush, Curtis Villamizar,
Danny McPherson, Chris Morrow, Tom Petch, Ilya Varlashkin, Enke Chen,
Tony Li, Florian Weimer, John Leslie, Paul Jakma, Rob Austein, Russ
Housley, Sandra Murphy, Steven M. Bellovin, Steve Kent, Steve Padgett,
and Alfred Hoenes for comments and suggestions. The comments and
suggestions received from the IESG reviewers are also much appreciated.

# Comparison of CURRENT_SPEC with RFC 4271 {#compare4271}

This section describes significant technical changes between the present
specification and RFC 4271. In addition, RFC 4271 contains a comparison
between that specification and older BGP specifications. Readers
interested in the evolution of RFC 4271 should also
consider consulting {{I-D.ietf-idr-bgp-issues}}, which "records the
issues discussed and the consensus reached" during development. 

## Version 00 

- Integrated all verified errata.

- Converted source to Markdown format.

## Version 01

- Integrated RFC 6286, "Autonomous-System-Wide Unique BGP Identifier 
  for BGP-4". This also obsoletes RFC 6286. (Issue #16)

- Integrated RFC 6608, "Subcodes for BGP Finite State Machine Error".
  This also obsoletes RFC 6608. (Issue #17)
  
- Added a pointer to RFC 7705 ("Autonomous System Migration Mechanisms 
  and Their Effects on the BGP AS_PATH Attribute"). (Issue #21)
  
- Merge RFC 8212 ("Default EBGP Route Propagation Behavior without 
  Policies"). This also obsoletes RFC 8212. (Issue #22)
  
- Merge RFC 9687 ("Border Gateway Protocol 4 (BGP-4) Send Hold Timer")
  This also obsoletes RFC 9687. (Issue #25)

- Address IANA review comments related to IANA Considerations section.
  (Issue #54)
  
- Say "session attribute" in FSM section, to disambiguate from path 
  attribute. (Issue #56)
  
- Created a "roadmap" section, which replaces the "placeholder" section.
  The roadmap section is a work in progress, but there's something
  there now, at least. (Issue #58, still in progress)
  
- Change from "trailing bits are irrelevant" to "trailing bits MUST be
  zero". (Issue #63)
  
- Removed the requirement that Partial must be set if an attribute 
  is added to a route in flight. This was found to not be universally
  implemented in practice, and its removal poses no interoperability
  concerns. (Issue #83)
  
- SHOULD prepend -> MUST prepend. (Issue #84)
  
- Tighten up "no cost can be determined" rule in tie-breakers. (Issue #90)

- Removed a bullet from "information reduction" subsection that 
  related to use of AS_SETs. (Issue #95, partial, issue remains open)
  
- Add an informative reference to I-D.ietf-idr-bgp-issues. (Issue #101)

- Mandate that ORIGIN values 3-255 must never be sent. RFC 7606 already
  says what to do if they are received (treat-as-withdraw). (Issue #102)

- Add IANA registry for AS_PATH segment types. (Issue #103)

- Fix HoldTimer description in OpenConfirm Event 26. (Issue #109)

- Clarify that detection of an AS loop is a semantic error, not a 
  syntax error in the AS_PATH, despite use of an error code that 
  includes the word "malformed". (Issue #110)
  
- Remove mentions of RFC 4020 from IANA section. (Issue #114)

- Clarify apparent (but not actual) bad cross-reference in 
  Administrative Events section. The old text said "section" where
  it really meant "field". Cleaned up the surrounding words a bit, too.
  (Issue #118)
  
## Version 02

- Bring changelog up to date, including for earlier versions.
  
- Add references to RFC 8654 ("Extended Message Support for BGP") from
  all parts of the spec that it touches. (Issue #23)
  
## Version 03

- The primary contribution of this version is to integrate RFC 7606
  ("Revised Error Handling for BGP UPDATE Messages").  (Issue #19) 
  
This also pulled in a couple of dependent/related issues:

- Removed the paragraph about "unrecognized well-known attribute."
  (Issue #136)
  
- Deprecated UPDATE error subcodes 2-6, 8, 9, and 11, because the 
  corresponding RFC 4271 error conditions no longer generate
  NOTIFICATIONs under the revised error handling procedures.
  (Issue #137)

Because this was a large change, some details beyond the obvious 
are called out below:

- Added permission for an implementation to revert to session reset 
  behavior by configuration. 
  
- RFC 4271 said a semantically incorrect Next Hop should result in
  the update message being "ignored". This isn't mentioned in 7606
  but that was an oversight. Changed "ignored" to "treat-as-withdraw".
    
- The Withdrawn Routes field was sometimes (inconsistently) given in
  ALL CAPS. Made it consistently mixed-case.
  
- RFC 7606 is not fully obsoleted, because it also revises numerous
  other RFCs, and it didn't seem desirable to pull all those revisions
  into this spec.
  
- Added a definition for what "recognized" means. There seems to be 
  general understanding of this by practitioners, but as far as I can 
  tell, we've never formalized it, and some of the error procedures 
  rely on it.
  
- Added definitions for AFI, SAFI, AFI/SAFI, MP_REACH_NLRI, 
  MP_UNREACH_NLRI. This might end up being the wedge that pulls all of 
  RFC 4760 along, who knows.
    
To do and/or not done:

- In the FSM, the description of an UpdateMsgErr event in Established 
  state is wrong now. This wasn't fixed in RFC 7606, and our FSM needs
  more work, so I've opened #140 to track, but not otherwise addressed
  it.
  
- Section 8 ("Guidance for Authors of BGP Specifications") isn't 
  integrated. 
  
- The philosophical overview of Section 1 isn't integrated. It might 
  be worth creating an appendix talking about the error-handling
  philosophy, to retain this information, since it's non-obvious to
  those who didn't live through it. That might also be a place to 
  put the Section 8 material.
  
- Because not all of 7606 is integrated, and especially not the various
  attribute updates for non-4271 attributes, some fancy footwork may be
  needed with "updates" description text. I stubbed in a beginning, but
  it will need polishing.
  
## Version 04

- Add references to RFC 6793 ("BGP Support for Four-Octet Autonomous 
  System (AS) Number Space") from all the parts of the spec that it
  touches. (Issue #18)
  
- Merge RFC 7607, "Codification of AS 0 Processing". (Issue #20) As 
  part of this, also introduced a new top-level section, "Protocol
  Invariants". For now, this is the home for the definition of the
  system's own AS number (this previously was not defined!). It 
  seems likely we will find more things to put in this section; if
  it ends up holding only the one definition we can look for a place
  to demote it, if wanted.

- Merge RFC 9072, "Extended Optional Parameters Length for BGP 
  OPEN Message". This also obsoletes RFC 9072. (Issue #24) 
  
- Merge RFC 9774, "Deprecation of AS_SET and AS_CONFED_SET in BGP".
  (Issue #47) This required substantial restructuring of the aggregation
  procedures. RFC 4271's aggregation description relied on construction
  of AS_SETs, now deprecated. The replacement algorithm collapses to
  "find the longest leading sequence". 

- Merge RFC 4486, "Subcodes for BGP Cease Notification Message".
  (Issue #147)
    
- Changed the definition of AGGREGATOR from containing an IPv4 address
  to containing a BGP Identifier. This finesses the lack of an
  IPv6-specific encoding and is barely a normative change, since the
  previous definition already stated that the address SHOULD be the BGP
  Identifier. One can also view this as fixing a long-standing
  specification defect, since a BGP Identifier has not been required to
  be an IP address since RFC 6286. (Issue #150)

## Version 05

- Fixed two lingering places where BGP Identifier was described
  as an IP address, that were missed during RFC 6286 integration.
  (Issue #154)

- Got rid of the mandatory/discretionary/well-known taxonomy, 
  while retaining "optional" and "transitive". Instead of relying
  on the taxonomy to tell people how to set the Optional, Transitive,
  and Partial bits for any of the mandatory attributes, spell out
  the concrete requirements where the attributes are defined.
  (Issue #49) (Issue #55) (Issue #138) (Issue #139)
  
## Version 06

- Renamed "Unsupported Capability" to "Required Capability Not 
  Received". (Issue #158)
  
- Integrated RFC 5492, "Capabilities Advertisement with BGP-4".
  This also obsoletes RFC 5492. (Issue #160) Capabilities are now
  mandatory other than for backward compatibility; they're 
  necessary for four-octet ASN support.
  
- Integrated RFC 6793, "BGP Support for Four-Octet Autonomous 
  System (AS) Number Space". This also obsoletes RFC 6793. (Issue #164)
  There is one normative change vs. RFC 6793, which is that support for
  the compatibility mode is made optional. A non-normative change is
  that much of the explanatory material was not carried forward. Section
  5 ("Handling BGP Communities") is only advisory and was also not
  carried forward. 
  
To do and/or not done:

- No changes were made to the FSM as part of the integration of RFC 6793. 
  Some FSM text still reflects assumptions from the 2-octet ASN era and
  will be reviewed separately as part of a planned FSM update.
  
## Version 07

- Integrated RFC 4760, "Multiprotocol Extensions for BGP-4".
  (Issue #163)(Issue #59)(Issue #185) The document is reframed
  using MP-BGP as the first-class encoding; it's described as being
  preferred (though not mandatory) for AFI/SAFI 1/1, and the RFC 4271
  encoding is moved to a backward compatibility section. 
  
- Defined "key". (Issue #52)

- Strongly discourage the use of the legacy encoding, while leaving it
  specified and legal. (Issue #57)
  
- Fixed RFC 4760 errata. (Issue #168)(Issue #201)(Issue #202)(Issue #203)
  (Issue #205)

- Defined and mandated EoR. (Issue #170)

- Added CAR as an example. (Issue #186)

- Clarified that keepalives are only needed if the session is quiet.
  (Issue #211)
  
- Got rid of the acronym "PIB" for "Policy Information Base". 
  (Issue #213)(Issue #80)
  
- Got rid of "overlapping routes" never-implemented rule. 
  (Issue #214)(Issue #95)(Issue #91)

- Removed the vestigial remaining part of the "Information Reduction"
  section. (Issue #217) Once done, also changed several mentions of
  "aggregation and information reduction" to just "aggregation".

- Added robustness rules for when an update combines announcements and
  withdrawals, and/or old and new NLRI encodings. (Issue #218)(Issue #167)
  
- Restored RFC 7606's rule for an UPDATE message with multiple
  attribute errors (RFC 7606 Section 3, item h), which had not been
  carried over, in a shorter but equivalent form. (Issue #222)

## Version 08

- Reference RFC 4724 (Graceful Restart) from the points in the 
  FSM that it modifies, and from the connection collision 
  section. (Issue #15)
  
- Add the tie-breakers from RFC 4456, Section 9. This has the 
  effect of changing the lettered list -- CLUSTER_LIST length
  is now item (g) and lowest peer address has become item (h).
  (Issue #64)
  
- Correct a minor bug in the definition of the AS_PATH aggregation 
  algorithm. (Issue #96)

- Make the description of ORIGIN less dated. Also add a short
  appendix talking about its history; the appendix is likely to evolve
  or even be deleted as the document progresses. Removed the
  long-standing recommendation that ORIGIN values not be modified by
  transit speakers. This is a normative change. (Issue #105)
  (Issue #261)
  
- Supply a definition for best path/bestpath. (Issue #135)

- Strengthen requirement for conformance to preferred capability
  encoding to MUST; downgrade requirement for accepting non-preferred
  encoding to SHOULD. This is a (minor) normative change. (Issue #159)

- Move Routing Table definition to Definitions section; also
  tighten it up a bit. (Issue #172)

- Several clarity/readability improvements. (Issue #174)

- Mention what AS_PATH prepending is used for. (Issue #175)

- Document "always compare med" (as an option that MAY be provided
  but MUST be disabled by default). (Issue #176)

- Don't re-specify the Decision Process (badly!) in the Fatal 
  Error Handling section; instead, describe the consequences.
  Also adds another reference to Graceful Restart. (Issue #177)

- Remove the AFI/SAFI disable error handling strategy. This is a
  normative change, but it appears to be a never-implemented feature.
  (Issue #178)

- In AS_PATH error handling, distinguish between semantic and
  syntactic errors. This includes a normative change; see the
  GitHub issue for full details. (Issue #179)
  
- Reference RFC 5065 (Confederations) from LOCAL_PREF and MED,
  in some cases where it modifies their handling. (Issue #180)

- Any BGP message resets the hold timer, not just certain 
  types. This is nominally a normative change, but I believe in this
  case the spec was incorrect. (Issue #181)

- Rewrite RIB conceptual description for greater accuracy and 
  brevity. (Issue #183)

- MIB sentence was severely outdated. Deleted it. (Issue #190)

- Correct a conflict between SHOULD and MUST for the same
  essential requirement (port 179). This downgrades a MUST
  to a SHOULD to make the two consistent. (Issue #191)

- Editorial and proofreading fixes. (Issue #182)(Issue #187)
  (Issue #189)(Issue #192)
  
- Add a forward reference for sendholdtimer. (Issue #199)

- Get rid of talk of "feasible" and "unfeasible" routes. We
  never talk about routes in this way in practice, and the 
  document doesn't need these terms. (Issue #225)
  
- Keepalive interval can be < 1 sec after jitter is applied and
  that's OK. (Issue #229)
  
- Emphasize that route preference calculation must be 
  independent of other routes. This is often overlooked.
  (Issue #233)
  
- Consolidated path attribute definitions into the Path Attributes
  section, removing them from the Update format section. Previously,
  they were split across the two. This is not a normative change,
  but it is a relatively large part of the diff. (Issue #169)
  (Issue #257)
  
- Clean up naming of (legacy) Withdrawn Routes field (Issue #259)
  
- Clean up listing flag bit 4 as deprecated. (Issue #260)

## Version 09

# TCP Options that May Be Used with BGP {#tcpopts}

If a local system TCP user interface supports the TCP PUSH function,
then each BGP message SHOULD be transmitted with PUSH flag set.
Setting PUSH flag forces BGP messages to be transmitted to the
receiver promptly.

If a local system TCP user interface supports setting the DSCP field
{{?RFC2474}} for TCP connections, then the TCP connection used by BGP
SHOULD be opened with bits 0-2 of the DSCP field set to 110 (binary).

An implementation MUST support the TCP MD5 option {{RFC2385}}.

# Security Considerations

A BGP implementation MUST support the authentication mechanism
specified in RFC 2385 {{RFC2385}}.  The authentication provided by this
mechanism could be done on a per-peer basis.

BGP makes use of TCP for reliable transport of its traffic between
peer routers.  To provide connection-oriented integrity and data
origin authentication on a point-to-point basis, BGP specifies use of
the mechanism defined in RFC 2385.  These services are intended to
detect and reject active wiretapping attacks against the inter-router
TCP connections.  Absent the use of mechanisms that effect these
security services, attackers can disrupt these TCP connections and/or
masquerade as a legitimate peer router.  Because the mechanism
defined in the RFC does not provide peer-entity authentication, these
connections may be subject to some forms of replay attacks that will
not be detected at the TCP layer.  Such attacks might result in
delivery (from TCP) of "broken" or "spoofed" BGP messages.

The mechanism defined in RFC 2385 augments the normal TCP checksum
with a 16-byte message authentication code (MAC) that is computed
over the same data as the TCP checksum.  This MAC is based on a one-
way hash function (MD5) and use of a secret key.  The key is shared
between peer routers and is used to generate MAC values that are not
readily computed by an attacker who does not have access to the key.
A compliant implementation must support this mechanism, and must
allow a network administrator to activate it on a per-peer basis.

RFC 2385 does not specify a means of managing (e.g., generating,
distributing, and replacing) the keys used to compute the MAC.  RFC
3562 {{?RFC3562}} (an informational document) provides some guidance in
this area, and provides rationale to support this guidance.  It notes
that a distinct key should be used for communication with each
protected peer.  If the same key is used for multiple peers, the
offered security services may be degraded, e.g., due to an increased
risk of compromise at one router that adversely affects other
routers.

The keys used for MAC computation should be changed periodically, to
minimize the impact of a key compromise or successful cryptanalytic
attack.  RFC 3562 suggests a crypto period (the interval during which
a key is employed) of, at most, 90 days.  More frequent key changes
reduce the likelihood that replay attacks (as described above) will
be feasible.  However, absent a standard mechanism for effecting such
changes in a coordinated fashion between peers, one cannot assume
that BGP-4 implementations complying with this RFC will support
frequent key changes.

Obviously, each should key also be chosen to be difficult for an
attacker to guess.  The techniques specified in RFC 1750 for random
number generation provide a guide for generation of values that could
be used as keys.  RFC 2385 calls for implementations to support keys
"composed of a string of printable ASCII of 80 bytes or less."  RFC
3562 suggests keys used in this context be 12 to 24 bytes of random
(pseudo-random) bits.  This is fairly consistent with suggestions for
analogous MAC algorithms, which typically employ keys in the range of
16 to 20 bytes.  To provide enough random bits at the low end of this
range, RFC 3562 also observes that a typical ACSII text string would
have to be close to the upper bound for the key length specified in
RFC 2385.

BGP vulnerabilities analysis is discussed in {{RFC4272}}.

# IANA Considerations {#iana}

## Path Attribute Flags

IANA is requested to create a registry called "BGP Path Attribute Flags"
within the "Border Gateway Protocol (BGP) Parameters" group. The allocation
policy is Standards Action.

Bits 0-3 are defined in {{updatefmt}}. Bit 4, marked deprecated, was
proposed in draft-ietf-idr-optional-transitive-02 and later removed in
draft-ietf-idr-optional-transitive-04, but not before at least one known
implementation had shipped. At the time of writing, it is not considered
safe to assign.

| Bit Position | Name            | Reference       |
|--------------|-----------------|-----------------|
| 0            | Optional        | (this document) |
| 1            | Transitive      | (this document) |
| 2            | Partial         | (this document) |
| 3            | Extended Length | (this document) |
| 4            | Deprecated (was introduced in draft-ietf-idr-optional-transitive-03 as "Neighbor-Complete") | (this document) |
| 5-7          | Unassigned                        |

##  Message Types

All the BGP messages contain an 8-bit message type, for which IANA
has created and is maintaining a registry entitled "BGP Message
Types".  IANA is requested to update its reference to this document.
This document defines the following message types:

|Name          | Value  |   Definition     |
|--------------|--------|------------------| 
|OPEN          |  1     | See {{openfmt}}  |
|UPDATE        |  2     | See {{updatefmt}}  | 
|NOTIFICATION  |  3     | See {{notifyfmt}}  | 
|KEEPALIVE     |  4     | See {{keepalivefmt}}  | 

Future assignments are to be made using the Standards Action process
defined in {{RFC8126}}.  Assignments consist of a name and the value.

## Path Attribute Types

The BGP UPDATE messages may carry one or more Path Attributes, where
each Attribute contains an 8-bit Attribute Type Code.  IANA is
already maintaining such a registry, entitled "BGP Path Attributes".
This document defines the following Path Attributes Type Codes:

| Name              | Value   | Definition        |
|-------------------|---------|--------------------
| ORIGIN            |  1      | See {{origin}} |
| AS_PATH           |  2      | See {{aspath}} | 
| NEXT_HOP          |  3      | See {{legacynexthop}} | 
| MULTI_EXIT_DISC   |  4      | See {{med}} |
| LOCAL_PREF        |  5      | See {{localpref}} |
| ATOMIC_AGGREGATE  |  6      | See {{atomic}} |
| AGGREGATOR        |  7      | See {{aggregator}} |
| MP_REACH_NLRI     | 14      | See {{mpreach}} |
| MP_UNREACH_NLRI   | 15      | See {{mpunreach}} |
| AS4_PATH          | 17      | See {{as4path}} |
| AS4_AGGREGATOR    | 18      | See {{as4agg}} |

These codes have already been allocated by IANA; their reference 
should be updated to this document. 

Future assignments are to be made using the Standards Action process
defined in {{RFC8126}}.  Assignments consist of a name and the value.

## Error Codes

The BGP NOTIFICATION message carries an 8-bit Error Code, for which
IANA has created and is maintaining a registry entitled "BGP Error
(Notification) Codes".  This document defines the following Error Codes:

| Name                      | Value  | Definition
|---------------------------|--------|--------------|
| Message Header Error      | 1      | {{msgheadererr}}  |  
| OPEN Message Error        | 2      | {{openmsgerr}}  |
| UPDATE Message Error      | 3      | {{updatemsgerr}}  |
| Hold Timer Expired        | 4      | {{holdtimerexperr}}  |
| Finite State Machine Error| 5      | {{fsmerr}}  |
| Cease                     | 6      | {{ceaseerr}}  |

Future assignments are to be made using the Standards Action process
defined in {{RFC8126}}.  Assignments consist of a name and the value.

## Error Subcodes

The BGP NOTIFICATION message carries an 8-bit Error Subcode, where
each Subcode has to be defined within the context of a particular
Error Code, and thus has to be unique only within that context.

IANA has created and is maintaining a set of registries, "BGP Error
Subcodes", with a separate registry for each BGP Error Code.  Future
assignments are to be made using the Standards Action process defined in
{{RFC8126}}.  Assignments consist of a name and the value.

IANA maintains a subregistry below the BGP Error Subcodes registry
called "Message Header Error subcodes". IANA is requested to rename this
subregistry "BGP Message Header Error subcodes". This document defines
the following BGP Message Header Error subcodes:

| Name                         | Value | Definition
|------------------------------|-------|------------------|
| Unspecific                   | 0     | See {{msgheadererr}}  |
| Connection Not Synchronized  | 1     | See {{msgheadererr}}  |
| Bad Message Length           | 2     | See {{msgheadererr}}  |
| Bad Message Type             | 3     | See {{msgheadererr}}  |

IANA maintains a subregistry below the BGP Error Subcodes registry
called "OPEN Message Error subcodes". IANA is requested to rename this
subregistry "BGP OPEN Message Error subcodes". This document defines 
the following OPEN Message Error subcodes:

| Name                          | Value | Definition      |
|-------------------------------|-------|-----------------| 
| Unspecific                    | 0     | See {{openmsgerr}} |
| Unsupported Version Number    | 1     | See {{openmsgerr}} |
| Bad Peer AS                   | 2     | See {{openmsgerr}} |
| Bad BGP Identifier            | 3     | See {{openmsgerr}} |
| Unsupported Optional Parameter| 4     | See {{openmsgerr}} |
| [Deprecated]                  | 5     | See {{RFC4271}} Appendix A  |
| Unacceptable Hold Time        | 6     | See {{openmsgerr}} |
| Required Capability Not Received | 7  | See {{caperror}} |

IANA maintains a subregistry below the BGP Error Subcodes registry
called "UPDATE Message Error subcodes". IANA is requested to rename this
subregistry "BGP UPDATE Message Error subcodes". This document defines 
the following UPDATE Message Error subcodes:

| Name                             |Value | Definition      |
|----------------------------------|------|-----------------|
| Unspecific                       |  0   | See {{updatemsgerr}} |
| Malformed Attribute List         |  1   | See {{updatemsgerr}} |
| Unrecognized Well-known Attribute (deprecated)|  2   | See {{updatemsgerr}} |
| Missing Well-known Attribute  (deprecated)    |  3   | See {{updatemsgerr}} |
| Attribute Flags Error (deprecated)            |  4   | See {{updatemsgerr}} |
| Attribute Length Error (deprecated)           |  5   | See {{updatemsgerr}} |
| Invalid ORIGIN Attribute (deprecated)         |  6   | See {{updatemsgerr}} |
| [Deprecated]                     |  7   | See {{RFC4271}} Appendix A  |
| Invalid NEXT_HOP Attribute (deprecated)       |  8   | See {{updatemsgerr}} |
| Optional Attribute Error (deprecated)         |  9   | See {{updatemsgerr}} |
| Invalid Network Field            | 10   | See {{updatemsgerr}} |
| Malformed AS_PATH (deprecated)                | 11   | See {{updatemsgerr}} |

RFC 6608 created the registry "BGP Finite State Machine Error Subcodes".
IANA is requested to update the reference in that registry (both overall,
and individual code points) to this document.

RFC 4486 created the registry "BGP Cease NOTIFICATION message subcodes".
IANA is requested to update the reference in that registry (both overall,
and individual code points that reference RFC 4486) to this document.

## AS_PATH Segment Types

IANA is requested to create a registry called "BGP AS_PATH Segment Types"
within the "Border Gateway Protocol (BGP) Parameters" group. The allocation
policy is Standards Action.

Values 0 and 255 are reserved. Values 1 and 2 are defined in
{{aspath_segtypes}}. The values 3 and 4, defined in {{RFC5065}} are also
included. (Note that it is not an error that the order of SET and
SEQUENCE are reversed between the respective types.) 

| Name  |  Value | Reference | 
|-------|-----------------------------------------------------|
| Reserved | 0 | This Document |
| AS_SET (deprecated) | 1 |  This Document |
| AS_SEQUENCE | 2 | This Document |
| AS_CONFED_SEQUENCE | 3 | {{RFC5065}} |
| AS_CONFED_SET (deprecated) | 4 | {{RFC5065}} |
| Reserved | 255 | This Document |

## BGP OPEN Optional Parameter Types

With the publication of RFC 9072, IANA assigned value 255 as the
Extended Length type code in the "BGP OPEN Optional Parameter Types"
registry. With the publication of this document, RFC 9072 will be
obsoleted; thus, IANA is requested to update the reference to refer to
this document.

## Registrations from RFC 5492

IANA maintains a registry called "Capability Codes" whose reference 
is RFC 5492. Since this document obsoletes RFC 5492, IANA is requested
to update the reference to this document.

IANA is requested to update the reference for Capabilities in the 
BGP OPEN Optional Parameter Types registry to reference this document.

## References to BGP Specification

IANA is requested to update all references to RFC4271 in the "Border
Gateway Protocol (BGP) Parameters" registry group to refer to this
document.

IANA is requested to replace all references to RFC 4271 in the IP Flow
Information Export (IPFIX) Entities registry group at
https://www.iana.org/assignments/ipfix with references to this document.

<!--
# Aggregation

RFC 4271's aggregation rules were seldom implemented as written (basic
aggregation was pervasively implemented. "Complex" from the appendix was
not) and almost never used in practice. This specification simplifies
aggregation, to document only the implemented and practiced procedures. 

etc

-->

# Notes

## On the ORIGIN Path Attribute {#origin_notes}

The ORIGIN attribute's original purpose related to the insertion of the
then-new BGP protocol into an Internet that was routed using the EGP
protocol and various ad-hoc methods; the different codes expressed,
roughly, the perceived reliability of the associated route, and in
particular, the confidence level that it led to a loop-free path.

In the modern Internet, this purpose has long since been eclipsed, but
the ORIGIN attribute remains part of the protocol. Some operators choose
to use it as a coarse metric to influence route selection. The value is
modified by some operators as part of local routing policy and thus may
not be consistent with the value announced by the route's originator or
even the one announced by intermediate autonomous systems.

There is no firm requirement on the selection of ORIGIN values for
routes imported or redistributed from other protocols (including but not
limited to static configuration). One reasonable choice is to assign
the value IGP unless configured otherwise.
