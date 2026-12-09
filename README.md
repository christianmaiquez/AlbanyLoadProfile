# Albany Electricity Load Profile (January to October 2026)

When is electricity demand highest at Albany, and how long do peaks last?

## Key findings
- Peak half-hour demand was about 263 MW (not yet checked for network switching or data errors)
- Load factor: 0.416
- Highest average demand: 185 MW, July, 6:30 to 7 pm
- At 6:30 pm, average demand was about 78% higher in July than February
- Demand was above 175 MW only about 3% of the time

![Load duration curve](load_curve.png)
![Average demand heatmap](heatmap.png)

## Skills demonstrated
- **Data preparation:** Combined and reshaped monthly grid data files into an analysis-ready dataset using Power Query
- **Large dataset analysis:** Summarised about 14,600 half-hour periods of electricity demand with PivotTables
- **Power systems analysis:** Converted energy (kWh) to demand (MW) and assessed peak demand, load factor and load duration
- **Data visualisation:** Built a load duration curve and a seasonal demand heatmap to show when the network is busiest
- **Excel formulas:** Used MONTH, TIME, IF, ROW, COUNT, AVERAGE and MAX to prepare data and calculate key measures
- **Communicating results:** Turned the analysis into findings relevant to network capacity and peak load management

## Data
Electricity Authority (EMI), Grid_export dataset.
Includes all grid points with codes beginning ALB.