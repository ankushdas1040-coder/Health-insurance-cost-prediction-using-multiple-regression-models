# Health Insurance Payment Prediction App

This project is an end-to-end Machine Learning web application designed to predict the health insurance payment amount for individuals based on various health and demographic parameters. The frontend is built using **Streamlit**.

## Features

The application takes the following user inputs to predict the insurance claim cost:
- **Age**: The age of the primary beneficiary.
- **BMI**: Body Mass Index, providing an understanding of body, weight that is relatively high or low relative to height.
- **Number of Children**: Number of children covered by health insurance / Number of dependents.
- **Blood Pressure**: Patient's blood pressure level.
- **Gender**: The gender of the primary beneficiary (Male / Female).
- **Diabetic**: Whether the patient is diabetic.
- **Smoker**: Whether the patient is a regular smoker.

## Project Structure

- **`app.py`**: The main Streamlit web application script. It loads the pre-trained model and encoders, takes user input, processes it, and displays the predicted insurance payment.
- **`analysis_model.ipynb`**: A Jupyter Notebook containing the data exploration, preprocessing, model training, and evaluation steps. It was used to generate the best performing model.
- **`insurance.csv`**: The dataset used for training the machine learning model.
- **`best_model.pkl`**: The finalized machine learning model saved in a pickle format.
- **`scaler.pkl`**: The saved Standard Scaler object used to normalize numerical features during both training and prediction.
- **`label_encoder_*.pkl`**: Saved LabelEncoder objects to transform categorical inputs (gender, diabetic status, smoker status) into a format the model can understand.

## Technologies Used

- **Python 3**
- **Streamlit**: For building the interactive web interface.
- **Pandas** & **NumPy**: For data manipulation and scientific computing.
- **Scikit-Learn**: For building the machine learning model.
- **Joblib**: For saving and loading the trained model and preprocessing pipelines.

## How to Run the App Locally

### Prerequisites

Ensure you have Python installed on your system. You will also need to install the required Python packages.

1. Navigate to the project directory in your terminal:
   ```bash
   cd "c:\Users\ankush das\OneDrive\Desktop\health insurance cost prediction ml\project"
   ```

2. Install the necessary dependencies. You can install them manually or create a virtual environment first:
   ```bash
   pip install streamlit pandas numpy scikit-learn joblib
   ```

### Running the App

Once all dependencies are installed, you can start the Streamlit server to run the application:

```bash
streamlit run app.py
```

The app will automatically open in your default web browser. If it doesn't, you can manually navigate to the local URL provided in the terminal (typically `http://localhost:8501`).

## Using the Interface

1. Open the web interface.
2. Fill in your details (Age, BMI, Blood Pressure, etc.) using the input fields.
3. Click on the **Predict Payment** button.
4. The estimated insurance payment amount will be displayed on the screen.
