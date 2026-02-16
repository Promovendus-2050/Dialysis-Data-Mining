##The Core Problem

##Question 1
In recent times, the cost of care has shot up, especially in developed countries. Kidney care, in
particular dialysis, has a disproportionately high ecologic footprint within healthcare through
greenhouse emissions, natural resources depletion and waste generation. Dialysis is 18 times
more resource intensive than the general healthcare emissions burden of a typical patient. A
typical haemodialysis session uses ~400L of tap water and ~20 kWh per patient and produces
several kgs of waste. Thus, there is an urgent need to drastically lower the footprint of dialysis.

#Answer
Definition of Efficiency (State-wise):
Efficiency in dialysis centers means achieving the best patient outcomes (low mortality, low hospitalization, low readmission) while minimizing resource usage (stations, shifts, staff, water, energy) and adverse events (infection, transfusion).

Based on the variables, I’ll define Efficiency as:

“A composite score combining high patient survival, low mortality & hospitalization, minimal readmission, low infection/transfusion, and adequate access to treatment with fewer stations/resources.”

So for state-level efficiency, I will aggregate facility-level scores and rank states.

Which states in the US are most Efficient in terms of hospital dialysis case treatment and
discharge?

#Question 2
A Table of + and - indicators

##Answer
Indicator Type	Variable	Justification
Positive (+)	Five Star	Higher rating = better quality care

Positive (+)	Patient Survival Category (Better than Expected)	Indicates better patient outcomes

Positive (+)	% Prevalent Patients Waitlisted	Higher = better long-term transplant management

Positive (+)	Fistula Rate	Higher fistula usage = better practice (lower infection risk)

Positive (+)	Offers Home Hemodialysis Training	Improves flexibility & reduces in-center resource load

Negative (-)	Mortality Rate (Facility)	Lower mortality = higher efficiency

Negative (-)	Hospitalization Rate	Lower hospitalization = better care

Negative (-)	Readmission Rate	Lower readmissions = better follow-up

Negative (-)	Standard Infection Ratio (SIR)	Lower infection = safer practice

Negative (-)	Transfusion Rate	Lower transfusions = better anemia management

Negative (-)	Long-Term Catheter Usage	Lower = better vascular access care


```python
def first_fit(block_size, process_size):
    allocation = [-1] * len(process_size)

    for i in range(len(process_size)):
        for j in range(len(block_size)):
            if block_size[j] >= process_size[i]:
                allocation[i] = j
                block_size[j] -= process_size[i]
                break
    return allocation


def best_fit(block_size, process_size):
    allocation = [-1] * len(process_size)

    for i in range(len(process_size)):
        best_idx = -1
        for j in range(len(block_size)):
            if block_size[j] >= process_size[i]:
                if best_idx == -1 or block_size[j] < block_size[best_idx]:
                    best_idx = j
        if best_idx != -1:
            allocation[i] = best_idx
            block_size[best_idx] -= process_size[i]
    return allocation


def worst_fit(block_size, process_size):
    allocation = [-1] * len(process_size)

    for i in range(len(process_size)):
        worst_idx = -1
        for j in range(len(block_size)):
            if block_size[j] >= process_size[i]:
                if worst_idx == -1 or block_size[j] > block_size[worst_idx]:
                    worst_idx = j
        if worst_idx != -1:
            allocation[i] = worst_idx
            block_size[worst_idx] -= process_size[i]
    return allocation


def print_allocation(process_size, allocation):
    print("\nProcess No.\tProcess Size\tBlock No.")
    for i in range(len(process_size)):
        print(f"{i + 1}\t\t{process_size[i]}\t\t", end="")
        if allocation[i] != -1:
            print(allocation[i] + 1)
        else:
            print("Not Allocated")


if __name__ == "__main__":
    block_size = [100, 500, 200, 300, 600]
    process_size = [212, 417, 112, 426]

    print("\nFirst Fit Allocation:")
    ff_allocation = first_fit(block_size.copy(), process_size)
    print_allocation(process_size, ff_allocation)

    print("\nBest Fit Allocation:")
    bf_allocation = best_fit(block_size.copy(), process_size)
    print_allocation(process_size, bf_allocation)

    print("\nWorst Fit Allocation:")
    wf_allocation = worst_fit(block_size.copy(), process_size)
    print_allocation(process_size, wf_allocation)

```

    
    First Fit Allocation:
    
    Process No.	Process Size	Block No.
    1		212		2
    2		417		5
    3		112		2
    4		426		Not Allocated
    
    Best Fit Allocation:
    
    Process No.	Process Size	Block No.
    1		212		4
    2		417		2
    3		112		3
    4		426		5
    
    Worst Fit Allocation:
    
    Process No.	Process Size	Block No.
    1		212		5
    2		417		2
    3		112		5
    4		426		Not Allocated



