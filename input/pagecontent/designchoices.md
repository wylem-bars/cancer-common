# Design Choices

Dependencies on international and European FHIR specifications

The guide aims to maintain an international and European scope and therefore avoids introducing dependencies on country-specific FHIR Implementation Guides, such as the HL7 US mCODE Implementation Guide, even when the referenced profiles are future or informative.

- Dependencies should be limited to:
- Base FHIR R4 specifications.
- International HL7 Implementation Guides.
- HL7 Europe base Implementation Guides.

Where concepts or requirements from country-specific specifications such as mCODE are relevant, equivalent European artefacts should be defined within the http://hl7.eu/fhir/ namespace rather than introducing a direct dependency on the original specification.

## Cancer Staging and Grading

Different staging or grading classification systems are used in oncology, depending on the tumour type and clinical context. At the logical model level, this guide does not restrict the set of supported classification systems.

### Representation of staging systems

The staging system may be represented in two different ways, depending on whether the classification is **composite** or **single-value** in nature.

For **TNM**, and other composite staging systems used for most solid tumours, the staging framework is explicitly indicated using the *classificationType* element, and the stage is represented through multiple *stageValue* elements (e.g. T, N, and M).

For **other staging or grading systems**, which are typically represented by a single value (e.g. FIGO stage, Gleason / ISUP Grade Group), the classification is **implicitly expressed** through the value of *stageValue.code*, and the *classificationType* element is typically **not populated**.

Examples of commonly used classification systems include:

- **TNM**, widely adopted for most solid tumours;
- **Gleason / ISUP Grade Group**, used for prostate cancer grading;
- **FIGO** staging systems, used for gynaecological malignancies;
- other tumour-specific staging or grading systems used in clinical practice.

These examples are provided for illustration purposes and are not intended to represent an exhaustive or prescriptive list.

### Representation of stage information

The stage information itself is **not represented as a single atomic field**.

## Data Availability Considerations

The logical models defined by this guide are intended to support the exchange and reuse of cancer-related information across heterogeneous European healthcare systems. However, the availability and granularity of clinical information may vary between countries, healthcare providers, and Electronic Health Record (EHR) systems.

Consequently, the cardinality and validation constraints of certain elements must account for the information that can realistically be collected and exchanged by source systems. The guide aims to avoid forcing implementations to populate unavailable information with inferred, assumed, or artificially generated values, while maintaining a minimum level of data consistency and completeness.

### Representation of sex and gender information

The logical model distinguishes between *sexAtBirth* and *observedSexGender*. However, many European EHR systems record only a single administrative sex/gender field and do not systematically collect sex at birth as a separate data element.

Requiring *sexAtBirth* would therefore force implementations to provide an inferred or artificially populated value when this information is not available in the source system.

To accommodate these differences in data availability:

- Both *sexAtBirth* and *observedSexGender* have a cardinality of **0..1**, allowing either element to be absent when the corresponding information is not available.
- The absence of *sexAtBirth* generates a **warning**, indicating that this information is expected but may not be available in the source system.
- An **error** invariant ensures that at least one of the two elements (*sexAtBirth* or *observedSexGender*) is populated.

This approach preserves the distinction between the two concepts while allowing implementations to represent the information actually available in their source systems, without introducing fabricated or inferred values.

### Representation of cause-of-death information

The `CauseOfDeath` element is optional (0..1), as cause-of-death information may not always be available in real-world Electronic Health Record (EHR) systems.

Two separate invariants are therefore defined to distinguish between data consistency and data completeness:

- **Consistency constraint (error):** `CauseOfDeath` must not be populated when `VitalStatus` is not `Dead`. This prevents the recording of cause-of-death information in an inconsistent clinical context.
- **Data completeness expectation (warning):** `CauseOfDeath` is expected when `VitalStatus` is `Dead`, but its absence does not constitute a validation error, since this information may be unavailable in the source system.

This approach ensures that inconsistent information is prevented while accommodating differences in data availability across healthcare systems.

### Representation of death date

The `DeathDate` element is optional (0..1) at the logical model level, but is expected when `VitalStatus` is `Dead`.

Unlike cause-of-death information, the date of death is generally recorded in clinical and administrative systems. Its absence is therefore considered a data completeness issue that warrants an **error** severity rather than a warning.

Additionally, `DeathDate` must not be populated when `VitalStatus` is `Alive`, as this would represent an inconsistency in the patient's vital status.