In order to get started working with OSCM, some basic data is necessary. Only the platform operator organization with administrator user is created during the installation. There are no marketplaces or other organizations and users.
This guide will describe a simple scenario for demo purposes using the existing organization and user.  

The complete documentation can be found [here](https://github.com/servicecatalog/documentation).  

The configuration of the OSCM platform is done using the administration portal with URL:  

`http:\\<host>:<port>\oscm-portal`

Login into the portal using the operator credentials that you setup by the installation (default: `administrator`, `admin123`)

## Configuration Settings

Check if the right values for the configuration settings are set by installation.  

Go to `Update configuration settings` menu item in `Operation` menu.  

The most important:  
- `BASE_URL` used in mails as a link to OSCM;
- `REPORT_*` settings, used for connecting with Birt report engine;
- `KAFKA_BOOTSTRAP_SERVERS`, if you test event-based provisioning with Kafka (available as prototype since v17.4.0).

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

## Import Service Definitions

Go to `Import service definition` menu item in `Technical service` menu.

TODO

## Prepare Service for Marketplace

TODO

## Publish Service on Marketplace

TODO
## Subscribe to Service

