Module for plotting stock/forex chart data with Alligator indicators and signals.

The module provides functions to:

- Plot chart data from a Pandas DataFrame, including OHLC bars and indicators.

- Create plots for the Alligator oscillator (AO) and Average directional movement index (AC). 

- Plot Alligator Jaw, Teeth and Lips indicators on the main chart.

- Identify and plot Fractals, Fibonacci dividers, AO/AC buy/sell signals on the chart. 

- Handle offsets, colors and styles for different elements on the chart.

- Save and display the resulting matplotlib figure.

Key functions:

- plot_from_cds_df: Main function to plot chart from a CleanedDataSet object

- create_ao_ac_plots: Create AO and AC plots 

- make_plot__price_peaks_indicator: Plot price peak indicators

- make_plot_fractals_indicator: Plot fractals indicators

- make_plot__fdb_signals: Plot FDB signals  

- plot: Alias function to call main plotting function

The module relies on external dependencies like:

- Pandas for handling time series data
- Matplotlib/mplfinance for financial chart plotting  
- Alligator/Fractals indicator libraries for calculating values
- Logging for debug outputs

It provides a customizable and reusable way to visualize technical analysis studies on stock/forex charts.

----

## example usage of the JGTADS module:

```python
import JGTADS as ads

# Load sample data
data = ads.load_sample_data() 

# Configure chart style  
cc = ads.JGTChartConfig()
cc.set_default_style()

# Plot chart
fig, axes = ads.plot("EURUSD", "M15", nb_bar_on_chart=500, 
                     recreate_data=False, show=True, cc=cc)

# Or using alias function  
fig, axes = ads.plotcdf(data, "EURUSD", "M15")

# Save figure
fig.savefig("chart.png")

# Customize plot elements
cc.fdb_signal_color = "green" 
cc.ao_plot_type = "column"

# Replot with updated config
fig, axes = ads.plot("EURUSD", "M15", cc=cc)
```

This shows:

- Loading sample data from the module 
- Configuring visual style parameters
- Plotting the chart for an instrument/period
- Saving the figure
- Customizing specific plot elements
- Replotting with the new configuration


