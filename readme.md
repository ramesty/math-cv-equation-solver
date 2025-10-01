# Solving Math Equations using Computer Vision

This is a simple computer vision project designed to classify 28x28 images of characters commonly used in mathematical expressions. The goal is to accurately identify these symbols to help interpret handwritten math equations.

---

## 🧾 Character Classes

['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'dot', 'minus', 'plus', 'slash', 'w', 'x', 'y', 'z']


---

## 📊 Initial Results

After initial training, the model achieved **69% accuracy** in correctly classifying characters.

### Common Misclassifications:
- `'Z'` was often misclassified as `'2'`
- `'9'` was often misclassified as `'3'`
- `'Y'` was misclassified as `'7'`, `'8'`, or `'9'`

> 🔍 **Note:** Mathematical operators (`plus`, `minus`, `slash`) were generally classified accurately and did not require additional data.

---

## 🛠️ Improvements Made

To improve performance:
- Increased the training data for poor-performing classes: **`Z`, `2`, `9`, `3`, and `Y`** (additional data sourced from **EMNIST** and **MNIST** folders)
- Applied **class weighting** to underperforming classes: `2`, `9`, and `z`

### ✅ Final Result:
- Improved total model accuracy to **95%**

Two versions of the classifier are included for comparison:
- `num_classifier_net` (69% accuracy)
- `num_classifier_net_improved` (95% accuracy)

---

## 🔁 Reproducing the Project

Follow these steps to set up and run the project locally:

### 1. Clone the repository
git clone https://github.com/ramesty/math-cv-equation-solver
cd math-cv-equation-solver

### 2. Create and activate a virtual environment

On Windows:
python -m venv venv
venv\Scripts\activate

On macOS/Linux:
python3 -m venv venv
source venv/bin/activate

### 3. Install dependencies
pip install -r requirements.txt

### 4. Add the virtual environment as a Jupyter kernel
python -m ipykernel install --user --name=venv --display-name "Python (venv)"

### 5. Launch Jupyter Notebook
jupyter notebook


Once in the browser, navigate to CNN.ipynb to view the source code. Then you need to change the
kernel to "Python (venv)". Now you can run the cells sequentially to reproduce results!

Note that I had to remove /data folder since it was too large to push to github. If you would
like to recreate, download the EMNIST dataset and add it to Project_code/data directory