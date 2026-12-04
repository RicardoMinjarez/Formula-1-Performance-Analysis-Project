# Formula-1-Performance-Analysis-Project 🏎️
A comparative data analysis project examining Formula 1 performance across four selected circuits during the 2025 and 2026 seasons. The project focuses on evaluating and comparing key performance metrics, including car speed, lap times, and session performance.

### Introduction
With new regulations introduced in 2026, Formula 1 is entering a new phase of automotive engineering. One of the most significant changes involves the power unit regulations, which place greater emphasis on electrical power and energy management.

These changes are expected to influence several aspects of vehicle performance, including acceleration, straight-line speed, lap times, and overall racing performance.

This project aims to compare Formula 1 performance between the 2025 and 2026 seasons to investigate potential differences associated with the new technical regulations. The analysis focuses on four selected circuits:

- Monza
- Sakhir
- Silverstone
- Spa-Francorchamps

These circuits were chosen because they offer different track characteristics, including high-speed straights, technical corners, acceleration zones, and heavy braking sections. Comparing performance across these different racing environments provides an opportunity to explore how vehicle performance varies between the two seasons.

### Main Research Question
How does Formula 1 performance, particularly lap times and speed, differ between the 2025 and 2026 seasons across four selected circuits, and what potential relationships can be observed with the introduction of the new power unit regulations?

### Project Objectives

The objectives of this analysis:

- Evaluate and compare average lap times between the 2025 and 2026 seasons.
- Examine speed trap measurements and their relationship with lap performance.
- Investigate relationships between speed measurements and lap durations.
- Apply machine learning techniques to explore relationships between performance variables and predict lap durations.

### Tools

The following tools and libraries are used throughout this project:

- Python: Data analysis and programming.
- OpenF1 API: Retrieving Formula 1 session, lap timing, and speed-related data.
- Pandas: Data cleaning, manipulation, and analysis.
- NumPy: Numerical computations.
- Matplotlib: Data visualization.
- Machine Learning: Predictive modeling and performance analysis.

### Data Collection

Data was collected through the OpenF1 API for the 2025 and 2026 Formula 1 seasons.

The analysis includes Race and Qualifying sessions across the four selected circuits, using available lap-level information. The collected dataset initially contained 8,915 laps across 14 available sessions.

After data cleaning and filtering, 7,743 laps remained for analysis and machine learning.

### Performance Variables

The analysis examines several performance indicators:

- Lap Duration: Total time required to complete a lap, measured in seconds
- Sector Durations:	Time recorded across the three individual circuit sectors
- i1_speed:	Speed recorded at the first intermediate speed trap
- i2_speed:	Speed recorded at the second intermediate speed trap
- st_speed:	Speed recorded at the designated speed trap

The speed variables represent measurements at specific track locations rather than average speed throughout an entire lap.

### Project Goal

The goal of this project is to identify and evaluate performance differences between the 2025 and 2026 Formula 1 seasons using variables such as speed, lap duration, and session types.

Through statistical analysis, data visualization, and predictive modeling, this project aims to uncover performance trends and explore whether observed differences are consistent with the changes introduced by the 2026 technical regulations.

### Data Cleaning and Preparation

Several steps were performed to improve data quality:

- Inspected missing values across the collected dataset.
- Checked for duplicate laps using session, driver, and lap identifiers.
- Converted lap start timestamps into datetime format.
- Removed pit-out laps to improve lap-time comparisons.
- Investigated unusually long lap durations.
- Excluded laps exceeding 165 seconds based on the filtering criteria used in the analysis.
- Applied median imputation to missing numerical predictor variables during machine learning preprocessing.
- The final dataset contained 7,743 laps.

### Limitations

There are several limitations to consider when interpreting the results:

- Season Coverage: The analysis does not include the complete race calendars for both seasons.
- Battery and Energy Data: Direct battery usage and electrical energy deployment data are not included in the available dataset.
- Performance Variables: The analysis relies on available timing, lap, and speed-related data.
- Regulation Impact: Performance differences cannot be attributed exclusively to the new regulations, as other factors, including circuit conditions, weather, tire compounds, teams, and drivers, may also influence the results.

Therefore, this project will focus on identifying statistical relationships and performance trends rather than establishing direct causation between the new regulations and observed outcomes.

### Machine Learning

A Linear Regression model was developed to predict lap durations.

The model incorporated the following predictor variables:

Season year
Circuit
Session type
Lap number
Intermediate speed measurements
Speed trap measurements

### Model Evaluation

The model was evaluated using three main performance metrics:

- Mean Absolute Error (MAE) =	3.45 seconds
- Mean Squared Error (MSE) = 25.78
- R² Score = 0.901

The model achieved an R2 score of approximately 90.1%, indicating that it explained a substantial proportion of the variation in lap durations within the test dataset.

### Findings

- Lap duration averages differed across the four circuits between the two seasons.
- Speed measurements showed negative correlations with lap duration, indicating that higher recorded speeds were generally associated with shorter lap times.
- Performance differences were not consistent across all circuits.
- The analysis identified relationships between speed measurements and lap duration.
- The Linear Regression model demonstrated promising predictive performance on the test dataset.

### Conclusion

This project explored Formula 1 performance differences between the 2025 and 2026 seasons using lap-level data from four selected circuits.

By examining lap durations, sector times, speed measurements, and session types, the analysis identified differences in performance across circuits and seasons.

Machine learning provided an additional perspective on lap performance, with the Linear Regression model achieving an R2 score of approximately 90.1% and a Mean Absolute Error of 3.45 seconds.

However, limitations involving the availability of 2026 data, the cancellation of the Sakhir Grand Prix, and the absence of direct battery and electrical energy deployment measurements prevent definitive conclusions about the impact of the new hybrid regulations.

Overall, this project demonstrates the use of Python, exploratory data analysis, data visualization, and machine learning to investigate real-world motorsport performance data.
