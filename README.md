**Netflix Shows & Movies**

Name:Yaazhini S

Reg no: 212224230308

**Aim**


To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

**Procedure / Algorithm**

  1)Load dataset (netflix_titles.csv).
  
  2)Count movies vs TV shows.
  
  3)Group by country → top contributors.
  
  4)Create pivot table (release year vs type).
  
  5)Visualize with bar & line charts.

**Program**
```
import pandas as pd
df = pd.read_csv(
    "https://raw.githubusercontent.com/allenkong221/netflix-titles-dataset/main/netflix_titles.csv"
)
df
df.head()
df.tail()
print("Shape:", df.shape)
print("Rows:", df.shape[0])
print("Columns:", df.shape[1])
print("Column Names:")
for col in df.columns:
    print(col)
print(df.columns)
print(df.dtypes)
df.info()
df.describe()

```
```
df.isnull()
df.isnull().sum()
print((df.isnull().sum() / len(df)) * 100)
print(
    "Director missing percentage:",
    df['director'].isnull().sum() / len(df['director']) * 100
)

df['director'] = df['director'].fillna('Unknown')
print(
    "Director missing percentage after filling:",
    df['director'].isnull().sum() / len(df['director']) * 100
)
df['country'] = df['country'].fillna('Unknown')
df['cast'] = df['cast'].fillna('Unknown')
df['rating'] = df['rating'].fillna('Unknown')
print(df.isnull().sum())
df_drop = df.dropna(subset=['director', 'country'])
df_drop.head()
```
```
movies = df.loc[df['type'] == 'Movie']
print(movies.head())

tv_show = df.loc[df['type'] == 'TV Show']
print(tv_show)

print(df[['title', 'country', 'release_year']])

print(df.loc[100:120])

print(
    df.loc[
        (df['type'] == 'Movie') &
        (df['release_year'] > 2018)
    ]
)

print(
    df.loc[
        df['country'].str.contains('India', na=False),
        ['title', 'country']
    ]
)

print(
    df.loc[
        (df['type'] == 'TV Show') &
        (df['country'].str.contains('United States', na=False))
    ]
)

print(
    df.loc[
        (df['type'] == 'Movie') &
        (df['rating'] == 'PG-13')
    ]
)
```
```
df['Title Length'] = df['title'].str.len()

print(df['Title Length'].head())
df['Movie Age'] = 2026 - df['release_year']

print(df['Movie Age'])

df['Is Recent Content'] = df['release_year'] > 2018

print(df['Is Recent Content'])

print(
    df[
        [
            'title',
            'release_year',
            'Title Length',
            'Movie Age',
            'Is Recent Content'
        ]
    ].head()
)

longest_index = df['Title Length'].idxmax()
print("Longest title:", df.loc[longest_index, 'title'])

shortest_index = df['Title Length'].idxmin()
print("Shortest title:", df.loc[shortest_index, 'title'])

print("Average Movie Age:", df['Movie Age'].mean())

oldest_index = df['release_year'].idxmin()

print(
    "Oldest content:",
    df.loc[oldest_index, ['title', 'release_year']]
)

newest_index = df['release_year'].idxmax()

print(
    "Newest content:",
    df.loc[newest_index, ['title', 'release_year']]
)
```
```

print(df['title'].str.upper())

print(df['title'].str.lower())

print(df['title'].str.len())

print(
    df.loc[
        df['title'].str.contains(
            'Love',
            na=False,
            case=False
        ),
        ['title']
    ]
)

print(
    df.loc[
        df['title'].str.contains(
            'Life',
            na=False,
            case=False
        ),
        ['title']
    ]
)

print(
    df.loc[
        df['title'].str.startswith(
            'The',
            na=False
        ),
        ['title']
    ]
)

print(
    df.loc[
        df['title'].str.endswith(
            'Story',
            na=False
        ),
        ['title']
    ]
)

df['Primary Genre'] = df['listed_in'].str.split(',').str[0]

print(df['Primary Genre'].head())

print(
    df[
        ['title', 'listed_in', 'Primary Genre']
    ].head()
)
```
```
print(
    df.groupby('type')['title'].count()
)

print(
    df.groupby('type')['release_year'].mean()
)

print(
    df.groupby('rating')['title'].count()
)
```
```
countries = (
    df['country']
    .dropna()
    .str.split(',')
    .explode()
    .str.strip()
)

print(
    countries.value_counts().head(10)
)

directors = (
    df['director']
    .dropna()
    .str.split(',')
    .explode()
    .str.strip()
)

print(
    directors.value_counts().head(10)
)

genres = (
    df['listed_in']
    .dropna()
    .str.split(',')
    .explode()
    .str.strip()
)

print(
    genres.value_counts().head(10)
)
```
```
country_data = df.assign(
    country=df['country'].str.split(',')
).explode('country')

country_data['country'] = (
    country_data['country'].str.strip()
)

pivot_country = country_data.pivot_table(
    index='country',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)

print(pivot_country)



pivot_year = df.pivot_table(
    index='release_year',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)

print(pivot_year)
```
```

multi_df = df.set_index(['country', 'type'])

print(
    multi_df.loc['India', 'Movie']
)

print(
    multi_df.loc['United States', 'TV Show']
)
```
```

movies = df[df['type'] == 'Movie']
tv_shows = df[df['type'] == 'TV Show']

combined_df = pd.concat(
    [movies, tv_shows]
)

print(combined_df.head())

title_director = df[['title', 'director']]

title_country = df[['title', 'country']]

merged_df = pd.merge(
    title_director,
    title_country,
    on='title'
)

print(merged_df.head())
```
```
df['date_added'] = pd.to_datetime(
    df['date_added'],
    errors='coerce'
)

df['Year Added'] = df['date_added'].dt.year

df['Month Added'] = df['date_added'].dt.month_name()

print(
    df[
        [
            'title',
            'date_added',
            'Year Added',
            'Month Added'
        ]
    ].head()
)

yearly_additions = (
    df.groupby(
        ['Year Added', 'type']
    )
    .size()
    .unstack(fill_value=0)
)

print(yearly_additions)

monthly_additions = (
    df.groupby(
        ['Month Added', 'type']
    )
    .size()
    .unstack(fill_value=0)
)

print(monthly_additions)

```
```
countries = (
    df['country']
    .dropna()
    .str.split(',')
    .explode()
    .str.strip()
)

top_country = countries.value_counts().idxmax()

print(
    "Country with highest Netflix content:",
    top_country
)

print(
    countries.value_counts().head(10)
)



year_counts = df['Year Added'].value_counts()

highest_year = year_counts.idxmax()
highest_count = year_counts.max()

print(
    "Year with highest additions:",
    highest_year
)

print(
    "Number of additions:",
    highest_count
)



most_common_rating = (
    df['rating']
    .value_counts()
    .idxmax()
)

print(
    "Most common rating:",
    most_common_rating
)



genres = (
    df['listed_in']
    .dropna()
    .str.split(',')
    .explode()
    .str.strip()
)

most_common_genre = (
    genres.value_counts().idxmax()
)

print(
    "Most common genre:",
    most_common_genre
)



type_counts = df['type'].value_counts()

type_percentage = (
    type_counts / len(df)
) * 100

print(type_percentage)

```
```
print(
    "Country with highest content:",
    countries.value_counts().idxmax()
)

print(
    "Year with highest additions:",
    df['Year Added'].value_counts().idxmax()
)

print(
    "Most common rating:",
    df['rating'].value_counts().idxmax()
)

print(
    "Most common genre:",
    genres.value_counts().idxmax()
)

print("Content percentage:")

print(
    (df['type'].value_counts() / len(df)) * 100
)
```

