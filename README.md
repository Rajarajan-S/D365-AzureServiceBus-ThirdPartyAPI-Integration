# D365-AzureServiceBus-ThirdPartyAPI-Integration

This repo documents the steps to be made for a simple D365 - Az Service bus integration which sends out data to 3rd party (mock api used here)

Scenario:
When an account record is created in Dynamics 365, it will be passed to service bus queue in Azure using power automate flow and then from Service bus queue, 
the data will be posted to an external API (webhook.site for mock).

Prerequisites:
-Azure freen trial subscription,
-Dynamics 365 free trial (any module),
-webhook.site for making test API requests (free)
