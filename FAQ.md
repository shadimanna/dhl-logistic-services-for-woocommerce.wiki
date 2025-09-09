### 01. How can I check what causes the DHL plugin to not work properly? 
You can follow these steps to check if it happens because of a plugin or a theme conflict
- Temporarily switch to a default theme, such as Twenty Twenty
- Temporarily deactivate all your plugins except for WooCommerce and our plugin
- Attempt another test

### 02. Can DHL plugin support team help me troubleshoot my site?
We would need access to your WP Admin and FTP to review this issue, please contact us at "dhlsupport [at] progressusmarketing.com”.

### 03. How to configure the DHL plugin in order to make it works properly?
Please follow the steps in this guide https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/wiki/Documentation

### 04. How to find my EKP ?
Your DHL account number (10 digits - numerical), also called "EKP“. This will be provided by your local DHL sales organization.
To obtain your EKP number, please refer to the guide provided here: [How to Retrieve Your EKP Number](https://dhl.support.netresearch.de/support/solutions/articles/12000024659-how-are-the-customer-number-ekp-and-participation-numbers-teilnahmenummer-configured) for step-by-step instructions.

### 05. I am getting an error that says "Could not create label - login failed”
Can you make sure to use the Business Customer Portal <strong>username</strong> and <strong>not</strong> the email and try again.
Can you confirm that you can login to the Business Customer Portal https://geschaeftskunden.dhl.de/frame/.  If not then that is likely the issue.

### 06. It says "The DHL plugin is not supported in your store’s “Base Location”"
eCS Asia is no longer supported in this plugin, please go here to download and use it https://github.com/shadimanna/dhl-for-woocommerece-ecs.
Let us know if you have any issues with this.

### 07. Does this plugin support for US and Canada regions?
Unfortunately, there are no plans to support US and Canada at the moment.

### 08. I am trying to configure DHL-Paket, but there’s no DHL in shipping methods. Also, I can’t see any warnings etc in the plugin panel.
There is NO live shipping rates/methods with this plugin…it is to create labels only.

### 09. I need quick help on some technical stuff, how can I get direct support?
In case you’re using the plugin from the Netherlands, Belgium or Luxembourg, please contact cimparcel@dhl.com to get direct support.

### 10. can I send custom arguments to DHL (like extra order fields etc...)
You can always use the "pr_shipping_dhl_label_args" WordPress filter and modify the arguments sent to DHL, but you will need a developer to do this.  Here are some examples https://gist.github.com/shadimanna

### 11. Lable Not Downloading Please help!
Please try saving the permalinks again and verify if this issue is fixed, under “settings->permalink”.

Also, is the WordPress/WooCommerce installation on the root of the domain or a folder?

If the download still does not work, check that the root URL of the site does not include a “folder” structure i.e. https://toolsforgents.com/de/

### 12. I am Getting "SECURITY_VIOLATION" when calling "Location search Europe"
Contact DHL support to unlock API usage.

### 13. I am getting the following error "SOAP-ERROR: Encoding: object has no 'accountOwner' property"
This issue shows when the bank details in the settings are not entered and COD is being used.

### 14. No DHL in shipping method?
There are NO live shipping rates/methods with this plugin…it is to create labels only.

### 15. What to do if “Others” is marked in the CN22 (at the top) instead of “Sales of goods”?
You can place this snippet of code in your child theme - https://gist.github.com/shadimanna/ee399d365ed58226d9861876dbee88dd .

### 16. What to do if "Error - No file" error occurs when downloading the labels?
If you have faced this issue, please try to go to the Permalink Settings, and for "Common Settings" set the "Post" option and save the settings.

### 17. What to do if I want to have my own customs item description in the CN22 declaration? 
In this case, please use the filter - https://gist.github.com/shadimanna/d6514f02f934adbd6b9c3c46fe64422d .

### 18. How Can I Add a Custom Base Country for DHL Labels ?
Please Add the following code snippet on your theme’s functions.php and replace “DE” with the country code you want.

add_filter('pr_shipping_dhl_base_country', 'my_custom_base_country');
function my_custom_base_country( $base_country ) {

return 'DE';

 }

### 19. How Can I Modify The Price Of Free Products Progamertically
Please Add the following code snippet on your theme’s functions.php and replace “0.01” with the country code you want
```
add_filter('pr_shipping_dhl_label_args', 'modify_item_price', 10, 2);

function modify_item_price($args, $order_id) {


	if( isset( $args['items'] ) ) {


		foreach ($args['items'] as $item_key => $item_value) {


			if( $item_value['item_value'] == 0 ) {


				$args['items'][ $item_key ]['item_value'] = 0.01;


			}


		}


	}


	return $args;

}
```
### 20. How can I modify Item Price to be have 2 decimal points ?
Please Add the following code snippet on your theme’s functions.php

```
add_filter('pr_shipping_dhl_label_args', 'modify_item_price', 10, 2);

function modify_item_price($args, $order_id) {

	if( isset( $args['items'] ) ) {

		foreach ($args['items'] as $item_key => $item_value) {


			if( isset( $item_value['item_value'] ) ) {


				$args['items'][ $item_key ]['item_value'] = round( floatval( $item_value['item_value'] ), 2);


			}

		}

	}

	return $args;

}
```

### 21. How can I add the Product Id Instead of the SKU Value?
Please Add the following code snippet on your theme’s functions.php
```
add_filter('pr_shipping_dhl_label_args', 'modify_item_sku', 10, 2);

function modify_item_sku($args, $order_id) {

	if( isset( $args['items'] ) ) {

		foreach ($args['items'] as $item_key => $item_value) {

			if( isset( $item_value['sku'] ) ) {

				$product_id = wc_get_product_id_by_sku( $item_value['sku'] );

				if( $product_id ) {

					$args['items'][ $item_key ]['sku'] = $product_id;


				}
			}


		}

	}

	return $args;

}
```
### 22. How can I Add Order Number Instead of Order ID on DHL Label?
Please add the following code snippet in your theme’s functions.php
```
add_filter('pr_shipping_dhl_label_args', 'modify_order_id_to_number', 10, 2);


function modify_order_id_to_number($args, $order_id) {

	$order = wc_get_order( $order_id );

	$args['dhl_settings']['dhl_label_ref'] = $order->get_order_number();

	return $args;


}
```

### 23. How to setup flat weight for germany shipping destination?
Please add the following code snippet on your theme’s functions.php and replace the “30” with any value you want
```
add_filter('pr_shipping_dhl_order_weight', 'custom_add_weight', 10, 2);

function custom_add_weight($total_weight, $order_id) {

	$order = wc_get_order( $order_id );

	if ($order) {

		$shipping_address = $order->get_address( 'shipping' );

		if( $shipping_address['country'] == 'DE' ) {


			return 30;

		}

	}



	return $total_weight;


}
```
### 24. How to remove state from address if it doesn’t contain at least 2 chars?
Please add the following code snippet on your theme’s functions.php
```
add_filter('pr_shipping_dhl_label_args', 'maybe_remove_state', 10, 2);

function maybe_remove_state($args, $order_id) {


	if( isset( $args['shipping_address']['state'] ) && ( strlen( $args['shipping_address']['state'] ) < 2 || strlen( $args['shipping_address']['state'] ) > 20 ) ) {


		unset($args['shipping_address']['state']);


	}


	return $args;


}
```
### 25. How to add company name into dhl label
Please add the following code on your themes functions.php
```
add_filter('pr_shipping_dhl_label_args', 'maybe_remove_state', 10, 2);




function maybe_remove_state($args, $order_id) {


	if( isset( $args['shipping_address']['state'] ) && ( strlen( $args['shipping_address']['state'] ) < 2 || strlen( $args['shipping_address']['state'] ) > 20 ) ) {


		unset($args['shipping_address']['state']);


	}


	return $args;


}
```
### 26. How to add company name into dhl label
Please add the following code on your themes functions.php
```
add_filter('pr_shipping_dhl_label_args', 'maybe_add_company', 10, 2);

function maybe_add_company($args, $order_id) {

	if( ! empty( $args['shipping_address']['company'] ) ) {

		if( ! empty( $args['shipping_address']['address_2'] ) ) {

			$args['shipping_address']['address_2'] = $args['shipping_address']['address_1'] . ', ' . $args['shipping_address']['address_2'];

		} else {


			$args['shipping_address']['address_2'] = $args['shipping_address']['address_1'];

		}


		$args['shipping_address']['address_1'] = $args['shipping_address']['company'];

	}

	return $args;

}
```

### 26. How I change Customs item description?
Please add the foollowing code into the theme’s functions.php file and replace “ENTER THE DESCRIPTION YOU WANT"  with anything you want
 ```
add_filter('pr_shipping_dhl_label_args', 'modify_item_sku', 10, 2);

function modify_item_sku($args, $order_id) {

	if( isset( $args['items'] ) ) {

		foreach ($args['items'] as $item_key => $item_value) {

			$item_value['item_description'] = "ENTER THE DESCRIPTION YOU WANT";

		}

	}

	return $args;

}
```
### 27.How to change Label’s export type into “sale of goods”?
Please add the following code into the theme’s functions.php
```
// Override DHL Label Export Type, and return "Sale of goods"

add_filter( 'pr_shipping_dhl_paket_label_shipment_export_type' , 'custom_dhl_export_type', 10, 1 );


function custom_dhl_export_type($type) {


	return 'COMMERCIAL_GOODS';


}
```
### 28. I am getting an error that says "Encoding: object has no 'countryCodeOrigin' property
This happens if the product does not have the "Country of Manufacturing" set correctly, please follow this guide to fix it 
(https://github.com/shadimanna/dhl-logistic-services-for-woocommerce/wiki/Documentation)

### 29. How can I override the REST API reference number prefix?

By default, the plugin will send the reference number (refNo) with an `order_` prefix before the order ID.
You can override this behavior with filters.

Please add the following code into the theme’s functions.php

```
add_filter( 'pr_shipping_dhl_paket_label_ref_no_prefix', function () {
    return '';
}, 10 );
```

```
add_filter( 'pr_shipping_dhl_paket_label_ref_no_prefix', function () {
    return 'order-';
}, 10 );
```

### 30. What is the REST API limitation for reference numbers?

DHL REST requires the refNo to be at least 8 characters long.
If the reference number does not meet this requirement, requests may fail.
Make sure the final refNo string always respects this limitation.