**Ouptut**

<img width="557" height="727" alt="image" src="https://github.com/user-attachments/assets/53b02d04-a479-4fbc-a33f-7887fb50bdde" />
<img width="1752" height="665" alt="image" src="https://github.com/user-attachments/assets/5668dec6-f745-4a38-b221-c74caf66fdf2" />
<img width="732" height="850" alt="image" src="https://github.com/user-attachments/assets/8412e21b-a922-4848-a5aa-f92d6bbdde17" />
<img width="1041" height="863" alt="image" src="https://github.com/user-attachments/assets/e482c6d4-5163-4d00-859a-b49cc01995b3" />
<img width="598" height="886" alt="image" src="https://github.com/user-attachments/assets/c28e36de-0fd0-439f-a6c6-b50e8cea860a" />
<img width="352" height="427" alt="image" src="https://github.com/user-attachments/assets/f8f0cbe1-81e2-4e8e-afb0-ea69a0ae280f" />
<img width="362" height="603" alt="image" src="https://github.com/user-attachments/assets/3e8ab60b-18b2-4545-b4b1-64b0a9ce9b95" />
<img width="341" height="518" alt="image" src="https://github.com/user-attachments/assets/d2bba4ca-a28d-4427-8122-fe51f5d0b56a" />
<img width="707" height="886" alt="image" src="https://github.com/user-attachments/assets/2ecb0f32-d952-476c-a11b-190f6e53dcaa" />
<img width="767" height="881" alt="image" src="https://github.com/user-attachments/assets/2ed3145f-2e1d-4018-be50-0cbe323b70c1" />
<img width="710" height="583" alt="image" src="https://github.com/user-attachments/assets/5c2f9208-d85e-44c0-bc8a-9f74cf39b03d" />
<img width="623" height="477" alt="image" src="https://github.com/user-attachments/assets/05943fd2-d08c-46e0-a49b-fb98f326feba" />
<img width="563" height="247" alt="image" src="https://github.com/user-attachments/assets/59a5cdec-55cc-4848-b0f1-122cb65b4f15" />


**Result**

Helps Netflix in content planning & investments.
