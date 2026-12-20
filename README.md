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
<b>Exercise 5/10 — Missing Value Handling</b>

Let's practise <code>isna()</code>, <code>fillna()</code> and <code>dropna()</code>.

Use this new dataset:
```Python
df = pd.DataFrame({
    "station_id": [201, 202, 203, 204, 205, 206],
    "district": ["Kolkata", "Howrah", "Nadia", "Kolkata", "Howrah", "Nadia"],
    "ndvi": [0.25, np.nan, 0.72, 0.31, 0.48, np.nan],
    "lst": [37.5, 34.2, np.nan, 38.1, 35.0, 29.4],
    "rainfall": [280, 190, 420, np.nan, 210, 460]
})
```
<b>Your tasks:</b>
<ul>
    <li>Count missing values in every column.</li>
    <li>Fill missing NDVI values with the overall mean NDVI.</li>
    <li>Fill missing LST values with the overall median LST.</li>
    <li>Remove rows where rainfall is missing.</li>
    <li>Display the final DataFrame and its shape.</li>
</ul>

Remember to use a copy if you want to preserve the original dataset.

# Python Script & Solution of Exercise 05/10

```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [201, 202, 203, 204, 205, 206],
    "district": ["Kolkata", "Howrah", "Nadia", "Kolkata", "Howrah", "Nadia"],
    "ndvi": [0.25, np.nan, 0.72, 0.31, 0.48, np.nan],
    "lst": [37.5, 34.2, np.nan, 38.1, 35.0, 29.4],
    "rainfall": [280, 190, 420, np.nan, 210, 460]
})

print(df.isna()) # This one only I looked from Google coz I by mistakenly wrote isnan() instead of isna()

df1 = df.copy()

df1["ndvi"] = df1["ndvi"].fillna(df["ndvi"].mean())
df1["lst"] = df1["lst"].fillna(df["lst"].median())
df1["rainfall"] = df["rainfall"].dropna()
print(df1)
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 6/10 — Sorting and Ranking</b>

Back to the original dataset from Exercise 1.

<b>Your tasks:</b>
<ul>
    <li>Sort stations by LST in descending order.</li>
    <li>Display the top 3 hottest stations.</li>
    <li>Sort stations by rainfall in ascending order.</li>
    <li>Display only <code>station_id</code>, <code>district</code> and <code>rainfall</code>.</li>
</ul>
Use <code>sort_values()</code> & <code>head()</code>.


# Python Script & Solution of Exercise 06/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [201, 202, 203, 204, 205, 206],
    "district": ["Kolkata", "Howrah", "Nadia", "Kolkata", "Howrah", "Nadia"],
    "ndvi": [0.25, np.nan, 0.72, 0.31, 0.48, np.nan],
    "lst": [37.5, 34.2, np.nan, 38.1, 35.0, 29.4],
    "rainfall": [280, 190, 420, np.nan, 210, 460]
})

df1 = df.copy()

df1 = df1.sort_values(by="lst",ascending=False)
print(df1.head(3))

df2 = df.copy()
df2 = df2.sort_values(by="rainfall",ascending=True)
df2 = df2.dropna(subset=["rainfall"]) # well I added this too
print(df2[["station_id","district","rainfall"]])
```
```Python
GOING TO UPLOAD soon.....
```


<b>Exercise 7/10 — Merge and Join</b>

Let's revise combining datasets.

Use this original dataset:

```Python
df = pd.DataFrame({
    "station_id": [101, 102, 103, 104],
    "district": ["Kolkata", "Howrah", "Nadia", "Hooghly"],
    "ndvi": [0.21, 0.45, 0.78, 0.56]
})
```

And create another DataFrame:

```Python
district_info = pd.DataFrame({
    "district": ["Kolkata", "Howrah", "Nadia", "Hooghly"],
    "population": [4500000, 1200000, 2800000, 1800000],
    "risk_level": ["High", "Medium", "Low", "Medium"]
})
```

<b>Your tasks:</b>
<ul>
    <li>Merge both DataFrames using <code>district</code> as the common column.</li>
    <li>Use a <code>left</code> join</li>
    <li>Store the result in <code>merged_df.</code></li>
    <li>Display <code>station_id</code>, <code>district</code>, <code>population</code> and <code>risk_level</code>.</li>
    <li>Check the shape.</li>
