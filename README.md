Your Name: Aruna Karagulova

ID: 23B031333

# SIS 6 — Advanced Reporting Concepts

## 1. Row Level Security

Power BI enables you to go from data to insight to action quickly, yet you must make sure the data in your Power BI reports and dashboards is recent. Knowing how to refresh the data is often critical in delivering accurate results.

You can define roles and rules within Power BI Desktop. In Power BI Service you can add a member to the role by typing in the email address, or name, of the user, security group or distribution list you want to add. You cannot add Groups created within Power BI.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls).

![Power BI Desktop role selection](screenshots/01_rls_desktop.png)

![United States role in Power BI Service](screenshots/02_rls_service_us.png) ![Canada role in Power BI Service](screenshots/03_rls_service_canada.png)

**Static Row-Level Security was implemented based on sales territories. Two security roles were created: This is about sales in Canada and the US. Each role restricts access to sales data for a specific country.**

**Both roles were tested using Power BI Desktop and Power BI Service. A user was also assigned to the Canada\_Sales role in the online service to show how access is managed**

## 2. Using Bookmarks to Improve User Experience

You can use the Bookmarks, Buttons, and Selections features in Power BI Desktop to make your report more compelling, interactive, and simpler for users to navigate.

**Bookmarks** - Capture the currently configured view of a report page so you can quickly return to that view later. You can use bookmarks for different reasons. For example, you can use them to keep track of your own progress when creating reports. You can also use them to build a PowerPoint-like presentation that goes through the bookmarks in order, thereby telling a story with your report.

**Selections** - Allow you to determine what items in the report are visible and what items are hidden. Selections are used alongside bookmarks and buttons.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-bookmarks?tabs=powerbi-desktop).

![Selection and Bookmarks panes](screenshots/04_bookmarks_configuration.png) ![Bookmark menu with Data off and Display on](screenshots/05_bookmark_display_options.png)

**Two bookmarks, Show Bar Chart and Show Map, were created to control which visuals are shown. The Data option was switched off to keep the filters selected when you switch between views**

## 3. Using Buttons to Improve User Experience

You can use the Bookmarks, Buttons, and Selections features in Power BI Desktop to make your report more compelling, interactive, and simpler for users to navigate.

**Buttons** - Create a more interactive experience for the report users. With the addition of buttons that have assigned actions, your report behaves similar to an app, where users can hover, select, and interact more with the content.

The options for the button action types are as follows:

1. **Back**
2. **Bookmark**
3. **Drill through**
4. **Page navigation**
5. **Q&A**
6. **Web URL**

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-buttons?tabs=powerbi-desktop).

![Sales by country in the map view](screenshots/06_buttons_map_view.png) ![Sales by country in the bar chart view](screenshots/07_buttons_bar_chart_view.png)

![Button action for Show Bar Chart](screenshots/08_bar_chart_button_action.png) ![Button action for Show Map](screenshots/09_map_button_action.png)

**I connected the Bar chart and Map buttons to the relevant bookmarks. You can switch between the two visuals in the same area without leaving the report page. This saves space and makes the report more interactive**

## 4. Creating tooltips based on report pages

You can create visually rich report tooltips that appear when you hover over visuals, based on report pages you create in Power BI Desktop. By creating a report page that serves as your tooltip, your custom tooltips can include visuals, images, and any other collection of items you create in the report page.

There are all sorts of interesting things you can do with report tooltips.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-tooltips?tabs=powerbi-desktop).

![Report page tooltip for United States](screenshots/10_country_tooltip.png)

**A custom tooltip page called Country Tooltip was created and connected to the Sales by Country chart.**

**When you move the mouse over a country, a small window will appear with its name, total sales, the quantity of products sold and sales by product category. This gives more information without making the main report page too busy**

## 5. FIELD PARAMETERS

Field parameters allow users to dynamically change the measures or dimensions being analyzed within a report. This feature can help your report readers explore and customize the analysis of the report by selecting the different measures or dimensions they're interested in.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-field-parameters) or using this [link](https://www.sqlbi.com/articles/fields-parameters-in-power-bi/).