```python
import matplotlib.pyplot as plt

# Predefined dataset
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]
values = [15, 25, 35, 20, 5]
categories = ['A', 'B', 'C', 'D', 'E']

# 1. Line Chart
plt.figure(figsize=(6, 4))
plt.plot(x, y, marker='o', color='b')
plt.title('Line Chart')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.grid(True)
plt.show()

# 2. Bar Chart
plt.figure(figsize=(6, 4))
plt.bar(categories, values, color='orange')
plt.title('Bar Chart')
plt.xlabel('Categories')
plt.ylabel('Values')
plt.show()

# 3. Scatter Plot
plt.figure(figsize=(6, 4))
plt.scatter(x, y, color='green')
plt.title('Scatter Plot')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.show()

# 4. Pie Chart
plt.figure(figsize=(6, 6))
plt.pie(values, labels=categories, autopct='%1.1f%%', startangle=90)
plt.title('Pie Chart')
plt.show()

# 5. Histogram
data = [1, 1, 2, 3, 3, 3, 4, 4, 5, 5, 5, 5, 6, 7, 8, 8, 9, 10]
plt.figure(figsize=(6, 4))
plt.hist(data, bins=6, color='purple', edgecolor='black')
plt.title('Histogram')
plt.xlabel('Value Range')
plt.ylabel('Frequency')
plt.show()

# 6. Boxplot
plt.figure(figsize=(6, 4))
plt.boxplot(data)
plt.title('Boxplot')
plt.ylabel('Values')
plt.show()

```


    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_0.png)
    



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_1.png)
    



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_2.png)
    



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_3.png)
    



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_4.png)
    



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_7_5.png)
    


#Question 3
Data Cleaning and Preprocessing - Then, clean the data by checking for missing values,
duplicates, and any necessary transformations.


```python
# Import libraries
import pandas as pd
import numpy as np

# Load dataset
df = pd.read_csv("dialysis_facility.csv")

# Check data info
print(df.info())

# Missing values
print("\nMissing Values per Column:\n", df.isnull().sum())

# Drop duplicates
df.drop_duplicates(inplace=True)

# Handle missing values
# Example: Fill categorical with mode, numerical with median
for col in df.columns:
    if df[col].dtype == 'object':
        df[col].fillna(df[col].mode()[0], inplace=True)
    else:
        df[col].fillna(df[col].median(), inplace=True)

# Convert date columns to datetime
date_cols = [col for col in df.columns if 'Date' in col]
for col in date_cols:
    df[col] = pd.to_datetime(df[col], errors='coerce')

# Standardize categorical values (trim spaces, lowercase)
df.columns = [col.strip() for col in df.columns]
for col in df.select_dtypes(include='object').columns:
    df[col] = df[col].str.strip().str.lower()

# Save cleaned file
df.to_csv("dialysis_cleaned.csv", index=False)

print("Data cleaning completed.")

```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 7580 entries, 0 to 7579
    Columns: 142 entries, # Of Dialysis Stations to nPCR Data Availability Code
    dtypes: float64(76), int64(27), object(39)
    memory usage: 8.2+ MB
    None
    
    Missing Values per Column:
     # Of Dialysis Stations                                 0
    95% C.I. (lower limit) for PPPW                      264
    95% C.I. (lower limit) for SWR                      3435
    95% C.I. (upper limit) for PPPW                      264
    95% C.I. (upper limit) for SWR                      3435
                                                        ... 
    Transfusion Rate: Lower Confidence Limit (2.5%)     2547
    Transfusion Rate: Upper Confidence Limit (97.5%)    2547
    YEARS Modality Switch BASED UPON                       0
    ZIP Code                                               0
    nPCR Data Availability Code                            0
    Length: 142, dtype: int64


    /tmp/ipython-input-103485893.py:23: FutureWarning: A value is trying to be set on a copy of a DataFrame or Series through chained assignment using an inplace method.
    The behavior will change in pandas 3.0. This inplace method will never work because the intermediate object on which we are setting values always behaves as a copy.
    
    For example, when doing 'df[col].method(value, inplace=True)', try using 'df.method({col: value}, inplace=True)' or df[col] = df[col].method(value) instead, to perform the operation inplace on the original object.
    
    
      df[col].fillna(df[col].median(), inplace=True)
    /tmp/ipython-input-103485893.py:21: FutureWarning: A value is trying to be set on a copy of a DataFrame or Series through chained assignment using an inplace method.
    The behavior will change in pandas 3.0. This inplace method will never work because the intermediate object on which we are setting values always behaves as a copy.
    
    For example, when doing 'df[col].method(value, inplace=True)', try using 'df.method({col: value}, inplace=True)' or df[col] = df[col].method(value) instead, to perform the operation inplace on the original object.
    
    
      df[col].fillna(df[col].mode()[0], inplace=True)
    /tmp/ipython-input-103485893.py:28: UserWarning: Could not infer format, so each element will be parsed individually, falling back to `dateutil`. To ensure parsing is consistent and as-expected, please specify a format.
      df[col] = pd.to_datetime(df[col], errors='coerce')


    Data cleaning completed.


