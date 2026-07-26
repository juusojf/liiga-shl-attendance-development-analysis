# Liiga vs. SHL: Attendance trend analysis (2000–2026)

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Data Source](https://img.shields.io/badge/Data-Liiga%20%26%20SHL-green)

## Overview
A comparison of attendance trends between Finland's Liiga and Sweden's SHL 
across 25+ seasons. Rather than comparing absolute numbers which would 
favour SHL given Sweden's larger population, both leagues are indexed to 
their 2000-01 baseline to compare relative growth or decline.

## Key Findings
- SHL has grown 36% relative to its 2000-01 baseline by 2025-26
- Liiga has declined 12% from its baseline
- SHL recovered more strongly from COVID-19 in relative terms and achieved new average attendance record in season 2025-26 - Liiga's trend on the other hand is opposite to SHL's.

### Notable explanatory context for the findings
- Liiga has gone up in the number of regular season games as SHL on the other hand has gone lower
- Liiga lost Jokerit - one of the highest attendance drawing teams - to KHL in 2014 and they have not returned since.
- Liiga has expanded the total team amount to 16 while SHL has stayed at 14.
- Sweden has had relegation qualifiers between worst SHL teams and best 2nd division teams in some form throughout the observed period, Liiga on the other hand was closed from 2000-2008 and again from 2013-2024.
- During the latest closed Liiga era, Liiga expanded to cities that are in the lower end as attendance drawers (Sport, KooKoo, Jukurit)

**For seasonal context, please check the notes in the visualizations**

## Interactive visualizations
- [Attendance index (2000-01 = 100)](https://juusojf.github.io/liiga-shl-attendance-development-analysis/visualizations/01_attendance_index.html)
- [Average attendance per game](https://juusojf.github.io/liiga-shl-attendance-development-analysis/visualizations/02_absolute_attendance.html)

## Data
Data collected manually from official league websites:
- [Liiga](https://liiga.fi)
- [SHL](https://shl.se)

Average attendance per game calculated as:
`total_home_attendance / (teams * home_games_per_team)`

Both leagues indexed to 2000-01 season (= 100).

## Tools
| Tool | Purpose |
|------|---------|
| Python 3.11 | Core language |
| pandas | Data manipulation |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Analysis environment |
| Git / GitHub | Version control |
| Claude | AI-assisted workflows |

## Limitations
- Data collected manually - minor errors possible
- Blues attendance data incomplete for 2014-15 and 2015-16

## AI Workflow
This project uses the same AI workflows documented in the 
[Finnish NHL Players: A Zone-Level Shooting Efficiency Analysis](https://github.com/juusojf/analysis-on-finnish-nhlers-shooting-efficiency/blob/main/AI_WORKFLOW.md) project.

Key AI contributions in this project:
- Data collection acceleration: screenshots of season attendance data provided by analyst, summations calculated by AI, random tests for calculations by analyst
- Methodology validation: indexing approach and metric selection pressure-tested with AI
- Bulk code generation, used mostly for plotly visuals

## Author
**Juuso Forsman**
- BSc., Information and Service Management at Aalto University
- Incoming MSc. (sep. 2026-), Business Analytics at Aalto University
