# Customer Segmentation using Machine Learning

## Overview
This project uses K-Means Clustering to group customers based on their Annual Income and Spending Score. The goal is to identify different customer segments for better business decision-making and targeted marketing.

## Dataset
- Mall Customers Dataset
- Features:
  - CustomerID
  - Gender
  - Age
  - Annual Income (k$)
  - Spending Score (1-100)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Project Workflow
1. Load the dataset
2. Perform data analysis and visualization
3. Select relevant features
4. Use the Elbow Method to determine optimal clusters
5. Apply K-Means Clustering
6. Visualize customer segments

## Project Structure

Customer-Segmentation-Project/
├── data/
├── images/
├── notebooks/
├── src/
├── README.md
└── requirements.txt

## Results
The model successfully segments customers into different groups based on spending behavior and income levels. These insights can help businesses improve marketing strategies and customer engagement.

## How to Run

```bash
pip install -r requirements.txt
python src/segmentation.py