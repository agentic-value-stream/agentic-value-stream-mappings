# Agentic Value Stream mappings

Bi-directional mapping assertions between the Agentic Value Stream concept and
each upstream authority.

## What a mapping is here

A mapping asserts how one semantic construct corresponds to another, and where
the correspondence stops. It is not a copy of the other side's content.

| Mapping | Target authority | Relationship |
|---|---|---|
| `enterprise-semantics-to-wsf.yaml` | World Semantic Foundation | Specialisation: AVS specialises the WSF Value Stream |
| `enterprise-semantics-to-opendea.yaml` | OpenDEA | Specialisation: AVS specialises the OpenDEA Value Stream |
| `agentic-value-stream-to-dea-value-streams.yaml` | TechNeHub Labs Value Stream catalog | Qualification: a catalogued value stream may qualify as AVS |

## Boundary assertions

Every mapping carries boundary assertions naming what the mapping does not
establish. These are the most load-bearing part of a mapping: they are what
stop a reader from inferring an equivalence that was never asserted.

## No vendoring

No upstream content is vendored here. Identifiers and official names are
referenced; schemas, examples, and conformance kits stay upstream under their
own licence.
