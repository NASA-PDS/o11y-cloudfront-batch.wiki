# What is QuickSight?

> Amazon QuickSight(QS) is a cloud-scale business intelligence (BI) service that you can use to deliver easy-to-understand insights to the people who you work with, wherever they are. Amazon QuickSight connects to your data in the cloud and combines data from many different sources. In a single data dashboard, QuickSight can include AWS data, third-party data, big data, spreadsheet data, SaaS data, B2B data, and more. As a fully managed cloud-based service, Amazon QuickSight provides enterprise-grade security, global availability, and built-in redundancy. It also provides the user-management tools that you need to scale from 10 users to 10,000, all with no infrastructure to deploy or manage.

To learn more, view the [QuickSight User Manual](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html)

***

# Prerequisites
- JPL (Commercial or GovCloud) Account
- AWS Athena
- AWS QuickSight

# PDS Dataset

The PDS QuickSight Dashboard references the `prd_vw_all_agg` dataset imported from AWS Athena. This table aggregates PDS Node server logs for each day from 11-29-20 to 3-22-22. We've filtered out requests for the data archives contained within each site so we could focus on the tools and web services. See "Filters" below for more info on that.

<img width="636" alt="image" src="https://user-images.githubusercontent.com/9289796/171528205-9fc6851d-7214-4b8e-b94c-7966ccee9600.png">


You can schedule refreshes for a dataset in QS so that any updates in AWS will be automatically pushed to the respective dashboard. The following illustration shows this basic workflow:

![image](https://user-images.githubusercontent.com/9289796/171527654-71a44f1e-1f7f-4a02-b35b-11cefc93cd98.png)


For more info on scheduling refreshes, view the documentation [here](https://docs.aws.amazon.com/quicksight/latest/user/refreshing-data.html).

***

# PDS Dashboard

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/9289796/171527942-43f734ae-69c6-4011-8c63-beb680b030b8.png">


The `All PDS` Dashboard is organized into several pages, each containing visuals created from the PDS dataset. The first page displays usage and metrics aggregated across all the PDS Nodes while the others focus on the information coming from a single Node.

## Fullscreening a Visual

To get a better look at a visual, click it once to "select" it in the sheet. Then, click the "fullscreen" icon in the top right menu. Click the icon again to reset the size.

![image](https://user-images.githubusercontent.com/9289796/171684866-a209f9b5-33b6-4125-8567-04770d689b64.png)

## Selecting a more specific time series in a Bar Chart

By default, each bar chart aggregates data transfer by month over the entire timespan of the dataset. To change the time interval, click a bar on the chart and select one of the "Drill down" or "Drill up" options that appears in the menu.

<img width="1451" alt="image" src="https://user-images.githubusercontent.com/9289796/171695364-b9163eae-94e3-4651-a5e0-f08a5d174d91.png">

You can view by Quarter, Month, Week, and Day. To return to the default view, click the "Reset" button in the top left of the QS UI.

![image](https://user-images.githubusercontent.com/9289796/171695709-bf18895f-869a-4fc1-83f2-a5a3cd0d1c71.png)


## Filtering Data in a Visual

There are two ways to exclude data types from a dashboard visual:

### Focus/ Exclude a data type
1. In the dashboard, click a data type in the visual or it's key.
1. Select one of the "Focus only on" or "Exclude" options that appears in the menu.
1. To return to the original visual, click the "Reset" button in the top left of the QS UI.

### Add a new filter to a visual
1. In the dashboard, click the visual you would like to filter.
1. Click "Filter" on the left side the dashboard to open the Filters panel. 
 
    **NOTE: The filter pane is hidden on smaller browser windows you don't see it right away, try increasing the width of your browser window.**

    ![image](https://user-images.githubusercontent.com/9289796/171703235-349e23b9-e8b9-470b-994c-c6261c7e2d1b.png)  
1. Click the "+" icon to create a new filter for the selected visual and then choose a field that you want to filter.
1. Click the new filter in the pane to configure it. You can also click the three dots icon to the right of the new filter and select "Edit".
1. In the Edit filter pane that opens, for Applied to, choose one of the following options.

    - **Only this visual** – The filter applies to the selected item only.

    - **Some visuals** – The filter applies to visuals with valid column mappings.

    - **All visuals of this dataset** – The filter applies to all the items based on this dataset.

    - **All applicable visuals** – The filter applies to any visuals that have valid column mappings.

    Depending on the data type of the field, your remaining options for configuring the filter vary. For more information about the types of filters you can create and their configurations, see [Filter types in Amazon QuickSight](https://docs.aws.amazon.com/quicksight/latest/user/filtering-types.html).







***

# Other Notes

Formula used for calculated field with normalized score (gb_score etc.)

```
(sum(gigabytes) - minOver(sum(gigabytes), [date])) /
(maxOver(sum(gigabytes), [date]) - minOver(sum(gigabytes), [date]))
```