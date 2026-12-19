# Daily Pandas Practice with ChatGPT, Claude. Meta AI (WhatsApp) 20th December 2026
<b>Exercise 1/10 — DataFrame Fundamentals</b>
Use this dataset:
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "district": [
        "Kolkata", "Howrah", "Nadia", "Hooghly",
        "Kolkata", "Nadia", "Howrah", "Hooghly"
    ],
    "ndvi": [0.21, 0.45, 0.78, 0.56, 0.18, 0.82, 0.39, 0.64],
    "lst": [37.2, 34.5, 28.1, 31.4, 38.5, 27.6, 35.8, 30.2],
    "rainfall": [280, 190, 420, 350, 300, 460, 210, 390]
})
```
<b>Your Task:</b>
<ul>
  <li>Display the first 5 rows.</li>
  <li>Display the last 3 rows.</li>
  <li>Find the number of rows and columns.</li>
  <li>Display all column names.</li>
  <li>Display statistical information about numerical columns.</li>
  <li>Select only district, <code>ndvi</code> and <code>lst</code></li>
</ul>

Take your time. Don't worry if you need to look up syntax occasionally.

# Python Script & Solution of Exercise 01/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "district": [
        "Kolkata", "Howrah", "Nadia", "Hooghly",
        "Kolkata", "Nadia", "Howrah", "Hooghly"
    ],
    "ndvi": [0.21, 0.45, 0.78, 0.56, 0.18, 0.82, 0.39, 0.64],
    "lst": [37.2, 34.5, 28.1, 31.4, 38.5, 27.6, 35.8, 30.2],
    "rainfall": [280, 190, 420, 350, 300, 460, 210, 390]
})
print(df.head(3)) # 1
print(df.tail(3)) # 2
print(df.shape) # 3 only this one I forgot and remembered from google
print(df.columns) # 4
print(df.dtypes) # 5
print(df[["district","ndvi","lst"]]) # 6
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 2/10 — Column Selection and Filtering</b>

Using the same dataset:

<b>Task:</b>
<ul>
  <li>Select only <code>station_id</code> and <code>rainfall</code>.</li>
  <li>Filter stations where NDVI is greater than <code>0.60</code>.</li>
  <li>Filter stations where LST is greater than <code>32</code> AND rainfall is greater than <code>200</code>.</li>
  <li>Display only <code>station_id</code>, <code>district</code>, <code>ndvi</code> and <code>lst</code> for the filtered results.</li>
</ul>

# Python Script & Solution of Exercise 02/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "district": [
        "Kolkata", "Howrah", "Nadia", "Hooghly",
        "Kolkata", "Nadia", "Howrah", "Hooghly"
    ],
    "ndvi": [0.21, 0.45, 0.78, 0.56, 0.18, 0.82, 0.39, 0.64],
    "lst": [37.2, 34.5, 28.1, 31.4, 38.5, 27.6, 35.8, 30.2],
    "rainfall": [280, 190, 420, 350, 300, 460, 210, 390]
})

df1 = df.copy()
print(df1[["station_id","rainfall"]])

df2 = df.copy()
df2 = df2[df2["ndvi"] > 0.60]
df2 = df2[(df2["lst"] > 32) & (df2["rainfall"] > 200)]
df2 = df2[["station_id","district","ndvi","lst"]]
print(df2)
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 3/10 — GroupBy and Aggregation</b>

Using the same dataset, calculate:
<ul>
  <li>Mean NDVI for each district.</li>
  <li>Maximum LST for each district.</li>
  <li>Mean rainfall for each district.</li>
  <li>Minimum rainfall for each district.</li>
</ul>

<b>Requirement:</b> Use a single <code>groupby()</code> with <code>.agg()</code> and named aggregation.

Hint:

```Python
df.groupby("district").agg(
    new_column=("existing_column", "aggregation")
)
```

# Python Script & Solution of Exercise 03/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "district": [
        "Kolkata", "Howrah", "Nadia", "Hooghly",
        "Kolkata", "Nadia", "Howrah", "Hooghly"
    ],
    "ndvi": [0.21, 0.45, 0.78, 0.56, 0.18, 0.82, 0.39, 0.64],
    "lst": [37.2, 34.5, 28.1, 31.4, 38.5, 27.6, 35.8, 30.2],
    "rainfall": [280, 190, 420, 350, 300, 460, 210, 390]
})

df1 = df.copy()
grouped_01 = df1.groupby("district")["ndvi"].agg("mean").reset_index()
grouped_02 = df1.groupby("district")["lst"].agg("max").reset_index()
grouped_03 = df1.groupby("district")["rainfall"].agg("mean").reset_index()
grouped_04 = df1.groupby("district")["rainfall"].agg("min").reset_index()

print(grouped_01)
print(grouped_02)
print(grouped_03)
print(grouped_04)
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 4/10 — <code>transform()</code> vs <code>agg()</code></b>

Let's check whether you remember the difference.

Using the same dataset:

<b>Tasks:</b>
<ul>
  <li>Create a column named <code>district_mean_ndvi</code>.</li>
  <li>Calculate the mean NDVI for each district using <code>transform(<b>"mean"</b>)</code>.</li>
  <li>Create another column named <code>district_mean_lst</code>.</li>
  <li>Calculate the mean LST for each district using <code>transform("<b>mean</b>")</code>.</li>
  <li>Display all rows with <code>station_id</code>, <code>district</code>, <code>ndvi</code>, <code>district_mean_ndvi</code>, <code>lst</code>, and <code>district_mean_lst</code>.</li>
</ul>

<b>Important</b>: The resulting DataFrame must retain all 8 original rows.

# Python Script & Solution of Exercise 04/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104, 105, 106, 107, 108],
    "district": [
        "Kolkata", "Howrah", "Nadia", "Hooghly",
        "Kolkata", "Nadia", "Howrah", "Hooghly"
    ],
    "ndvi": [0.21, 0.45, 0.78, 0.56, 0.18, 0.82, 0.39, 0.64],
    "lst": [37.2, 34.5, 28.1, 31.4, 38.5, 27.6, 35.8, 30.2],
    "rainfall": [280, 190, 420, 350, 300, 460, 210, 390]
})

df1 = df.copy()
df1["district_mean_ndvi"] = df1.groupby("district")["ndvi"].transform("mean")
df1["district_mean_lst"] = df1.groupby("district")["lst"].transform("mean")
df1 = df1[["station_id","district","ndvi","district_mean_ndvi","lst","district_mean_lst"]]
print(df1)
```
```Python
GOING TO UPLOAD soon.....
```
