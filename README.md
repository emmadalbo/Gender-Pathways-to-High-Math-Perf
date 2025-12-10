# IMPORTANT- Student Questionnaire File and pisa2022_small.csv File
The file "CY08MSP_STU_QQQ.SAV" points to is the student questionnaire file from PISA 2022. It must be downloaded directly from OECD's website itself for legal reasons. The dataset pisa2022_small.csv (created from make_small_pisa_csv.ipynb), as a subset of the PISA dataset, also cannot be included here for legal reasons. To experiment with this code, the file must be downloaded and shrunk yourself.

# PYTHON FILES (in-order):
1. make_small_pisa_csv.ipynb (Takes full .SAV file and creates a smaller version by removing undesired columns)
2. build_logreg_models.ipynb (Build the logistic regression models and export the coefficients)
3. analyze_coefficients.ipynb (Analyze the coefficients)

# OTHER FILES:
- LANGN_codes.csv and LANGTEST_codes.csv: codes to convert values from numeric code to actual language for these columns
- Outputs: pisa_coefficients.csv (output from build_logreg_models.ipynb); pisa_metadata json;
- LICENSE

# Required modules for imports:
-pyreadstat
-pandas as pd
-numpy as np
-seaborn
-matplotlib.pyplot
-os
-json
-platform
-datetime
-sklearn