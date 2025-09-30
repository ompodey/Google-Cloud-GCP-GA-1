# Google-Cloud-GCP-GA-1

# G.A. - 1: Iris Classifier using Vertex AI (Submission)

## Project overview
This repository contains code and artifacts for the "Iris Classifier using Vertex AI" assignment. The pipeline:
- stores dataset in GCS,
- trains a Decision Tree model and uploads models to GCS under `iris_classifier/model/<timestamp>/`,
- runs an inference script which downloads models from GCS, evaluates them on an eval set, and writes outputs to `iris_classifier/output/<model_ts>/<eval_ts>/` in the bucket.

## Files included
- `final_notebook.ipynb` — cleaned notebook combining training and interface script steps.
- `requirements.txt` - contains all the requireds libraries/packages.

## How to run locally (reproduce evaluation)
1. Install dependencies:
   ```bash
     pip install -r requirements.txt
2. Set environment variables in your terminal or update the script
3. Run the notebook.
4. Results will be written under iris_classifier/output/... locally and uploaded to GCS.

## Notes / Known issues
- Please ensure to have valid gcp credentials that are needed. As the google cloud stoarage, vertex ai ect. may not work without these credentials.
## Project Structure after sucessfull execution
```bash
gs://unique_gcs_bucket_id/
├── data/
│ └── iris.csv
├── iris_classifier/
│ ├── model/
│ │ ├── 20250930_151700/
│ │ │ └── model.joblib
│ │ └── 20250930_151710/
│ │ └── model.joblib
│ └── output/
│ ├── 20250930_151700/20250930_151826/
│ │ ├── eval_results.json
│ │ └── predictions.csv
│ └── 20250930_151710/20250930_151826/
│ ├── eval_results.json
│ └── predictions.csv
```
#### Contact
21f2000968@ds.study.iitm.ac.in
Om Podey