</ul>

# Python Script & Solution of Exercise 07/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [101, 102, 103, 104],
    "district": ["Kolkata", "Howrah", "Nadia", "Hooghly"],
    "ndvi": [0.21, 0.45, 0.78, 0.56]
})

district_info = pd.DataFrame({
    "district": ["Kolkata", "Howrah", "Nadia", "Hooghly"],
    "population": [4500000, 1200000, 2800000, 1800000],
    "risk_level": ["High", "Medium", "Low", "Medium"]
})



merged_df = df.merge(district_info,on="district",how="left")
df1 = merged_df.copy()
df1 = df1[["station_id","district","population","risk_level"]]
print(df1)
print(df1.shape) # 4 rows & 4 columns
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 9/10 — Functions and apply()</b>

One of our final revision exercises!

Use this dataset:

```Python
df = pd.DataFrame({
    "station_id": [301, 302, 303, 304, 305, 306],
    "ndvi": [0.15, 0.32, 0.48, 0.65, 0.82, 0.91]
})
```

<b>Your tasks:</b>
<ul>
    <li>Define a function named <code>classify_ndvi()</code>.</li>
    <li>Classify NDVI using these conditions</li>
    <li><b>NDVI </b>Below 0.20 as <b>Very Low</b>.</li>
    <li><b>NDVI </b>0.20 to below 0.40 as <b>Low</b</li>
    <li><b>NDVI </b>0.40 to below 0.60 as <b>Moderate</b</li>
    <li><b>NDVI </b>0.60 to below 0.80 as <b>High</b</li>
    <li><b>NDVI </b>0.80 or above as <b>Very High</b</li>
</ul>

# Python Script & Solution of Exercise 09/10
```Python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "station_id": [301, 302, 303, 304, 305, 306],
    "ndvi": [0.15, 0.32, 0.48, 0.65, 0.82, 0.91]
})

def classify_ndvi(ndvi):
    if ndvi < 0.20:
        return "Very Low"
    elif ndvi < 0.40:
        return "Low"
    elif ndvi < 0.60:
        return "Moderate"
    elif ndvi < 0.80:
        return "High"
    else:
        return "Very High"

df["vegetation_class"] = df["ndvi"].apply(classify_ndvi)
print(df)
```
```Python
GOING TO UPLOAD soon.....
```

<b>Exercise 10/10 — Final Revision Challenge</b>

Let's finish with <code>concat()</code>, <code>drop_duplicates()</code> and <code>reset_index()</code>.

Two field survey teams collected environmental data.
```Python
team_a = pd.DataFrame({
    "station_id": [401, 402, 403],
    "district": ["Kolkata", "Howrah", "Nadia"],
    "ndvi": [0.25, 0.61, 0.78]
})

team_b = pd.DataFrame({
    "station_id": [403, 404, 405],
    "district": ["Nadia", "Hooghly", "Kolkata"],
    "ndvi": [0.78, 0.45, 0.32]
})
```
<b>Your tasks:</b>
<ul>
    <li>Combine both DataFrames vertically using <code>pd.concat()</code>.</li>
    <li>Remove duplicate records based on <code>station_id.</code></li>
    <li>Reset the index using <code>drop=True</code>.</li>
    <li>Display the final DataFrame.</li>
    <li>Display its shape.</li>
</ul>

This is your final exercise in Round 3. Let's see if you remember the syntax! 🚀

# Python Script & Solution of Exercise 09/10
```Python
import pandas as pd
import numpy as np

team_a = pd.DataFrame({
    "station_id": [401, 402, 403],
    "district": ["Kolkata", "Howrah", "Nadia"],
    "ndvi": [0.25, 0.61, 0.78]
})

team_b = pd.DataFrame({
    "station_id": [403, 404, 405],
    "district": ["Nadia", "Hooghly", "Kolkata"],
    "ndvi": [0.78, 0.45, 0.32]
})

merged_df = pd.concat([team_a,team_b],axis=0)
merged_df = merged_df.drop_duplicates(subset=["station_id"])
print(merged_df)
```
```Python
GOING TO UPLOAD soon.....
```
