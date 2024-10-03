# Exploratory Data Analysis 


**EDA adalah proses analisis data yang bertujuan untuk memahami karakteristik dataset secara lebih mendalam. Dalam EDA, kita mengeksplorasi data, mengidentifikasi pola, menggali hubungan antar variabel, dan mencari insights yang dapat membantu dalam pengambilan keputusan lebih lanjut.**


       import numpy as np
       import pandas as pd
       import matplotlib.pyplot as plt
       import seaborn as sns

### Load Data

      data = pd.read_csv  pd.read_csv("C:\\Users\\IPSD\\Virtual_Reality_in_Education_Impact.csv")
      data

**Output**

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Student_ID</th>
      <th>Age</th>
      <th>Gender</th>
      <th>Grade_Level</th>
      <th>Field_of_Study</th>
      <th>Usage_of_VR_in_Education</th>
      <th>Hours_of_VR_Usage_Per_Week</th>
      <th>Engagement_Level</th>
      <th>Improvement_in_Learning_Outcomes</th>
      <th>Subject</th>
      <th>Instructor_VR_Proficiency</th>
      <th>Perceived_Effectiveness_of_VR</th>
      <th>Access_to_VR_Equipment</th>
      <th>Impact_on_Creativity</th>
      <th>Stress_Level_with_VR_Usage</th>
      <th>Collaboration_with_Peers_via_VR</th>
      <th>Feedback_from_Educators_on_VR</th>
      <th>Interest_in_Continuing_VR_Based_Learning</th>
      <th>Region</th>
      <th>School_Support_for_VR_in_Curriculum</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>STUD0001</td>
      <td>13</td>
      <td>Non-binary</td>
      <td>Postgraduate</td>
      <td>Science</td>
      <td>No</td>
      <td>6</td>
      <td>1</td>
      <td>Yes</td>
      <td>Computer Science</td>
      <td>Intermediate</td>
      <td>3</td>
      <td>Yes</td>
      <td>5</td>
      <td>High</td>
      <td>No</td>
      <td>Neutral</td>
      <td>No</td>
      <td>South America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>1</th>
      <td>STUD0002</td>
      <td>16</td>
      <td>Non-binary</td>
      <td>Undergraduate</td>
      <td>Medicine</td>
      <td>No</td>
      <td>6</td>
      <td>1</td>
      <td>Yes</td>
      <td>Math</td>
      <td>Beginner</td>
      <td>2</td>
      <td>Yes</td>
      <td>3</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Positive</td>
      <td>No</td>
      <td>Oceania</td>
      <td>No</td>
    </tr>
    <tr>
      <th>2</th>
      <td>STUD0003</td>
      <td>15</td>
      <td>Prefer not to say</td>
      <td>High School</td>
      <td>Science</td>
      <td>No</td>
      <td>4</td>
      <td>5</td>
      <td>Yes</td>
      <td>Art</td>
      <td>Advanced</td>
      <td>5</td>
      <td>Yes</td>
      <td>2</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Neutral</td>
      <td>Yes</td>
      <td>Oceania</td>
      <td>No</td>
    </tr>
    <tr>
      <th>3</th>
      <td>STUD0004</td>
      <td>24</td>
      <td>Female</td>
      <td>Postgraduate</td>
      <td>Engineering</td>
      <td>Yes</td>
      <td>2</td>
      <td>4</td>
      <td>No</td>
      <td>Economics</td>
      <td>Beginner</td>
      <td>5</td>
      <td>No</td>
      <td>3</td>
      <td>High</td>
      <td>No</td>
      <td>Neutral</td>
      <td>No</td>
      <td>Europe</td>
      <td>Yes</td>
    </tr>
    <tr>
      <th>4</th>
      <td>STUD0005</td>
      <td>22</td>
      <td>Non-binary</td>
      <td>Undergraduate</td>
      <td>Arts</td>
      <td>Yes</td>
      <td>10</td>
      <td>3</td>
      <td>No</td>
      <td>Art</td>
      <td>Beginner</td>
      <td>4</td>
      <td>Yes</td>
      <td>1</td>
      <td>Medium</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>North America</td>
      <td>Yes</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4995</th>
      <td>STUD4996</td>
      <td>18</td>
      <td>Male</td>
      <td>Undergraduate</td>
      <td>Engineering</td>
      <td>No</td>
      <td>10</td>
      <td>4</td>
      <td>No</td>
      <td>Biology</td>
      <td>Advanced</td>
      <td>1</td>
      <td>Yes</td>
      <td>1</td>
      <td>High</td>
      <td>Yes</td>
      <td>Neutral</td>
      <td>Yes</td>
      <td>Asia</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4996</th>
      <td>STUD4997</td>
      <td>25</td>
      <td>Male</td>
      <td>High School</td>
      <td>Medicine</td>
      <td>No</td>
      <td>5</td>
      <td>1</td>
      <td>Yes</td>
      <td>Art</td>
      <td>Advanced</td>
      <td>4</td>
      <td>Yes</td>
      <td>5</td>
      <td>Medium</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>South America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4997</th>
      <td>STUD4998</td>
      <td>25</td>
      <td>Female</td>
      <td>High School</td>
      <td>Engineering</td>
      <td>No</td>
      <td>1</td>
      <td>4</td>
      <td>No</td>
      <td>Computer Science</td>
      <td>Beginner</td>
      <td>2</td>
      <td>No</td>
      <td>3</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>North America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4998</th>
      <td>STUD4999</td>
      <td>22</td>
      <td>Female</td>
      <td>Undergraduate</td>
      <td>Science</td>
      <td>No</td>
      <td>4</td>
      <td>3</td>
      <td>Yes</td>
      <td>Math</td>
      <td>Beginner</td>
      <td>3</td>
      <td>Yes</td>
      <td>3</td>
      <td>Low</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>Africa</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4999</th>
      <td>STUD5000</td>
      <td>21</td>
      <td>Male</td>
      <td>Undergraduate</td>
      <td>Medicine</td>
      <td>Yes</td>
      <td>1</td>
      <td>1</td>
      <td>No</td>
      <td>Economics</td>
      <td>Intermediate</td>
      <td>2</td>
      <td>Yes</td>
      <td>4</td>
      <td>Low</td>
      <td>No</td>
      <td>Positive</td>
      <td>Yes</td>
      <td>Asia</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>
