🎀 Breast Cancer Prediction & Hospital Locator An end-to-end medical diagnostic web application that uses Machine Learning to predict the likelihood of breast cancer and provides patients with actionable next steps, including staging and hospital recommendations.

🚀 Overview Early detection is the most critical factor in surviving breast cancer. This project provides a tool for both healthcare professionals and individuals to assess risks based on 30 key medical indicators, such as tumor radius, texture, and perimeter.

✨ Key Features Predictive Modeling: Uses a Support Vector Machine (SVM) classifier trained on the UCI Wisconsin Breast Cancer dataset to identify Malignant vs. Benign tumors.

Automated Staging: Includes a custom algorithm that estimates the cancer stage (Stage 0 to Stage 4) based on prediction probability scores.

Dynamic Hospital Locator: If a result is malignant, users can select their city to find nearby oncology specialized hospitals.

Interactive Maps: Integrates Leaflet.js and Folium to plot hospital locations with clickable markers for easy navigation.

🛠️ Technology Stack Backend: Python, Flask

Machine Learning: Scikit-learn (SVM), Pandas, NumPy

Frontend: HTML5, CSS3, JavaScript (BoxIcons, ScrollReveal, Swiper.js)

Mapping: Leaflet.js, Folium, Geopy

📋 Installation & Setup Clone the repository:

Bash

git clone https://github.com/your-username/your-repo-name.git cd your-repo-name Install dependencies:

Bash

pip install -r requirements.txt Run the application:

Bash

python app.py Access the tool: Open http://127.0.0.1:5000 in your browser.

🧠 Model Details Algorithm: Support Vector Machine (SVM) with a Linear Kernel.

Preprocessing: Features are standardized using StandardScaler to ensure the model treats all medical parameters with equal importance.

Training Split: 80% Training, 20% Testing.

🔮 Future Enhancements Real-time API Integration: Transition from hardcoded hospital lists to the Google Places API for real-time location updates.

Image Processing: Implement CNN (Convolutional Neural Networks) to allow users to upload mammogram images directly for diagnosis.

Patient History: Add a secure database (PostgreSQL) to allow doctors to track patient progress over time.
