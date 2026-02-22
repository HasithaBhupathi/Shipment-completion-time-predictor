###################################### Applications Information #####################################

The objective of this application is to predict the total process time of a shipment or plant return. 
Behind the application, we used the machine learning model called KNeighborsRegressor and historical 
data from 2025.9.15-2025.12.15 to develop this application. The accuracy of the model is better because
when we evaluate the model, we found R2-Score = 0.434 for picking and R2-Score = 0.583 for loading process
This provides the reliability of this application.

###################################### User Manual ##################################################

Step 1. Make a new folder (eg, Shipment-completion-time-predictor)  for our application.
Step 2. Copy our application files (App.py, requirements.txt, Readme.txt, loading_time_model.pkl, and 
        picking_time_model.pkl) into that folder.
Step 3. In that folder, create a virtual environment using the command "python -m venv my_venv" on the
        terminal. This creates a folder named my_venv containing the isolated Python environment.

         Shipment-completion-time-predictor/
         ├── my_venv/                  
         │   └── ...                # Python interpreter and libraries installed here
         ├── App.py                 # ✅ Main Streamlit application file
         ├── loading_time_model.pkl # ✅ Saved trained ML model
         ├── picking_time_model.pkl # ✅ List of required libraries with versions
         ├── requirements.txt       # ✅ List of required libraries with versions
         └── README.md              # ℹ️ Project description and usage instructions            

Step 4. Activate the created virtual environment (my_venv) using the command "my_venv\Scripts\activate".
        Then you’ll see the environment name (my_venv) appears in your terminal prompt.
Step 5. Now you can install libraries using the command "pip install -r requirements.txt"
Step 6. Now you can run the application using the command "streamlit run App.py"
Step 7. When you are done, you can deactivate the created virtual environment (my_venv) using the
        command "deactivate".

######################################### Thank You! ###############################################