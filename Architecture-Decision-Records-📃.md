# 2023-11-29 Error toasts have to be dismissed manually

## Status

Proposed.

## Context

Information relevant for the user is displayed in toasts which after a custom set timeout close automatically.

## Decision

A timeout set for toasts that contain error messages will be ignored. Such toasts can only be closed manually by clicking the close button.

## Consequences

* (+) The user is forced to handle error messages and thus is more aware of errors that occur.

# 2023-11-07 Plugin-based architecture

## Status

Accepted.

## Context

With recurring requirements, a desire grows to avoid repetition and reuse components. This can be implemented with a plugin-based architecture to create new map clients and have the most common features already done.

## Decision

An architecture for the client has been designed that models how we get to re-use functionality without re-writing it while still being open for extensions. The following graphic explains the architecture in further detail.

![polar-2-architecture](https://github.com/Dataport/polar/assets/108349707/70090841-051c-44a7-8fde-2a9252a5d2ef)

## Consequences

* (+) Higher quality of features since multiple parties use them.
* (+) Implement once, use multiple times.
* (+) Parts are easier to exchange/develop, and not all clients are required to update immediately.
* (-) More difficult to understand the codebase.

# 2023-11-07 We write ADRs from now on

## Status

Accepted.

## Context

As time goes by, it becomes unclear whether architectural decisions have been made accidentally or on purpose, and, if on purpose, what the motivations were.

## Decision

From now on, all greater or debatable architectural decisions shall be denoted as an ADR within this document, like the "example ADR" you are currently reading. The used template is from [here](https://github.com/joelparkerhenderson/architecture-decision-record/tree/main/locales/en/templates/decision-record-template-by-michael-nygard). Also, questions arising about architecture shall be answered in such an ADR format to procude future references.

## Consequences

* (+) Architecture decisions will become more transparent and understandable.
* (+) A truth base is defined and referencable.
* (-) Time needed for documentation.