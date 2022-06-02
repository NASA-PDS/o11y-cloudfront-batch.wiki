# What is QuickSight?

> Amazon QuickSight is a cloud-scale business intelligence (BI) service that you can use to deliver easy-to-understand insights to the people who you work with, wherever they are. Amazon QuickSight connects to your data in the cloud and combines data from many different sources. In a single data dashboard, QuickSight can include AWS data, third-party data, big data, spreadsheet data, SaaS data, B2B data, and more. As a fully managed cloud-based service, Amazon QuickSight provides enterprise-grade security, global availability, and built-in redundancy. It also provides the user-management tools that you need to scale from 10 users to 10,000, all with no infrastructure to deploy or manage.

To learn more, view the [QuickSight User Manual](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html)

***

# PDS Dataset

The PDS QuickSight Dashboard references the `prd_vw_all_agg` dataset imported from AWS Athena. This table aggregates server logs across the PDS Node sites over the past year (2021). QuickSight refreshes `prd_vw_all_agg` periodically, so any updates in AWS will be pushed to the PDS Dashboard as well. The following illustration shows this basic workflow:

![image](https://user-images.githubusercontent.com/9289796/171527654-71a44f1e-1f7f-4a02-b35b-11cefc93cd98.png)

***

# PDS Dashboard


# Misc Notes




Formula used for calculated field with normalized score (gb_score etc.)

```
(sum(gigabytes) - minOver(sum(gigabytes), [date])) /
(maxOver(sum(gigabytes), [date]) - minOver(sum(gigabytes), [date]))
```