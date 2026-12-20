# Ex.No: 02 LINEAR AND POLYNOMIAL TREND ESTIMATION
### AIM:
To Implement Linear and Polynomial Trend Estiamtion Using Python.

### ALGORITHM:
Import necessary libraries (NumPy, Matplotlib)

Load the dataset

Calculate the linear trend values using least square method

Calculate the polynomial trend values using least square method

End the program
### PROGRAM:
```
# Import libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Read dataset
data = pd.read_csv('gld_price_data.csv', parse_dates=['Date'])

# Set Date as index
data.set_index('Date', inplace=True)

# Calculate yearly average
yearly = data['GLD'].resample('YE').mean()

# Get years and gold prices
years = yearly.index.year
gold = yearly.values

# Calculate X values
x = years - years[len(years)//2]

# Linear trend
a, b = np.polyfit(x, gold, 1)
linear = a * x + b

# Polynomial trend
p = np.polyfit(x, gold, 2)
poly = np.polyval(p, x)

# Print equations
print("Linear Trend: y =", a, "x +", b)
print("Polynomial Trend:", p[0], "x² +", p[1], "x +", p[2])

# Plot graphs
plt.figure(figsize=(10, 10))

# Linear graph
plt.subplot(2, 1, 1)
plt.plot(years, gold, 'bo-', label='Actual Gold Price')
plt.plot(years, linear, 'k--', label='Linear Trend')
plt.title('Linear Trend Estimation plot')
plt.xlabel('Year')
plt.ylabel('Gold Price')
plt.legend()

# Polynomial graph
plt.subplot(2, 1, 2)
plt.plot(years, gold, 'bo-', label='Actual Gold Price')
plt.plot(years, poly, 'k--', label='Polynomial Trend')
plt.title('Polynomial Trend Estimation (Degree 2) plot')
plt.xlabel('Year')
plt.ylabel('Gold Price')
plt.legend()

plt.tight_layout()
plt.show()
```


### OUTPUT
A - LINEAR TREND ESTIMATION and B- POLYNOMIAL TREND ESTIMATION
<img width="851" height="813" alt="image" src="https://github.com/user-attachments/assets/663a6d63-dd6e-4781-a692-4d65a0a9b30f" />

### RESULT:
Thus the python program for linear and Polynomial Trend Estiamtion has been executed successfully.
