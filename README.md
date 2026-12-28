# One-Page Checkout v2.7.1

This documentation contains implementation details associated with the *guest-checkout* and *registered-account* features introduced by v2.0.0 of [***One-Page Checkout***](https://github.com/lat9/one_page_checkout) (*OPC*) for Zen Cart and augments the information already present in the plugin's readme. The roots of OPC's *guest-checkout* and *registered-account* processing (*OPC-GC/RA*) are found in the [COWOA](https://www.zen-cart.com/showthread.php?196995-COWOA-%28for-ZC-v1-5-x%29) (by @DivaVocals, @countrycharm and others) and [COWAA](https://www.zen-cart.com/downloads.php?do=file&id=2131) (by @davewest) plugins &hellip; but the implementation is quite different.

**Notes:** 


1. Supports Zen Cart versions **2.0.0** through 2.2.3.
5. Validated on PHP versions 8.0 through 8.5.

## PRO-Webs shipping state patches

Use the patch matching your installed **OPC version**. These patches prevent stale state or province text from overriding the selected zone when OPC builds an order address.

- [OPC-2.5.4-State-Patch.zip](downloads/OPC-2.5.4-State-Patch.zip?raw=1)
- [OPC-2.6.3-State-Patch.zip](downloads/OPC-2.6.3-State-Patch.zip?raw=1)
- [OPC-2.7.0-State-Patch.zip](downloads/OPC-2.7.0-State-Patch.zip?raw=1)
- [OPC-2.7.1-State-Patch.zip](downloads/OPC-2.7.1-State-Patch.zip?raw=1)

Each ZIP contains only `includes/classes/OnePageCheckout.php`. Back up that file first. Extract the matching ZIP in the Zen Cart store root. If your copy is customized, merge the one-line change instead of overwriting it. No database changes are required.

The full installers below already include the shipping state fix. Use the standalone patches only for existing installations that need the fix.

## PRO-Webs downloads by Zen Cart version

Each ZIP includes OPC 2.7.1, both PRO-Webs payment patches and the shipping state fix. Download the ZIP for your exact store version.

| Zen Cart version | Combined ZIP |
| --- | --- |
| 2.0.0 | [PROWEBS-OPC-2.7.1-Zen-Cart-2.0.0.zip](downloads/PROWEBS-OPC-2.7.1-Zen-Cart-2.0.0.zip?raw=1) |
| 2.0.1 | [PROWEBS-OPC-2.7.1-Zen-Cart-2.0.1.zip](downloads/PROWEBS-OPC-2.7.1-Zen-Cart-2.0.1.zip?raw=1) |
| 2.1.0 | [PROWEBS-OPC-2.7.1-Zen-Cart-2.1.0.zip](downloads/PROWEBS-OPC-2.7.1-Zen-Cart-2.1.0.zip?raw=1) |
| 2.2.2 | [PROWEBS-OPC-2.7.1-Zen-Cart-2.2.2.zip](downloads/PROWEBS-OPC-2.7.1-Zen-Cart-2.2.2.zip?raw=1) |
| 2.2.3 | [PROWEBS-OPC-2.7.1-Zen-Cart-2.2.3.zip](downloads/PROWEBS-OPC-2.7.1-Zen-Cart-2.2.3.zip?raw=1) |

Follow the ZIP's `INSTALL.txt` and the included OPC installation or upgrade instructions. Merge any store-specific customizations before copying the contents of `upload/`. Each ZIP includes a checksum manifest.

The packages use the guest-success observer from OPC 2.7.1 and include the updated checkout instructions. Existing Zen Cart core patches are managed separately. Test checkout and payment returns on staging before deploying.

## Overview ##

v1.0.0 of *One-Page Checkout* enables a Zen Cart store &mdash; without additional fees &mdash; to present an up-to-date checkout experience to its customers. 

v2.0.0+ continues that fee-less tradition, with the introduction of the following features:

- ***Guest checkout***. Enables a store to provide a fast-path through its checkout process.  An *OPC-GC* customer's information is gathered and saved for *only the current order*.  In this checkout path, the `create_account`, `checkout_shipping`, `checkout_payment` and `checkout_confirmation` steps are combined in a single, AJAX-aided `checkout_one` page.

- ***Registered accounts***.  Enables a store to gather *minimal* information from a customer in its account-creation processing.  An *OPC-RA* customer has all the benefits of a regular store customer, but they have not yet provided any address-related information.  They can sign up for newsletters, product notifications and wishlists &hellip; just like full-account holders.  When an *OPC-RA* customer checks out, the `checkout_one` page's processing requires that they supply that address information.

- ***Temporary addresses***.  A non-guest-customer has the option of using an address *only for the current order*.  

Refer to the links below for additional information.

## Additional Information ###

Refer to the [readme.html](https://htmlpreview.github.io/?https://github.com/lat9/one_page_checkout/blob/master/docs/one_page_checkout/readme.html) and the [Wiki](https://github.com/lat9/one_page_checkout/wiki) in this GitHub repository for additional details.
