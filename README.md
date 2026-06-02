# Income Prediction using Machine Learning and Flask

## Overview

This project predicts whether a person's annual income is **greater than $50K** or **less than or equal to $50K** using a Machine Learning model trained on the Adult Census Income Dataset. The trained model is deployed as a web application using the Flask framework.

## Features

- Income classification (>50K or <=50K)
- Data preprocessing and cleaning
- Decision Tree Classifier model
- Flask-based web interface
- Real-time predictions through a browser

---

## Dataset

The project uses the **Adult Census Income Dataset**, which contains demographic and employment-related information such as:

- Age
- Workclass
- Education
- Marital Status
- Occupation
- Relationship
- Race
- Gender
- Capital Gain
- Capital Loss
- Hours per Week
- Native Country
- Income Target

Sample dataset columns include age, workclass, education, occupation, relationship, race, gender, and income. :contentReference[oaicite:0]{index=0}

---

## Project Structure

```text
income-prediction/
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── adult.csv
├── preprocessing.py
├── script.py
├── model.pkl
├── README.md
└── venv/
```

---

## Machine Learning Pipeline

### 1. Data Preprocessing

The preprocessing script performs:

- Handling missing values
- Label Encoding of categorical features
- Marital status grouping
- Removal of redundant columns:
  - `fnlwgt`
  - `educational-num`
- Train-Test Split (70:30)

The processed data is then used to train a Decision Tree model. :contentReference[oaicite:1]{index=1}

### 2. Model Training

Algorithm used:

- **Decision Tree Classifier**
  - Criterion: Gini Index
  - Max Depth: 5
  - Minimum Samples per Leaf: 5

The trained model is serialized and saved as:

```python
model.pkl
```

for later use in the Flask application. :contentReference[oaicite:2]{index=2}

---

## Flask Application

The web application:

1. Accepts user input through an HTML form.
2. Loads the trained model (`model.pkl`).
3. Generates predictions.
4. Displays one of the following results:
   - Income more than 50K
   - Income less than 50K

The Flask routes include:

- `/`
- `/index`
- `/result`

for prediction processing. :contentReference[oaicite:3]{index=3}

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/income-prediction.git

cd income-prediction
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install flask pandas numpy scikit-learn
```

---

## Train the Model

Run:

```bash
python preprocessing.py
```

This will:

- Process the dataset
- Train the Decision Tree model
- Generate `model.pkl` :contentReference[oaicite:4]{index=4}

---

## Run the Flask Application

```bash
python script.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

The application will be available locally. :contentReference[oaicite:5]{index=5}

---

## Technologies Used

- Python
- Flask
- Pandas
- NumPy
- Scikit-Learn
- HTML/CSS

---

## Future Improvements

- Improve model accuracy using ensemble methods
- Add feature scaling and advanced preprocessing
- Deploy on Render, Railway, or Heroku
- Add user authentication
- Create a responsive UI

---

## Author

Bharath Naragund

---

## License

This project is open-source and available for educational and learning purposes.
