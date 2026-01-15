# FlightFare-price-prediction
📊 Project Analysis

Flight ticket pricing is a complex and dynamic problem influenced by multiple factors such as airline type, journey date, route, number of stops, travel duration, and departure or arrival timings. Prices fluctuate frequently due to demand, operational costs, competition, and scheduling constraints. This project aims to analyze these influencing factors and build a machine learning–based solution to predict flight prices accurately.

Dataset Understanding

The dataset used in this project contains historical flight booking information, including airline name, source, destination, route, journey date, departure time, arrival time, duration, number of stops, additional services, and the final ticket price. The dataset is structured and does not contain major missing values, making it suitable for predictive modeling after appropriate preprocessing.

Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand patterns and relationships between features and flight prices. Visual analysis showed that:

Flight prices vary significantly across different airlines.

Non-stop flights generally cost more than flights with one or more stops.

Source and destination locations strongly influence pricing.

Longer flight durations tend to have higher prices.

These insights confirm that flight pricing follows realistic market behavior and that the selected features are relevant for prediction.

Feature Engineering

Raw features such as dates, times, and durations were transformed into numerical formats to make them usable by machine learning algorithms.

Journey dates were split into day and month.

Departure and arrival times were converted into hours.

Duration values were cleaned and separated into hours and minutes.

Categorical variables were encoded numerically using label encoding.

This step significantly improved the model’s ability to learn meaningful patterns from the data.

Model Building and Evaluation

Multiple regression models were trained and evaluated, including Linear Regression, Decision Tree Regressor, and Random Forest Regressor. Performance was measured using R² score, Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).

Among all models, Random Forest Regressor delivered the best performance due to its ability to handle non-linearity and reduce overfitting through ensemble learning.

Final Outcome

The final model successfully predicts flight prices based on historical data and selected features. This system can assist customers in planning their travel by estimating ticket prices in advance and can also help airlines analyze pricing strategies.

Overall, the project demonstrates the effective application of data analysis, feature engineering, and machine learning techniques to solve a real-world business problem.
