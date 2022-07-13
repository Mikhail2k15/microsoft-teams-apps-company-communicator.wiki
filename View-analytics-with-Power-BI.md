# View analytics with Power BI
## Prerequisites
* [Install Power BI Desktop](https://powerbi.microsoft.com/desktop/)
* [Download the Power BI template](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CompanyCommunicatorInsightsTemplate.pbit)

### Get your Application Insights ID and Key
1. Log in to the [Azure Portal](https://portal.azure.com/).
1. Navigate to the App Service resource created in the Company Communicator resource group.
1. In the sidebar, navigate to Settings> Configuration on the sidebar.
1. Copy the **AppInsightsId** and **AppInsightsApiKey** values for the next steps.

### Get your Storage Account Name and Key
1. Log in to the [Azure Portal](https://portal.azure.com/).
1. Navigate to the Storage Account resource created in the Company Communicator resource group.
1. In the sidebar, navigate to Settings> Configuration on the sidebar.
1. Copy the **Name** and **Account Key** values for the next steps.

## Open Power BI Template and provide the data sources connection settings
1. Open the Power BI Template and paste your AppInsightsId and click **Edit**
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIAppInsightsEdit1.png)
2. Click **Edit Credentials**, select **Basic** authentication and provide your AppInsightsApiKey for **User name**
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIAppInsightsBasicAuth.png)
3. File > Options and Settings > Data Source Settings
4. Change Source for a Storage account
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIStorageAccountChange.png) 
5. Provide your storage account name
6. Edit Permissions for your storage account
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIStorageAccountEditPermissions.png)
7. Edit -> Account Key
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIStorageAccountAccountKey.png)
8. Hit **Refresh** to get all data from your instance of Company Communicator
![](https://github.com/Mikhail2k15/microsoft-teams-apps-company-communicator/blob/main/Wiki/PowerBI/CCPowerBIRefresh.png)