![Order quantity with MTD selected](screenshots/11_field_parameter_mtd.png) ![Order quantity with YTD selected](screenshots/12_field_parameter_ytd.png) ![Order quantity with QTD selected](screenshots/13_field_parameter_qtd.png)

**I created two additional DAX measures, Order Quantity MTD and Order Quantity QTD and also used the existing Order Quantity YTD measure**

**To switch between these calculations, I added a field parameter called Period and a slicer with three options: MTD, QTD and YTD**

**The main advantage of field parameters is that users can change measures dynamically without creating separate charts or using complex DAX logic**

**P.S.: The new chart and slicer were placed on a separate page called "Sales by Period" because the original DAX page was already filled with other visuals**

## 6. DECOMPOSITION TREE

The decomposition tree visual in Power BI lets you visualize data across multiple dimensions. It automatically aggregates data and enables drilling down into your dimensions in any order. It's also an artificial intelligence (AI) visualization, so you can ask it to find the next dimension to drill down into based on certain criteria. This tool is valuable for ad hoc exploration and conducting root cause analysis.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree).

![Sales decomposition by country, category and subcategory](screenshots/14_sales_decomposition_tree.png)

**I created a breakdown of sales by country, product category and product subcategory**

**That visual lets users explore sales data in more detail. The results show that the United States has the highest sales amount and Road Bikes is the leading bike subcategory in this country**

## 7. CONDITIONAL FORMATTING

Conditional formatting in Power BI Desktop allows you to specify customized cell colors, including color gradients, that are based on field values. Additionally, you can use conditional formatting to represent cell values with data bars, KPI icons, or active web links. Conditional formatting allows you to draw attention to, or highlight, data in text or numeric fields using color, icons or data bars.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-conditional-table-formatting).

## 8. PARAMETERS FOR DATA SOURCE

Parameters in Power Query are a useful way to change values dynamically in your Get Data and Transform process. Parameters can be used to change values without opening the Power Query (Transform Data) window in the Power BI Desktop, and they are helpful even in the Power BI Service in a way that you can change values manually without the need to open PBIX file in the Desktop and re-publish it.

You can see more interesting and useful information on an [official Microsoft site](https://learn.microsoft.com/en-us/power-query/power-query-query-parameters).

*You can find more detailed explanation on those topics with examples in* **PowerBI\_Advanced\_Reporting\_Concepts** *file.*

## 9. Create lab report

Create a report on test data from your previous home tasks (Tasks 5-6) with following artefacts:

1. Configure RLS based on a chosen security pattern. Give short description of your security groups and make screenshots of how it was configured in Power BI Desktop and Power BI Online Service.
2. Using bookmarks and buttons create a functionality to switch between bar chart and a map visual that are positioned in the same area. Give short description of you work.
3. On the page with YTD calculation created in previous lab work, add the possibility to switch between MTD, QTD and YTD views for the user. You can use different ways of implementation, so add a description of the method you used and specify why you choose this logic.
4. Create a decomposition tree visual with at least 3 independent variables. Give short description of you work.
5. Add a tooltip for the selected visual. Give short description of you work.
6. \*Try to **create** Custom visual in Power BI Desktop. Add description of the method you chose and explain what the usage of your visual is and what opportunities the visual you created gives you in comparison with the default visuals.

![Calendar Heatmap for 2013](screenshots/15_calendar_heatmap_2013.png)

![Calendar Heatmap for 2014](screenshots/16_calendar_heatmap_2014.png)

**The Calendar Heatmap was developed using Deneb and Vega-Lite JSON in Power BI Desktop. Each square on the grid represents a day, and the brightness of each square shows how much money was made that day. White cells show where there is missing data**

**You can switch between years and view detailed sales information by hovering over individual days**

**This type of chart is better than standard line and bar charts because it is easier to see seasonal trends, weekly patterns and periods of high or low sales**