##Question 4
Descriptive Statistics - Begin by calculating basic statistics for continuous variables


```python
# Descriptive statistics for numeric columns
print(df.describe())

# Example insights
mortality_stats = df['Mortality Rate (Facility)'].describe()
print("\nMortality Rate Stats:\n", mortality_stats)

stations_stats = df['# Of Dialysis Stations'].describe()
print("\nDialysis Stations Stats:\n", stations_stats)

```

           # Of Dialysis Stations  95% C.I. (lower limit) for PPPW  \
    count             7580.000000                       7580.00000   
    mean                17.606201                          5.58219   
    min                  0.000000                          0.00000   
    25%                 12.000000                          1.70000   
    50%                 17.000000                          3.90000   
    75%                 23.000000                          7.40000   
    max                 80.000000                         49.10000   
    std                  8.679418                          5.70858   
    
           95% C.I. (lower limit) for SWR  95% C.I. (upper limit) for PPPW  \
    count                     7580.000000                      7580.000000   
    mean                         0.249356                        42.722467   
    min                          0.000000                         0.000000   
    25%                          0.120000                        32.800000   
    50%                          0.170000                        41.600000   
    75%                          0.210000                        51.400000   
    max                          3.510000                        97.000000   
    std                          0.312833                        14.697291   
    
           95% C.I. (upper limit) for SWR  Adult HD Kt/V data availability code  \
    count                     7580.000000                           7580.000000   
    mean                         2.564491                             22.804749   
    min                          0.260000                              1.000000   
    25%                          2.317500                              1.000000   
    50%                          2.440000                              1.000000   
    75%                          2.570000                              1.000000   
    max                         10.210000                            258.000000   
    std                          0.974718                             66.017109   
    
           Adult PD Kt/V data availability code  CMS Certification Number (CCN)  \
    count                           7580.000000                     7580.000000   
    mean                             158.031530                   329081.158839   
    min                                1.000000                    12306.000000   
    25%                                1.000000                   152568.500000   
    50%                              201.000000                   332634.500000   
    75%                              257.000000                   452778.250000   
    max                              258.000000                   852608.000000   
    std                              113.404987                   202438.036471   
    
                      Certification Date Claims Date  ...  \
    count                           7580           0  ...   
    mean   2005-03-12 12:11:12.506596352         NaT  ...   
    min              1968-01-01 00:00:00         NaT  ...   
    25%              1997-04-01 18:00:00         NaT  ...   
    50%              2006-12-13 00:00:00         NaT  ...   
    75%              2015-10-02 00:00:00         NaT  ...   
    max              2024-08-28 00:00:00         NaT  ...   
    std                              NaN         NaN  ...   
    
          Serum phosphorus Data Availability Code  Standard Infection Ratio  \
    count                             7580.000000               7580.000000   
    mean                                 8.843008                  0.310388   
    min                                  1.000000                  0.000000   
    25%                                  1.000000                  0.000000   
    50%                                  1.000000                  0.220000   
    75%                                  1.000000                  0.410000   
    max                                258.000000                  5.880000   
    std                                 41.317620                  0.378549   
    
           Standardized ED visits ratio (Facility)  \
    count                              7580.000000   
    mean                                  0.993628   
    min                                   0.000000   
    25%                                   0.730000   
    50%                                   0.940000   
    75%                                   1.180000   
    max                                   4.850000   
    std                                   0.409981   
    
          Standardized ED visits within 30 days of hospital discharge ratio (Facility)  \
    count                                        7580.000000                             
    mean                                            1.049455                             
    min                                             0.000000                             
    25%                                             0.740000                             
    50%                                             1.010000                             
    75%                                             1.300000                             
    max                                             4.610000                             
    std                                             0.484523                             
    
           Standardized First Kidney Transplant Waitlist Ratio  \
    count                                        7580.000000     
    mean                                            0.908522     
    min                                             0.000000     
    25%                                             0.737500     
    50%                                             0.820000     
    75%                                             0.900000     
    max                                             6.190000     
    std                                             0.606344     
    
           Transfusion Rate (Facility)  \
    count                  7580.000000   
    mean                     29.665989   
    min                       0.000000   
    25%                      21.400000   
    50%                      26.700000   
    75%                      32.800000   
    max                     280.000000   
    std                      18.734270   
    
           Transfusion Rate: Lower Confidence Limit (2.5%)  \
    count                                      7580.000000   
    mean                                         12.103681   
    min                                           0.000000   
    25%                                           7.000000   
    50%                                           9.800000   
    75%                                          13.300000   
    max                                         208.600000   
    std                                          11.338206   
    
           Transfusion Rate: Upper Confidence Limit (97.5%)      ZIP Code  \
    count                                       7580.000000   7580.000000   
    mean                                         114.529987  50411.067942   
    min                                           25.900000    603.000000   
    25%                                           97.700000  29434.500000   
    50%                                          111.000000  45844.000000   
    75%                                          126.700000  76705.750000   
    max                                          328.400000  99801.000000   
    std                                           37.162206  27924.120309   
    
           nPCR Data Availability Code  
    count                  7580.000000  
    mean                    254.891161  
    min                       1.000000  
    25%                     259.000000  
    50%                     259.000000  
    75%                     259.000000  
    max                     259.000000  
    std                      21.631597  
    
    [8 rows x 116 columns]
    
    Mortality Rate Stats:
     count    7580.000000
    mean       22.158997
    std         5.584219
    min         0.000000
    25%        18.600000
    50%        21.700000
    75%        25.300000
    max        66.700000
    Name: Mortality Rate (Facility), dtype: float64
    
    Dialysis Stations Stats:
     count    7580.000000
    mean       17.606201
    std         8.679418
    min         0.000000
    25%        12.000000
    50%        17.000000
    75%        23.000000
    max        80.000000
    Name: # Of Dialysis Stations, dtype: float64



