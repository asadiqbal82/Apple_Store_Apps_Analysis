# Apple Store Apps Analysis

A small Python project where I look at apps from the Apple App Store and answer simple questions with pandas.

## Data
Kaggle dataset "Mobile App Store ( 7200 apps)":
https://www.kaggle.com/datasets/ramamet4/app-store-apple-data-set-10k-apps

I used the file `AppleStore.csv`. It is also in this repository.

`AppleStore.csv` is from the Kaggle dataset above by Ramanathan Perumal.
The data is under the GPL 2 license. My code is under Apache 2.0.

## Questions I answered
1. How many apps are there, and how many are free?
2. Which genres have the most apps?
3. Which free music apps have the most ratings?
4. Which paid apps have the most ratings?
5. Which genres have the best average rating?

## Results

**Apps**
| | Count |
|---|---|
| Total apps | 7197 |
| Free apps | 4056 |

**Top 10 genres (number of apps)**
| prime_genre | count |
|---|---|
| Games | 3862 |
| Entertainment | 535 |
| Education | 453 |
| Photo & Video | 349 |
| Utilities | 248 |
| Health & Fitness | 180 |
| Productivity | 178 |
| Social Networking | 167 |
| Lifestyle | 144 |
| Music | 138 |

**Top 5 free music apps (sorted by number of ratings)**
| track_name | rating_count_tot |
|---|---|
| Pandora - Music & Radio | 1126879 |
| Spotify Music | 878563 |
| Shazam - Discover music, artists, videos & lyrics | 402925 |
| iHeartRadio – Free Music & Radio Stations | 293228 |
| SoundCloud - Music & Audio | 135744 |

**Top 5 paid apps (sorted by number of ratings)**
| track_name | price |
|---|---|
| Fruit Ninja Classic | 1.99 |
| Clear Vision (17+) | 0.99 |
| Minecraft: Pocket Edition | 6.99 |
| Plants vs. Zombies | 0.99 |
| Doodle Jump | 0.99 |

**Top 5 genres by average rating**
| prime_genre | user_rating |
|---|---|
| Productivity | 4.005618 |
| Music | 3.978261 |
| Photo & Video | 3.800860 |
| Business | 3.745614 |
| Health & Fitness | 3.700000 |

## Result images
The same tables as above, saved as pictures.

![How many apps](images/01_how_many_apps.png)

![Top 10 genres](images/02_top10_genres.png)

![Top 5 free music apps](images/03_top5_free_music_apps.png)

![Top 5 paid apps](images/04_top5_paid_apps.png)

![Top 5 genres by rating](images/05_top5_genres_by_rating.png)

## What I learned
- Load a CSV file with `pd.read_csv`
- Filter rows, for example only free apps
- Sort a table with `sort_values`
- Count values with `value_counts`
- Find an average for each group with `groupby` and `mean`

## How to run
1. Download `AppleStore.csv` from this repository or from the Kaggle link above.
2. Open `Apple_Store_Apps_Analysis.ipynb` in Google Colab.
3. Upload `AppleStore.csv` in the Files panel.
4. Click **Runtime > Run all**.

## Tools
Python, pandas, Google Colab
