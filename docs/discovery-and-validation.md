# Product Discovery and Validation

## Discovery objective

Establish whether industrial maintenance and reliability teams have a distinct, recurring need for condition monitoring and failure-risk assessment focused on rectifiers, chargers, and DC backup systems—and what evidence would make the output useful and trustworthy.

## Candidate users and workflows

Candidate roles include maintenance and reliability engineers, power-system operators, service technicians, facilities/site engineers, and asset or maintenance managers. These roles and their buying/approval responsibilities are hypotheses for discovery, not validated segments.

Representative workflows to investigate:

- Review the health of an installed rectifier, charger, or DC backup asset.
- Understand whether a changing operating pattern is normal, explainable, or worth investigating.
- Correlate condition changes with operating context and maintenance history.
- Prioritize inspection or maintenance attention across assets.
- Explain why an asset was flagged and what evidence supports the assessment.

## Product and domain questions

### Assets and operating context

- Which rectifier, charger, and DC backup configurations are most important to the target users?
- Which associated components should be included in the monitored asset boundary?
- Which operating environments, duty cycles, loads, and site conditions materially affect interpretation?
- Which failure modes or degradation patterns are most costly or operationally important?

### Data and evidence

- Which operating signals are available from the equipment or existing monitoring systems?
- What are the sampling frequency, quality, completeness, time alignment, and retention characteristics?
- Are asset configuration, maintenance records, alarms, inspections, and known failure outcomes available?
- How are missing, stale, contradictory, or recalibrated measurements identified?
- What evidence must accompany an alert or risk estimate for a technician to trust and investigate it?

### Risk and maintenance decisions

- What does “failure risk” mean to the user: probability over a stated horizon, risk category, degradation severity, or another measure?
- Which lead time is useful for inspection or maintenance planning?
- What are the relative costs of false positives and false negatives?
- Which actions may be suggested, and which require qualified human review?
- How should uncertainty and insufficient history be communicated?

### Trust, safety, and operations

- Which equipment controls and protection functions must remain entirely outside the product boundary?
- What cybersecurity, access, tenant, privacy, and data-retention requirements apply at industrial sites?
- Who is authorized to view asset condition and maintenance history?
- What audit trail is needed for alerts, assessments, and human decisions?
- Which site, vendor, and operational constraints affect installation and support?

## Validation dimensions

Validation should distinguish:

1. **Data readiness:** representative operating data, asset context, maintenance history, and known outcomes are available and usable.
2. **Signal quality:** missingness, sensor faults, calibration changes, time alignment, and operating-mode changes are handled explicitly.
3. **Detection quality:** anomaly and degradation assessments are evaluated against reviewed examples and known events.
4. **Risk calibration:** risk estimates are compared with defined outcomes and time horizons; confidence is not inferred from a score alone.
5. **Lead-time usefulness:** an assessment arrives early enough to inform a real maintenance decision.
6. **Alert burden:** false positives and repeated alerts do not overwhelm operators or undermine trust.
7. **Evidence clarity:** users can understand the signals, context, assumptions, and limitations behind an assessment.
8. **Safety boundary:** monitoring and decision support do not silently become equipment control or protection logic.
9. **Operational fit:** the workflow fits site access, cybersecurity, maintenance responsibilities, and data-governance requirements.

No numeric acceptance threshold is set here. Thresholds require representative data, a validated user workflow, and an agreed evaluation protocol.

## Open questions

- Who is the primary user and who owns the purchase or service decision?
- Which asset classes and failure modes should be validated first?
- Which data sources can be used lawfully and reliably?
- What evidence is sufficient to support a maintenance recommendation?
- What level of risk estimation is useful and defensible?
- Which existing equipment/vendor monitoring systems already satisfy the need?
- What are the consequences of a missed event, a false alert, or an incorrect risk estimate?

This document records discovery questions and validation dimensions only. It does not create an execution plan, implementation order, architecture decision, or release commitment.