<p>5000 rows × 20 columns</p>
</div>

### Basic Info
### Menampilkan 5 data teratas

      data.head()

**Output**
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Student_ID</th>
      <th>Age</th>
      <th>Gender</th>
      <th>Grade_Level</th>
      <th>Field_of_Study</th>
      <th>Usage_of_VR_in_Education</th>
      <th>Hours_of_VR_Usage_Per_Week</th>
      <th>Engagement_Level</th>
      <th>Improvement_in_Learning_Outcomes</th>
      <th>Subject</th>
      <th>Instructor_VR_Proficiency</th>
      <th>Perceived_Effectiveness_of_VR</th>
      <th>Access_to_VR_Equipment</th>
      <th>Impact_on_Creativity</th>
      <th>Stress_Level_with_VR_Usage</th>
      <th>Collaboration_with_Peers_via_VR</th>
      <th>Feedback_from_Educators_on_VR</th>
      <th>Interest_in_Continuing_VR_Based_Learning</th>
      <th>Region</th>
      <th>School_Support_for_VR_in_Curriculum</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>STUD0001</td>
      <td>13</td>
      <td>Non-binary</td>
      <td>Postgraduate</td>
      <td>Science</td>
      <td>No</td>
      <td>6</td>
      <td>1</td>
      <td>Yes</td>
      <td>Computer Science</td>
      <td>Intermediate</td>
      <td>3</td>
      <td>Yes</td>
      <td>5</td>
      <td>High</td>
      <td>No</td>
      <td>Neutral</td>
      <td>No</td>
      <td>South America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>1</th>
      <td>STUD0002</td>
      <td>16</td>
      <td>Non-binary</td>
      <td>Undergraduate</td>
      <td>Medicine</td>
      <td>No</td>
      <td>6</td>
      <td>1</td>
      <td>Yes</td>
      <td>Math</td>
      <td>Beginner</td>
      <td>2</td>
      <td>Yes</td>
      <td>3</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Positive</td>
      <td>No</td>
      <td>Oceania</td>
      <td>No</td>
    </tr>
    <tr>
      <th>2</th>
      <td>STUD0003</td>
      <td>15</td>
      <td>Prefer not to say</td>
      <td>High School</td>
      <td>Science</td>
      <td>No</td>
      <td>4</td>
      <td>5</td>
      <td>Yes</td>
      <td>Art</td>
      <td>Advanced</td>
      <td>5</td>
      <td>Yes</td>
      <td>2</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Neutral</td>
      <td>Yes</td>
      <td>Oceania</td>
      <td>No</td>
    </tr>
    <tr>
      <th>3</th>
      <td>STUD0004</td>
      <td>24</td>
      <td>Female</td>
      <td>Postgraduate</td>
      <td>Engineering</td>
      <td>Yes</td>
      <td>2</td>
      <td>4</td>
      <td>No</td>
      <td>Economics</td>
      <td>Beginner</td>
      <td>5</td>
      <td>No</td>
      <td>3</td>
      <td>High</td>
      <td>No</td>
      <td>Neutral</td>
      <td>No</td>
      <td>Europe</td>
      <td>Yes</td>
    </tr>
    <tr>
      <th>4</th>
      <td>STUD0005</td>
      <td>22</td>
      <td>Non-binary</td>
      <td>Undergraduate</td>
      <td>Arts</td>
      <td>Yes</td>
      <td>10</td>
      <td>3</td>
      <td>No</td>
      <td>Art</td>
      <td>Beginner</td>
      <td>4</td>
      <td>Yes</td>
      <td>1</td>
      <td>Medium</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>North America</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>
