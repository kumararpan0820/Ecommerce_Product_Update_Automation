# E-commerce Product Catalogue Automation

## Project Overview

This project automates the process of updating an existing e-commerce product catalogue using data received from farmer delivery extracts.

The system intelligently matches products even when product names, spelling, or naming formats differ between datasets. It updates product prices, MRP, and stock quantities while maintaining data integrity and generating detailed reports.

## Problem Statement

Managing product catalogues manually can lead to:
- Incorrect product matching.
- Inconsistent pricing and stock information.
- Duplicate or unmatched product records.
- Manual data entry errors.
- Time-consuming catalogue updates.

This project addresses these challenges through an automated data processing and matching workflow.

## Key Features

- **Automated Product Matching:** Uses fuzzy string matching to identify similar product names.
- **Price Updates:** Updates Sale Price and MRP using farmer extract data.
- **Stock Management:** Adds delivered quantities to existing stock quantities after validation.
- **Data Quality Checks:** Identifies missing values, duplicate records, and inconsistent data.
- **Ambiguous Match Detection:** Flags uncertain matches for manual review.
- **Unmatched Product Identification:** Separately reports products that cannot be matched confidently.
- **Data Integrity:** Preserves existing catalogue fields that are not part of the update process.
- **Automated Reporting:** Generates updated catalogue files and validation reports.

## Technologies Used

- Python
- Pandas
- NumPy
- RapidFuzz
- OpenPyXL
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

1. Upload Product Catalogue and Farmer Extract Excel files.
2. Load and explore both datasets.
3. Perform data quality and missing-value analysis.
4. Identify duplicate and inconsistent records.
5. Normalize product names, pack sizes, and units.
6. Apply fuzzy matching to identify corresponding products.
7. Validate product matches and pricing information.
8. Update approved product records.
9. Generate unmatched and manual-review reports.
10. Export the final updated catalogue and analysis reports.

## Input Files

- Product Details Excel: Existing product catalogue containing product information, prices, and stock quantities.
- Farmer Extract Excel: Updated product details, delivered quantities, pack sizes, and pricing information.

## Output Files

- Updated Product Catalogue
- Matched Products Report
- Unmatched Products Report
- Manual Review Report
- Data Validation Report
- Processing Summary

## Project Objective

The primary objective is to reduce manual catalogue management efforts, improve product matching accuracy, minimize data entry errors, and create a reusable automation workflow for e-commerce product updates.

## Future Enhancements

- Machine learning-based product matching.
- Automated Excel file processing.
- Web-based dashboard for catalogue management.
- Integration with e-commerce inventory management systems.
- Advanced product similarity and validation techniques.

---

**Developed using Python for automated e-commerce catalogue management and data quality improvement.**
