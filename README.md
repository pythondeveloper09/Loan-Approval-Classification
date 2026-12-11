# Loan Approval Status Prediction App

An end-to-end Machine Learning web application that predicts whether a loan application will be **Approved (`Y`)** or **Rejected (`N`)** based on applicant demographics, financial details, and credit history. The model is built using **Logistic Regression** (`scikit-learn`) and deployed via an interactive **Streamlit** web interface.

---

## Project Structure

```text
├── 11Aug_Loan_Approval_LogReg.ipynb   # Jupyter Notebook for data cleaning, EDA, and model training
├── app.py                             # Streamlit web application for real-time predictions
├── loan_data.csv                      # Raw dataset (614 rows, 13 columns)
├── lr_loan_status.pkl                 # Pre-trained serialized Logistic Regression model
├── requirements.txt                   # Python package dependencies
└── README.md                          # Project documentation
