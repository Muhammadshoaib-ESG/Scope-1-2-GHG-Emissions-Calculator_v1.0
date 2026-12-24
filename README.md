# GHG Emissions Calculator (Scope 1 & 2) in Excel

An Excel workbook that calculates **Scope 1 and Scope 2 greenhouse gas emissions** for a company. You enter your activity data (fuel, refrigerant, energy), choose from drop-downs, and the emissions, energy use, summary and dashboard are calculated automatically.

Version: 1.5

## Contents
1. What it calculates
2. Workbook tabs
3. How to use it (step by step)
4. Worked examples
5. How the total is built
6. Emission factors and sources
7. Built-in checks and data limits
8. Requirements
9. Author, disclaimer and copyright

## 1. What it calculates
| Scope | Sources | Output |
|---|---|---|
| Scope 1 | Stationary and mobile fuel combustion | CO2, CH4, N2O and total (kg and t CO2e) |
| Scope 1 | Refrigerant leaks (fugitive), by Top-up or Screening method | kg gas released, kg and t CO2e |
| Scope 2 | Purchased electricity, heating and cooling | Location-based and market-based t CO2e |
| Energy | Fuels and purchased energy | Energy consumed in megajoules (MJ) and GJ |

## 2. Workbook tabs
| Tab | Purpose |
|---|---|
| About Me | Author, copyright and disclaimer |
| Instructions | Short rules and step-by-step guide |
| Refrigerant Guide | Column-by-column guide for the Top-up and Screening methods |
| Company | Company details, reporting year, base year, boundary, facility list |
| Dashboard (Company) | Totals, breakdowns, energy (MJ), data checks and charts |
| Fuels-Stationary & Mobile | Scope 1 combustion data entry |
| Refrigerants | Scope 1 fugitive emissions data entry |
| Purchased Energy | Scope 2 data entry |
| Summary | All-years table, total emissions, memo items, data check |
| EF Library | Fuel emission factors |
| Scope 2 EF Library | Tier 1 and Tier 2 electricity, heating and cooling factors |
| GWP Library | Global warming potentials and refrigerant leak factors |
| Energy Conversion | Unit conversions and energy content of fuels |

## 3. How to use it
Fill the **grey cells** only. Use the drop-downs. The **Check** column of each row must show **OK**, or the row is not counted.

1. **Company:** enter the company name, location and data manager. Select the reporting year (2019 onwards), an optional base year, the
