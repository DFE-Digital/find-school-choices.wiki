# Decision Log

Use the [template](https://github.com/DFE-Digital/find-school-choices/blob/main/docs/PROJECT-DECISION-TEMPLATE.md) to document decisions
---

Decision Ways of working - peer review

Status: Accepted

Date: 18/02/2025

Decider's: Spencer O'Hegarty and Aasim Ahmed

## Decision:

Favour walkthroughs than pull requests for larger pieces of work. 
Trunk-based development (push to `main` directly).
Allow the pipeline to tell us when something requires attention

## Description:

// TODO AASIM

## Context and Problem Statement

// TODO AASIM

## Decision Drivers

We are a small team that can communicate and want to minimise barriers to iterating.

## Considered Options

Feature branches - team not large enough

## Decision Outcome

Follow trunk-based development and see how we progress.

## Consequences

## More Information

[Overview of trunk-based development](https://trunkbaseddevelopment.com/)
---

**Status**: Accepted

**Date**: 11/02/2025

**Decider's**: Spencer O'Hegarty and Aasim Ahmed

**Decision:** Incorporate 'Clean-architectural' principles.

**Description:** The service is expected to be delivered in an agile manner which will necessiate the ability to eaily modify and scale the service at any time throughout the development lifecycle. The correct choice of architectural principles will be key to facilitating this outcome.

---

## Context and Problem Statement

Align with an approach throughout the development phase which will promote best-practices not least the separation of concerns, testability, flexibility, maintainability and scalability.

## Decision Drivers

Ensure adherence to a modern standards approach to software development.

## Considered Options

N-Tier
Mediator (Observer approach)

## Decision Outcome

The use of MediatR or creation of an in-house mediator-pattern approach would eliminiate the explicit use of a use-case interface and mapping constructs between layers. However, the reconcillation of requests to use-case behaviour is not defined explicitly (via the IOC container) therefore it has been agreed that the explicit intention aligned to an expected response would be un-clear and possibly make it harder to on-board.

N-tier is rejected outright .

Apply clean-architechtural principles where appropriate.
* It divides the system into layers, each with a specific responsibility, making the code easier to manage and understand;
* Allows isolation of business logic from external dependencies, facilitating cleaner unit tests;
* It allows the modification or replacement of components (like databases or UI frameworks) with minimal impact on the rest of the system;
* Clear boundaries and well-defined interfaces allows the straightforward maintainance and iteration of the codebase;
* It supports the growth of the application by keeping the architecture modular and organized.

## Consequences

Requirement to upskill
Potential for increased vebosity in the codebase

## More Information


