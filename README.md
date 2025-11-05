How to Access and Load the Model

Step 1 — Download the Model Files
Download the following files from this repository:
--> device_monitor_model.pkl
--> label_encoder.pkl
  
Step 2 — Install Required Libraries
Make sure you have the required Python libraries installed:
--> pip install pandas scikit-learn joblib

Step 3 — Load the Model and Encoder
import joblib
import pandas as pd

# Load the trained model and encoder
model = joblib.load('device_monitor_model.pkl')
label_encoder = joblib.load('label_encoder.pkl').

Example Output
Enter Temperature (°C): 29
Enter Current (A): 10
📊 Predicted Device Status: Normal

------------------------------------------------------------------

Model Information
--> Algorithm: Decision Tree Classifier
--> Input Features: Temperature, Current
--> Output Labels: Normal, Warning, Out of Range
