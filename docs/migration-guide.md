# Migration Guide: Event Polling to Push Delivery

This guide outlines how a Splunk admin can migrate the [Bitwarden Event Logs](https://splunkbase.splunk.com/app/6592) Splunk application from polling events to pushed events from their Bitwarden Organizations.

Past versions of the Splunk application exclusively used a polling model, where the application used repeated calls to the Bitwarden API to retrieve event data. New versions of the application include the ability to retrieve events pushed from the Bitwarden platform into a HTTP Event Collector exposed on the Splunk instance ([see docs](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.3/get-data-with-http-event-collector/set-up-and-use-http-event-collector-in-splunk-web)).

## Migration Steps

In order to migrate Bitwarden Organization logs from a polling configuration to a push based configuration, admins will complete the following (each step detailed below):

1. [Update the Bitwarden Splunk application](#1-update-the-bitwarden-splunk-application)
2. [Configure event push delivery in Bitwarden Splunk application](#2-configure-event-push-delivery-in-bitwarden-splunk-application)
3. [Complete setup for event push delivery in Bitwarden Admin Console](#3-complete-setup-for-event-push-delivery-in-bitwarden-admin-console)

### 1. Update the Bitwarden Splunk application

Splunk admins need to update the app to any version `v2.2.0` or later through Splunkbase. The download happens in place on their instance and does not require uninstalling their existing version of the Bitwarden Splunk application.

Updating the application will not affect existing event polling configurations, events will continue to be polled just as before the update.

### 2. Configure event push delivery in Bitwarden Splunk application

Once in the updated application, the admin should navigate to the setup form. The setup form includes an option for "HEC Event Collector", which enables push event delivery. After this is selected, the Splunk admin needs to enable HEC event collection in the Splunk settings, which can be done following Splunk instructions [here](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/10.6/get-data-with-http-event-collector/set-up-and-use-http-event-collector-in-splunk-web).

![Bitwarden Splunk app setup page with HEC Event Collector selected](images/splunk-app-setup-hec.png)

**Important note**: when creating the HEC token, ensure its **Source type** is set to `bitwarden:events` (see image below). The Bitwarden Splunk app's dashboards will only display events with this source type. If the source type isn't set, events are indexed with the default `httpevent` source type and will not appear in the dashboards. See [Pushed events do not appear in the dashboards](#pushed-events-do-not-appear-in-the-dashboards).

![HEC token source type set to bitwarden:events](images/hec-token-source-type.png)

As you are completing the HEC setup, take note of both the HEC endpoint and authentication token, and proceed to the next step where push delivery is configured in the Bitwarden Admin Console.

In case finding your HEC endpoint isn't obvious: it should look like the following: `https://<your_splunk_hostname>:<hec_port>/services/collector/raw`, where `hec_port` is typically 8088 by default and `your_splunk_hostname` will vary. **Note that the `/services/collector/raw` endpoint must be used in order for events to be delivered properly.**

### 3. Complete setup for event push delivery in Bitwarden Admin Console

Login to the Bitwarden Admin Console as a member of the Organization you wish to receive event data for. From there, navigate to the "Integrations" page, then to the "Event management" tab. Locate the Splunk option in the list, and click "Connect Splunk".

![Connect Splunk form in the Bitwarden Admin Console](images/admin-console-connect-splunk.png)

The configuration form requires the HEC endpoint and authentication token received from Splunk in the step before. Enter them and save the configuration.

You have now successfully configured Bitwarden to push Organization event data into your Splunk instance!

Follow the Bitwarden Help Center [documentation](TODO) if necessary.

## Important Notes

### Event Availability in Splunk

For either configuration type, you will know event data is being properly delivered into Splunk once you see the Bitwarden Splunk application's included dashboards populate with data. See sections below about when event data should be delivered for each configuration type.

#### Poll Configurations

Upon completing the setup form for polling event data in the Bitwarden Splunk application, the application will begin polling Bitwarden endpoints for event data.

#### Push Configurations

Upon completing the configuration in Bitwarden's Admin Console for the Organization of your choice, the Bitwarden platform will begin to push events into your Splunk instance.

Pushed events have a different structure from polled events (event fields are nested under `event`, and user details under `event.enrichment_details`). The application maps these onto the same field names used by polled events, so the dashboards display both together.

#### Pushed events do not appear in the dashboards

If pushed events can be found in Splunk search but the dashboards remain empty, check the source type of the events:

```
index=* "bw_serviceName" | stats count by index, sourcetype
```

If the source type is anything other than `bitwarden:events` (typically `httpevent`), edit the HEC token in Splunk (Settings > Data Inputs > HTTP Event Collector) and set its source type to `bitwarden:events`. Only events received after the change will appear in the dashboards.

### Duplicate or Lost Events

#### Duplicate Events

Bitwarden event data may be received by Splunk multiple times, which can result in events appearing duplicated. This happens when push and poll configurations are enabled at the same time for the same Bitwarden Organization. This should only happen momentarily, while transitioning between the event delivery configuration types.

#### Missing Events

Bitwarden event data may be missing if an existing polling configuration is deleted, or a push configuration is not properly completed in the Bitwarden Admin Console. Push configurations will not begin receiving event data until the setup is finished in the Bitwarden Admin Console.
