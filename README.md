<h1>🎧 Spotify Listening Behavior Analytics Dashboard (Power BI)</h1>

<h2>📌 Project Overview</h2>

This project presents a 3-page interactive Spotify Listening Behavior Analytics Dashboard built using Power BI.

The dashboard analyzes long-term listening behavior across albums, artists, and tracks, providing insights into:
* Listening trends over time
* Platform usage patterns
* Track frequency vs listening duration
* Hourly & daily listening behavior
* Top-performing artists, albums, and tracks

The project demonstrates advanced data modeling, DAX calculations, dynamic filtering, and storytelling with data.

<h2>🧾 Dataset Information</h2>

The dataset includes:
* Track Name
* Artist Name
* Album Name
* Listening Timestamp
* Platform (Android, iOS, Web, etc.)
* Shuffle Status
* Skipped Status
* Listening Duration (milliseconds)

<h2>📊 Dashboard Structure (3 Pages)</h2>

<h3>1️⃣ Overview Page</h3>

🎯 Purpose:
Provides a high-level summary of listening behavior across years and platforms.

<h4>🔢 Key KPIs:</h4>

* 7,905 Albums Played
* 4,112 Artists Played
* 13,665 Tracks Played
* Year-over-Year comparison (Latest Year vs Previous Year)
* Weekday vs Weekend split

<h4>📈 Visuals Included:</h4>

* Year-wise listening trend (Albums, Artists, Tracks)
* Donut charts (Weekday vs Weekend listening)
* Top 5 Albums, Artists, Tracks (by total play count)
* Platform filter (Android, iOS, Web Player, etc.)
* Shuffle & Skipped slicers

<h4>💡 Insights Derived:</h4>

* Listening peaked significantly around 2021–2022
* Weekday listening dominates weekend activity
* A small group of artists contributes to a large share of total plays (Pareto effect)

<h3>2️⃣ Listening Behavior Page</h3>

🎯 Purpose:
Deep dive into listening behavior by time and engagement.

<h4>📊 Key Visuals:</h4>

<h4>🕒 Listening Hour vs Days (Heatmap)</h4>

* Displays hourly listening distribution (0–23 hours)
* Identifies peak listening hours
* Compares patterns between each day of week
* Helps understand behavioral trends

<h4>📉 Avg Listening Time vs Track Frequency (Scatter Plot)</h4>

* X-axis: Average Listening Time (minutes)
* Y-axis: Track Frequency
* Highlights highly repeated tracks
* Filters available for:
  * Minimum track frequency
  * Average listening threshold

<h4>💡 Insights Derived:</h4>

* Peak listening hours are concentrated in evening & late-night slots
* Some tracks have high frequency but moderate listening duration
* Long-duration tracks are not always frequently replayed

<h3>3️⃣ Detailed Grid Page</h3>

🎯 Purpose:
Granular album-level breakdown with performance metrics.

<h4>📋 Matrix Table Includes:</h4>

* Album Name
* Number of Albums
* Number of Artists
* Number of Tracks
* Total Listening Time (Milliseconds)
* Average Listening Time (Minutes)

<h4>🔎 Use Case:</h4>

* Drill-down analysis
* Identify long-form content listening
* Compare album engagement depth

<h3>🧠 Data Modeling & DAX</h3>

<h4>Key Measures Created:</h4>

* Total Albums = DISTINCTCOUNT(Album Name)
* Total Artists = DISTINCTCOUNT(Artist Name)
* Total Tracks = DISTINCTCOUNT(Track Name)
* Total Listening Time (ms)
* Avg Listening Time (minutes)
* Year-over-Year Growth %
* Weekday vs Weekend Segmentation
* Dynamic filtering with slicers

<h4>Advanced Concepts Used:</h4>

* Time intelligence functions
* Dynamic ranking (Top N)
* Scatter plot performance segmentation
* Heatmap conditional formatting
* Multi-page navigation with bookmarks

<h3>🚀 Key Business Value</h3>

This project simulates real-world streaming analytics use cases such as:
* User engagement analysis
* Retention pattern identification
* Platform usage behavior
* Content popularity analysis
* Time-based consumption modeling

These concepts are directly applicable to music streaming, OTT platforms, or subscription-based businesses.