</div>

### Menampilkan 5 data terbawah

        data.tail()

**Output**

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Student_ID</th>
      <th>Age</th>
      <th>Gender</th>
      <th>Grade_Level</th>
      <th>Field_of_Study</th>
      <th>Usage_of_VR_in_Education</th>
      <th>Hours_of_VR_Usage_Per_Week</th>
      <th>Engagement_Level</th>
      <th>Improvement_in_Learning_Outcomes</th>
      <th>Subject</th>
      <th>Instructor_VR_Proficiency</th>
      <th>Perceived_Effectiveness_of_VR</th>
      <th>Access_to_VR_Equipment</th>
      <th>Impact_on_Creativity</th>
      <th>Stress_Level_with_VR_Usage</th>
      <th>Collaboration_with_Peers_via_VR</th>
      <th>Feedback_from_Educators_on_VR</th>
      <th>Interest_in_Continuing_VR_Based_Learning</th>
      <th>Region</th>
      <th>School_Support_for_VR_in_Curriculum</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>4995</th>
      <td>STUD4996</td>
      <td>18</td>
      <td>Male</td>
      <td>Undergraduate</td>
      <td>Engineering</td>
      <td>No</td>
      <td>10</td>
      <td>4</td>
      <td>No</td>
      <td>Biology</td>
      <td>Advanced</td>
      <td>1</td>
      <td>Yes</td>
      <td>1</td>
      <td>High</td>
      <td>Yes</td>
      <td>Neutral</td>
      <td>Yes</td>
      <td>Asia</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4996</th>
      <td>STUD4997</td>
      <td>25</td>
      <td>Male</td>
      <td>High School</td>
      <td>Medicine</td>
      <td>No</td>
      <td>5</td>
      <td>1</td>
      <td>Yes</td>
      <td>Art</td>
      <td>Advanced</td>
      <td>4</td>
      <td>Yes</td>
      <td>5</td>
      <td>Medium</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>South America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4997</th>
      <td>STUD4998</td>
      <td>25</td>
      <td>Female</td>
      <td>High School</td>
      <td>Engineering</td>
      <td>No</td>
      <td>1</td>
      <td>4</td>
      <td>No</td>
      <td>Computer Science</td>
      <td>Beginner</td>
      <td>2</td>
      <td>No</td>
      <td>3</td>
      <td>Low</td>
      <td>Yes</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>North America</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4998</th>
      <td>STUD4999</td>
      <td>22</td>
      <td>Female</td>
      <td>Undergraduate</td>
      <td>Science</td>
      <td>No</td>
      <td>4</td>
      <td>3</td>
      <td>Yes</td>
      <td>Math</td>
      <td>Beginner</td>
      <td>3</td>
      <td>Yes</td>
      <td>3</td>
      <td>Low</td>
      <td>No</td>
      <td>Negative</td>
      <td>Yes</td>
      <td>Africa</td>
      <td>No</td>
    </tr>
    <tr>
      <th>4999</th>
      <td>STUD5000</td>
      <td>21</td>
      <td>Male</td>
      <td>Undergraduate</td>
      <td>Medicine</td>
      <td>Yes</td>
      <td>1</td>
      <td>1</td>
      <td>No</td>
      <td>Economics</td>
      <td>Intermediate</td>
      <td>2</td>
      <td>Yes</td>
      <td>4</td>
      <td>Low</td>
      <td>No</td>
      <td>Positive</td>
      <td>Yes</td>
      <td>Asia</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>
