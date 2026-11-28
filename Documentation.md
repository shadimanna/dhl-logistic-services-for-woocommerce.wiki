This plugin allows **DHL labels** to be created and downloaded for the orders placed in your WooCommerce store. It also adds optional DHL delivery services to the checkout, and lets you buy **Deutsche Post Internetmarke** postage for letters directly from an order.

**To be clear, this plugin does NOT display any DHL shipping methods or shipping rates on the frontend for the end customer.** You can use any shipping method you prefer on the frontend and still create a DHL label on the backend for that order.

_This documentation describes version 4.1 of the plugin. Screenshots were taken with WordPress 7.1 and WooCommerce 11._

**Contents**

* [Tutorial videos](#tutorial-videos)
* [Requirements](#requirements)
* [Installation](#installation)
* [Setup Wizard](#setup-wizard)
* [Settings](#settings)
* [Customer Facing (Checkout)](#customer-facing-checkout)
* [Label Creation](#label-creation)
* [Bulk Label Creation](#bulk-label-creation)
* [Request Pickup](#request-pickup)
* [Deutsche Post Internetmarke](#deutsche-post-internetmarke)
* [Product Settings](#product-settings)

# Tutorial videos
Five short videos show the plugin in use. They are in German, with subtitles.

| # | Video | Covers |
|---|---|---|
| 01 | [<img src="https://img.youtube.com/vi/JChnCENWUlw/mqdefault.jpg" width="240" alt="First-time setup">][video-01]<br>[First-time setup][video-01] | Installation and the setup wizard |
| 02 | [<img src="https://img.youtube.com/vi/hEbuYmN7ohg/mqdefault.jpg" width="240" alt="Settings">][video-02]<br>[Settings][video-02] | The DHL Paket settings |
| 03 | [<img src="https://img.youtube.com/vi/QwMpDJMxR7U/mqdefault.jpg" width="240" alt="Creating a label">][video-03]<br>[Creating a label][video-03] | Creating and downloading a label from an order |
| 04 | [<img src="https://img.youtube.com/vi/nbeKuhGNH0g/mqdefault.jpg" width="240" alt="Checkout options">][video-04]<br>[Checkout options][video-04] | Delivery day, drop-off location and the location finder |
| 05 | [<img src="https://img.youtube.com/vi/LmE3GvKS07A/mqdefault.jpg" width="240" alt="Bulk labels">][video-05]<br>[Bulk labels][video-05] | Creating labels for several orders at once |

# Requirements
* DHL Paket is available for stores whose base location is Germany.
* A DHL business customer account (username, password and EKP number) from the [DHL business customer portal](https://geschaeftskunden.dhl.de/).
* A current version of WordPress and WooCommerce. Both the classic checkout and the Cart/Checkout Blocks are supported, as is High-Performance Order Storage (HPOS).

Since version 4.0 the plugin connects to DHL through the REST API only. The old SOAP connection, the "Used API" setting and the separate developer portal login are gone. If your store used SOAP before, the plugin shows a one-time notice asking you to confirm your credentials under the settings described below.

# Installation
▶ Video: [First-time setup][video-01]

1. Go to: WordPress Admin > Plugins > Add New Plugin and search for "DHL Shipping Germany for WooCommerce", or download the .zip file from the WordPress repository https://wordpress.org/plugins/dhl-for-woocommerce/ and use Upload Plugin.
2. Click Install Now and then Activate.

# Setup Wizard
▶ Video: [First-time setup][video-01]

The wizard guides you through the minimum required fields. Go to WooCommerce > Settings > Shipping > DHL Paket: as long as the plugin has not been set up, the wizard opens on that page by itself. The notice at the top of the page also offers a **Run wizard** button.

1. **Quick Set Up**: Click "Begin Setup".
   ![Setup Wizard Start](images/v4-wizard-start.png)
2. **Account Number (EKP)**: Your DHL account number (10 digits - numerical), also called "EKP". This will be provided by your local DHL sales organization.
   ![Setup Wizard EKP](images/v4-wizard-ekp.png)
3. **API Settings**: Enter the **Username** and **Password** of your [DHL business customer portal](https://geschaeftskunden.dhl.de/) account. Use your actual username (lower case), not your email address.
   ![Setup Wizard API Settings](images/v4-wizard-api.png)
4. **Participation Number**: The participation number consists of the last two characters of the respective accounting number, which you will find in your DHL contract data (for example, 01).
   ![Setup Wizard Participation Number](images/v4-wizard-participation.png)
5. **Shipper Address**: Enter the full shipper address, phone number and email. This address is also used for pickup requests.
   ![Setup Wizard Shipper Address](images/v4-wizard-shipper.png)
6. **All set**: Click "Finish Setup". All additional settings are under WooCommerce > Settings > Shipping > DHL Paket.
   ![Setup Wizard All Set](images/v4-wizard-all-set.png)

# Settings
▶ Video: [Settings][video-02]

To configure the plugin to your needs go to: WooCommerce > Settings > Shipping > DHL Paket. The settings are grouped into the tabs on the left; each tab is described below. Click "Save changes" after editing.

## Account and API Settings
![Account and API Settings](images/v4-settings-account.png)

* **Username**: Your username for the [DHL business customer portal](https://geschaeftskunden.dhl.de/). Do not use your email but rather your actual username, in lower case.
* **Password**: Your password for the DHL business customer portal. DHL requires a new password every 3 months (standard user) or 12 months (system user); the plugin warns you before it expires.
* **Get Account Settings**: After saving the username and password, use this button to read your EKP, participation numbers and password expiration from your DHL business account. If it succeeds, your credentials are working.
* **Account Number (EKP)**: Your DHL account number (10 digits - numerical), also called "EKP". This will be provided by your local DHL sales organization. See [How to retrieve your EKP number](https://dhl.support.netresearch.de/support/solutions/articles/12000024659-how-are-the-customer-number-ekp-and-participation-numbers-teilnahmenummer-configured).
* **Sandbox Mode**: Tick to test the plugin against the DHL sandbox instead of your production account. The plugin then uses DHL's test account, so the account fields above become read-only. Labels created in sandbox mode cannot be used for shipping.
* **Debug Log**: Tick to keep a log of the communication with the DHL server. The link next to the option opens the log. Use this in case of technical issues.

## Internetmarke account and API
Only needed if you want to buy Deutsche Post stamps for letters, see [Deutsche Post Internetmarke](#deutsche-post-internetmarke).

![Internetmarke Settings](images/v4-settings-internetmarke.png)

* **Username**: Your Portokasse account username.
* **Portokasse password**: Your Portokasse account password.
* **Portokasse ID (optional)**: Used to cross-check the account after login.
* **Test account connection**: Saves the Internetmarke credentials and tests the connection to Deutsche Post in one step. If you see authentication errors, confirm in your Portokasse account under My data → Business applications that the business application has been activated.

## DHL Products and Participation Number
![DHL Products and Participation Number](images/v4-settings-participation.png)

For each DHL product that you would like to use, enter your participation number. The participation number consists of the last two characters of the respective accounting number, which you will find in your DHL contract data (for example, 01). The **Get Account Settings** button fills these in for you.

The supported products are:

* Domestic: DHL Paket, DHL Paket PRIO, DHL Kleinpaket (the successor of Warenpost National).
* International: DHL Paket International, DHL Europaket (B2B), DHL Paket Connect, DHL Warenpost International.
* **DHL Retoure**: the participation number used for return labels.

## Shipping Label Settings
![Shipping Label Settings](images/v4-settings-label-1.png)

* **Domestic Default Service**: The DHL product preselected for shipments within Germany. You can always change it within each individual order.
* **International Default Service**: The DHL product preselected for cross-border shipments. You can always change it within each individual order.
* **Send Customer Email** / **Send Customer Phone**: Whether the customer's email address and phone number are sent to DHL.
    * "Do not send" - never send it.
    * "Customer Confirmation" - displays a confirmation checkbox on the checkout page.
    * "Confirmed via terms & condition" - assumes confirmation via the website terms & conditions and does not ask the customer to explicitly confirm.

### Service defaults
![Service defaults](images/v4-settings-label-2.png)

These options set what is preselected in the DHL box of each order. Every one of them can still be changed per order before the label is created.

* **Visual Age Check default**: Minimum age (none, 16 or 18).
* **Additional Insurance default**
* **No Neighbor Delivery default**
* **Named Person Only default**
* **Premium default**
* **Bulky Goods default**
* **Ident Check default** and **Ident Check Age default**
* **Signed for by recipient default**
* **Endorsement type**: What happens to an undeliverable international parcel: "Sending back to sender" or "Abandonment of parcel".
* **Print Only If Codeable default**: Only create the label if DHL can validate the delivery address.
* **Parcel Outlet Routing default**: Undeliverable parcels are routed to a parcel outlet instead of being returned immediately.
* **GoGreen Plus default**: Books the GoGreen Plus service, for the shipment and its return label.

### Paperless Customs (Switzerland)
![Paperless Customs Settings](images/v4-settings-paperless.png)

For DHL Paket International shipments to Switzerland the commercial invoice can be uploaded to DHL digitally instead of being attached to the parcel.

* **Paperless Customs default**: Default state of the per-order Paperless Customs checkbox.
* **Paperless Customs signature image**: Signature image placed on the generated commercial invoice. Required for Paperless Customs.
* **Paperless Customs company logo (optional)**
* **Paperless Customs EORI number (optional)** and **Paperless Customs VAT number (optional)**: Printed on the generated commercial invoice when filled.

### Label, weight and tracking
![Label and Tracking Settings](images/v4-settings-label-3.png)

* **Additional Weight Type**:
    * "Absolute" - add a fixed weight to the order weight for each DHL label.
    * "Percentage" - add a percentage of the total product weight for each DHL label.
* **Additional Weight**: The extra weight, either an absolute amount or a percentage (e.g. 10 for 10%).
* **Package Description**: What is used to prefill the customs package description for cross-border packages.
* **Label Format**: The format of the shipping label. Note that the last option "100 x 70 mm" only works with DHL Kleinpaket.
* **Separate Return Label**: Save the return label as its own PDF instead of combining it with the shipping label, so it can be downloaded on its own from the order.
* **Email Return Label**: Attach the separate return label PDF to a customer email. Requires "Separate Return Label".
* **Attach Return Label To Email**: Shown when "Email Return Label" is ticked. Which customer email carries the return label: the order note sent when the label is created (recommended), or the Completed order, Processing order or Order details / invoice email. The label must already exist when the email is sent.
* **Logo**: Tick if you would like to add a logo to your label. The logo must be set within your DHL business customer portal.
* **Shipper Reference**: Shown when "Logo" is ticked. The shipper reference of the logo in your DHL business customer portal.
* **Tracking Note**: A note with the shipment tracking link is added to the order once a label is created, and it is emailed to the customer. Tick "Make Private" to **avoid** sending this email to the customer.
* **Tracking Text**: The text used for the tracking note. `{tracking-link}` is replaced by the tracking number and link. The tracking text can also be added to any email by using the placeholder `{pr_dhl_tracking_note}`.
* **Tracking Email**: Tick to add the tracking text to the "Completed order" email.
* **Tracking URL Language**: The language of the tracking page the link opens.
* **Create Label on Status**: Automatically create the label when an order reaches the selected status.
* **Order Status**: If ticked, the order status changes to "Completed" after a label has been created.

The plugin is also compatible with the "Shipment Tracking for WooCommerce" plugin.

## Preferred Service
![Preferred Service Settings](images/v4-settings-preferred.png)

These options control which DHL delivery services the customer can choose on the checkout page.

* **Closest Drop Point**: Lets the customer choose between delivery to the home address and delivery to the closest drop point (CDP). Offered for the destination countries where DHL provides it, such as France and Italy.
* **Delivery Day**: Enable customers to select a preferred day for delivery.
* **Delivery Day Price**: The price charged for the delivery day service, VAT included. It is added to the order total as a fee.
* **Cut Off Time**: The latest order time up to which the earliest delivery day (day of order + 2 working days) can be guaranteed. After this time the earliest day shown in the checkout shifts one day later.
* **Exclusion of transfer days**: The days of the week on which you do not hand parcels over to DHL.
* **Preferred Location**: Lets the customer name a drop-off location (for example "garage").
* **Preferred Neighbour**: Lets the customer name a neighbour who may accept the parcel.
* **Shipping Methods**: The shipping methods for which the DHL services and the location finder are displayed.
* **Exclude Payment Gateways**: The payment gateways for which the DHL services and the location finder are _hidden_.
* **COD Payment Gateways**: The payment gateways that are treated as cash on delivery for the DHL COD service.

## Location Finder
![Location Finder Settings](images/v4-settings-location-finder.png)

* **Packstation**, **Parcelshop**, **Post Office**: The types of DHL locations the customer can search for and ship to.
* **Map**: Show a map in the location finder. If the map is _not_ enabled, the customer can still search and pick a location from a dropdown list, or enter the address manually.
* **Map type**: "Google Maps" or "Open Street Map". OpenStreetMap needs no API key.
* **Limit Results**: Limit the displayed locations, from 1 to at most 50.
* **API Key**: The Google Maps API key. Only needed when the map type is Google Maps.

## Shipper Address / Pickup Request Address
![Shipper Address](images/v4-settings-shipper.png)

Enter the full shipper address, phone number and email. It is printed on the label and used for pickup requests.

## Return Address
![Return Address](images/v4-settings-return.png)

* **Create Return Label default**: Create a return label together with each shipping label by default.
* **Return Address**: The full address, phone number and email that returns are sent to.

## Bank Details
![Bank Details](images/v4-settings-bank.png)

Enter the bank details needed for cash on delivery (COD): **Account Owner**, **Bank Name**, **IBAN** and **BIC**. COD labels can only be created for orders in Euro and with the bank details filled in.

* **Payment Reference** / **Payment Reference 2**: Use `{order_id}` to send the order ID as the bank reference and `{email}` to send the customer email. Limited to 35 characters each.

## Business Hours (for DHL Pickup Request)
![Business Hours](images/v4-settings-business-hours.png)

Set the business hours (and optional additional business hours) during which DHL can pick up parcels at the shipper address.

# Customer Facing (Checkout)
▶ Video: [Checkout options][video-04]

These services are optional. They add fields to the checkout page so that customers can select the services enabled in the Settings section. They work in the classic checkout and in the Checkout Block, and are shown for physical orders shipped to Germany.

## Preferred Services
![Checkout Preferred Services](images/v4-checkout-preferred-services.png)

1. **Delivery day**: The customer can select the day of delivery. If you set a price, the surcharge is shown and added to the order total.
2. **Drop-off location or neighbor**: The customer can name a location where the parcel may be left, or a neighbour who may accept it. This option is hidden when the parcel goes to a Packstation or DHL branch.

## Location Finder
![Checkout Location Finder](images/v4-checkout-location-finder.png)

1. **Address Type**: Added above the shipping address if any location type is enabled.
    * **Regular Address**: The normal shipping address.
    * **DHL Packstation**: The customer's DHL "Post Number" is _mandatory_.
    * **DHL Branch**: The "Post Number" is optional if an email address is provided.
2. **Search Packstation / Branch**: Opens the location finder.
3. **Select a drop off point**: Lists the locations near the entered address, so the customer can pick one without opening the map.

![Location Finder Map](images/v4-checkout-location-map.png)

4. The search is prefilled from the customer's address, and the results can be filtered by location type (Packstation, Branch).
5. Clicking a location shows its details; "Select" fills its address into the shipping address.

## Closest Drop Point
![Checkout Closest Drop Point](images/v4-checkout-cdp.png)

For supported destination countries the customer chooses between "Home delivery" and "Closest Drop Point", which delivers to a parcel shop or parcel locker close to the home address.

# Label Creation
▶ Video: [Creating a label][video-03]

Open an order (WooCommerce > Orders) and go to the yellow **DHL** box (DHL Label & Tracking) in the sidebar.

![DHL Label Box](images/v4-order-label-box.png)

1. **Service selected**: Select a DHL product from the list. The list shows domestic or international products, depending on the destination country.
2. **Weight**: Pre-calculated if the ordered products have a weight set. It can be changed before creating the label.
3. **Multiple Packages**: Tick "Send multiple packages" if the order ships in more than one parcel, choose the total number of packages and enter the weight and dimensions of each.
4. **COD**: For orders paid with a COD payment gateway the COD amount is shown and sent to DHL.
5. **Return Address**: Tick "Create return label" to create a return label with the shipping label. The address is prefilled from the settings.

![Delivery Options and Additional Services](images/v4-order-services.png)

6. **Delivery Options**: Delivery Day, Preferred Location and Preferred Neighbor are prefilled with the customer's choices from the checkout.
7. **Additional Services**: Tick the services to book for this shipment. They are prefilled from your default settings.
    * **Visual Age Check**
    * **No Neighbour Delivery**
    * **Named Person Only**
    * **Signed for by recipient**
    * **Ident-Check**: Enter the first name, last name, date of birth and minimum age to verify.
    * **Print Only If Codeable**
    * **Parcel Outlet Routing**: With the email address to notify, prefilled from the order.
    * **GoGreen Plus**
    * **Additional Insurance**, **Premium**, **Bulky Goods**
    * **Email Notification** and **Closest drop-point delivery**: shown only when available for the selected product and destination.

![Crossborder](images/v4-order-crossborder.png)

8. **Crossborder**: Shown for international shipments, for example to Switzerland or the United States.
    * **Duties**: Who pays duties and taxes (Incoterms).
    * **Invoice Number**
    * **Movement Reference Number (MRN)**: The MRN of your export declaration, where one is required.
    * **Postal Delivered Duty Paid (PDDP)**: A DHL service for shipments to the United States and Puerto Rico. Every product needs an HS code; for the United States it must be the full 10 digits.
    * **Paperless Customs**: For DHL Paket International to Switzerland. Uploads the commercial invoice digitally instead of attaching it to the parcel. Cannot be combined with PDDP.
    * **Endorsement** (under Additional Services): "Sending back to sender" or "Abandonment of parcel".
9. Click **Generate Label**. Afterwards the box offers **Download Label**, a separate **return label** download if "Separate Return Label" is enabled, and **Delete Label**.

![Label Created](images/v4-order-label-created.png)

10. If DHL returns a warning together with the label, for example about a service that is a standing order on your account, it is shown in the DHL box.
11. **Tracking note**: A note with the tracking link (and the return label number, if one was created) is added under "Order notes". It is also emailed to the _customer_ unless the Tracking Note setting is "Make Private".

![Tracking Note](images/v4-order-tracking-note.png)

# Bulk Label Creation
▶ Video: [Bulk labels][video-05]

![Bulk Label Creation](images/v4-bulk-create.png)

1. On the Orders page select the orders that need labels.
2. Under "Bulk actions" select "DHL Create Labels" and click "Apply". The _default settings_ are used for each order, unless order specific settings have been saved. All selected orders are sent to DHL in a single request.
3. A notice confirms each created label, and "Bulk DHL labels file created - download file" links to one PDF with all of them.

![Bulk Labels Created](images/v4-bulk-result.png)

4. **DHL Label Created**: Once a label exists for an order, a check appears in this column.
5. **DHL Tracking Number**: Once a label exists for an order, the tracking link appears in this column.
6. "DHL Delete Labels" removes the labels of the selected orders.

# Request Pickup
1. On the Orders page select the orders that need a pickup, then select "DHL Request Pickup" under "Bulk actions". The pickup window opens.

![Pickup Request](images/v4-pickup-modal.png)

2. Choose whether to "Pickup ASAP" or on a "Pickup Date". The shipper address and business hours from the settings are used for the pickup.
3. Click "Submit" to make the request.
4. A note is added to the "Order notes" of each order with the pickup date confirmed by DHL.
5. To cancel a pickup, contact DHL directly.

# Deutsche Post Internetmarke
Since version 4.0 you can buy and print Deutsche Post postage stamps (Internetmarke) for letters and small goods directly from an order. You need a [Portokasse](https://portokasse.deutschepost.de/) account with enough balance; each stamp is paid from it.

1. Enter your Portokasse credentials under [Internetmarke account and API](#internetmarke-account-and-api) and click "Test account connection". The **INTERNETMARKE Label** box appears on orders once the credentials are saved.

![Internetmarke Box](images/v4-internetmarke-box.png)

2. **Product selected**: Choose a domestic or international Deutsche Post product.
3. **Additional services**: Tick the extra services offered for the selected product (for example registered mail).
4. Click **Generate label**. The stamp is bought from your Portokasse balance.
5. Use **Download label** to save the PDF, or **Delete label** to remove it from the order.
6. If a stamp was bought but its document could not be saved, the box shows **Retrieve document**. Retrieving it does not charge you again.

# Product Settings
To control the product settings used for cross-border shipments, go to Products > Edit > Product data > Shipping tab.

![Product Settings](images/v4-product-settings.png)

1. **Country of Manufacture (DHL)**: The country of origin of the product, used by customs.
2. **Harmonized Tariff Schedule (DHL)**: The HS code of the product. Including it ensures that the product is classified properly and that the correct duties and taxes are applied during customs clearance. Shipments to the United States need the full 10-digit code.
3. **Cannot Transfer On Day Of Order (DHL)**: For products that cannot be handed to DHL on the day of the order. Ticking this disables the preferred services on the checkout page when the product is in the cart.

# Need help?
See the [FAQ](https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/wiki/FAQ) or open a topic in the [support forum](https://wordpress.org/support/plugin/dhl-for-woocommerce/).

<!-- Tutorial video links. Every video link on this page points here; the thumbnails in the table use the same video IDs. -->
[video-01]: https://www.youtube.com/watch?v=JChnCENWUlw
[video-02]: https://www.youtube.com/watch?v=hEbuYmN7ohg
[video-03]: https://www.youtube.com/watch?v=QwMpDJMxR7U
[video-04]: https://www.youtube.com/watch?v=nbeKuhGNH0g
[video-05]: https://www.youtube.com/watch?v=LmE3GvKS07A
