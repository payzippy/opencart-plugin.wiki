This guide will walk you through the installation and setup of the Payment Module for OpenCart.

__This PHP plugin requires the cURL extension to be installed. Please be sure cURL is configured in your PHP installation before proceeding.__

This Payment Module supports the following versions:
- Stable Releases
- OpenCart 1.5.4
- OpenCart 1.5.5
- OpenCart 1.5.6


**Unzip Payment Module**

Unzip the plugin archive to the OpenCart root directory. This is the root directory of your store, and will contain sub folders such as "admin", "catalog" and “Vqmod”.
If you have not installed `vQmod` then please install `vQmod` first. `vQmod` is installed so that no files are replaced.


Installing vQmod is one time effort; once the vQmod is installed on your server you can install any number of vQmod based extensions

 - Download vQmod
Download vQmod http://code.google.com/p/vQmod/downloads/list
Preferably download latest version available for opencart (not the stand alone version)
Unzip it
Upload vQmod to root directory of your hosting account through FTP

 - Install vQmod
After upload run the installation by running install file through : http://www.yoursite.com/vQmod/install

 - You will see vQmod INSTALLED message

The ZIP file retains the correct directory structure if unzipped to the store's root directory.

### Installation and Configuration Steps :

1. Opencart  admin dashboard >> Extensions  >> Payments
2. Click on Install  to PayZippy Payment Gateway.
3. Click on Edit to Configure PayZippy Payment Gateway.
4. Here You need to configure you settings given by PayZippy with Payment methods you need to show in your payment gateway.

**Brief Description of Fields**

**Merchant Id** : This will be recieved by you when you sign up for Merchant account at PayZippy.

**Merchant Key Id** : This will be recieved by you when you sign up for Merchant account at PayZippy.

**Secret Key** : This will be recieved by you when you sign up for Merchant account at PayZippy.

**Payment Method** : Only the selected methods will be displyed on front (Checkout Page).

**Netbank Name** : Banks you want to allow for Net Banking method. (Checkout Page.

**EMI Tenures**:  Banks you want to allow for EMI method.

**User Defined Fields** : You can fill any value according to your needs.

**Total** : Define the total amount the order must have to show PayZippy payment method  becomes active in front..(Checkout page)

**New Order Status** : Default status of order when order is placed by PayZippy
payment method.

**Transaction Failed** : Status of orders which get failed by PayZippy

**Status** : To enable and disable payment gateway.

**Sort Order** : This will sort the position of PayZippy payment method on checkout.

### Test
1. Log out of the admin area.
2. Purchase a product from your storefront, and proceed to checkout.
3. Complete the purchase, and verify you are sent to the checkout success screen.

### Verify
1. Log back into the admin area.
2. In the Customers drop-down menu, click on Orders.
3. Your order should be the only listing, click edit to view the details.
4. Verify the transaction details were logged in theComments section of the order screen.
5. (Optional) If the Transaction Type was left at Pre Authorization, you will need the transaction id to settle the sale from within the Payment Gateway Back Office.


Thanks
