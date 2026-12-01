---
title: "QLOG extensions for Multiple Paths in QUIC"
abbrev: "qlog-multipath"
category: info

docname: draft-huitema-quic-qlog-multipath-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "QUIC"
keyword:
 - QUIC
 - multipath
 - qlog
venue:
  group: "QUIC"
  type: "Working Group"
  mail: "quic@ietf.org"
  github: "huitema/qlog-multipath-extension"

author:
 -
    fullname: Christian Huitema
    organization: Private Octopus Inc.
    email: huitema@huitema.net
 -
    fullname: Yanmei Liu
    organization: Alibaba Inc.
    email: miaoji.lym@alibaba-inc.com
 -
    fullname: Altanai Bisht
    organization: Cisco Systems
    email: albisht@cisco.com
 -
    fullname: Noriyuki Kurosu
    organization: Individual
    email: 3p0rta26@gmail.com


normative:

   QUIC-TRANSPORT:
       RFC9000
   QUIC-MULTIPATH:
       RFC10069
   QLOG-MAIN:
       I-D.ietf-quic-qlog-main-schema
   QLOG-QUIC:
       I-D.ietf-quic-qlog-quic-events


informative:
  ANRW-2020:
    title: "Debugging QUIC and HTTP/3 with qlog and qvis"
    date: "2020"
    seriesinfo: "ANRW '20: Proceedings of the 2020 Applied Networking Research Workshop"
    author:
    -
      ins: R. Marx
    -
      ins: M. Piraux
    -
      ins: P. Quax
    -
      ins: W. Lamotte

...

--- abstract

The qlog specifications define structured logs for QUIC connections.
This draft extends the qlog specification for QUIC events. It adds
an optional Path ID element to the description of events, defines new events to log the
creation and management of multiple paths, and specifies the logging format
of new frames introduced in RFC 10069.

--- middle

# Introduction {#intro}

The QLOG drafts define the syntax of QLOG {{QLOG-MAIN}}
and the events and frames for logging QUIC events {{QLOG-QUIC}}
found in QUIC connections per {{QLOG-QUIC}}. The extensions to {{QUIC-TRANSPORT}} for
managing multiple paths for a QUIC connections are defined in {{QUIC-MULTIPATH}},
which introduces new concepts such as path, new events such as creating or
abandoning paths, and new frames for managing traffic when using multiple
paths.

This draft defines an extension to the QUIC events specification in
{{QLOG-QUIC}} to enable logging of QUIC connections that manage
multiple paths according to {{QUIC-MULTIPATH}}.

Debugging tools like qvis have proven very useful when debugging QUIC implementations
(see {{ANRW-2020}}). This document provides a standard way to add specific information
in QLOG traces so updated tools can properly represent QUIC connections that use
multiple paths according to {{QUIC-MULTIPATH}}. For example, a key function of these
tools is to correlate packet departures and the arrival of the corresponding
acknowledgement. For plain QUIC connections, this can be done by examining
packet numbers. With multipath, there is a packet number space per path, and
correlation for 1RTT packets requires examining both packet numbers
and the ID of the path on which the
packet was sent. The required logging information is defined in this document.

