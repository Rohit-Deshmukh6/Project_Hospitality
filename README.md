# Hospitality Data Analysis | Python

An exploratory data analysis project focused on hotel booking performance, occupancy, revenue, booking channels, and guest ratings. The analysis uses Python and Pandas to clean, transform, combine, and analyze hospitality booking data.

## Business objective

Understand hotel performance across room categories, cities, dates, hotel types, and booking platforms. The analysis is intended to help hospitality stakeholders identify stronger-performing segments and areas that may need operational or commercial attention.

## Tools and libraries

- Python
- Jupyter Notebook
- Pandas
- Matplotlib

## Repository structure

```text
hospitality-data-analysis/
├── README.md
├── notebooks/
│   └── hospitality_analysis.ipynb
├── datasets/                 # Add the six source CSV files here
├── images/                   # Charts generated from notebook results
├── requirements.txt
└── .gitignore
```

## Dataset

The notebook references these CSV files:

- `dim_date.csv`
- `dim_hotels.csv`
- `dim_rooms.csv`
- `fact_aggregated_bookings.csv`
- `fact_bookings.csv`
- `new_data_august.csv`

The CSV files were not included with the uploaded notebook. Add the original files to `datasets/` before publishing a fully reproducible repository. Confirm that you have permission to redistribute the data; otherwise provide source instructions or a data dictionary instead.

## Analysis workflow

1. **Data loading and exploration** – load the dimension and fact tables; inspect dimensions, categories, booking platforms, and revenue ranges.
2. **Data cleaning** – examine invalid guest counts, revenue outliers, and missing ratings.
3. **Data transformation** – calculate occupancy percentage as successful bookings divided by room capacity, multiplied by 100.
4. **Data integration** – combine booking facts with hotel, room, and date dimensions.
5. **Business analysis** – compare occupancy by room class, weekday/weekend, and city; analyze revenue by city, month, hotel category, and booking platform; compare average ratings by city.

## Key findings from the notebook

> Values below are taken from the saved outputs in the supplied notebook. They should be revalidated after running the notebook from a clean environment with the original CSV files.

| Area | Finding |
|---|---|
| Room class occupancy | Presidential: 59.30%; Standard: 58.22%; Elite: 58.04%; Premium: 58.03% |
| Day type occupancy | Weekend: 72.39%; Weekday: 50.90% |
| June 2022 occupancy | Delhi: 62.47%; Hyderabad: 58.46%; Mumbai: 58.38%; Bangalore: 56.58% |
| Revenue by city | Mumbai: ₹66.86 Cr; Bangalore: ₹42.04 Cr; Hyderabad: ₹32.52 Cr; Delhi: ₹29.44 Cr |
| Monthly revenue generated | May 2022: ₹68.37 Cr; June 2022: ₹65.19 Cr; July 2022: ₹67.17 Cr |
| Revenue by hotel category | Luxury: ₹105.26 Cr; Business: ₹65.60 Cr |
| Booking platform | “Others” contributed ₹69.93 Cr, the largest platform grouping in the notebook output |
| Average guest rating | Delhi: 3.78; Mumbai: 3.65; Hyderabad: 3.66; Bangalore: 3.41 |

### Business interpretation

- Weekend occupancy is materially higher than weekday occupancy in the analyzed data. This suggests an opportunity to investigate weekday demand and test corporate, local, or extended-stay offers.
- Delhi leads the June 2022 city-level occupancy comparison, while Bangalore has the lowest value among the four cities in that month.
- Mumbai contributes the highest realized revenue among the cities in the notebook output.
- Luxury properties contribute more realized revenue than Business properties in the analyzed records.
- The aggregated “Others” booking-platform category contributes the most revenue. Its underlying channel composition should be examined before making channel investment decisions.
- Bangalore has the lowest average rating in the city comparison. Review themes and service issues should be investigated before drawing conclusions about causes.

## Visualizations

### Occupancy analysis
![Average occupancy by room class](images/occupancy_analysis.png)

![Weekend vs weekday occupancy](images/weekday_weekend.png)

![June occupancy by city](images/june_city_occupancy.png)

### Revenue analysis
![Realized revenue by city](images/revenue_by_city.png)

![Monthly revenue generated](images/monthly_revenue.png)

![Revenue by hotel category](images/hotel_category_revenue.png)

![Revenue by booking platform](images/booking_platform_revenue.png)

### Guest experience
![Average guest ratings by city](images/guest_ratings.png)

## How to run

1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place the six CSV files in the `datasets/` folder.
4. Open `notebooks/hospitality_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run all cells from top to bottom.

## Data quality and reproducibility notes

Before treating this as a final analytical deliverable, address these items in the notebook:

- The guest-count filter currently uses `no_guests >= 0`. If zero guests are invalid for this dataset, use `no_guests > 0` and document the rule.
- The revenue outlier filter uses only an upper three-standard-deviation threshold. The calculated lower threshold is not applied. Review the distribution and justify the treatment.
- The monthly chart/question is labelled as realized revenue, but the notebook groups `revenue_generated`. Align the metric with the intended business question.
- The weekday/weekend output uses the source label `weekeday`; standardize the spelling for presentation.
- `ratings_given` contains many missing values in the notebook output. Calculate average ratings using non-null values and disclose the number of ratings included.
- The August data is concatenated into `latest_df`, but the later revenue analysis shown in the notebook does not clearly use that combined dataset. Verify the intended reporting period.
- Replace `plt.show` with `plt.show()` so the chart renders explicitly.
- Re-run the notebook from a fresh kernel and confirm every cell executes in order. Avoid relying on variables left over from an earlier interactive session.

## Author

Rohit Deshmukh

---
If you use this project, please cite or acknowledge the original dataset provider where required.
