# WB-election-analysis



# West Bengal Assembly Election – 294 Seat Projection

## Overview
This project contains a district-wise seat distribution model for the West Bengal Legislative Assembly elections. The dataset is provided in Excel format and ensures that the total number of seats correctly sums to 294, which is the official strength of the assembly.

## Objective
- Provide an accurate district-wise seat breakdown  
- Correct inconsistencies found in earlier datasets  
- Serve as a base dataset for election analysis and modeling  
- Enable further extensions such as predictions and visualizations  

## Dataset Details

| Column Name   | Description                                      |
|--------------|--------------------------------------------------|
| District     | Name of the district                             |
| Total Seats  | Number of assembly constituencies in the district |

A total row is included in the Excel file using a formula to verify the sum of all seats.

## Key Correction
An earlier version of this dataset incorrectly showed a total of 306 seats due to an error in the Bardhaman region.

### Correct Distribution:
- Purba Bardhaman: 16 seats  
- Paschim Bardhaman: 9 seats  

Previously, Purba Bardhaman was incorrectly assigned 23 seats, resulting in an excess of 7 seats.

## Final Statistics
- Total Districts: 23  
- Total Assembly Seats: 294  

## File Structure

project-folder/
│
├── wb_correct_294.xlsx
└── README.md



## Use Cases
This dataset can be used for:
- Election data analysis  
- Dashboard creation (Excel / Power BI / Tableau)  
- Political trend modeling  
- Academic research projects  
- Data science and machine learning experiments  

## How to Use
1. Download the Excel file  
2. Open in Microsoft Excel or Google Sheets  
3. Use filters, pivot tables, or charts for analysis  
4. Extend the dataset with additional columns (party, vote share, etc.)

## Future Improvements
- Add party-wise seat projections  
- Include historical election data  
- Expand to constituency-level dataset (all 294 seats)  
- Build interactive dashboards  

## Disclaimer
This dataset is intended for analytical and educational purposes only. It does not represent official election results or predictions.

## License
This project is open for educational and non-commercial use.
