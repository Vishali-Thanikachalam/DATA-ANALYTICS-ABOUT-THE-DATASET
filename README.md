# DATA-ANALYTICS-ABOUT-THE-DATASET

## Aim
To perform data analytics on a given dataset using Python and Pandas, understand the characteristics of the dataset, identify different types of data, examine missing values, and prepare the dataset for further analysis and machine learning.

---

## Introduction
Data Analytics is the process of examining, cleaning, transforming, and interpreting data to discover useful information, patterns, trends, and relationships.

A dataset generally consists of:
* **Rows:** Individual observations or records.
* **Columns:** Attributes or features describing each record.
* **Numerical Data:** Data represented using numbers.
* **Categorical Data:** Data represented using categories or labels.

In this experiment, the dataset contains information about customers and their purchasing behavior (**10 records** and **4 columns**).

| Attribute | Description |
| :--- | :--- |
| **Country** | Country of the customer |
| **Age** | Age of the customer |
| **Salary** | Salary of the customer |
| **Purchased** | Indicates whether the customer purchased the product |

---

## Theory

### 1. What is Data Analytics?
Data Analytics is the systematic process of collecting, examining, cleaning, transforming, and interpreting data to obtain meaningful information and support decision-making.

**General Data Analytics Workflow:**
> Data Collection → Data Understanding → Data Cleaning → Data Transformation → Data Analysis → Interpretation

For example, an e-commerce company may collect customer information (**Country**, **Age**, **Salary**, **Purchase status**) to identify customer purchasing patterns and understand the factors that influence purchasing decisions.

---

## Dataset
A dataset is a structured collection of related data organized into rows and columns. Datasets are widely used in data analytics, data science, machine learning, artificial intelligence, and research.

In this experiment, the dataset contains customer-related information: `Country`, `Age`, `Salary`, and `Purchased`.

### Dataset Characteristics
| Property | Value |
| :--- | :--- |
| **Number of Records** | 10 |
| **Number of Attributes** | 4 |
| **Categorical Attributes** | Country, Purchased |
| **Numerical Attributes** | Age, Salary |

---

## Types of Datasets

### 1. Publicly Available Dataset
A publicly available dataset is a collection of data made accessible to students, researchers, developers, and the general public. These datasets can usually be downloaded or accessed online for analysis and research.

* **Common Use Cases:** Data Analytics, Data Science, Machine Learning, Artificial Intelligence, Research, Academic Laboratory Experiments.
* **Common Formats:** CSV, Excel, JSON, XML, Text, Images, Audio.

#### Examples of Public Dataset Sources
* [UCI Machine Learning Repository](https://archive.ics.uci.edu/)
* [Kaggle](https://www.kaggle.com/)
* Government Open Data Portals
* [Google BigQuery Public Datasets](https://cloud.google.com/bigquery/public-data)
* [India's Open Government Data Platform (data.gov.in)](https://data.gov.in/) *(Provides publicly accessible datasets covering education, healthcare, environment, economy, science, and technology.)*

#### Examples of Public Datasets
* **Iris Dataset:** Flower classification
* **Heart Disease Dataset:** Healthcare analysis
* **Student Performance Dataset:** Educational analytics
* **Online Retail Dataset:** Customer purchasing analysis
* **Weather Dataset:** Environmental analysis

Public datasets are useful because they allow students and researchers to practice data analysis without having to collect data manually.

---

### 2. Real-Time Dataset
A real-time dataset contains data that is continuously generated or collected from real-world systems and made available for processing and analysis immediately or with minimal delay.

* **Common Sources:** Sensors, IoT devices, Mobile applications, GPS devices, Smart meters, Websites, Financial systems, Medical devices.
* **Common Use Cases:** Monitoring, prediction, automation, and real-time decision-making.

#### Examples of Real-Time Data
| Domain | Tracked Metrics / Data Points |
| :--- | :--- |
| **Smart Traffic** | Vehicle speed, vehicle count, traffic density, vehicle location |
| **Smart Grid** | Electricity consumption, voltage, current, power usage, smart-meter readings |
| **Healthcare** | Heart rate, blood pressure, body temperature, oxygen level |
| **Weather Monitoring** | Temperature, humidity, rainfall, wind speed |
| **Banking** | Financial transactions, payments, account activity |
| **E-Commerce** | Customer clicks, product views, orders, purchases |
| **Transportation** | Vehicle location, speed, travel time, traffic conditions |

---

## Python and Pandas
Python provides several powerful libraries for data analytics. **Pandas** is one of the most widely used libraries, offering data structures and functions for manipulating and analyzing structured data.

### Typical Operations Using Pandas
* Loading datasets
* Inspecting dataset structure
* Identifying data types
* Detecting missing values
* Cleaning data
* Filtering records
* Performing statistical analysis
* Preparing data for machine learning

### Example
```python
import pandas as pd

dataset = pd.read_csv("Data.csv")

print(dataset.head())
print(dataset.shape)
print(dataset.info())
print(dataset.isnull().sum())

```

---

## Data Analytics Workflow

```text
Data Collection
       ↓
Data Understanding
       ↓
Data Cleaning
       ↓
Data Transformation
       ↓
Data Analysis
       ↓
Interpretation
       ↓
Machine Learning

```

This workflow helps ensure that raw data is properly understood and prepared before applying analytical or machine learning techniques.

---

## Result

Thus, the dataset and fundamental data analytics concepts were studied successfully using Python and Pandas. The characteristics of the dataset, different data types, publicly available datasets, real-time datasets, and their applications were analyzed. The dataset was also examined for its structure and suitability for further data analysis and machine learning.
