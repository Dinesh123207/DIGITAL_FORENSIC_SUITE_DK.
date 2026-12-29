<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="DIGITAL_FORENSIC_SUITE_DK. — Project Banner" />
</p>

# Digital Forensic Suite DK

## Detailed Summary

Python digital forensic utility workspace containing a C++-to-Python interoperability helper (`C++ to python_lib.py`) and encryption utilities (`encryption_code`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  PY["Python Wrapper (C++ to python_lib.py)"] --> ENC["Encryption Module (encryption_code)"]
  ENC --> OUT["Processed Forensic Output"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. Prepare forensic input"] --> B["2. Call Python/C++ helper"]
  B --> C["3. Apply encryption/analysis routine"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python (with C++ library helper) |