This document defines how a path ID can be added to event headers in {{path-id-def}},
adds events describing the management of paths in {{mp-events}},
explains the effects of adding a path ID to events defined in
{{QLOG-QUIC}} in {{add-path-id}},
specifies the logging of multipath specific frames in {{multipath-frames}},
and that of the multipath transport parameter in {{mp-parameters}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Event Schema Definition {#event-schema}

This document extends the `quic` namespace of
{{QLOG-QUIC}} to cover the multipath extension
defined in {{QUIC-MULTIPATH}}. The event schema URN for this extension is
`urn:ietf:params:qlog:events:quic#multipath`. The fragment `multipath`
identifies the extension within the `quic` namespace, as specified in
{{Section 8.1 of QLOG-MAIN}}.


## Draft Event Schema Identification

This section is to be removed before publishing as an RFC.

Only implementations of the published RFC can use the unversioned URN
defined in {{event-schema}}. Until such an RFC exists,
implementations MUST NOT identify themselves as using this URI.

Implementations of draft versions of this document MUST
append a hyphen and the corresponding draft number to that URN. For
exampledraft 00 of this document is identified using the URI
`urn:ietf:params:qlog:events:quic#multipath-00`.

# Adding a path identifier to event headers {#path-id-def}

Managing multiple paths per connection requires identifying these paths.
Per {{QUIC-MULTIPATH}}, this is done using a path ID. This path ID
will be added to events as specified in {{mp-events}} and {{add-path-id}}.
Each of these events MUST include the following field in its top-level
`Event` map alongside `time`, `name`, and `data`
({{Section 7 of QLOG-MAIN}}).

~~~ cddl
MultipathEventFields = (path_id: uint32)
~~~

`path_id` identifies the path ID as defined  in {{QUIC-MULTIPATH}}. It
is scoped to the connection and represented by a `uint32` in the log.

`path_id` is distinct from qlog's `tuple` / `tuple_id`. A path ID identifies a
logical QUIC path; multiple path IDs can use the same 4-tuple, and one Path ID
can use a new 4-tuple after migration. Implementations MUST NOT infer a path
ID from a tuple identifier.  Tuple details can
be recorded with `quic:tuple_assigned` (see {{QLOG-QUIC}}).

The top-level `path_id` field gives tools one place to find the path ID
across packet, recovery, and path management events. For example, the
field stays in the same place when a `packet_lost` event omits the optional
packet header. The base qlog schema also uses an optional top-level
`tuple` field to associate an event with a network tuple
({{Section 7.2 of QLOG-MAIN}}).
{{add-path-id}} describes when existing QUIC events include `path_id`.


# Multipath specific events and event extensions {#mp-events}

The three events in this section have Base importance. They record
changes to the paths of a connection as seen by the endpoint. Packet
events record the frames that carry path management signals. A single
change can involve several frames, and a local decision can precede the
first frame that signals it.

All the events described in this section affect a single path. The
corresponding `path_id` MUST be included in the respective event headers,
as specified in {{path-id-def}}.

The event data types extend the qlog main schema as follows. The
optional `error_code` and `sequence_number` fields use the qlog
`uint64` type. Their values are limited to 0 through 2^62 - 1 by
{{Sections 4.2 and 4.3 of QUIC-MULTIPATH}}.

~~~ cddl
$ProtocolEventData /= QUICPathCreated / QUICPathAbandoned /
                      QUICPathStatusUpdated
~~~

## path_created

`quic:path_created` is emitted once when the endpoint starts using a Path ID
for a new path. For an additional path, the client logs the event when it
initiates the path and the server logs it when it accepts the attempt and
sets up the path locally ({{Section 3.1 of QUIC-MULTIPATH}}). Validation can
still be pending. For the initial path, the endpoint logs the event with
`path_id` 0 when the handshake completes with multipath negotiated.
Issuing connection IDs for future paths alone does not trigger this event.
Migration to a new tuple retains the existing Path ID and can be logged
with `quic:migration_state_updated`.

~~~ cddl
QUICPathCreated = {
    * $$quic-pathcreated-extension
}
~~~

## path_abandoned

`quic:path_abandoned` is emitted once when the endpoint abandons the
indicated Path ID under {{Section 3.4 of QUIC-MULTIPATH}}. The `initiator` is
`local` when the endpoint decides to close the path and `remote` when it
acts on the peer's PATH_ABANDON. These values use the `Initiator` type
from {{QLOG-QUIC}}. If known, `error_code` records
the numeric PATH_ABANDON error code for that decision.

An unused Path ID can be abandoned without a preceding `path_created`.
A repeated or reciprocal PATH_ABANDON and the eventual release of retained
path state do not produce additional abandonment events.

~~~ cddl
QUICPathAbandoned = {
    initiator: Initiator
    ? error_code: uint64 .le 4611686018427387903
    * $$quic-pathabandoned-extension
}
~~~

## path_status_updated

`quic:path_status_updated` is emitted when the endpoint changes the path
usage preference it advertises (`initiator` is `local`), or records a
change in the peer's advertised preference
(see {{Section 3.3 of QUIC-MULTIPATH}}). In the latter case,
`initiator` is `remote`.

`new` gives the updated preference. If included, `old` gives the previous
preference for the same Path ID and initiator. Omit `old` when no previous
preference is known. The first advertisement can precede path creation.
`sequence_number`, if present, is the Path Status Sequence Number of the
advertisement. An ignored out-of-order or duplicate advertisement, or a
newer advertisement that repeats the current preference, produces no
status change event ({{Section 4.3 of QUIC-MULTIPATH}}).

~~~ cddl
QUICPathStatusUpdated = {
    initiator: Initiator
    ? old: QUICPathStatus
    new: QUICPathStatus
    ? sequence_number: uint64 .le 4611686018427387903
    * $$quic-pathstatusupdated-extension
}

QUICPathStatus = "available" / "backup"
~~~

## Example

In this excerpt from a client's event list, the client opens path 1.
It then receives the peer's first preference for path 1 in a packet on
path 0. Later the client abandons path 1 at the application's request.

~~~ json
[
  { "time": 12.0, "name": "quic:path_created",
    "path_id": 1, "data": {} },
  { "time": 18.0, "name": "quic:path_status_updated",
    "path_id": 1, "data": { "initiator": "remote", "new": "backup",
                            "sequence_number": 0 } },
  { "time": 97.0, "name": "quic:path_abandoned",
    "path_id": 1, "data": { "initiator": "local",
                            "error_code": 62 } }
]
~~~

# Add a Path ID to existing QUIC events {#add-path-id}

Until the logging endpoint has both sent and received the `initial_max_path_id`
transport parameter on this connection ({{Section 2 of QUIC-MULTIPATH}}),
it MUST omit the top-level `path_id` from every event. During this exchange,
`quic:parameters_set` can record the advertised value in `data.initial_max_path_id`,
as described in {{mp-parameters}}.

After the support for multiple path is negotiated, packet events for 1 RTT
packets MUST include the `path_id`.
Packet events for types other than 1-RTT (e.g., 0-RTT, Initial,
Handshake, Retry, and Version Negotiation) MUST omit the field.

Once multipath support has been negotiated, implementations MUST include
`path_id` in a non-packet event that describes a single known path,
including path 0.
They MUST omit the field for connection-wide events or when the path is unknown.

An omitted `path_id` does not imply path 0. An implementation MAY
place `path_id` in `common_fields` only when the same value applies to every
event in that trace, following the common-field rules in {{QLOG-MAIN}}.

The event-level field identifies the path on which the event's packet or
operation applies. A Path ID carried inside a frame remains a frame field and
can identify a different path. For example, a packet sent on path 0 can carry
a PATH_ACK frame acknowledging packets from path 1; the event has
`path_id: 0`, while the PATH_ACK frame has `path_id: 1`.

The field applies to the following existing events in the `quic` namespace
when the stated path context is known:

| Event | Meaning of `path_id` |
| --- | --- |
| `packet_sent`, `packet_received` | Path carrying the packet. |
| `packet_lost` | Path carrying the lost packet. |
| `marked_for_retransmit` | Original sending path of the packet whose data is marked for retransmission (see {{cross-path-retransmission}}). |
| `packet_dropped`, `packet_buffered` | Path associated with the packet, if it can be identified at that point. |
| `packets_acked` | Path of the acknowledged packets, not the path carrying the ACK or PATH_ACK frame. Implementations MUST split events when acknowledged packets belong to different paths. |
| `recovery_metrics_updated`, `recovery_parameters_set` | Path whose recovery or congestion-control values are reported. |
| `congestion_state_updated`, `ecn_state_updated`, `timer_updated` | Path whose state or timer changed. Omit it for a connection-wide update. |
| `mtu_updated`, `spin_bit_updated` | Path whose MTU or spin-bit state changed. |
| `connection_id_updated` | Path associated with the connection ID being updated. |
| `tuple_assigned` | Path only when the tuple assignment is for one specific Path ID; the tuple itself remains identified by `tuple_id`. |
| `migration_state_updated` | Path being migrated. Its Path ID remains the same as the tuple changes during migration. |
| `frames_parsed`, `frames_created` | Path associated with the packet or packets. Implementations MUST split an event if its packet numbers span different paths. Omit `path_id` for frames created before a path is selected. |

A path-management event identifies the affected path in its event header.
For example, an endpoint that abandons path 1 logs `quic:path_abandoned`
with `path_id` 1. If it later sends the PATH_ABANDON frame on path 0,
the `quic:packet_sent` event has `path_id` 0 and the frame object has
`path_id` 1.

The field is outside `data`, so existing QUIC event data definitions do not
need to be copied or redefined for each event. The table above specifies the
event-by-event semantics and applicability of the common field.
{{mp-events}} defines the new events. {{multipath-frames}}
defines the frame encodings.

## Correlating 1-RTT packet events across paths

Every event that identifies a specific 1-RTT packet MUST carry its
event-level `path_id`, even on path 0. For the packet number spaces
in {{Section 1 of QUIC-MULTIPATH}}, match 1-RTT events by
(`path_id`, `packet_number`) within one connection and sending direction.

The client logs two sends and one loss.

~~~ json
[
  { "time": 10.0, "name": "quic:packet_sent", "path_id": 0,
    "data": { "header": {
      "packet_type": "1RTT", "packet_number": 42 } } },
  { "time": 11.0, "name": "quic:packet_sent", "path_id": 1,
    "data": { "header": {
      "packet_type": "1RTT", "packet_number": 42 } } },
  { "time": 90.0, "name": "quic:packet_lost", "path_id": 0,
    "data": { "header": {
      "packet_type": "1RTT", "packet_number": 42 } } }
]
~~~

The server logs one receive event.

~~~ json
{ "time": 25.0, "name": "quic:packet_received", "path_id": 1,
  "data": { "header": {
    "packet_type": "1RTT", "packet_number": 42 } } }
~~~

The server's receive event matches the client's send event for `(1, 42)`.
The client's loss event matches its send event for `(0, 42)`.

## Cross-path retransmission {#cross-path-retransmission}

In `quic:marked_for_retransmit`, `path_id` identifies the path that carried
the lost packet, and in `quic:packet_sent`, it identifies the path carrying
the new packet with the retransmitted data.

For example, if a packet sent on path 1 is declared lost and its STREAM data is
retransmitted on path 0, the `quic:packet_lost` and `quic:marked_for_retransmit`
events both use `path_id` 1, while the `quic:packet_sent` event for the
retransmission uses `path_id` 0.

## Logging validation during migration

Path validation applies to the network tuple, as described in
{{Section 3.1 of RFC10069}} and {{Section 8.2 of RFC9000}}. When an
endpoint probes a candidate tuple for migration of an existing path, it
can log the probe using the `probing_*` states of
`quic:migration_state_updated`. The event-level `path_id` identifies the
path, and `data.tuple_id` can identify the candidate tuple. Use
`quic:tuple_assigned` to record the tuple details.

`probing_successful` records that the endpoint received a matching
`PATH_RESPONSE` for the probe and can consider the tuple for migration.
`migration_complete` records completion of the switch to that tuple.
The Path ID stays the same throughout the migration
({{Section 3.1.2 of RFC10069}}).

In this excerpt, a client probes a new tuple `t1` for path 1 and then
completes migration to it. The probing result and the migration result
are separate states of the same event type.

~~~ json
[
  { "time": 30.0, "name": "quic:tuple_assigned", "path_id": 1,
    "data": {
      "tuple_id": "t1",
      "tuple_local": { "address_v4": { "ip": "192.0.2.2", "port": 44300 } },
      "tuple_remote": { "address_v4": { "ip": "198.51.100.1", "port": 443 } }
    } },
  { "time": 30.1, "name": "quic:migration_state_updated", "path_id": 1,
    "data": { "new": "probing_started", "tuple_id": "t1" } },
  { "time": 45.0, "name": "quic:migration_state_updated", "path_id": 1,
    "data": { "new": "probing_successful", "tuple_id": "t1" } },
  { "time": 48.0, "name": "quic:migration_state_updated", "path_id": 1,
    "data": { "new": "migration_complete", "tuple_id": "t1" } }
]
~~~

## Adding a path on a validated tuple

An endpoint can reuse a previously validated tuple for a new Path ID
({{Section 3.1 of RFC10069}}). In this client trace, path 0 already uses
validated tuple `t0`. The client opens path 1 using the same local and
remote IP addresses and UDP ports. Both paths can remain active.
The client logs `quic:path_created` for path 1 and uses
`quic:tuple_assigned` to associate path 1 with the existing tuple `t0`.

~~~ json
[
  { "time": 12.0, "name": "quic:path_created", "path_id": 1, "data": {} },
  { "time": 12.1, "name": "quic:tuple_assigned", "path_id": 1,
    "data": {
      "tuple_id": "t0",
      "tuple_local": { "address_v4": { "ip": "192.0.2.1", "port": 44300 } },
      "tuple_remote": { "address_v4": { "ip": "198.51.100.1", "port": 443 } }
    } }
]
~~~

# Multipath transport parameter {#mp-parameters}

In `quic:parameters_set`, the `initial_max_path_id` field records the value
of the transport parameter defined in {{Section 2.1 of QUIC-MULTIPATH}}. Include
this field only if the endpoint identified by `initiator` advertised the
parameter.

~~~ cddl
$$quic-parametersset-extension //= (
    ? initial_max_path_id: uint32
)
~~~

## Example

In this excerpt from a client's event list, the client advertises a
maximum Path ID of 3 and the server advertises 1.

~~~ json
[
  { "time": 0.0, "name": "quic:parameters_set",
    "data": { "initiator": "local", "initial_max_path_id": 3 } },
  { "time": 31.2, "name": "quic:parameters_set",
    "data": { "initiator": "remote", "initial_max_path_id": 1 } }
]
~~~

# Multipath specific frames {#multipath-frames}

The following CDDL extends the `$QuicFrame` type socket defined in
{{Section 8.13 of QLOG-QUIC}}. These frame objects
can appear wherever a QUIC event records frames, including the `frames`
array of `quic:packet_sent` and `quic:packet_received`. The optional
`raw` field uses `RawInfo` from {{QLOG-MAIN}}.

Within a frame, `path_id` is the Path Identifier carried on the wire.
For example, a PATH_ACK sent on path 0 can acknowledge packets on path 1.
In that case the PATH_ACK object contains `"path_id": 1`.
QUIC variable-length integer fields are logged as decoded values within
the limits of {{QUIC-MULTIPATH}}.

~~~ cddl
$QuicFrame /= PathAckFrame / PathAbandonFrame / PathStatusFrame /
              PathNewConnectionIDFrame /
              PathRetireConnectionIDFrame /
              MaxPathIDFrame / PathsBlockedFrame /
              PathCIDsBlockedFrame
~~~

## PATH_ACK

Both wire types in {{Section 4.1 of QUIC-MULTIPATH}} use the frame type
`path_ack`. The `path_id` selects the packet number space being
acknowledged. As in the base `AckFrame`, `ack_delay` is expressed in
milliseconds after applying the ACK delay exponent. The `acked_ranges`
field contains decoded, inclusive packet number ranges. For example,
`[[40, 42], [48]]` acknowledges packets 40 through 42 and packet 48.

For wire type 0x3e, omit the ECN counts. For 0x3f, include all three
cumulative counts for the acknowledged path, including counts of zero.

~~~ cddl
PathAckFrame = { PathAckFields } /
               { PathAckFields, ect0: uint64, ect1: uint64,
                 ce: uint64 }

PathAckFields = (
    frame_type: "path_ack"
    path_id: uint32
    ? ack_delay: float32
    ? acked_ranges: [+ AckRange]
    ? raw: RawInfo
)
~~~

## PATH_ABANDON

For PATH_ABANDON (0x3e75), `path_id` identifies the path being closed.
The `error` field uses qlog transport error names, including `no_error`
for code 0. The four additional names below correspond to the codes in
{{Section 4.2.1 of QUIC-MULTIPATH}}. For a code with no known name, log
`"error": "unknown"` and include its numeric value in `error_code`.

~~~ cddl
PathAbandonFrame = {
    frame_type: "path_abandon"
    path_id: uint32
    error: $TransportError / CryptoError
    ? error_code: uint64
    ? raw: RawInfo
}

$TransportError /= "application_abandon_path" /      ; 0x3e
                   "path_resource_limit_reached" /   ; 0x3e75
                   "path_unstable_or_poor" /         ; 0x3e76
                   "no_cid_available_for_path"       ; 0x3e77
~~~

## PATH_STATUS_AVAILABLE and PATH_STATUS_BACKUP

The `frame_type` identifies the preference advertised for `path_id`.
Use `path_status_available` for 0x3e77 and `path_status_backup` for 0x3e76
({{Section 4.3 of QUIC-MULTIPATH}}).

~~~ cddl
PathStatusFrame = {
    frame_type: "path_status_available" / "path_status_backup"
    path_id: uint32
    sequence_number: uint64
    ? raw: RawInfo
}
~~~

## PATH_NEW_CONNECTION_ID and PATH_RETIRE_CONNECTION_ID

These frames use the fields of the base `NewConnectionIDFrame` and
`RetireConnectionIDFrame`, with an additional `path_id`. Both the
connection ID sequence number and the retirement threshold apply to the
indicated path ({{Sections 4.4 and 4.5 of QUIC-MULTIPATH}}). For
PATH_NEW_CONNECTION_ID (0x3e78), `connection_id_length`, when present,
is the length in bytes of the connection ID on the wire. For
PATH_RETIRE_CONNECTION_ID (0x3e79), the pair (`path_id`,
`sequence_number`) identifies the connection ID to retire.

~~~ cddl
PathNewConnectionIDFrame = {
    frame_type: "path_new_connection_id"
    path_id: uint32
    sequence_number: uint64
    retire_prior_to: uint64
    ? connection_id_length: uint8
    connection_id: ConnectionID
    ? stateless_reset_token: StatelessResetToken
    ? raw: RawInfo
}

PathRetireConnectionIDFrame = {
    frame_type: "path_retire_connection_id"
    path_id: uint32
    sequence_number: uint64
    ? raw: RawInfo
}
~~~

## MAX_PATH_ID, PATHS_BLOCKED, and PATH_CIDS_BLOCKED

MAX_PATH_ID (0x3e7a) advertises the largest acceptable Path ID in
`maximum`. PATHS_BLOCKED (0x3e7b) reports the Path ID limit in effect
at the sender in `limit`. Both fields represent the Maximum Path
Identifier on the wire. PATH_CIDS_BLOCKED (0x3e7c) identifies the path
that lacks an unused connection ID and reports the next connection ID
sequence number expected from the peer
({{Sections 4.6 and 4.7 of QUIC-MULTIPATH}}).

~~~ cddl
MaxPathIDFrame = {
    frame_type: "max_path_id"
    maximum: uint32
    ? raw: RawInfo
}

PathsBlockedFrame = {
    frame_type: "paths_blocked"
    limit: uint32
    ? raw: RawInfo
}

PathCIDsBlockedFrame = {
    frame_type: "path_cids_blocked"
    path_id: uint32
    next_sequence_number: uint64
    ? raw: RawInfo
}
~~~

## Example

In this packet sent on path 0, the PATH_ACK acknowledges packets on
path 1 and the PATH_CIDS_BLOCKED reports that the sender has run out
of connection IDs for path 2.

~~~ json
{
  "time": 16.5,
  "name": "quic:packet_sent",
  "path_id": 0,
  "data": {
    "header": { "packet_type": "1RTT", "packet_number": 90 },
    "frames": [
      { "frame_type": "path_ack", "path_id": 1,
        "acked_ranges": [[40, 42], [48]],
        "ect0": 4, "ect1": 0, "ce": 0 },
      { "frame_type": "path_cids_blocked", "path_id": 2,
        "next_sequence_number": 3 }
    ]
  }
}
~~~

# Security Considerations {#security}

The security and privacy considerations discussed in {{Section 14 of QLOG-MAIN}}
apply to this document as well.

# IANA Considerations {#iana}

This document registers a new entry in the "qlog event schema URIs"
registry defined in {{Section 15 of QLOG-MAIN}}.

Event schema URI:  `urn:ietf:params:qlog:events:quic#multipath`

Namespace:  `quic`

Event Types:  `path_created`, `path_abandoned`, `path_status_updated`

Description:  Event definitions related to the extensions to
the QUIC transport protocol defined in {{QUIC-MULTIPATH}}.

Reference:  {{mp-events}} of this document.

This document modifies the following QUIC events: `packet_sent`, `packet_received`, `packet_dropped`,
`packet_buffered`, `packets_acked`, `packet_lost`, `marked_for_retransmit`,
`recovery_metrics_updated`,
`recovery_parameters_set`, `congestion_state_updated`, `ecn_state_updated`,
`timer_updated`, `mtu_updated`, `spin_bit_updated`, `connection_id_updated`,
`tuple_assigned`, `migration_state_updated`, `frames_parsed`, and
`frames_created`.

This document adds the `initial_max_path_id` field to the
`parameters_set` event ({{mp-parameters}}).

--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
