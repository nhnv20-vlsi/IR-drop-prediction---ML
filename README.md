# IR-drop-prediction---ML
Exploring early-stage IR drop prediction in VLSI physical design using data-driven models.
IR Drop Prediction using Machine Learning
📌 Overview

IR drop (voltage drop due to resistance in power delivery networks) is a critical challenge in modern VLSI physical design. As technology scales and power density increases, ensuring power integrity becomes increasingly difficult.

Traditional signoff tools perform IR drop analysis late in the design cycle, often leading to:

Late detection of violations
Expensive design iterations
Increased turnaround time

This project explores a data-driven approach to predict IR drop earlier in the design flow using machine learning techniques.

🎯 Objective

To develop a methodology for:

Predicting static and dynamic IR drop
Using physical design and power/activity features
Reducing dependency on computationally expensive signoff analysis
Enabling faster design feedback loops
🧠 Approach
1. Physical Design Understanding
Study of power distribution networks (PDN)
Analysis of IR drop behavior across layout
Impact of placement, routing, and current distribution
2. Data Preparation
Grid-based representation of chip layout
Power/activity map generation
Synthetic / extracted datasets (initial phase)
3. Feature Engineering
Spatial features (cell density, routing congestion, distance from power sources)
Power-related features (switching activity, current demand)
4. Modeling
CNN for spatial IR drop prediction
ConvLSTM for dynamic (time-varying) behavior
Comparison with baseline methods