```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.set_theme(style="whitegrid")

```

##Question 5
Visualize the Mortality Rate vs. Dialysis Stations


```python
plt.figure(figsize=(8,6))
sns.scatterplot(data=df, x='# Of Dialysis Stations', y='Mortality Rate (Facility)', hue='State')
plt.title('Mortality Rate vs Dialysis Stations')
plt.xlabel('Dialysis Stations')
plt.ylabel('Mortality Rate')
plt.legend(bbox_to_anchor=(1, 1))
plt.show()

```


    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_14_0.png)
    


##Question 6
Box Plot of Mortality Rates by Facility Type


```python
plt.figure(figsize=(8,6))
sns.boxplot(data=df, x='Profit or Non-Profit', y='Mortality Rate (Facility)')
plt.title('Mortality Rates by Facility Type')
plt.xlabel('Facility Type')
plt.ylabel('Mortality Rate')
plt.show()

```


    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_16_0.png)
    


##Question 7
Mortality Rate Confidence Interval Visualization


```python
plt.figure(figsize=(8,6))
sns.pointplot(data=df, x='State', y='Mortality Rate (Facility)',
              ci=None, color='blue', markers='o')
plt.errorbar(x=range(len(df['State'].unique())),
             y=df.groupby('State')['Mortality Rate (Facility)'].mean(),
             yerr=[df.groupby('State')['Mortality Rate (Facility)'].std()],
             fmt='none', color='red', capsize=5)
plt.xticks(rotation=90)
plt.title('Mortality Rate with Confidence Intervals')
plt.show()

```

    /tmp/ipython-input-2717791270.py:2: FutureWarning: 
    
    The `ci` parameter is deprecated. Use `errorbar=None` for the same effect.
    
      sns.pointplot(data=df, x='State', y='Mortality Rate (Facility)',



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_18_1.png)
    


##Question 8
Comparative Analysis of Dialysis Facilities


```python
plt.figure(figsize=(10,6))
sns.barplot(data=df, x='State', y='Transfusion Rate (Facility)', ci=None)
plt.xticks(rotation=90)
plt.title('Transfusion Rate by State')
plt.xlabel('State')
plt.ylabel('Transfusion Rate')
plt.show()

```

    /tmp/ipython-input-1006337627.py:2: FutureWarning: 
    
    The `ci` parameter is deprecated. Use `errorbar=None` for the same effect.
    
      sns.barplot(data=df, x='State', y='Transfusion Rate (Facility)', ci=None)



    
![png](Ui23cs30_DS_Lab_2_files/Ui23cs30_DS_Lab_2_20_1.png)
    

