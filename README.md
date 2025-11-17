# UIPATH---COPY-AND-RENAME-FILES
# UiPath - Copy and Rename Files Workflow

This repository contains a simple **UiPath workflow** that demonstrates:

* **Copying all files** from a source folder to a destination folder
* **Renaming the files** automatically by appending a **timestamp** to each file name

---

## Project Overview

* Built using **UiPath Studio**
* Demonstrates usage of **Assign**, **For Each**, and **Copy File** activities
* A beginner-friendly project to learn **file automation** in UiPath

---

## Project Files

* `Main.xaml` → The main workflow file
* `project.json` → Project configuration

---

## Workflow Logic

### 🔹 Get Files

* Reads all files from the **source folder** using:

  ```
  Directory.GetFiles(sourcePath)
  ```
* Stores the result in a **String\[]** variable (`files`).

### 🔹 Loop and Rename

* Loops through each file using **For Each**.
* Extracts:

  * **File name** (without extension)
  * **Extension**
* Creates a **new file name** by appending a timestamp:

  ```
  fileName_yyyyMMddHHmmss.ext
  ```

### 🔹 Copy File

* Uses **Copy File** activity:

  * **From:** original file path
  * **To:** destination folder with the new timestamped name.

---

## Example Output

| Original Name | Renamed Output             |
| ------------- | -------------------------- |
| report.txt    | report\_20250915195030.txt |

*(Actual timestamp will vary each time you run the workflow)*

---

## Output Screenshot
<img width="1740" height="950" alt="Screenshot 2025-11-17 173130" src="https://github.com/user-attachments/assets/8fc234b1-e464-4f05-a436-bc650271313e" />
<img width="1734" height="944" alt="Screenshot 2025-11-17 173142" src="https://github.com/user-attachments/assets/743c32f7-9c75-44a9-94a9-2cea717aa81f" />
<img width="1919" height="1079" alt="Screenshot 2025-09-15 201819" src="https://github.com/user-attachments/assets/ca6e8913-54a6-454e-8f1f-f45809301294" />
