# Streamlit App — User Guide

This guide walks staff through the Streamlit UI for uploading and managing test data. No coding is required—just follow the steps below.

---

## 1. Access the App

1. Open the provided URL in your web browser (e.g., [https://human-performance-lab-data-management-system.streamlit.app/](https://human-performance-lab-data-management-system.streamlit.app/)).
2. You should see a login screen.

---

## 2. Logging In

1. Enter your **Username** and **Password**.  
2. Click **Log In**.  
3. Upon success, the sidebar will appear with navigation options.

If your credentials are incorrect, you will see an error message. Contact IT to reset your password if needed.

---

## 3. Navigating the Sidebar

Once logged in, you have these sections:

- **🏠 Home**: a welcome page with basic instructions and status.  
- **📂 Uploader**: where you upload new test files.  
- **📑 Reports**:  
  - **Create Report**: parse and review a newly uploaded test.  
  - **View Report**: browse previously uploaded reports.  
- **Log Out**: ends your session.

---

## 4. Uploading a Test File

1. Go to **📂 Uploader**.  
2. Click **Choose a file** and select an Excel (`.xls` or `.xlsx`) file.  
3. The app will detect the test type automatically.  
4. If detection succeeds, you will see a confirmation message:

   > ✅ {test} data detected.  

5. If detection fails, an error will prompt you to upload a valid file.

---

## 5. Reviewing and Saving

After upload and detection:

1. The app parses the file and shows the extracted data in expandable sections:  
   - **View Database Information**: shows the user and test document IDs.  
   - **View Report Data**: displays all parsed fields.  
2. Click each expander to review:  
   - **Original DataFrame** (spreadsheet view)  
   - **Report Info** and **Client Info**  
   - **Test Protocol** and **Tabular Data**  
3. When satisfied, the data is automatically stored in the system.

---

## 6. Generating a Report

1. Click **📑 Reports > Create Report**.  
2. In the search box, type the patient’s name and select them.  
3. Choose the specific test instance (e.g., “VO₂ Max – 07/29/2025”).  
4. If no report exists yet, click **Create Report**.  
5. Review each plot and add comments as needed.  
6. To exclude a plot from the final report, uncheck its **Include in Report** box.  
7. Enter your summary notes, then click **Save All** (reports won’t persist otherwise).  
8. After saving, click **Generate PDF** to build the report and upload it to the cloud.  
9. Finally, click **Download** to view or share the generated PDF.

---

## 7. Viewing Past Reports

1. Click **📑 Reports > View Report**.  
2. Use filters or a search box (if provided) to find a patient or date.  
3. Click on a report to see details or download the original PDF.

---

## 8. Editing a Report

1. Click **📑 Reports > Create Report**.  
2. In the search box, type the patient’s name and select them.  
3. Choose the specific test instance (e.g., “VO₂ Max – 07/29/2025”).  
4. If a report already exists, click **Edit Report**.  
5. Make any changes exactly as you would when creating a new report:  
   - Add or update comments on each plot  
   - Uncheck **Include in Report** for any plot you wish to omit  
   - Edit the summary text  
6. Click **Save All** to commit your changes.  
7. (Optional) Click **Generate PDF** to rebuild the PDF in the cloud.  
8. Click **Download** to view or share the updated report.

## 9. Logging Out

1. In the sidebar, click **Log Out**.  
2. You will return to the login screen.

Always log out when finished, especially on shared computers.

---

## 10. Common Issues

- **Upload Fails**: Ensure the file is Excel format and not corrupted.  
- **Session Reset on Refresh**: If you get logged out, simply log in again. For persistent login issues, clear your browser cache.  
- **Cannot View Reports**: Check your network connection or contact IT if you lack permissions.

---

*End of User Guide — July 2025*
