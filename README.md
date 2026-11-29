
# Beyond the Flight
## Airline Passenger Satisfaction Analysis

**General Assembly – Data Science Bootcamp**  
**Project 2 – Exploratory Data Analysis (EDA)**

---

## 1. Problem Statement

More than half of airline passengers (56.67%) are classified as neutral or dissatisfied with their travel experience. Low passenger satisfaction may negatively affect customer loyalty and airline reputation.

## 2. Project Objective

To identify the key factors associated with low passenger satisfaction and determine how airlines can improve the overall travel experience.

### Analytical Approach

1. Measure overall passenger satisfaction.
2. Identify passenger groups with low satisfaction rates.
3. Examine the relationship between flight delays and satisfaction.
4. Evaluate airline service quality and its relationship with satisfaction.
5. Identify service improvement priorities.

## 3. Executive Summary

This project explores airline passenger satisfaction using Exploratory Data Analysis (EDA). The original dataset contains 103,904 passenger records and 25 columns. Following data cleaning and preparation, 103,594 records and 24 columns were retained for analysis.

The analysis revealed that 56.66% of passengers were neutral or dissatisfied. Personal travelers and passengers in Economy and Economy Plus classes reported particularly low satisfaction rates. Flight delays and several airline service ratings were also associated with differences in passenger satisfaction.

The findings highlight digital passenger services, flight punctuality, and the experience of personal travelers as key areas for improvement.

## 4. Repository Structure

| Folder / File | Description |
|---|---|
| `data/` | Original dataset, cleaned dataset, and data dictionary |
| `notebooks/` | Jupyter Notebook containing data cleaning, analysis, and visualizations |
| `slides/` | Final project presentation in PDF format |
| `README.md` | Project overview, methodology, findings, and recommendations |

## 5. Dataset Overview

The dataset was provided by General Assembly and contains information about airline passengers, travel characteristics, flight delays, service ratings, and overall satisfaction.

| Metric | Value |
|---|---:|
| Original records | 103,904 |
| Original columns | 25 |
| Cleaned records | 103,594 |
| Cleaned columns | 24 |
| Removed records | 310 |
| Duplicate records | 0 |

### Data Dictionary

| Feature | Description |
|---|---|
| ID | Unique identifier for each passenger record |
| Gender | Passenger gender |
| Customer Type | Loyal or disloyal customer |
| Age | Passenger age |
| Type of Travel | Business or personal travel |
| Class | Business, Economy, or Economy Plus |
| Flight Distance | Distance traveled |
| Inflight wifi service | Rating of inflight Wi-Fi service |
| Departure/Arrival time convenient | Rating of flight schedule convenience |
| Ease of Online booking | Rating of the online booking process |
| Gate location | Rating of gate location |
| Food and drink | Rating of food and beverage services |
| Online boarding | Rating of online boarding |
| Seat comfort | Rating of seat comfort |
| Inflight entertainment | Rating of inflight entertainment |
| On-board service | Rating of onboard service |
| Leg room service | Rating of available legroom |
| Baggage handling | Rating of baggage handling |
| Checkin service | Rating of check-in service |
| Inflight service | Rating of inflight service |
| Cleanliness | Rating of cleanliness |
| Departure Delay in Minutes | Departure delay duration in minutes |
| Arrival Delay in Minutes | Arrival delay duration in minutes |
| satisfaction | Satisfied or neutral or dissatisfied |

### Engineered Features

| Feature | Description |
|---|---|
| Age Group | Under 18, 18–29, 30–44, 45–59, and 60+ |
| Arrival Delay Group | No Delay, 1–15 min, 16–30 min, 31–60 min, and Over 60 min |

These two features were created during EDA and are not included in the exported cleaned dataset.

## 6. Methodology

### Data Cleaning and Preparation

- Inspected dataset dimensions, data types, and descriptive statistics.
- Checked missing values, duplicate records, and inconsistent values.
- Removed 310 records with missing arrival delay values.
- Removed the unnecessary index column.
- Verified unique passenger IDs.
- Created age and arrival delay groups during EDA.
- Excluded zero Wi-Fi ratings from relevant service rating calculations because they represent Not Applicable.

### Exploratory Data Analysis

The analysis focused on:

- Overall passenger satisfaction.
- Passenger demographics.
- Travel class and travel type.
- Customer loyalty.
- Flight delays.
- Airline service ratings.
- Multivariate analysis.
- Service improvement priorities.

## 7. Key Findings

- **Overall Satisfaction:** 56.66% of passengers were neutral or dissatisfied, while only 43.34% were satisfied.

- **Passenger Age:** Passengers under 18 reported the lowest satisfaction rate (16.39%).

- **Travel Class:** Economy passengers reported the lowest satisfaction rate (18.61%), followed by Economy Plus (24.58%), compared with Business Class (69.43%).

- **Type of Travel:** Nearly 90% of personal travelers were neutral or dissatisfied.

- **Customer Type:** 76.32% of disloyal customers were neutral or dissatisfied.

- **Flight Delays:** Satisfaction decreased from 47.28% among passengers with no arrival delay to 35.27% among those delayed by 16–30 minutes.

- **Service Quality:** Ease of online booking (2.76), inflight Wi-Fi service (2.81), and gate location (2.98) received the lowest overall average ratings.

- **Service Rating Gap:** Online boarding showed the largest rating difference between satisfaction groups (1.37 points).

- **Target Segment:** Among 28,866 neutral or dissatisfied personal travelers, the three lowest-rated services were ease of online booking (2.37), inflight Wi-Fi service (2.40), and online boarding (2.72).

## 8. Recommendations

### Improve Digital Passenger Services

- Simplify the online booking process.
- Improve inflight Wi-Fi reliability and accessibility.
- Streamline online boarding procedures.

### Prioritize Personal Travelers

- Collect targeted feedback from personal travelers.
- Address their service-related concerns across all travel classes.

### Enhance Economy and Economy Plus Experiences

- Improve passenger comfort and service quality.
- Evaluate opportunities to improve seat comfort, legroom, and inflight entertainment.

### Improve Flight Punctuality and Delay Management

- Reduce avoidable flight delays.
- Provide timely flight updates and appropriate passenger assistance.

### Monitor Passenger Satisfaction

- Establish KPIs to track passenger satisfaction, service ratings, and flight delays.
- Regularly evaluate the effectiveness of service improvements.

## 9. Conclusion

The analysis identified personal travelers and passengers in Economy and Economy Plus classes as key segments with low satisfaction rates.

Digital passenger services and flight punctuality represent important opportunities for improvement. Addressing these areas may help airlines improve the overall passenger experience and strengthen customer loyalty.

## 10. Limitations and Further Research

- The airline name, geographical location, and data collection period were not provided.
- Ticket prices and flight routes were not available.
- Neutral and dissatisfied passengers are combined into a single category.
- The analysis identifies associations rather than causal relationships.

Future research could incorporate ticket prices, flight routes, additional passenger feedback, and historical satisfaction trends to better understand passenger expectations and evaluate service improvements.

## 11. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Seaborn
- Microsoft Excel
- Microsoft PowerPoint
- GitHub

## 12. Sources

- Airline Passenger Satisfaction Dataset – provided by General Assembly.
- Dataset Guide – provided by General Assembly.
- General Assembly Data Science course materials.

---

*General Assembly – Data Science Bootcamp | Project 2*
