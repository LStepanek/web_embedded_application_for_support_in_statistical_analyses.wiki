This page provides an overview of the folder and file structure of the Shiny application. The project is organized to ensure **modularity, maintainability, and ease of deployment**.


<p align="center">
    <img
        src = "https://raw.githubusercontent.com/LStepanek/web_embedded_application_for_support_in_statistical_analyses/refs/heads/main/www/app_architecture.png"
        style = "height:80px;"
    >
</p>


## **1. Folder Structure**
```
(root)
│-- datasets
│   │-- airquality.csv
│   │-- mtcars.csv
│   │-- npk.csv
│-- tabs
│   │-- tab_about.R
│   │-- tab_flowchart.R
│   │-- tab_introduction.R
│   │-- tab_method_2.R
│   │-- tab_summary_plots.R
│   │-- tab_upload.R
│-- www
│   │-- bootstrap.css
│   │-- cc_by_nc_nd.png
│   │-- logo_faculty_of_informatics_and_statistics.png
│   │-- logo_univesity_of_ostrava.png
│-- app.R
│-- functions.R
│-- global.R
│-- my_counter.Rdata
│-- RUN_APP.bat
│-- server.R
│-- ui.R
```

## **2. Folder Descriptions**
### **2.1 `datasets/`**
This folder contains built-in datasets used in the application.
- `airquality.csv` – Air quality dataset
- `mtcars.csv` – Motor Trend Car Road Tests dataset
- `npk.csv` – Classical agricultural experiment dataset

### **2.2 `tabs/`**
Contains individual script files for different UI tabs in the application.
- `tab_about.R` – About the application
- `tab_flowchart.R` – Flowchart visualization
- `tab_introduction.R` – Introduction section
- `tab_method_2.R` – Methodology -- 2nd variant (a demo tab)
- `tab_summary_plots.R` – Summary of visualized data
- `tab_upload.R` – Data upload interface

### **2.3 `www/`**
Holds **static assets** such as CSS files and images for branding and customization.
- `bootstrap.css` – Custom styles for the UI
- `cc_by_nc_nd.png` – License icon
- `logo_faculty_of_informatics_and_statistics.png` – Faculty of Informatics and Statistics logo
- `logo_univesity_of_ostrava.png` – University of Ostrava logo

## **3. File Descriptions**
### **3.1 Main Application Files**
- `app.R` – Entry point for the Shiny application.
- `server.R` – Contains server-side logic, handling reactivity and computations.
- `ui.R` – Defines the user interface elements and layout.
- `global.R` – Contains globally shared variables and functions.
- `functions.R` – Collection of helper functions used throughout the app.
- `my_counter.Rdata` – Stores persistent session data.

### **3.2 Deployment & Execution**
- `RUN_APP.bat` – Batch script for launching the application on Windows.
