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

## Data
Data collected manually from official league websites:
- [Liiga](https://liiga.fi)
- [SHL](https://shl.se)

Average attendance per game calculated as:
'total_home_attendance / (teams × home_games_per_team)'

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

## Author
**Juuso Forsman**
BSc., Information and Service Management at Aalto University
Incoming (sep. 2026-) MSc., Business Analytics at Aalto University
