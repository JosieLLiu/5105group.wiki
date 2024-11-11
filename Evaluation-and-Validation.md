# Uncertainty Estimation: Monte Carlo Simulation (Bonus2)

## Task Description

This section explains how to estimate uncertainty in GHG emissions using Monte Carlo simulation. The method generates random emission factors based on predefined distributions and simulates emissions over multiple iterations to quantify uncertainty. The following steps outline the process:

## Implementation Steps

### 1. Define Emission Factors with Distributions

Define the emission factors for each resource with their respective probability distributions. In this example, a normal distribution is used with specified mean and standard deviation values.

```python
emission_factors = {
    'electricity': {'distribution': 'normal', 'mean': 0.4733, 'std': 0.03},  # kg CO2e/kWh
    'natural_gas': {'distribution': 'normal', 'mean': 0.244, 'std': 0.02},  # kg CO2e/kWh
    'water': {'distribution': 'normal', 'mean': 0.57, 'std': 0.05}  # kg CO2e/m³
}
```

### 2. Set Simulation Parameters
Specify the number of Monte Carlo simulation iterations and prepare a list to store the results.

```python
# Number of simulations
n_simulations = 1000

# Store simulation results
simulation_results = []
```

Perform Monte Carlo Simulation
For each simulation iteration:
*Generate random emission factors based on the specified distributions.*

*Calculate total emissions for each building using the generated random factors.*
```python
for i in range(n_simulations):
    # Generate random emission factors
    random_factors = {}
    for key, value in emission_factors.items():
        if value['distribution'] == 'normal':
            random_factors[key] = np.random.normal(value['mean'], value['std'])

    # Calculate emissions for each building in the dataset
    emissions = []
    for index, row in converted_data.iterrows():
        total_emission = (
            row['Total Electricity Use (kWh)'] * random_factors['electricity'] +
            row['Total Natural Gas Use (kWh)'] * random_factors['natural_gas'] +
            row['Total Water Use (m³)'] * random_factors['water']
        )
        emissions.append(total_emission)

    # Store total emissions for this simulation
    simulation_results.append(emissions)
```
### 3.Analyze Simulation Results

Convert the simulation results into a NumPy array and calculate key statistical metrics:

- **Mean emissions**
- **Standard deviation of emissions**
- **95% confidence interval** (2.5th and 97.5th percentiles)

```python
# Convert results to a numpy array
simulation_results = np.array(simulation_results)

# Calculate statistics
mean_emission = np.mean(simulation_results, axis=0)
std_emission = np.std(simulation_results, axis=0)
percentile_95 = np.percentile(simulation_results, [2.5, 97.5], axis=0)
```

### 4.Summarize Results in a DataFrame
Create a DataFrame to display the uncertainty estimation results, including mean, standard deviation, and 95% confidence interval for GHG emissions.

```python
# Create a summary DataFrame
uncertainty_estimation = pd.DataFrame({
    'Mean GHG Emission (kg CO2e)': mean_emission,
    'Standard Deviation (kg CO2e)': std_emission,
    '95% Confidence Lower Bound (kg CO2e)': percentile_95[0],
    '95% Confidence Upper Bound (kg CO2e)': percentile_95[1]
})
```

### Summary

This Monte Carlo simulation-based uncertainty estimation provides insights into the variability of GHG emissions due to the stochastic nature of emission factors. The results include the mean emissions, standard deviation, and confidence intervals, allowing stakeholders to understand the potential range of emissions and make informed decisions.