
# Architecture

## High-Level Architecture

The system follows a staged data pipeline where each stage is responsible for a specific task and communicates using clearly defined domain models.

Flow:

1. `parsers` read raw files and generate `Candidate` models.
2. `normalizers` standardize field values such as email, phone, skills, dates, and location.
3. `merger` combines multiple normalized candidates into a single canonical record.
4. `provenance` generates field-level lineage information.
5. `confidence` calculates deterministic confidence scores for individual fields and the overall record.
6. `projector` converts the internal model into an output payload based on runtime configuration.
7. `validator` checks the final output against the required schema.
8. `pipeline` manages the complete process, while the CLI remains lightweight.

## Component Responsibilities

- `models`: Defines canonical dataclasses and result containers.
- `parsers`: Handles source-specific file ingestion.
- `normalizers`: Standardizes and cleans field values.
- `merger`: Handles conflict resolution and deduplication.
- `provenance`: Maintains field-level output lineage.
- `confidence`: Calculates deterministic confidence scores based on sources.
- `projector`: Handles configurable output selection, field renaming, and missing values.
- `validator`: Ensures the output follows the required schema.
- `config`: Loads project and runtime configurations.
- `utils`: Provides common helper functions, such as source-priority logic.

## Data Flow

Raw file -> parser -> `Candidate` -> normalizer -> normalized `Candidate` -> merger -> merged `Candidate` -> provenance + confidence -> projector -> validator -> JSON output

## Design Decisions

- Dataclasses were chosen instead of heavier modeling libraries to keep the project lightweight and easy to understand.
- Engines handle the main business logic, while service wrappers manage the wiring between components.
- JSON-based runtime configuration allows the output structure to be modified without changing the code.
- Validation is performed after projection to ensure that the final serialized output follows the required contract rather than validating only the internal model.

## Why the Architecture Is Modular

- Each component can be tested independently through unit tests.
- New data sources can be supported by adding and registering another parser.
- Projection and validation are separated from parsing and normalization.
- The CLI does not contain business logic, making the pipeline reusable in tests and future APIs.

## Trade-Offs

- File-type detection is based on file extensions, which is simple but less reliable than checking the actual file content.
- The current pipeline combines all parsed candidates into one record. This is sufficient for the assignment but does not provide complete identity resolution.
- Confidence scoring depends on provenance. Since the current parsers do not provide detailed provenance information, many populated fields currently receive an `Unknown` value.
- The custom schema validator reduces external dependencies but supports fewer features than a complete JSON Schema implementation.
