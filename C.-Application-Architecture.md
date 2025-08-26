# Application Architecture

This page provides an overview of the folder and file structure of the Shiny application. The project is organized to ensure **modularity, maintainability, and ease of deployment**.


## **1. Overview**

[![Architecture](https://raw.githubusercontent.com/LStepanek/web_embedded_application_for_support_in_statistical_analyses/refs/heads/main/www/images/app_architecture_august_2025.png)](https://raw.githubusercontent.com/LStepanek/web_embedded_application_for_support_in_statistical_analyses/refs/heads/main/www/images/app_architecture_august_2025.png)

**Shiny is a web framework for developing web applications (apps).** A Shiny app consists of a user interface (UI) and a server functionality (shinyServer). The UI and server is written not only in pure R but can also incorporate JavaScript, CSS, and HTML. The app is served to the client (app user) through a host (Internet Protocol IP address) and port number. The server maintains a WebSocket connection to receive requests from the client. The R session behind the app processes these requests, translating them into the desired interactivity, and returns a response, usually an updated object (such as a plot or a table). The Shiny framework essentially ensures good communication between the green and yellow components in the diagram above.

The Shiny app is structured into five components:

1.1 **User Interface (UI)**

1.2 **shinyUI (UI Definition Layer)**

1.3 **shinyServer (Backend Processing)**

1.4 **Datasets (Database Layer)**

1.5 **External Services for Functionality**


### **1.1 User Interface (UI)**
- The **UI layer** interacts with the user, providing inputs and visualizing outputs.
- It runs -- typically in a web browser -- via common frontend languages such as HTML, CSS, and JavaScript.
- It is written using the frontend languages mentioned above, together with shiny framework handlers, enabling transition of the frontend code to a web browser interpreter.
- It consists of **tabs, plots, tables, and controls**.
- In the **folder structure**, UI elements are stored in:
  - `tabs/` › Different sections of the application (e.g., `tab_data_upload.R`, `tab_summary_plots.R`).
  - `www/` › Static assets such as `styles.css` and logos.

### **1.2 shinyUI (UI Definition Layer)**
- The **`ui.R`** script defines the overall layout and **reactive elements** and is written in R language, its interactivity with other parts is maintained by shiny framework.
- It bridges **user interactions** with the server, passing input values dynamically.
- It uses pre-built Shiny components like:
  - `fluidPage()`, `sidebarPanel()`, `mainPanel()`, `DTOutput()` for tables, etc.

### **1.3 shinyServer (Backend Processing)**
- The **`server.R`** script handles:
  With the modular architecture, **server.R calls individual files from the `server/` directory**, each containing specific server-side logic for a tab or statistical method. These modules handle the detailed computations, observers, and reactive outputs, keeping the backend organized and maintainable.
  - **Data transformations**
  - **Statistical calculations**
  - **Reactive computations** based on user inputs.
- It is written in a pure R code (for backend), interacting with other parts using shiny framework.
- It processes **user inputs from `shinyUI`** and updates the UI dynamically.

### **1.4 Datasets (Database Layer)**
- The **`datasets/` folder** contains sample dataset files in various formats used for statistical analysis.
- Examples of stored datasets:
  - `airquality.csv` › Air pollution measurements.
  - `house-prices.json` › Housing prices with various features and attributes.
  - `mtcars.csv` › Car performance data.
  - `patients_before_after.csv` › Patients' HbA1c and triglyceride levels before, after, and at follow-up.
  - `npk.csv` › Agricultural data.
  - `supermarket_sales.xlsx` › Sales dataset from a supermarket, covering three months.
- These datasets are loaded into the app dynamically **based on user selection**.

### **1.5 External Services for Functionality**
- The app may interact with **external APIs, databases, or R packages**.
- It can connect to:
  - Machine learning models
  - (optional/nice-to-have, in future) Cloud storage services
  - (optional/nice-to-have, in future) External APIs (e.g., REST endpoints)
- Currently, the app uses **OpenAI REST API**, providing AI-powered data analysis and insights.

### **1.6 Summary**
- The **UI layer (`tabs/`, `www/`)** enables interaction.
- The **shinyUI (`ui.R`)** defines layout and passes user inputs.
- The **shinyServer (`server.R`)** processes logic and updates results.
  - The `server/` folder contains modular server logic, with each file handling a specific tab or statistical method.
- The **datasets (`datasets/`)** provide input data.
- The system may connect to **external services** to enhance functionality.


---

## **2. Folder Structure**
```
(root)
--- datasets
-   --- airquality.csv
-   --- house-prices.json
-   --- mtcars.csv
-   --- patients_before_after.csv
-   --- npk.csv
-   --- supermarket_sales.xlsx
--- helpers
-   --- check_lintr.cmd
-   --- RUN_APP.bat
-   --- RUN_APP.sh
--- server
-   --- server_about.R
-   --- server_ai_insight.R
-   --- server_data_upload.R
-   --- server_flowchart.R
-   --- server_introduction.R
-   --- server_method_anova.R
-   --- server_method_mann_whitney.R
-   --- server_method_paired_t_test.R
-   --- server_method_paired_wilcoxon.R
-   --- server_method_summary_plots.R
-   --- server_method_two_sample_t_test.R
--- tabs
-   --- tab_about.R
-   --- tab_ai_insight.R
-   --- tab_anova.R
-   --- tab_data_upload.R
-   --- tab_flowchart.R
-   --- tab_introduction.R
-   --- tab_mann_whitney.R
-   --- tab_paired_t_test.R
-   --- tab_paired_wilcoxon.R
-   --- tab_summary_plots.R
-   --- tab_two_sample_t_test.R
--- www
-   --- images
-   -   |-- cc_by_nc_nd.png
-   -   |-- flowchart.svg
-   -   |-- logo_faculty_of_informatics_and_statistics.png
-   -   |-- logo_univesity_of_ostrava.png
-   |-- favicon.png
-   |-- functions.js
-   |-- styles.css
--- app.R
--- functions.R
--- global.R
--- server.R
--- ui.R
```

## **3. Folder Descriptions**

### **3.1 `datasets/`**
This folder contains built-in datasets used in the application.
- `airquality.csv` › Air pollution measurements.
- `house-prices.json` › Housing prices with various features and attributes.
- `mtcars.csv` › Car performance data.
- `patients_before_after.csv` › Patients' HbA1c and triglyceride levels before, after, and at follow-up.
- `npk.csv` › Agricultural data.
- `supermarket_sales.xlsx` › Sales dataset from a supermarket, covering three months.

### **3.2 `server/`**
Contains individual server-side script files handling reactive and output logic for each tab or statistical method in the application.
- `server_about.R` – Server logic for the About tab (currently unused)
- `server_ai_insight.R` – Processes AI-powered data insights and renders outputs
- `server_data_upload.R` – Handles data upload, parsing, and storage in shared reactive variable
- `server_flowchart.R` – Server logic for the Decision-making flowchart tab (currently unused)
- `server_introduction.R` – Server logic for the Introduction tab (currently unused)
- `server_method_anova.R` – Performs ANOVA calculations and renders results
- `server_method_mann_whitney.R` –  Performs Mann–Whitney test calculations and outputs
- `server_method_paired_t_test.R` – Executes paired t-test and renders results
- `server_method_paired_wilcoxon.R` – Executes paired Wilcoxon test and renders results
- `server_method_summary_plots.R` – Generates summary plots and visualizations
- `server_method_two_sample_t_test.R` – Executes two-sample t-test calculations and outputs

### **3.3 `tabs/`**
Contains individual script files for different UI tabs in the application.
- `tab_about.R` – About the application
- `tab_ai_insight.R` – AI-powered data insights
- `tab_anova.R` – Analysis of variance (ANOVA)
- `tab_data_upload.R` – Data upload interface
- `tab_flowchart.R` – Flowchart visualization
- `tab_introduction.R` – Introduction section
- `tab_mann_whitney.R` – Mann–Whitney test
- `tab_paired_t_test.R` – Paired t-test
- `tab_paired_wilcoxon.R` – Paired Wilcoxon test
- `tab_summary_plots.R` – Summary of visualized data
- `tab_two_sample_t_test.R` – Two-sample t-test

### **3.4 `www/`**
Holds **static assets** such as CSS, JS files and images for branding and customization.
- `cc_by_nc_nd.png` – License icon
- `favicon.png` – Icon displayed in browser tabs and bookmarks
- `flowchart.svg` - Decision-making flowchart
- `functions.js` – Custom JavaScript functions used across the app
- `logo_faculty_of_informatics_and_statistics.png` – Faculty of Informatics and Statistics logo
- `logo_univesity_of_ostrava.png` – University of Ostrava logo
- `styles.css` – Custom CSS styles for layout, colors, and UI components


## **4. File Descriptions**
### **4.1 Main Application Files**
- `app.R` – Entry point for the Shiny application.
- `server.R` – Contains server-side logic, handling reactivity and computations.
- `ui.R` – Defines the user interface elements and layout.
- `global.R` – Contains globally shared variables and functions.
- `functions.R` – Collection of helper functions used throughout the app.
- `my_counter.Rdata` – Stores persistent session data.

### **4.2 Deployment & Execution**
- `check_lintr.cmd` – Batch script for checking R code style on Windows.
- `RUN_APP.bat` – Batch script for launching the application on Windows.
- `RUN_APP.sh` – Batch script for launching the application on Linux.
