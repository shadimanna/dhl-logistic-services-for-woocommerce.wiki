This plugin allows **DHL Labels** to be created and downloaded after an order is made in WooCommerce.

**To be clear, this plugin does NOT display any DHL shipping methods on the frontend for the end customer.** You can use any shipping method you prefer on the frontend for the end customer to checkout with and still create a DHL label on the backend for that order.

# Installation
1. Download the .zip file from the WordPress repository https://wordpress.org/plugins/dhl-for-woocommerce/.
2. Go to: WordPress Admin > Plugins > Add New and Upload Plugin with the file you downloaded with Choose File.
3. Install Now and Activate the extension.

# Setup Wizard
1. DHL for WooCommerce Setup Wizard was developed to guide you through the setup and minimum required fields.
   ![SetUp  Wizard EKP](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-setup_wiard_EKP.png)
2. **Account Number (EKP)**: Your DHL account number (10 digits - numerical), also called "EKP“. This will be provided by your local DHL sales organization.
   To obtain your EKP number, please refer to the guide provided here: [How to Retrieve Your EKP Number](https://dhl.support.netresearch.de/support/solutions/articles/12000024659-how-are-the-customer-number-ekp-and-participation-numbers-teilnahmenummer-configured) for step-by-step instructions.

   ![SetUp  Wizard API Setting](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-setup_wiard_API.png)
3. **Username**: Enter your username from the [DHL business customer portal](https://geschaeftskunden.dhl.de/). Do not use your email but rather your actual username.
4. **Password**: Your password from the DHL business customer portal.
   ![SetUp  Wizard Participation Number](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-setup_wiard_participation_number.png)
5. **Participation Number**: Please enter your participation number here. The participation number consists of the last two characters of the respective accounting number, which you will find in your DHL contract data (for example, 01).
   ![SetUp  Wizard Shipper Address](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-setup_wiard_shipper_address.png)
6. **Shipper Address**: Enter the full shipper address, email and phone number details.
   ![SetUp  Wizard All Set](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-setup_wiard_all_set.png)
7. **All Set**: Now, you are ready to use DHL for WooCommerce plugin!

# Settings
To configure the plugin to your needs:

1. Go to: WooCommerce > Settings > Shipping > DHL Paket.
   ![DHL for WooCommerce Settings](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-settings_1_update02.png)
2. **Username**: Enter your username from the [DHL business customer portal](https://geschaeftskunden.dhl.de/). Do not use your email but rather your actual username.
3. **Password**: Your password from the DHL business customer portal. 
4. **Get Account Settings**: After saving the account username and password, you can use this button to fetch EKP, participation settings and password expiration.
5. **Used API**: Choose API service "SOAP" or "REST". If "SOAP" is selected, you need to enter sandbox username & password (same login details as for the DHL developer portal)
6. **Account Number (EKP)**: Your DHL account number (10 digits - numerical), also called "EKP“. This will be provided by your local DHL sales organization.
7. **Sandbox Mode**: Check this box to test the plugin in Sandbox mode instead of a customer Production account.

    ![DHL for WooCommerce Settings Sandbox](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-for-woocommerce-settings_new_2.png)
8. **Sandbox Username**: Enter your sandbox username from the [DHL developer portal](https://entwickler.dhl.de/). Option available in "Sandbox Mode" only.
9. **Sandbox Password**: Enter your sandbox password from the [DHL developer portal](https://entwickler.dhl.de/). Option available in "Sandbox Mode" only.
10. **Debug Log**: Check to allow the plugin to create a log file containing the communication to the DHL server. This can be used in case of technical issues.
    
    ![DHL Participation](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-products-participation_new.png)
11. **DHL Products and Participation Number**: For each DHL product that you would like to use, please enter your participation number here. The participation number consists of the last two characters of the respective accounting number, which you will find in your DHL contract data (for example, 01).
    
    ![Shipping Product Defaults](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-shipping-label-products_new.png)
12. **Domestic Default Service**: Select your default DHL Paket shipping service for domestic shipments that you want to offer to your customers (you can always change this within each individual order afterwards).
13. **International Default Service**: Select your default DHL Paket shipping service for cross-border shipments that you want to offer to your customers (you can always change this within each individual order afterwards).

    ![Label Creation Crossborder](https://raw.githubusercontent.com/shadimanna/dhl-logistic-services-for-woocommerce/4faaf90a491305536ab76c7d81c0253675f8ffcb/wiki/cross%20border.JPG)
14. **Send Customer Email**:
    * "Do not send" - Do not send the customer email to DHL.
    * "Customer Confirmation" - Displays a confirmation on the Checkout Page.
    * "Confirmed via terms & condition" - assumes confirmation via the website terms & conditions and does not ask the customer to explicitly confirm.
15. **Send Customer Phone**:
    * "Do not send" - Do not send the customer phone number to DHL.
    * "Customer Confirmation" - Displays a confirmation on the Checkout Page.
    * "Confirmed via terms & condition" - assumes confirmation via the website terms & conditions and does not ask the customer to explicitly confirm.
    
    ![Fields default](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-label-field-defaults_new.png)

16. **Visual Age Check default**: Set the default value for the "Visual Age Check" option when creating a DHL label.
17. **Additional Insurance default**: Check to enable "Additional Insurance" by default when creating a DHL label.
18. **No Neighbor Delivery default**: Check to enable "No Neighbor Delivery" by default when creating a DHL label.
19. **Premium default**: Check to enable "Premium" by default when creating a DHL label.
20. **Bulky Goods default**: Check to enable "Bulky Goods" by default when creating a DHL label.
21. **Ident Check default**: Check to enable "Ident Check" by default when creating a DHL label.
22. **Ident Check Age default**: Set the default value for the "Ident Check Age" option when creating a DHL label. This should be used in conjunction with the previous field.
23. **Print Only If Codeable default**: Check to enable "Print Only If Codeable" by default when creating a DHL label.
24. **Parcel Outlet Routing default**: Check to enable "Parcel Outlet Routing" by default when creating a DHL label.

    ![WooCommerce Features](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-wc-features_new.png)

25. **Additional Weight Type**:
    * "Absolute" - Add an additional absolute weight amount to the order weight for each DHL label.
    * "Percentage" - Add a percentage amount to the total product weight for each DHL label.
26. **Additional Weight (kg or %)**: Set extra weight either an absolute amount or percentage (e.g. 10 for 10%).
27. **Label Format**: Select one of the formats to generate the shipping label in. Note that the last option "100 x 70 mm" only works with Warenpost.
28. **Logo**:  Check if you would like to add a logo to your label. The logo must be set within your DHL Business Portal.
29. **Tracking Note**:  A note with the shipment tracking link is added once a label is created, which also sends an email to the customer. Check this setting to **avoid** sending the email to the customer.
30. **Tracking Text**: Set the custom text when adding the tracking text to the order notes. {tracking-link} is where the tracking number and link will be set. In addition, the tracking text can be added to any email by using this placeholder `{pr_dhl_tracking_note}` within the email.
31. **Tracking Email**: Please, tick here to add tracking text when completed email is sent.
32. **Tracking URL Language**: Select language of the tracking link page.
33. **Create Label on Status**: This field allows the automated creation of the label on a specified status from the list.
34. **Order Status**: If the checked the status of the order will be changed to "Completed" after a label has been created.

    ![Preferred Services](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-preferred-day_new.png)

35. **Delivery Day**: Enable customers to select a preferred day for delivery.
36. **Delivery Day Price**: The associated price for using the "Preferred Day" service.
37. **Cut Off Time**: The cut-off time is the latest possible order time up to which the minimum preferred day (day of order + 2 working days) can be guaranteed. As soon as the time is exceeded, the earliest preferred day displayed in the frontend will be shifted to one day later (day of order + 3 working days).
38. **Exclusion of transfer days**: Excluded days of the week whereby a package cannot be transferred to DHL.

    ![Preferred Location](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-preferred-location_new.png)

39. **Preferred Location**: Enabling this will display a front-end option for the user to select their preferred location.
40. **Preferred Neighbour**: Enabling this will display a front-end option for the user to select their preferred neighbour.
41. **Shipping Methods**: Select the Shipping Methods which display the enabled DHL Paket preferred services and Location Finder.
42. **Exclude Payment Gateways**: Select the Payment Gateways to _hide_ the enabled DHL Paket preferred services and Location Finder.
43. **COD Payment Gateways**: Select the Payment Gateways to use with DHL COD services. You can press "ctrl" to select multiple options or click on a selected option to deselect it.

    ![Location Finder](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-location-finder_new.png)

44. **Packstation**: Enabling this will display Packstation locations on Google Maps when searching for drop off locations on the front-end.
45. **Parcelshop**: Enabling this will display Parcelshop locations on Google Maps when searching for drop off locations on the front-end.
46. **Post Office**: Enabling this will display Post Office locations on Google Maps when searching for drop off locations on the front-end.
47. **Google Maps**: Enabling this will display Google Maps on the front-end. If Google Maps is _not_ enabled, the user can still select the drop off location type and enter in the address manually.
48. **Limit Results**: Limit the displayed drop off results, from 1 to at most 50.
49. **API Key**: The Google Maps API Key is necessary to display the DHL Locations on a google map.

    ![Shipper Address](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-shipper-address_new.png)

50. **Shipper Address**: Enter the full shipper address, email and phone number details.

    ![Return Address](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-return-address_new.png)

51. **Create Return Label default**: Enable return address be default when creating a DHL label.
52. **Return Address**: Enter the full return address, email and phone number details.

    ![Bank details](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dhl-bank-details_new.png)

53. **Bank Details**: Enter your bank details needed for services that use COD. In order to use COD with DHL, you must use the default **WooCommerce COD payment method**.
    
    ![Business Hours](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/business_hours_new.png)

54. **Business Hours (for DHL Pickup Request)**: Set up the Business hours for DHL PickUp Request that suits your business.

# Customer Facing
These services are optional.  They add new fields on the Checkout page to allow customers to select the specified services mentioned in the Settings section.

## Preferred Services
![Frontend Preferred Services](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/preferred-services.png)
1. **Preferred day: Delivery at your preferred day**: Allows the end customer to select their delivery day. There is typically a fee to use this service which is added to the order total.
2. **Preferred location or neighbor**: Allows the end customer to select a specific location to deliver the package or alternatively a neighbor's address.

## Location Finder
![Location Finder Address](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/location-finder-address.png)
1. **Search Packstation**: This button is added if any drop off locations are enabled. If clicked it opens the Google Map screen.
2. **Address Type**: This field is added if any drop off locations are enabled.
    * **Regular Address**: Default shipping address fields are set.
    * **DHL Packstation**: The default shipping address fields are set and the "Post Number" field is added as _mandatory_.
    * **DHL Branch**: The default shipping address fields are set and the "Post Number" field is added as _optional_.
      ![Google Maps](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/dropoff-google-maps.png)
3. If the "Search Packstation" button is clicked this screen is opened.
4. The address fields are populated from the "Billing Address".
5. The Packstation and Branches can be filtered on the Google Maps display.
6. Clicking on a drop off point allows you to review its details and click "Select" to pre-fill its address in the "Shipping Address".

# Label Creation
1. Go to the DHL Meta Box in the edit order page for a given order.
2. ![DHL Products](https://raw.githubusercontent.com/shadimanna/dhl-logistic-services-for-woocommerce/master/wiki/1.jpeg)
3. **Service selected**: Select a DHL service from the list. The list will display domestic or international services, depending on the shipping country destination.
4. **Weight**: The weight will be pre-calculated if the ordered products have a weight set.  This can be modified before creating an order.
5. **Send multiple packages:**: Check this option if multiple packages are required for an order and select the number of packages. Enter the weight and package dimension for each package.
   ![Preferred Day](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/3.jpeg)
6. **Preferred Day**: The preferred delivery day will be pre-filled based on the customer's selection on the frontend.
7. **Preferred Location**: The preferred location will be pre-filled based on the customer's selection on the frontend.
   ![Label Services](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/2.jpeg)
8. **Visual Age Check**: Add visual check service and minimum required age to verify.
9. **No Neighbour Delivery**: Check to use this service.
10. **Named Person Only**: Check to use this service.
11. **Additional Insurance**: Check to use this service.
12. **Premium**: Check to use this service.
13. **Bulky Goods**: Check to use this service.
14. **Ident-Check**: Check to use this service. Add date of birth and minimum age to verify.
15. **Print Only If Codeable**: Check to use this service.
16. **Parcel Outlet Routing**: Check to use this service. Add merchant email, will be pre-filled from admin email.
![Cross Border](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/rsz_full_label_creation_box__1.jpg)

17. **Cross Border:**: Provide the information requested here when you're shipping outside Germany.
    ![Tracking note](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/tracking-note.png)

18. **tracking note:**:This tracking note will be added under the "Order notes" Meta Box. It will include a tracking link and the return label number if a return label was created. This note will also be sent to the _customer_ if it is **not** private, based on the settings.

# Bulk Label Creation
1. ![Bulk Label Creation](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/label-creation-bulk.png)
2. To create DHL labels in bulk, go to "Bulk actions" and select "DHL Create Labels" on the Orders page.
3. Select the orders that require labels to be created and click "Apply". The _default field settings_ will be used for each order, if no order specific setting have been set.
4. **DHL Label Created**: Once a label is created for an order a check will appear within this column.
5. **DHL Tracking Number**: Once a label is created for an order the tracking link will appear within this column.

# Request Pickup
1. ![Pickup request](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/pickup-request.png)
2. Select the orders that require a pickup then select "DHL Request Pickup" under the "Bulk actions" on the Order page.
3. ![Pickup Modal](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/pickup-modal.png)
4. On the Pickup modal select whether to "Pickup ASAP" or on a "Pickup Date" a week into the future.
5. Click "Submit" to make the request.
6. ![Pickup Note](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/blob/master/wiki/pickup-note.png)
7. A note will be added to the "Order notes" per order, with the returned date from DHL for the pickup.
8. To cancel a pickup call DHL directly.

# Product Settings

To control product settings that are specific to cross-border shipments, go to Products > Edit > Shipping Tab. Here, you can set the following options:
![product settings](https://raw.githubusercontent.com/shadimanna/dhl-logistic-services-for-woocommerce/master/wiki/country-manufacture.png)

1)Country of Manufacture (DHL)

Select the country of manufacture for each product. This is important for DHL to determine the country of origin of the product for customs purposes.


2)Harmonized Tariff Schedule (DHL)

Harmonized Tariff Schedule (HTS) is a number assigned to every possible commodity that can be imported or exported from any country. Including the HTS for each product will ensure that it is properly classified and that the correct duties and taxes are applied during the customs clearance process.


3)Cannot Transfer On Day Of Order (DHL)

Some products cannot be transferred to DHL on the same day of the order. This setting disables preferred services on the checkout page if the product is included in the order. Checking this option ensures that the product is not shipped prematurely. Please note that this option is only available for products that are shipped via DHL.