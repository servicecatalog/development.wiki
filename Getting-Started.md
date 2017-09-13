In order to get started working with OSCM, some basic data is necessary. Only the platform operator organization with administrator user is created during the installation. There are no marketplaces or other organizations and users.
This guide will describe a simple scenario for demo purposes using the existing organization and user.  

The complete documentation can be found [here](https://github.com/servicecatalog/documentation).  

The configuration of the OSCM platform is done using the administration portal with URL:  

`http:\\<host>:<port>\oscm-portal`

Login into the portal using the operator credentials that you setup by the installation  
(default: `administrator`, `admin123`)

## Configuration Settings

Check if the right values for the configuration settings are set by installation.  

Go to `Update configuration settings` menu item in `Operation` menu.  

The most important:  
- `BASE_URL` used in mails as a link to OSCM;
- `REPORT_*` settings, if you want to test the reporting with Birt;
- `KAFKA_BOOTSTRAP_SERVERS`, if you test event-based provisioning with Kafka (available as prototype since `v17.4.0`).

## Currency

If you want to offer paid services on marketplace, at least one currency must be added (e.g EUR).

Go to `Manage currencies` menu item in `Operation` menu.

## Email Notification

Go to `Edit profile` menu item in `Account` menu.

Enter valid email address and fill other mandatory fields for the platform operator. Save the changes.

## Organization Roles

In productive environment, different organizations or departments are responsible for managing the OSCM platform, managing the marketplaces, publishing services, subscribing to services etc. For simple demo or testing environment the platform operator organization will be adapted to be able to do all these operations.

Go to `Manage organization` menu item in `Operation` menu.

Select the `PLATFORM_OPERATOR` organization ID and check the organization roles `Supplier` and `Technology provider`. Some additional fields will be shown as mandatory. Fill them and save the changes. The platform operator organization can manage services now (import service definitions, prepare and publish services on marketplace). But it must have also user with corresponding roles. 
 
## User Roles

Go to `Manage users` menu item in `Account` menu.

Select the `administrator` user and check the roles `Technology manager` and `Service manager`. Save the changes. In order to act in these roles, the `administrator` user must logout and login again. You can see now additional menus (`Technical Service`, `Marketable Service`, `Price Model`) which contain operations for preparing services for the marketplace.

## Marketplace

Go to `Create marketplace` menu item in `Marketplace` menu.

Give a marketplace name (leave ID blank, it will be generated from the system), leave the default settings and select the platform operator organization as marketplace owner. Save the marketplace.

## Provisioning Service

OSCM can be integrated with some service provisioning system via SOAP API or Kafka (since `v17.4.0`). There are some  ready to use sample provisioning systems, which can be found in [OSCM releases](https://github.com/servicecatalog/development/releases):
- `oscm-integrationtests-pack.zip`
- `oscm-integration-app-pack.zip`

The packages contain web applications - mocks for soap-based provisioning systems. The corresponding service definitions (`TechnicalService.xml`) for importing in OSCM can also be found in the packages.

Additionally there is a provisioning microservice, event-based with Kafka, packaged as docker image on Docker Hub.
- [`servicecatalog/provisioning-service`](https://hub.docker.com/r/servicecatalog/provisioning-service/)  
A sample service definition for this service can be found [here](https://github.com/servicecatalog/oscm-helm/blob/master/oscm-demo-helm/oscm-service/TechnicalServicesHelmWordPress.xml). 

 

## Import Service Definitions

The service definitions can be prepared as XML files and imported into the system. They depend on the provisioning system they represent in OSCM. For testing you can adapt and use one of the XML files mentioned above.  
The XML schema for service definitions can be found [here](https://github.com/servicecatalog/development/blob/master/oscm-serviceprovisioning/javares/TechnicalServices.xsd). More details on how to write service definitions can be found in the [Technology Provider Guide](https://github.com/servicecatalog/documentation/blob/master/Development/oscm-doc-user/resources/manuals/integration/en/TechProv.pdf).


Go to `Import service definition` menu item in `Technical service` menu.

Select the XML file which contains service definition(s) and import it. The imported service(s) should appear bellow. With clicking on the service you can see its parameters and check if it can connect with the provisioning service it represents.

## Prepare Service for Marketplace

Go to `Define service` menu item in `Marketable service` menu.

Select the technical service imported previously. Fill in the mandatory fields and decide which parameters will be configurable by the user subscribing to this service (check the `User option` box for these parameters). 
Save the marketable service. In order to publish this service on a marketplace, the service manager should decide about the price model.

Go to `Define for service` menu item in `Price model` menu.

Select the marketable service and choose `Free of charge`. However this model of free services allows only one subscription per organization.

*Optional:*

If you want to create more subscriptions for the same service and organization, you must choose one of the paid models (`pro rata` or `per time unit`). In this case you must set payment type for the service and/or customer.

Go to `Manage payment types` menu item in `Customer` menu. 

You will see a table with the default payment type `Invoice` for new and existing services and organizations.
Check all the `Invoice` boxes and save the changes.


## Publish Service on Marketplace

Go to `Define publishing options` menu item in `Marketable service` menu.

Select the marketable service and the marketplace created previously. Save the changes.

Go to `Activate or deactivate services` menu item in `Marketable service` menu.

The marketable service should appear in a table. Check the box in the column `Active` for this service and save the changes. If the provisioning service specified in the technical service definition is accessible, the service should be activated and visible on the marketplace.

## Subscribe to Service

Click the `Go to Marketplace` link above the menus.

Select the marketplace and click the `Go to` button. You will be redirected to the marketplace portal and the published service should be visible. Click on `Get it now` button to subscribe. The subscription wizard will guide you through the subscription process.

