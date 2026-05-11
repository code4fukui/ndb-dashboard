# ndb-dashboard

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

An interactive dashboard for visualizing Japan's National Database (NDB) of Health Insurance Claims and Specific Health Checkups. This tool uses a [TabularMap](https://github.com/tabularmaps/hq) layout to display prefectural data related to diabetes and hyperglycemia.

- **[Prefectural NDB Open Data Dashboard](https://code4fukui.github.io/ndb-dashboard/)**: Visualizes the number of patients per medical procedure by prefecture.
- **[Hyperglycemia Health Checkup Dashboard](https://code4fukui.github.io/ndb-dashboard/glucose.html)**: Visualizes prefectural response rates to a health checkup question about using blood sugar-lowering medication.


![A screenshot of the dashboard showing a grid-based map of Japan with prefectures color-coded. Below the map are two tables ranking the prefectures from highest to lowest based on the selected health metric. A dropdown menu at the top allows for selecting different datasets.](https://user-images.githubusercontent.com/124952/283030311-660c3866-512c-473d-82d2-89b1c7849133.png)


## Features

- **Interactive Prefectural Map**: Visualize health data across all 47 prefectures of Japan using a clear, grid-based TabularMap.
- **Dynamic Data Filtering**: Use the dropdown menu to instantly switch between different medical procedures (e.g., "糖尿病合併症管理料" - Diabetes Complication Management Fee) or demographic groups (e.g., "合計" - Total, "男中計" - Male Subtotal).
- **Color-Coded Heatmap**: Prefectures are colored on a dynamic scale, making it easy to compare regions and identify trends at a glance.
- **Ranked Data Tables**: Below the map, view a detailed ranking of all prefectures for the selected metric, showing both high and low performers with raw counts and population-adjusted ratios.

## Usage

Simply open the demo links in your browser to use the dashboards.

To