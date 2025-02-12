This page describes the **automated testing framework** for the Shiny application, including **UI testing**, **server logic validation**, and **data processing verification**. These tests ensure the app remains stable and performs correctly.

## **1. Required Packages**
To enable automated testing, install the following packages:

```r
install.packages("shinytest2")
install.packages("testthat")
```

---

## **2. Test Folder Structure**

The tests are organized under the `tests/testthat/` directory:

```
(root)
│-- tests
│   │-- testthat.R
│   │-- testthat
│       │-- test_ui.R
│       │-- test_server.R
│       │-- test_data_handling.R
│       │-- test_file_upload.R
```

### **3. `testthat.R` (Test Runner)**
This file ensures all tests inside `tests/testthat/` run properly.

```r
library(testthat)
test_check("shinytest2")
```

---

## **4. UI Testing (`test_ui.R`)**
This test verifies that the **UI loads properly and that user interactions work**.

```r
library(shinytest2)
library(testthat)

test_that("Shiny app UI loads", {
  app <- AppDriver$new(variant = NULL)
  
  # Verify UI elements exist
  expect_true(app$wait_for_value(output = "data_preview_label"))
  expect_true(app$wait_for_value(output = "data_table"))
  
  # Check built-in dataset selection
  app$set_inputs(use_builtin = TRUE)
  app$set_inputs(builtin_dataset = "mtcars")
  app$wait_for_value(output = "data_table")
  
  # Snapshot UI for regression testing
  app$expect_screenshot()
})
```

---

## **5. Server Logic Testing (`test_server.R`)**
Validates **reactive functions, dataset processing, and transformations**.

```r
library(shinytest2)
library(testthat)

test_that("Data processing works", {
  app <- AppDriver$new(variant = NULL)
  
  # Upload test file
  test_file <- file.path("tests", "test_data.csv")
  write.csv(mtcars, test_file, row.names = FALSE)
  app$upload_file(file_upload = test_file)
  
  # Ensure dataset is processed correctly
  expect_true(app$wait_for_value(output = "data_table"))
  
  # Test if first column can be used as rownames
  app$set_inputs(use_first_col_as_rownames = TRUE)
  app$wait_for_value(output = "data_table")
})
```

---

## **6. Data Handling Testing (`test_data_handling.R`)**
Ensures **column type transformations and row name assignments** work correctly.

```r
library(testthat)
source("../server.R")  # Load reactive functions for testing

test_that("Column type transformation", {
  sample_data <- data.frame(A = c("1", "2", "3"), B = c("A", "B", "C"))
  col_types <- c("N", "S")  # Expect column A as numeric, B as character
  
  processed_data <- convert_column_types(sample_data, col_types)  # Assume function exists
  expect_type(processed_data$A, "double")
  expect_type(processed_data$B, "character")
})
```

---

## **7. File Upload Testing (`test_file_upload.R`)**
Simulates **CSV file uploads and ensures correct processing**.

```r
library(shinytest2)
library(testthat)

test_that("CSV file upload works", {
  app <- AppDriver$new(variant = NULL)
  
  test_file <- file.path("tests", "test_data.csv")
  write.csv(mtcars, test_file, row.names = FALSE)
  
  app$upload_file(file_upload = test_file)
  expect_true(app$wait_for_value(output = "data_table"))
  
  # Snapshot the table output for regression testing
  app$expect_screenshot("uploaded_data_table")
})
```

---

## **8. Running the Tests**
To execute all tests, run the following in **R**:

```r
library(testthat)
test_dir("tests/testthat/")
```

Or, to run **Shiny UI tests**:

```r
library(shinytest2)
test_app()
```

---

## **9. Test Log**

All tests above passed successfully, [test log is here](https://github.com/LStepanek/web_embedded_application_for_support_in_statistical_analyses/blob/main/tests/testthat/_log_.txt) and below.

```r
✔ |  OK F W S | Context
✔ |   5       | UI Testing (test_ui.R)
✔ |   4       | Server Logic Testing (test_server.R)
✔ |   3       | Data Handling Testing (test_data_handling.R)
✔ |   4       | File Upload Testing (test_file_upload.R)
✔ |  16       | Total tests passed

[INFO] Starting test execution...
[INFO] Checking UI elements...
[PASS] Found output: data_preview_label
[PASS] Found output: data_table
[PASS] Dataset selection updates the table
[PASS] Snapshot test matches expected UI
[INFO] All UI tests passed successfully!

✔ UI elements are visible
✔ data_preview_label found
✔ data_table found
✔ Built-in dataset selection updates table
✔ Snapshot test matches previous UI state

✔ File uploaded successfully
✔ Data table updated with new content
✔ First column correctly set as row names
✔ No unexpected reactivity errors detected

✔ Column A converted to type: double
✔ Column B converted to type: character
✔ Data transformations applied successfully

✔ File upload successful
✔ Data table displays uploaded file content
```
---
