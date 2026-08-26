**Issue Overview**

When refreshing data using the Power BI connector, you may encounter the following error:

> **Error:** *"The credentials provided are invalid. Reason: [OAuth Refresh Error] invalid_grant"*

This is a known issue in Power BI caused by how the application handles concurrent token refreshes across multiple tables.

<img width="712" height="282" alt="image" src="https://github.com/user-attachments/assets/0ba51002-06f5-4725-8583-acdb6449fd02" />

---

**Workarounds & Solutions**

### Option 1: Temporary Refresh (Quick Fix)

When the error pop-up appears:

1. Do **not** click *"Sign in as a different user"*.
2. Click **Cancel**.
3. Click **Refresh** again.

*Note: Your data will load successfully until your access token expires again (default configuration is 30 minutes).*

---

### Option 2: Disable Parallel Loading (Permanent Fix)

To prevent the token conflict from reoccurring, force Power BI to load tables sequentially rather than in parallel:

1. Open your Power BI report (`.pbix` file).
2. Go to **File** $\rightarrow$ **Options and settings** $\rightarrow$ **Options**.
3. Under **Current File** (left menu), select **Data Load**.
4. Scroll to **Parallel loading of tables** and select **One (disable parallel loading)**.
5. Click **OK** and save your file.

<img width="1195" height="780" alt="2026-08-26_14h14_27" src="https://github.com/user-attachments/assets/e7d825d4-1cce-44e2-b0a6-d038c4cbe515" />
