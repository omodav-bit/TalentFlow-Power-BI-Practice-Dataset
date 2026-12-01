# TalentFlow Power BI Practice Dataset

This repository provides a downloadable practice dataset for the *Microsoft Power BI: From Beginner to Professional* learning project.

## Download the dataset

Download **TalentFlow_PowerBI_GitHub_Ready_Package_v1.zip** from the repository's **Releases** section (recommended), or use the ZIP file stored in the repository if no release has been created.

Extract the ZIP file. It contains:
- Ten CSV exports from the TalentFlowAnalytics reporting views
- An export manifest
- A data dictionary
- A relationship reference
- A validation report
- Instructions for importing the CSV files into Power BI

## Reporting period

The reporting date view covers 1 January 2021 to 31 December 2025 (1,826 dates).

## Included reporting views

| Reporting view | Exported rows |
|---|---:|
| vw_DimCandidate | 50,000 |
| vw_DimClient | 500 |
| vw_DimDate_2021_2025 | 1,826 |
| vw_DimJob | 5,000 |
| vw_DimLocation | 25 |
| vw_DimRecruiter | 100 |
| vw_FactApplications_2021_2025 | 27,603 |
| vw_FactPlacements_2021_2025 | 138,926 |
| vw_FactTargets_2021_2025 | 6,000 |
| vw_FactTimesheets_2021_2025 | 27,925 |
| **Total** | **257,905** |

## Import into Power BI

1. Download and extract the dataset package.
2. In Power BI Desktop, select **Get data → Text/CSV**.
3. Import the ten CSV files from the package's `Data` folder.
4. Refer to `Documentation/Relationships.csv` when creating the model relationships.
5. Refer to `Documentation/Data_Dictionary.csv` for the exported columns.

## Source and scope

The CSV files were exported from the ten reporting views in the TalentFlowAnalytics SQL Server database. The date-filtered reporting views cover 2021–2025. The package does not contain the SQL Server `.bak` backup or database credentials.

The package's validation report documents the checks performed against the supplied exports. These checks do not replace a full business-rule audit of every report calculation.

## Repository publication

Replace any draft repository link in the accompanying book with the final public GitHub repository URL after publication. Do not publish the SQL Server backup, credentials, passwords, or private connection details.
