# Premier League Football Analytics (2016–2026)

## Project Overview

An interactive Football Analytics project built using Microsoft Power BI, analyzing Premier League player performance across multiple seasons (2016–2026).

The project explores player statistics, performance trends, team comparisons, positional analysis, and Gameweek insights through an interactive multi-page dashboard.

## Project Objectives

- Analyze player performance across multiple Premier League seasons.
- Compare players using key performance indicators.
- Explore team and positional performance.
- Identify performance trends across different seasons and Gameweeks.
- Build an interactive analytical experience using Power BI.

## Dashboard Preview

The dashboard consists of six interactive pages:

### 1. Overview
![Overview](Screenshots/Overview.png)

### 2. Player Dossier
![Player Dossier](Screenshots/Player_Dossier.png)

### 3. Head-to-Head
![Head-to-Head](Screenshots/Head_to_Head.png)

### 4. Clubs
![Clubs](Screenshots/Clubs.png)

### 5. Roles
![Roles](Screenshots/Roles.png)

### 6. Matchweeks
![Matchweeks](Screenshots/Matchweeks.png)

## Dashboard Features

| Dashboard Page | Description |
|---|---|
| Overview | Provides a high-level summary of player performance and key statistics across seasons. |
| Player Dossier | Offers detailed insights into an individual player's performance, statistics, and history. |
| Head-to-Head | Enables direct performance comparisons between two selected players. |
| Clubs | Explores team-level statistics and player contributions across clubs. |
| Roles | Analyzes performance patterns across different player positions (FWD, MID, DEF, GK). |
| Matchweeks | Examines player performance and point distribution across Gameweeks. |

## Key Performance Indicators

- Total Points
- Goals Scored
- Assists
- Total Minutes
- Matches Played
- Points Per Match (PPM)
- Points Per 90 Minutes

## Data Model

The project uses a **Star Schema** data model to organize and analyze football data efficiently.

![Data Model](Screenshots/Data_Model.png)

### Main Tables

- Fact_Player_History
- Fact_Player_GW
- Dim_Player
- Dim_Team
- Dim_Date
- Dim_Gameweek

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- Data Cleaning & Transformation
- Data Modeling

## Repository Structure

```text
Premier-League-Football-Analytics/
│
├── Dashboard/
│   └── Premier_League_Analytics.pbix
│
├── Data/
│   └── Cleaned/
│       ├── Dim_Gameweek.csv
│       ├── Dim_Player.csv
│       ├── Dim_Team.csv
│       ├── Fact_Player_GW.csv
│       └── Fact_Player_History.csv
│
├── Screenshots/
│   ├── Overview.png
│   ├── Player_Dossier.png
│   ├── Head_to_Head.png
│   ├── Clubs.png
│   ├── Roles.png
│   ├── Matchweeks.png
│   └── Data_Model.png
│
└── README.md
```

## Dataset Coverage

- **Competition:** English Premier League
- **Seasons:** 2016–17 to 2026–27
- **Scope:** Player performance and Gameweek statistics

## Project Deliverables

- Interactive Power BI dashboard.
- Cleaned and processed datasets.
- Dashboard screenshots and visualizations.
- Data model and analytical measures.

## Author

**Fares Mohamed**

Aspiring Data Engineer | Data Analytics & Business Intelligence

- GitHub: [@FaresAlawany](https://github.com/FaresAlawany)
- LinkedIn: [Fares Mohamed](https://www.linkedin.com/in/faresalawany/)

---

This project was developed for football data analysis, visualization, and portfolio demonstration.
