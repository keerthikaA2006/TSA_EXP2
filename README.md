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
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Read Dataset
data = pd.read_csv('/content/gld_price_data.csv', parse_dates=['Date'])

data.head()

# Set Date as Index
data.set_index('Date', inplace=True)

# Yearly Average Gold Price
resampled_data = data['GLD'].resample('YE').mean().to_frame()

resampled_data.head()

# Extract Year
resampled_data.index = resampled_data.index.year

resampled_data.reset_index(inplace=True)

resampled_data.rename(columns={'Date': 'Year'}, inplace=True)

resampled_data.head()

# Get Year and Gold Price Values
years = resampled_data['Year'].tolist()

gold_price = resampled_data['GLD'].tolist()

# Linear Trend Estimation
X = [i - years[len(years) // 2] for i in years]

x2 = [i ** 2 for i in X]

xy = [i * j for i, j in zip(X, gold_price)]

n = len(years)

b = (n * sum(xy) - sum(gold_price) * sum(X)) / (n * sum(x2) - (sum(X) ** 2))

a = (sum(gold_price) - b * sum(X)) / n

linear_trend = [a + b * X[i] for i in range(n)]

# Polynomial Trend Estimation (Degree 2)
x3 = [i ** 3 for i in X]

x4 = [i ** 4 for i in X]

x2y = [i * j for i, j in zip(x2, gold_price)]

coeff = [
    [len(X), sum(X), sum(x2)],
    [sum(X), sum(x2), sum(x3)],
    [sum(x2), sum(x3), sum(x4)]
]

Y = [sum(gold_price), sum(xy), sum(x2y)]

A = np.array(coeff)

B = np.array(Y)

solution = np.linalg.solve(A, B)

a_poly, b_poly, c_poly = solution

poly_trend = [
    a_poly + b_poly * X[i] + c_poly * (X[i] ** 2)
    for i in range(n)
]

# Visualising Results
print(f"Linear Trend: y={a:.2f} + {b:.2f}x")

print(f"\nPolynomial Trend: y={a_poly:.2f} + {b_poly:.2f}x + {c_poly:.2f}x²")

resampled_data['Linear Trend'] = linear_trend

resampled_data['Polynomial Trend'] = poly_trend

resampled_data.set_index('Year', inplace=True)

# Plot Both Graphs
plt.figure(figsize=(10, 12))

# Linear Trend Estimation Plot
plt.subplot(2, 1, 1)

plt.plot(resampled_data.index, resampled_data['GLD'],
         color='blue', marker='o', label='Actual Gold Price')

plt.plot(resampled_data.index, resampled_data['Linear Trend'],
         color='black', linestyle='--', label='Linear Trend')

plt.title('Linear Trend Estimation plot')

plt.xlabel('Year')

plt.ylabel('Gold Price')

plt.legend()

# Polynomial Trend Estimation Plot
plt.subplot(2, 1, 2)

plt.plot(resampled_data.index, resampled_data['GLD'],
         color='blue', marker='o', label='Actual Gold Price')

plt.plot(resampled_data.index, resampled_data['Polynomial Trend'],
         color='black', linestyle='--', label='Polynomial Trend')

plt.title('Polynomial Trend Estimation (Degree 2) plot')

plt.xlabel('Year')

plt.ylabel('Gold Price')

plt.legend()

plt.tight_layout()

plt.show()
```


### OUTPUT
A - LINEAR TREND ESTIMATION
<img width="1006" height="636" alt="image" src="https://github.com/user-attachments/assets/be235c7b-8b8d-435e-8d59-b00fb6847269" />


B- POLYNOMIAL TREND ESTIMATION
<img width="1003" height="606" alt="image" src="https://github.com/user-attachments/assets/3e923d2c-e25a-4d9a-98b6-68b155aaa596" />

### RESULT:
Thus the python program for linear and Polynomial Trend Estiamtion has been executed successfully.
