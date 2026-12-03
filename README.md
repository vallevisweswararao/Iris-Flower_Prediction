🌸 Iris Flower Prediction Using Machine Learning

📌 Project Overview

The Iris Flower Prediction project is a Machine Learning-based web application that predicts the species of an Iris flower based on its physical measurements.

The application uses the K-Nearest Neighbors (KNN) Classification Algorithm to classify flowers into three different species:

* Iris Setosa
* Iris Versicolor
* Iris Virginica

A user-friendly web interface is developed using HTML, CSS, and Bootstrap, while Flask is used to connect the frontend with the trained Machine Learning model.

🎯 Project Objective

The main objective of this project is to build a Machine Learning model that can accurately classify Iris flower species using four input features.

📊 Dataset Information

The Iris dataset contains three different flower species with four important features.

Input Features

Feature	Description
SepalLengthCm	Length of the sepal in centimeters
SepalWidthCm	Width of the sepal in centimeters
PetalLengthCm	Length of the petal in centimeters
PetalWidthCm	Width of the petal in centimeters

Output Classes

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

🛠️ Technologies Used

* Python – Programming Language
* NumPy – Numerical Computations
* Pandas – Data Manipulation
* Scikit-learn – Machine Learning
* KNN Algorithm – Classification Algorithm
* Flask – Backend Framework
* HTML – Webpage Structure
* CSS – Styling
* Bootstrap – Responsive Web Design
* Pickle – Saving and Loading the Trained Model

🤖 Machine Learning Algorithm

This project uses the K-Nearest Neighbors (KNN) algorithm.

KNN is a supervised Machine Learning algorithm used for classification.

It predicts the flower species by comparing the input measurements with the nearest data points in the training dataset.

⚙️ Project Workflow

1. Collect the Iris dataset.
2. Perform data preprocessing.
3. Separate input features and target variable.
4. Split the dataset into training and testing data.
5. Train the KNN classification model.
6. Save the trained model using Pickle.
7. Develop a frontend using HTML, CSS, and Bootstrap.
8. Connect the frontend with Flask.
9. Accept flower measurements from the user.
10. Predict and display the Iris flower species.

📂 Project Structure

Iris-Flower_Prediction/
│
├── templates/
│   └── index.html
│
├── IRIS.pkl
│
├── app.py
│
├── requirements.txt
│
├── Procfile
│
└── README.md

🚀 Installation and Execution

Step 1: Clone the Repository

git clone https://github.com/vallevisweswararao/Iris-Flower_Prediction.git

Step 2: Navigate to Project Folder

cd Iris-Flower_Prediction

Step 3: Install Required Libraries

pip install -r requirements.txt

Step 4: Run the Application

python app.py

Step 5: Open in Browser

[http://127.0.0.1:5000/](https://iris-flower-prediction-1-drgx.onrender.com)

🧪 Sample Input

Feature	Value
SepalLengthCm	5.1
SepalWidthCm	3.5
PetalLengthCm	1.4
PetalWidthCm	0.2

Expected Output: Iris Setosa

💡 Features

* Simple and user-friendly interface.
* Predicts three different Iris flower species.
* Uses a trained Machine Learning classification model.
* Real-time prediction through a Flask web application.
* Responsive webpage design.
* Easy-to-use input form.

🔮 Future Enhancements

* Improve model performance.
* Add data visualization.
* Display prediction confidence.
* Enhance the user interface.
* Deploy the application online.

👨‍💻 Developed By

Viswa

Machine Learning | Python | Data Science

📜 Conclusion

This project demonstrates how Machine Learning can be integrated with Flask to develop a real-time prediction web application.

It provides practical experience in data preprocessing, model training, classification, model deployment, and frontend-backend integration.
