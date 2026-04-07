task 1:

| Field               | Type                             | Action                           | Justification                                                                                                                    |
| ------------------- | -------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **full_name**       | Direct PII                       | **Drop / Pseudonymize**          | Directly identifies an individual. Not required for analysis → best to drop. If linking records is needed, use pseudonymization. |
| **email**           | Direct PII                       | **Drop**                         | Unique personal identifier; no analytical value for health trends. High privacy risk.                                            |
| **date_of_birth**   | Indirect PII                     | **Mask / Generalize**            | Can identify individuals when combined with other fields. Convert to age or age group (e.g., 20–30).                             |
| **zip_code**        | Indirect PII                     | **Mask / Generalize**            | Can lead to re-identification (especially rare locations). Keep only first 2–3 digits or region.                                 |
| **job_title**       | Indirect PII                     | **Keep / Generalize (optional)** | Low risk alone, useful for socioeconomic analysis. Generalize if very specific roles exist.                                      |
| **diagnosis_notes** | Sensitive PII (Highly Sensitive) | **Mask / Anonymize**             | Contains health data (HIPAA-like sensitive info). Remove identifiers using NLP or redact personal mentions.


task 2:

Violation 1: Hardcoded API Key

Problem:
The API key is directly written in the code, which is insecure and can be exposed publicly.

Fix:

import os

API_KEY = os.getenv("API_KEY")
Violation 2: Collecting Excess Data & Storing Raw PII

Problem:
The script fetches 100 pages without checking API limits and stores raw personal data permanently, violating data privacy principles.

Fix:

import time

MAX_PAGES = 20

for page in range(1, MAX_PAGES + 1):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break

    data = response.json()
    records.extend(data["results"])

    time.sleep(1)

cleaned_records = anonymize(records)
save_to_database(cleaned_records)
