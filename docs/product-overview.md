# Product Overview

## Product intent

DCVoltSentinel is a condition-monitoring and predictive-maintenance product concept for industrial rectifiers, chargers, and DC backup systems. Its intended purpose is to help teams identify degradation and anomaly patterns, estimate failure risk, and plan maintenance before power availability is affected.

The product is specific to DC power reliability. It is not intended to become a generic condition-monitoring engine for every industrial asset.

## Problem context

Industrial DC power systems may support control, protection, communications, backup, and other essential site functions. A loss of availability can have consequences beyond the individual device. Maintenance teams therefore need useful visibility into asset condition and early indications of degradation, not only a record of alarms after a problem has occurred.

The product concept focuses on connecting condition signals to understandable asset-health evidence and maintenance decisions. The value of any risk estimate depends on the quality, coverage, context, and historical relevance of the available data.

## Assets in the product domain

The initial domain is limited to:

- Industrial rectifiers.
- Industrial chargers.
- DC backup systems.

The exact boundary between a power-conversion asset, its associated storage, connected loads, and site-level DC distribution remains a discovery topic. This document does not select supported equipment models or define a device taxonomy.

## Intended workflow

At a conceptual level, the product aims to:

1. Establish which DC power assets are in scope and what operating context is available.
2. Review the quality, freshness, and completeness of relevant condition data.
3. Identify unusual patterns or indications of degradation.
4. Present the evidence and assumptions behind an asset-level condition or failure-risk estimate.
5. Help maintenance and reliability personnel decide what to inspect, investigate, or schedule.

This workflow is a product description, not an implementation sequence or a claim that the capabilities are already available.

## Candidate users

Potential users to validate include maintenance and reliability engineers, DC power-system operators, service technicians, facilities/site engineers, and asset or maintenance managers. Their responsibilities, purchasing roles, daily workflows, and decision authority have not yet been validated.

## Product principles

- **Asset-specific context:** keep the product focused on industrial rectifiers, chargers, and DC backup systems.
- **Evidence before alerts:** show the signals, operating context, assumptions, and limitations that support a condition assessment.
- **Honest uncertainty:** incomplete, stale, or ambiguous data should be visible rather than converted into false confidence.
- **Maintenance support:** provide information for human inspection and maintenance planning; do not imply automatic work execution.
- **Operational caution:** no safety-critical control or protection action is implied by a monitoring or risk estimate.

## Claims and limitations

No prediction accuracy, remaining-useful-life accuracy, failure-prevention rate, customer acceptance, or production readiness is established by this product overview. Those claims require representative data, explicit outcome definitions, and an agreed validation protocol.

The overview intentionally leaves sensor selection, telemetry protocols, analytics methods, model/provider choices, data architecture, deployment, and release decisions open.