</div>

### Menampilkan informasi data

       data.info()

**Output**

![Screenshot 2024-10-03 141314](https://github.com/user-attachments/assets/3f98a663-c747-4832-9eca-bcae755a1ad4)


### Menampilkan statistika deskriptif

      data.describe()

**Output**

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Age</th>
      <th>Hours_of_VR_Usage_Per_Week</th>
      <th>Engagement_Level</th>
      <th>Perceived_Effectiveness_of_VR</th>
      <th>Impact_on_Creativity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>5000.000000</td>
      <td>5000.000000</td>
      <td>5000.000000</td>
      <td>5000.000000</td>
      <td>5000.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>21.182200</td>
      <td>5.025400</td>
      <td>3.021400</td>
      <td>2.951600</td>
      <td>3.019600</td>
    </tr>
    <tr>
      <th>std</th>
      <td>5.461957</td>
      <td>3.140816</td>
      <td>1.427358</td>
      <td>1.417625</td>
      <td>1.437508</td>
    </tr>
    <tr>
      <th>min</th>
      <td>12.000000</td>
      <td>0.000000</td>
      <td>1.000000</td>
      <td>1.000000</td>
      <td>1.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>16.000000</td>
      <td>2.000000</td>
      <td>2.000000</td>
      <td>2.000000</td>
      <td>2.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>21.000000</td>
      <td>5.000000</td>
      <td>3.000000</td>
      <td>3.000000</td>
      <td>3.000000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>26.000000</td>
      <td>8.000000</td>
      <td>4.000000</td>
      <td>4.000000</td>
      <td>4.000000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>30.000000</td>
      <td>10.000000</td>
      <td>5.000000</td>
      <td>5.000000</td>
      <td>5.000000</td>
    </tr>
  </tbody>
</table>
</div>

 ### Cek data duplikat

     data.duplicated().sum()

**Output**

0

### Cek missing value

      null_values = data.isnull().sum()
      null_values

**Output**

![image](https://github.com/user-attachments/assets/e5a178aa-3c87-4885-9097-944b3eaa6264)

### cek unique values

      unik = data.nunique()
      unik


![image](https://github.com/user-attachments/assets/bbe514db-0452-4818-b2a2-f82616aa20ec)

### Visualize nilai unik

      #menghitung data unik
      unique_counts = data.nunique()
      #membuat bar plot
      unique_counts.plot(kind='bar', figsize=(8,6), color='pink')
      #memasukkan judul untuk bar plot
      plt.title("unique values")
      #menampilkan bar plot
      plt.show()

![image](https://github.com/user-attachments/assets/a2b37ab1-4f93-4739-baf6-16950591be16)

 ### Cek tipe data

      data.dtypes

![image](https://github.com/user-attachments/assets/563ff0bf-27b3-4f72-9b1d-d413e82de053)

### filter berdasarkan Gender
```
# menghitung jumlah masing-masing kolom gender
gender_counts = data['Gender'].value_counts()
# membuat pie chart 
plt.pie(gender_counts, labels=gender_counts.index, autopct='%1.1f%%')
# menambahkan judul
plt.title('Distribusi Gender')
# menampilakn pie chart
plt.show()
```
![image](https://github.com/user-attachments/assets/ed8b6d72-9698-42ee-80fd-661ee90b1da9)

### filter berdasarkan jumlah female student dalam bidang science
``` 
filtered_data = data[(data['Field_of_Study'] == 'Science') & (data['Gender'] == 'Female')]

# mengatur ukuran  gambar
plt.figure(figsize=(7, 6))
# menghitung jumlah observasi pada sumbu x
sns.countplot(x='Grade_Level', data=filtered_data, color='salmon')
# menambahkan judul
plt.title("Count of Female Students in Science by Grade Level")
plt.xlabel("Grade Level")
plt.ylabel("Count")
plt.xticks(rotation=45)
plt.show()
```

![image](https://github.com/user-attachments/assets/2c75b6a2-73a4-4a2e-9c2c-234030c55057)

### filter berdasarkan jumlah male student dalam bidang engineering
```
filtered_data2 = data[(data['Field_of_Study'] == 'Engineering') & (data['Gender'] == 'Male')]

plt.figure(figsize=(7, 6))
sns.countplot(x='Grade_Level', data=filtered_data2, color='salmon')
plt.title("Count of Male Students in Engineering by Grade Level")
plt.xlabel("Grade Level")
plt.ylabel("Count")
plt.xticks(rotation=45)
plt.show()
```

![image](https://github.com/user-attachments/assets/8085a230-8857-4cdd-940b-d0bf7198c60b)

### box plot untuk deteksi outliers

      numeric_columns = ['Age', 'Hours_of_VR_Usage_Per_Week', 'Perceived_Effectiveness_of_VR', 
                         'Engagement_Level', 'Impact_on_Creativity']

      # Visualize outliers using box plots
      plt.figure(figsize=(8, 6))
      sns.boxplot(data=data[numeric_columns])
      plt.title("Box Plot for Outlier Detection in Numeric Columns")
      plt.xticks(rotation=25)
      plt.show()

      # Calculate the IQR for outlier detection
      Q1 = data[numeric_columns].quantile(0.25)
      Q3 = data[numeric_columns].quantile(0.75)
      IQR = Q3 - Q1

      # Detect outliers
      outliers = ((data[numeric_columns] < (Q1 - 1.5 * IQR)) | (data[numeric_columns] > (Q3 + 1.5 * IQR))).sum()
      outliers

![image](https://github.com/user-attachments/assets/097c742b-1970-43c2-87b4-9158a89f7ef0)
![image](https://github.com/user-attachments/assets/ce815e39-52c1-4d03-97e4-5632764b8578)

### membuat korelasi untuk kolom numerik

      columns_for_correlation = ['Age', 'Perceived_Effectiveness_of_VR', 'Impact_on_Creativity', 
                                 'Engagement_Level', 'Hours_of_VR_Usage_Per_Week']

      # Compute the correlation matrix
      correlation_matrix = data[columns_for_correlation].corr()

      # Plot the heatmap
      plt.figure(figsize=(8, 6))
      sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', linewidths=0.5)
      plt.title("Correlation Matrix of Selected Columns")
      plt.show()

![image](https://github.com/user-attachments/assets/fa59c466-6ce8-4c71-86a3-a639156bcf05)

