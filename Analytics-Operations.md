## Analytics
Use the Spring Social for Microsoft Partner Center to programmatically retrieve analytic information.
> [MSDN Documentation](https://msdn.microsoft.com/en-us/library/partnercenter/mt797763.aspx)
### Get partner licenses deployment information
Get partner licenses deployment information aggregated to include all customers.

```java
final AnalyticsOperations analyticsOperations = partnerCenterAdmin.getAnalyticsOperations();
final PartnerCenterResponse<PartnerLicensesDeploymentInsights> licensesDeploymentInsights = analyticsOperations.getPartnerLicensesDeploymentInformation().getBody();
```