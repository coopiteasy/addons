

# Coop IT Easy Addons
<!-- /!\ Non OCA Context : Set here the badge of your runbot / runboat instance. -->
[![Pre-commit Status](https://github.com/coopiteasy/addons/actions/workflows/pre-commit.yml/badge.svg?branch=16.0)](https://github.com/coopiteasy/addons/actions/workflows/pre-commit.yml?query=branch%3A16.0)
[![Build Status](https://github.com/coopiteasy/addons/actions/workflows/test.yml/badge.svg?branch=16.0)](https://github.com/coopiteasy/addons/actions/workflows/test.yml?query=branch%3A16.0)
[![codecov](https://codecov.io/gh/coopiteasy/addons/branch/16.0/graph/badge.svg)](https://codecov.io/gh/coopiteasy/addons)
<!-- /!\ Non OCA Context : Set here the badge of your translation instance. -->

<!-- /!\ do not modify above this line -->

TODO

<!-- /!\ do not modify below this line -->

<!-- prettier-ignore-start -->

[//]: # (addons)

Available addons
----------------
addon | version | maintainers | summary
--- | --- | --- | ---
[account_invoice_provider_reference](account_invoice_provider_reference/) | 16.0.1.0.0 |  | Invoice Provider Reference
[account_move_payment_mode_sepa](account_move_payment_mode_sepa/) | 16.0.1.0.0 | <a href='https://github.com/victor-champonnois'><img src='https://github.com/victor-champonnois.png' width='32' height='32' style='border-radius:50%;' alt='victor-champonnois'/></a> | Account Move Payment Mode SEPA
[account_peppol_backport_multi_sender](account_peppol_backport_multi_sender/) | 16.0.1.0.2 |  | Allow multiple companies with the same Peppol address to send Peppol documents
[board_signature](board_signature/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Adds board representative's name, function and signature to companies
[company_today](company_today/) | 16.0.1.0.0 |  | Store today's date on the company model.
[container_meals](container_meals/) | 16.0.1.0.0 |  | Deliver meals in containers
[contract_delivery_address](contract_delivery_address/) | 16.0.1.0.0 |  | Add contact's default delivery address to contract
[contract_sale_no_generation](contract_sale_no_generation/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Add a type of contract that will not generate invoices
[customer_wallet](customer_wallet/) | 16.0.1.0.1 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> <a href='https://github.com/legalsylvain'><img src='https://github.com/legalsylvain.png' width='32' height='32' style='border-radius:50%;' alt='legalsylvain'/></a> | Allow customers to pay using a wallet which is tracked by the company.
[customer_wallet_portal](customer_wallet_portal/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> <a href='https://github.com/legalsylvain'><img src='https://github.com/legalsylvain.png' width='32' height='32' style='border-radius:50%;' alt='legalsylvain'/></a> | My Home displays expenditures using customer wallet
[customer_wallet_pos](customer_wallet_pos/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> <a href='https://github.com/legalsylvain'><img src='https://github.com/legalsylvain.png' width='32' height='32' style='border-radius:50%;' alt='legalsylvain'/></a> | Enable usage of the Customer Wallet in the Point of Sale.
[delivery_carrier_combine_price_rule](delivery_carrier_combine_price_rule/) | 16.0.1.0.0 |  | Chose how to combine price rule on a delivery carrier.
[delivery_distribution_list](delivery_distribution_list/) | 16.0.1.0.0 |  | Manage the distribution of a product through all the deposit points
[delivery_product_restriction](delivery_product_restriction/) | 16.0.1.0.0 |  | Allow some product to be shipped only by some delivery carrier
[document_hosting](document_hosting/) | 16.0.1.0.0 |  | Manage documents that can be published on website with ??.
[event_track_multi_date](event_track_multi_date/) | 16.0.1.0.0 |  | Multiple Dates per Track
[hide_variant_price_difference](hide_variant_price_difference/) | 16.0.1.0.1 |  | On website sale views, hide the tags next to product variants that show the price difference compared to the current price.
[hr_pos_config_ids](hr_pos_config_ids/) | 16.0.0.0.1 |  | Add an pos_config_ids to the Employee model to allow a PoS user that have sufficient rights on the Employees to give them access to one or more PoS.
[l10n_be_national_number](l10n_be_national_number/) | 16.0.2.0.0 | <a href='https://github.com/victor-champonnois'><img src='https://github.com/victor-champonnois.png' width='32' height='32' style='border-radius:50%;' alt='victor-champonnois'/></a> | Emptied.
[membership_global_member_view](membership_global_member_view/) | 16.0.1.0.0 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Global view of the members, for all companies and without seeing personal data
[partner_contact_type_default](partner_contact_type_default/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> | Set 'contact' as default type when creating a partner as a contact of another partner.
[payment_sepa_dd](payment_sepa_dd/) | 16.0.1.0.4 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Pay via SEPA Direct Debit
[payment_sepa_dd_payment_mode](payment_sepa_dd_payment_mode/) | 16.0.1.0.0 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Manage payment mode with payment_sepa_dd
[pos_solidarity_rounding](pos_solidarity_rounding/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> | Round POS payments up for willing customers as a gesture of solidarity.
[pos_solidarity_rounding_portal](pos_solidarity_rounding_portal/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> | Allow registered users to change their solidarity rounding configuration in the account settings.
[product_contract_payment_mode](product_contract_payment_mode/) | 16.0.1.0.0 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Create contract with right payment mode
[product_contract_sale_generation](product_contract_sale_generation/) | 16.0.1.0.1 |  | Prevent loop between product_contract and contract_sale_generation
[product_contract_storable](product_contract_storable/) | 16.0.1.0.0 |  | Allow product contract to be of type other than services
[product_label_report](product_label_report/) | 16.0.1.0.1 |  | This module allows to show the print barcode and name of the product.
[product_margin_classification_unit_price](product_margin_classification_unit_price/) | 16.0.1.0.0 | <a href='https://github.com/victor-champonnois'><img src='https://github.com/victor-champonnois.png' width='32' height='32' style='border-radius:50%;' alt='victor-champonnois'/></a> | Product Margin Classfication Unit Price
[purchase_quick_usability](purchase_quick_usability/) | 16.0.1.0.0 |  | Add minimum quantity and purchase UoM fields to purchase order products quick add view
[purchase_supplier_free_shipping_threshold](purchase_supplier_free_shipping_threshold/) | 16.0.1.0.0 | <a href='https://github.com/victor-champonnois'><img src='https://github.com/victor-champonnois.png' width='32' height='32' style='border-radius:50%;' alt='victor-champonnois'/></a> | Free Shipping Threshold On Suppliers
[resource_work_time_from_contracts](resource_work_time_from_contracts/) | 16.0.1.0.0 |  | Take the contracts of an employee into account when computing work time per day
[sale_order_auto_carrier](sale_order_auto_carrier/) | 16.0.1.0.0 |  | Compute automatically the carrier on a sale order
[sale_order_packaging_info](sale_order_packaging_info/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> | Create a table of packaging products on sales orders
[sale_order_volume](sale_order_volume/) | 16.0.1.1.0 |  | Computes the volume of products per category ordered and display it on
[stock_picking_only_suppliers_products](stock_picking_only_suppliers_products/) | 16.0.1.0.0 |  | On a stock picking, only display the supplier's products.
[stock_picking_product_link_margin](stock_picking_product_link_margin/) | 16.0.1.0.0 | <a href='https://github.com/carmenbianca'><img src='https://github.com/carmenbianca.png' width='32' height='32' style='border-radius:50%;' alt='carmenbianca'/></a> | When clicking on the product smart button on a stock picking, a list view displaying margins will be used instead of the default product list view.
[stock_settings_manager](stock_settings_manager/) | 16.0.1.0.0 |  | Add an Inventory/Settings Manager Group that is allowed to actually set the parameters of the inventory, including barcodes settings, and downgrade the Inventory/Administrator Group to allow it to only manage products and do inventory adjustements.
[subscription_web_access](subscription_web_access/) | 16.0.1.0.2 |  | Compute whether a partner has ongoing contracts
[website_rebrand_coopiteasy](website_rebrand_coopiteasy/) | 16.0.1.0.0 |  | Replace default Odoo website branding by Coop IT Easy branding
[website_sale_order_autoconfirm](website_sale_order_autoconfirm/) | 16.0.1.0.0 |  | Autoconfirm Sale orders created via ecommerce with SEPA products
[website_sale_product_compatibility](website_sale_product_compatibility/) | 16.0.1.0.0 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Generic module to add compatibility check between products.
[website_sale_product_contract_gift](website_sale_product_contract_gift/) | 16.0.1.2.3 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Configure product contract to be a gift to someone else.
[website_sale_product_contract_no_qty](website_sale_product_contract_no_qty/) | 16.0.1.0.0 | <a href='https://github.com/mihien'><img src='https://github.com/mihien.png' width='32' height='32' style='border-radius:50%;' alt='mihien'/></a> | Remove the possibility to increment or decrement the number of subscriptions being bought in th e-commerce
[website_sale_product_trial](website_sale_product_trial/) | 16.0.1.0.0 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Configure product contract to be a trial subscription.
[website_sale_restrict_sepa_dd](website_sale_restrict_sepa_dd/) | 16.0.1.0.1 | <a href='https://github.com/remytms'><img src='https://github.com/remytms.png' width='32' height='32' style='border-radius:50%;' alt='remytms'/></a> | Restrict payment by SEPA Direct Debit for some products

[//]: # (end addons)

<!-- prettier-ignore-end -->

## Licenses

This repository is licensed under [AGPL-3.0](LICENSE).

However, each module can have a totally different license, as long as they adhere to Coop IT Easy SC
policy. Consult each module's `__manifest__.py` file, which contains a `license` key
that explains its license.

----
<!-- /!\ Non OCA Context : Set here the full description of your organization. -->
