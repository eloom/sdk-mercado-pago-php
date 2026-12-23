# OpenAPIClient-php

The MercadoPago REST API. Please see https://www.mercadopago.com/developers for more details.

For more information, please visit [https://www.mercadopago.com/developers](https://www.mercadopago.com/developers).

## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer authorization: bearerAuth
$config = Eloom\MercadoPagoApi\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Eloom\MercadoPagoApi\Api\AddressesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$customerId = 'customerId_example'; // string
$address = {"zip_code":"01310-100","street_name":"Av. Paulista","street_number":"1000","city":"São Paulo","state":"SP"}; // \Eloom\MercadoPagoApi\Model\Address

try {
    $result = $apiInstance->createCustomerAddress($customerId, $address);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AddressesApi->createCustomerAddress: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.mercadopago.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AddressesApi* | [**createCustomerAddress**](docs/Api/AddressesApi.md#createcustomeraddress) | **POST** /v1/customers/{customer_id}/addresses | Create a customer address
*AddressesApi* | [**deleteCustomerAddress**](docs/Api/AddressesApi.md#deletecustomeraddress) | **DELETE** /v1/customers/{customer_id}/addresses/{address_id} | Delete a customer address
*AddressesApi* | [**getCustomerAddress**](docs/Api/AddressesApi.md#getcustomeraddress) | **GET** /v1/customers/{customer_id}/addresses/{address_id} | Get a customer address
*AddressesApi* | [**listCustomerAddresses**](docs/Api/AddressesApi.md#listcustomeraddresses) | **GET** /v1/customers/{customer_id}/addresses | List customer addresses
*AddressesApi* | [**updateCustomerAddress**](docs/Api/AddressesApi.md#updatecustomeraddress) | **PUT** /v1/customers/{customer_id}/addresses/{address_id} | Update a customer address
*CancellationsRefundsApi* | [**cancelPayment**](docs/Api/CancellationsRefundsApi.md#cancelpayment) | **PUT** /v1/payments/{id}/cancellations | Cancel a payment
*CancellationsRefundsApi* | [**createRefund**](docs/Api/CancellationsRefundsApi.md#createrefund) | **POST** /v1/payments/{id}/refunds | Create a refund
*CancellationsRefundsApi* | [**getRefund**](docs/Api/CancellationsRefundsApi.md#getrefund) | **GET** /v1/payments/{id}/refunds/{refund_id} | Get a specific refund
*CancellationsRefundsApi* | [**listRefunds**](docs/Api/CancellationsRefundsApi.md#listrefunds) | **GET** /v1/payments/{id}/refunds | List refunds for a payment
*CardsApi* | [**createCardToken**](docs/Api/CardsApi.md#createcardtoken) | **POST** /v1/card_tokens | Create a card token (client-side only)
*CardsApi* | [**deleteCard**](docs/Api/CardsApi.md#deletecard) | **DELETE** /v1/customers/{customer_id}/cards/{id} | Delete a saved card
*CardsApi* | [**getCard**](docs/Api/CardsApi.md#getcard) | **GET** /v1/customers/{customer_id}/cards/{id} | Get a saved card
*CardsApi* | [**getCardToken**](docs/Api/CardsApi.md#getcardtoken) | **GET** /v1/card_tokens/{id} | Get a card token
*CardsApi* | [**listCards**](docs/Api/CardsApi.md#listcards) | **GET** /v1/customers/{customer_id}/cards | List customer cards
*CardsApi* | [**saveCard**](docs/Api/CardsApi.md#savecard) | **POST** /v1/customers/{customer_id}/cards | Save a card to a customer
*CardsApi* | [**updateCard**](docs/Api/CardsApi.md#updatecard) | **PUT** /v1/customers/{customer_id}/cards/{id} | Update a saved card
*ChargebacksApi* | [**getChargeback**](docs/Api/ChargebacksApi.md#getchargeback) | **GET** /v1/chargebacks/{id} | Get chargeback by ID
*ChargebacksApi* | [**updateChargeback**](docs/Api/ChargebacksApi.md#updatechargeback) | **PUT** /v1/chargebacks/{id} | Upload chargeback documentation
*ClaimMessagesApi* | [**attachClaimFile**](docs/Api/ClaimMessagesApi.md#attachclaimfile) | **POST** /post-purchase/v1/claims/{claim_id}/attachments | Attach a file to a claim message
*ClaimMessagesApi* | [**downloadClaimFile**](docs/Api/ClaimMessagesApi.md#downloadclaimfile) | **GET** /post-purchase/v1/claims/{claim_id}/attachments/{fileName}/download | Download an attached file
*ClaimMessagesApi* | [**getClaimFile**](docs/Api/ClaimMessagesApi.md#getclaimfile) | **GET** /post-purchase/v1/claims/{claim_id}/attachments/{fileName} | Get attached file metadata
*ClaimMessagesApi* | [**getClaimMessages**](docs/Api/ClaimMessagesApi.md#getclaimmessages) | **GET** /post-purchase/v1/claims/{claim_id}/messages | Get claim messages
*ClaimMessagesApi* | [**sendClaimMessage**](docs/Api/ClaimMessagesApi.md#sendclaimmessage) | **POST** /post-purchase/v1/claims/{claim_id}/actions/send-message | Send a message in a claim
*ClaimResolutionsApi* | [**getClaimMediationResolutions**](docs/Api/ClaimResolutionsApi.md#getclaimmediationresolutions) | **GET** /post-purchase/v1/claims/{claim_id}/expected-resolutions | Get expected mediation resolutions
*ClaimResolutionsApi* | [**requestClaimMediation**](docs/Api/ClaimResolutionsApi.md#requestclaimmediation) | **POST** /post-purchase/v1/claims/{claim_id}/actions/open-dispute | Request claim mediation
*ClaimShippingApi* | [**uploadShippingEvidence**](docs/Api/ClaimShippingApi.md#uploadshippingevidence) | **POST** /post-purchase/v1/claims/{claim_id}/actions/evidences | Upload shipping evidence
*ClaimsApi* | [**getClaim**](docs/Api/ClaimsApi.md#getclaim) | **GET** /post-purchase/v1/claims/{claim_id} | Get claim details
*ClaimsApi* | [**getClaimEvidence**](docs/Api/ClaimsApi.md#getclaimevidence) | **GET** /post-purchase/v1/claims/{claim_id}/evidences | Get claim evidence
*ClaimsApi* | [**getClaimHistory**](docs/Api/ClaimsApi.md#getclaimhistory) | **GET** /post-purchase/v1/claims/{claim_id}/status_history | Get claim status history
*ClaimsApi* | [**getClaimReasons**](docs/Api/ClaimsApi.md#getclaimreasons) | **GET** /post-purchase/v1/claims/reasons/{reason_id} | Get claim reason
*ClaimsApi* | [**searchClaims**](docs/Api/ClaimsApi.md#searchclaims) | **GET** /post-purchase/v1/claims/search | Search claims
*CustomersApi* | [**createCustomer**](docs/Api/CustomersApi.md#createcustomer) | **POST** /v1/customers | Create a customer
*CustomersApi* | [**deleteCustomer**](docs/Api/CustomersApi.md#deletecustomer) | **DELETE** /v1/customers/{id}/delete | Delete a customer
*CustomersApi* | [**getCustomer**](docs/Api/CustomersApi.md#getcustomer) | **GET** /v1/customers/{id} | Get customer by ID
*CustomersApi* | [**searchCustomers**](docs/Api/CustomersApi.md#searchcustomers) | **GET** /v1/customers/search | Search customers
*CustomersApi* | [**updateCustomer**](docs/Api/CustomersApi.md#updatecustomer) | **PUT** /v1/customers/{id} | Update a customer
*IdentificationTypesApi* | [**listIdentificationTypes**](docs/Api/IdentificationTypesApi.md#listidentificationtypes) | **GET** /v1/identification_types | List identification types
*InvoicesApi* | [**getAuthorizedPayment**](docs/Api/InvoicesApi.md#getauthorizedpayment) | **GET** /authorized_payments/{id} | Get subscription invoice
*InvoicesApi* | [**searchAuthorizedPayments**](docs/Api/InvoicesApi.md#searchauthorizedpayments) | **GET** /authorized_payments | Search subscription invoices
*MerchantOrdersApi* | [**createMerchantOrder**](docs/Api/MerchantOrdersApi.md#createmerchantorder) | **POST** /merchant_orders | Create a merchant order
*MerchantOrdersApi* | [**getMerchantOrder**](docs/Api/MerchantOrdersApi.md#getmerchantorder) | **GET** /merchant_orders/{id} | Get merchant order
*MerchantOrdersApi* | [**searchMerchantOrders**](docs/Api/MerchantOrdersApi.md#searchmerchantorders) | **GET** /merchant_orders/search | Search merchant orders
*MerchantOrdersApi* | [**updateMerchantOrder**](docs/Api/MerchantOrdersApi.md#updatemerchantorder) | **PUT** /merchant_orders/{id} | Update merchant order
*OAuthApi* | [**createOAuthToken**](docs/Api/OAuthApi.md#createoauthtoken) | **POST** /oauth/token | Create OAuth token
*OrdersApi* | [**addOrderTransaction**](docs/Api/OrdersApi.md#addordertransaction) | **POST** /v1/orders/{order_id}/transactions | Add a transaction to an order
*OrdersApi* | [**cancelOrder**](docs/Api/OrdersApi.md#cancelorder) | **POST** /v1/orders/{order_id}/cancel | Cancel an order
*OrdersApi* | [**captureOrder**](docs/Api/OrdersApi.md#captureorder) | **POST** /v1/orders/{order_id}/capture | Capture an authorized order
*OrdersApi* | [**createOrder**](docs/Api/OrdersApi.md#createorder) | **POST** /v1/orders | Create an order
*OrdersApi* | [**deleteOrderTransaction**](docs/Api/OrdersApi.md#deleteordertransaction) | **DELETE** /v1/orders/{order_id}/transactions/{transaction_id} | Delete a transaction from an order
*OrdersApi* | [**getOrder**](docs/Api/OrdersApi.md#getorder) | **GET** /v1/orders/{id} | Get order by ID
*OrdersApi* | [**processOrder**](docs/Api/OrdersApi.md#processorder) | **POST** /v1/orders/{order_id}/process | Process an order
*OrdersApi* | [**refundOrder**](docs/Api/OrdersApi.md#refundorder) | **POST** /v1/orders/{order_id}/refund | Refund an order
*OrdersApi* | [**searchOrders**](docs/Api/OrdersApi.md#searchorders) | **GET** /v1/orders | Search orders
*OrdersApi* | [**updateOrderTransaction**](docs/Api/OrdersApi.md#updateordertransaction) | **PUT** /v1/orders/{order_id}/transactions/{transaction_id} | Update a transaction on an order
*POSApi* | [**createPOS**](docs/Api/POSApi.md#createpos) | **POST** /pos | Create a point of sale
*POSApi* | [**deletePOS**](docs/Api/POSApi.md#deletepos) | **DELETE** /pos/{id} | Delete a point of sale
*POSApi* | [**getPOS**](docs/Api/POSApi.md#getpos) | **GET** /pos/{id} | Get a point of sale
*POSApi* | [**listPOS**](docs/Api/POSApi.md#listpos) | **GET** /users/{user_id}/pos | List POS devices for a user
*POSApi* | [**searchPOS**](docs/Api/POSApi.md#searchpos) | **GET** /pos | Search points of sale
*POSApi* | [**updatePOS**](docs/Api/POSApi.md#updatepos) | **PUT** /pos/{id} | Update a point of sale
*PaymentMethodsApi* | [**getInstallments**](docs/Api/PaymentMethodsApi.md#getinstallments) | **GET** /v1/payment_methods/installments | Get installment options
*PaymentMethodsApi* | [**listPaymentMethods**](docs/Api/PaymentMethodsApi.md#listpaymentmethods) | **GET** /v1/payment_methods | List available payment methods
*PaymentsApi* | [**createPayment**](docs/Api/PaymentsApi.md#createpayment) | **POST** /v1/payments | Create a payment
*PaymentsApi* | [**getPayment**](docs/Api/PaymentsApi.md#getpayment) | **GET** /v1/payments/{id} | Get payment by ID
*PaymentsApi* | [**searchPayments**](docs/Api/PaymentsApi.md#searchpayments) | **GET** /v1/payments/search | Search payments
*PaymentsApi* | [**updatePayment**](docs/Api/PaymentsApi.md#updatepayment) | **PUT** /v1/payments/{id} | Update or capture a payment
*PayoutsApi* | [**cancelPayoutTransaction**](docs/Api/PayoutsApi.md#cancelpayouttransaction) | **PUT** /v1/payouts/{payout_id}/transactions/{transaction_id}/cancel | Cancel a payout transaction
*PayoutsApi* | [**createPayout**](docs/Api/PayoutsApi.md#createpayout) | **POST** /v1/payouts | Create a batch of payout transactions
*PayoutsApi* | [**getTransactionIntent**](docs/Api/PayoutsApi.md#gettransactionintent) | **GET** /v1/transaction-intents/{id} | Get disbursement status
*PayoutsApi* | [**listPayoutTransactions**](docs/Api/PayoutsApi.md#listpayouttransactions) | **GET** /v1/payouts/{payout_id}/transactions | List payout transactions
*PayoutsApi* | [**processTransactionIntent**](docs/Api/PayoutsApi.md#processtransactionintent) | **POST** /v1/transaction-intents/process | Create a disbursement (Pix or bank transfer)
*PlansApi* | [**createSubscriptionPlan**](docs/Api/PlansApi.md#createsubscriptionplan) | **POST** /preapproval_plan | Create a subscription plan
*PlansApi* | [**getSubscriptionPlan**](docs/Api/PlansApi.md#getsubscriptionplan) | **GET** /preapproval_plan/{id} | Get subscription plan
*PlansApi* | [**searchSubscriptionPlans**](docs/Api/PlansApi.md#searchsubscriptionplans) | **GET** /preapproval_plan/search | Search subscription plans
*PlansApi* | [**updateSubscriptionPlan**](docs/Api/PlansApi.md#updatesubscriptionplan) | **PUT** /preapproval_plan/{id} | Update a subscription plan
*PointDeprecatedApi* | [**cancelPointPaymentIntent**](docs/Api/PointDeprecatedApi.md#cancelpointpaymentintent) | **DELETE** /point/integration-api/devices/{deviceid}/payment-intents/{paymentintentid} | Cancel a payment intent
*PointDeprecatedApi* | [**createPointPaymentIntent**](docs/Api/PointDeprecatedApi.md#createpointpaymentintent) | **POST** /point/integration-api/devices/{deviceid}/payment-intents | Create a payment intent on a Point device
*PointDeprecatedApi* | [**getPointPaymentIntent**](docs/Api/PointDeprecatedApi.md#getpointpaymentintent) | **GET** /point/integration-api/payment-intents/{paymentintentid} | Get payment intent details
*PointDeprecatedApi* | [**listPointDevices**](docs/Api/PointDeprecatedApi.md#listpointdevices) | **GET** /point/integration-api/devices | List Point devices
*PreferenceApi* | [**checkoutPreferencesIdExpirePut**](docs/Api/PreferenceApi.md#checkoutpreferencesidexpireput) | **PUT** /checkout/preferences/{id}/expire | Expires a Preference
*PreferencesApi* | [**createPreference**](docs/Api/PreferencesApi.md#createpreference) | **POST** /checkout/preferences | Create a preference
*PreferencesApi* | [**getPreference**](docs/Api/PreferencesApi.md#getpreference) | **GET** /checkout/preferences/{id} | Get preference by ID
*PreferencesApi* | [**searchPreferences**](docs/Api/PreferencesApi.md#searchpreferences) | **GET** /checkout/preferences/search | Search preferences
*PreferencesApi* | [**updatePreference**](docs/Api/PreferencesApi.md#updatepreference) | **PUT** /checkout/preferences/{id} | Update a preference
*QRDeprecatedApi* | [**createDynamicQROrder**](docs/Api/QRDeprecatedApi.md#createdynamicqrorder) | **PUT** /instore/orders/qr/seller/collectors/{user_id}/pos/{external_pos_id}/qrs | Create dynamic QR order (deprecated)
*QRDeprecatedApi* | [**createInstoreOrderV1**](docs/Api/QRDeprecatedApi.md#createinstoreorderv1) | **PUT** /mpmobile/instore/qr/{user_id}/{external_id} | Create in-store order (deprecated V1)
*QRDeprecatedApi* | [**createInstoreOrderV2**](docs/Api/QRDeprecatedApi.md#createinstoreorderv2) | **PUT** /instore/qr/seller/collectors/{user_id}/stores/{external_store_id}/pos/{external_pos_id}/orders | Create in-store order (deprecated V2)
*QRDeprecatedApi* | [**createQRTrammaDynamic**](docs/Api/QRDeprecatedApi.md#createqrtrammadynamic) | **POST** /instore/orders/qr/seller/collectors/{user_id}/pos/{external_pos_id}/qrs | Create a QR trama (deprecated Dynamic QR)
*QRDeprecatedApi* | [**deleteInstoreOrderV1**](docs/Api/QRDeprecatedApi.md#deleteinstoreorderv1) | **DELETE** /mpmobile/instore/qr/{user_id}/{external_id} | Delete in-store order (deprecated V1)
*QRDeprecatedApi* | [**deleteInstoreOrderV2**](docs/Api/QRDeprecatedApi.md#deleteinstoreorderv2) | **DELETE** /instore/qr/seller/collectors/{user_id}/pos/{external_pos_id}/orders | Delete in-store order (deprecated V2)
*QRDeprecatedApi* | [**getInstoreOrderV2**](docs/Api/QRDeprecatedApi.md#getinstoreorderv2) | **GET** /instore/qr/seller/collectors/{user_id}/pos/{external_pos_id}/orders | Get in-store order (deprecated V2)
*QRIntegratorApi* | [**createQRIntegratorConfig**](docs/Api/QRIntegratorApi.md#createqrintegratorconfig) | **PATCH** /instore/integrator | Create or update QR integrator configuration
*QRIntegratorApi* | [**getQRIntegratorConfig**](docs/Api/QRIntegratorApi.md#getqrintegratorconfig) | **GET** /instore/integrator | Get QR integrator configuration
*QROrdersApi* | [**confirmCashoutQR**](docs/Api/QROrdersApi.md#confirmcashoutqr) | **POST** /instore/orders/{merchant_order_id}/confirmation | Confirm QR cashout status
*ReleasesReportApi* | [**createReleaseReport**](docs/Api/ReleasesReportApi.md#createreleasereport) | **POST** /v1/account/release_report | Create a releases report
*ReleasesReportApi* | [**createReleaseReportConfig**](docs/Api/ReleasesReportApi.md#createreleasereportconfig) | **POST** /v1/account/release_report/config | Create releases report configuration
*ReleasesReportApi* | [**disableReleaseReportSchedule**](docs/Api/ReleasesReportApi.md#disablereleasereportschedule) | **DELETE** /v1/account/release_report/schedule | Disable automatic releases report generation
*ReleasesReportApi* | [**downloadReleaseReport**](docs/Api/ReleasesReportApi.md#downloadreleasereport) | **GET** /v1/account/release_report/{file_name} | Download a releases report file
*ReleasesReportApi* | [**enableReleaseReportSchedule**](docs/Api/ReleasesReportApi.md#enablereleasereportschedule) | **POST** /v1/account/release_report/schedule | Enable automatic releases report generation
*ReleasesReportApi* | [**getReleaseReport**](docs/Api/ReleasesReportApi.md#getreleasereport) | **GET** /v1/account/release_report | Get releases report list
*ReleasesReportApi* | [**getReleaseReportConfig**](docs/Api/ReleasesReportApi.md#getreleasereportconfig) | **GET** /v1/account/release_report/config | Get releases report configuration
*ReleasesReportApi* | [**getReleaseReportTask**](docs/Api/ReleasesReportApi.md#getreleasereporttask) | **GET** /v1/account/release_report/task/{task_id} | Get releases report task status
*ReleasesReportApi* | [**listScheduledReleaseReports**](docs/Api/ReleasesReportApi.md#listscheduledreleasereports) | **GET** /v1/account/release_report/list | List scheduled releases reports
*ReleasesReportApi* | [**searchReleaseReports**](docs/Api/ReleasesReportApi.md#searchreleasereports) | **GET** /v1/account/release_report/search | Search releases reports
*ReleasesReportApi* | [**updateReleaseReportConfig**](docs/Api/ReleasesReportApi.md#updatereleasereportconfig) | **PUT** /v1/account/release_report/config | Update releases report configuration
*SettlementsReportApi* | [**createSettlementReport**](docs/Api/SettlementsReportApi.md#createsettlementreport) | **POST** /v1/account/settlement_report | Create a settlements report
*SettlementsReportApi* | [**createSettlementReportConfig**](docs/Api/SettlementsReportApi.md#createsettlementreportconfig) | **POST** /v1/account/settlement_report/config | Create settlements report configuration
*SettlementsReportApi* | [**disableSettlementReportSchedule**](docs/Api/SettlementsReportApi.md#disablesettlementreportschedule) | **DELETE** /v1/account/settlement_report/schedule | Disable automatic settlements report generation
*SettlementsReportApi* | [**downloadSettlementReport**](docs/Api/SettlementsReportApi.md#downloadsettlementreport) | **GET** /v1/account/settlement_report/{file_name} | Download a settlements report file
*SettlementsReportApi* | [**enableSettlementReportSchedule**](docs/Api/SettlementsReportApi.md#enablesettlementreportschedule) | **POST** /v1/account/settlement_report/schedule | Enable automatic settlements report generation
*SettlementsReportApi* | [**getSettlementReport**](docs/Api/SettlementsReportApi.md#getsettlementreport) | **GET** /v1/account/settlement_report | Get settlements report list
*SettlementsReportApi* | [**getSettlementReportConfig**](docs/Api/SettlementsReportApi.md#getsettlementreportconfig) | **GET** /v1/account/settlement_report/config | Get settlements report configuration
*SettlementsReportApi* | [**getSettlementReportTask**](docs/Api/SettlementsReportApi.md#getsettlementreporttask) | **GET** /v1/account/settlement_report/task/{task_id} | Get settlements report task status
*SettlementsReportApi* | [**listScheduledSettlementReports**](docs/Api/SettlementsReportApi.md#listscheduledsettlementreports) | **GET** /v1/account/settlement_report/list | List scheduled settlements reports
*SettlementsReportApi* | [**searchSettlementReports**](docs/Api/SettlementsReportApi.md#searchsettlementreports) | **GET** /v1/account/settlement_report/search | Search settlements reports
*SettlementsReportApi* | [**updateSettlementReportConfig**](docs/Api/SettlementsReportApi.md#updatesettlementreportconfig) | **PUT** /v1/account/settlement_report/config | Update settlements report configuration
*StoresApi* | [**createStore**](docs/Api/StoresApi.md#createstore) | **POST** /users/{user_id}/stores | Create a store
*StoresApi* | [**deleteStore**](docs/Api/StoresApi.md#deletestore) | **DELETE** /users/{user_id}/stores/{id} | Delete a store
*StoresApi* | [**getStore**](docs/Api/StoresApi.md#getstore) | **GET** /stores/{id} | Get store by ID
*StoresApi* | [**searchStores**](docs/Api/StoresApi.md#searchstores) | **GET** /users/{user_id}/stores/search | Search stores
*StoresApi* | [**updateStore**](docs/Api/StoresApi.md#updatestore) | **PUT** /users/{user_id}/stores/{id} | Update a store
*SubscriptionsApi* | [**createSubscription**](docs/Api/SubscriptionsApi.md#createsubscription) | **POST** /preapproval | Create a subscription
*SubscriptionsApi* | [**exportSubscriptions**](docs/Api/SubscriptionsApi.md#exportsubscriptions) | **GET** /preapproval/export | Export subscriptions
*SubscriptionsApi* | [**getSubscription**](docs/Api/SubscriptionsApi.md#getsubscription) | **GET** /preapproval/{id} | Get subscription
*SubscriptionsApi* | [**searchSubscriptions**](docs/Api/SubscriptionsApi.md#searchsubscriptions) | **GET** /preapproval/search | Search subscriptions
*SubscriptionsApi* | [**updateSubscription**](docs/Api/SubscriptionsApi.md#updatesubscription) | **PUT** /preapproval/{id} | Update subscription
*TerminalsApi* | [**cancelPointRefundIntent**](docs/Api/TerminalsApi.md#cancelpointrefundintent) | **DELETE** /point/integration-api/devices/{deviceid}/refund/{refundintentid} | Cancel a refund intent on a terminal
*TerminalsApi* | [**cancelTerminalAction**](docs/Api/TerminalsApi.md#cancelterminalaction) | **POST** /terminals/v1/actions/{action_id}/cancel | Cancel a terminal action
*TerminalsApi* | [**createPointRefundIntent**](docs/Api/TerminalsApi.md#createpointrefundintent) | **POST** /point/integration-api/devices/{deviceid}/refund | Create a refund intent on a terminal
*TerminalsApi* | [**createTerminalAction**](docs/Api/TerminalsApi.md#createterminalaction) | **POST** /terminals/v1/actions | Create a terminal print action
*TerminalsApi* | [**getPointRefundIntent**](docs/Api/TerminalsApi.md#getpointrefundintent) | **GET** /point/integration-api/refund/{refundintentid} | Get a refund intent status
*TerminalsApi* | [**getTerminalAction**](docs/Api/TerminalsApi.md#getterminalaction) | **GET** /terminals/v1/actions/{action_id} | Get terminal action status
*TerminalsApi* | [**listTerminals**](docs/Api/TerminalsApi.md#listterminals) | **GET** /terminals/v1/list | Get list of terminals
*TerminalsApi* | [**updateTerminalOperationMode**](docs/Api/TerminalsApi.md#updateterminaloperationmode) | **PATCH** /terminals/v1/setup | Update terminal operation mode
*WalletConnectApi* | [**createAdvancedPayment**](docs/Api/WalletConnectApi.md#createadvancedpayment) | **POST** /v1/advanced_payments | Create an advanced payment
*WalletConnectApi* | [**createWalletAgreement**](docs/Api/WalletConnectApi.md#createwalletagreement) | **POST** /v2/wallet_connect/agreements | Create a Wallet Connect agreement
*WalletConnectApi* | [**createWalletDiscount**](docs/Api/WalletConnectApi.md#createwalletdiscount) | **POST** /v2/wallet_connect/discounts | Create a discount promise
*WalletConnectApi* | [**createWalletPayerToken**](docs/Api/WalletConnectApi.md#createwalletpayertoken) | **POST** /v2/wallet_connect/agreements/{agreement_id}/payer_token | Create a payer token from agreement
*WalletConnectApi* | [**deleteWalletAgreement**](docs/Api/WalletConnectApi.md#deletewalletagreement) | **DELETE** /v2/wallet_connect/agreements/{agreement_id} | Revoke a Wallet Connect agreement
*WalletConnectApi* | [**getAdvancedPayment**](docs/Api/WalletConnectApi.md#getadvancedpayment) | **GET** /v1/advanced_payments/{advanced_payment_id} | Get an advanced payment
*WalletConnectApi* | [**getWalletAgreement**](docs/Api/WalletConnectApi.md#getwalletagreement) | **GET** /v2/wallet_connect/agreements/{agreement_id} | Get a Wallet Connect agreement
*WalletConnectApi* | [**updateAdvancedPayment**](docs/Api/WalletConnectApi.md#updateadvancedpayment) | **PUT** /v1/advanced_payments/{advanced_payment_id} | Capture or cancel an advanced payment
*WalletConnectApi* | [**validateWalletCoupon**](docs/Api/WalletConnectApi.md#validatewalletcoupon) | **POST** /v2/wallet_connect/coupons | Validate a coupon

## Models

- [AddOrderTransaction201Response](docs/Model/AddOrderTransaction201Response.md)
- [AddOrderTransactionRequest](docs/Model/AddOrderTransactionRequest.md)
- [Address](docs/Model/Address.md)
- [AttachClaimFile201Response](docs/Model/AttachClaimFile201Response.md)
- [AuthorizedPayment](docs/Model/AuthorizedPayment.md)
- [AuthorizedPaymentPayment](docs/Model/AuthorizedPaymentPayment.md)
- [AuthorizedPaymentSearchResult](docs/Model/AuthorizedPaymentSearchResult.md)
- [AutoRecurring](docs/Model/AutoRecurring.md)
- [AutoRecurringFreeTrial](docs/Model/AutoRecurringFreeTrial.md)
- [BankAccount](docs/Model/BankAccount.md)
- [CancelPaymentRequest](docs/Model/CancelPaymentRequest.md)
- [CaptureOrder200Response](docs/Model/CaptureOrder200Response.md)
- [Card](docs/Model/Card.md)
- [CardCardholder](docs/Model/CardCardholder.md)
- [CardDetails](docs/Model/CardDetails.md)
- [CardPaymentMethod](docs/Model/CardPaymentMethod.md)
- [CardSecurityCode](docs/Model/CardSecurityCode.md)
- [CardToken](docs/Model/CardToken.md)
- [CardTokenCardholder](docs/Model/CardTokenCardholder.md)
- [CardTokenRequest](docs/Model/CardTokenRequest.md)
- [CardTokenRequestCardholder](docs/Model/CardTokenRequestCardholder.md)
- [Claim](docs/Model/Claim.md)
- [ClaimEvidence](docs/Model/ClaimEvidence.md)
- [ClaimHistoryEntry](docs/Model/ClaimHistoryEntry.md)
- [ClaimMessage](docs/Model/ClaimMessage.md)
- [ClaimMessageFrom](docs/Model/ClaimMessageFrom.md)
- [ClaimPlayersInner](docs/Model/ClaimPlayersInner.md)
- [ClaimReason](docs/Model/ClaimReason.md)
- [ClaimSearchResult](docs/Model/ClaimSearchResult.md)
- [ConfirmCashoutQRRequest](docs/Model/ConfirmCashoutQRRequest.md)
- [CreateAdvancedPayment201Response](docs/Model/CreateAdvancedPayment201Response.md)
- [CreateAdvancedPayment201ResponseWalletPayment](docs/Model/CreateAdvancedPayment201ResponseWalletPayment.md)
- [CreateAdvancedPaymentRequest](docs/Model/CreateAdvancedPaymentRequest.md)
- [CreateAdvancedPaymentRequestPayer](docs/Model/CreateAdvancedPaymentRequestPayer.md)
- [CreateAdvancedPaymentRequestWalletPayment](docs/Model/CreateAdvancedPaymentRequestWalletPayment.md)
- [CreateMerchantOrder201Response](docs/Model/CreateMerchantOrder201Response.md)
- [CreateMerchantOrder201ResponseCollector](docs/Model/CreateMerchantOrder201ResponseCollector.md)
- [CreateMerchantOrderRequest](docs/Model/CreateMerchantOrderRequest.md)
- [CreateMerchantOrderRequestPayer](docs/Model/CreateMerchantOrderRequestPayer.md)
- [CreateOAuthToken200Response](docs/Model/CreateOAuthToken200Response.md)
- [CreateOAuthTokenRequest](docs/Model/CreateOAuthTokenRequest.md)
- [CreatePayoutRequest](docs/Model/CreatePayoutRequest.md)
- [CreatePayoutRequestTransactionsInner](docs/Model/CreatePayoutRequestTransactionsInner.md)
- [CreatePointPaymentIntent201Response](docs/Model/CreatePointPaymentIntent201Response.md)
- [CreatePointPaymentIntentRequest](docs/Model/CreatePointPaymentIntentRequest.md)
- [CreatePointPaymentIntentRequestPayment](docs/Model/CreatePointPaymentIntentRequestPayment.md)
- [CreatePointRefundIntent200Response](docs/Model/CreatePointRefundIntent200Response.md)
- [CreatePointRefundIntentRequest](docs/Model/CreatePointRefundIntentRequest.md)
- [CreateQRIntegratorConfigRequest](docs/Model/CreateQRIntegratorConfigRequest.md)
- [CreateStoreRequest](docs/Model/CreateStoreRequest.md)
- [CreateTerminalAction200Response](docs/Model/CreateTerminalAction200Response.md)
- [CreateTerminalActionRequest](docs/Model/CreateTerminalActionRequest.md)
- [CreateTerminalActionRequestConfig](docs/Model/CreateTerminalActionRequestConfig.md)
- [CreateTerminalActionRequestContent](docs/Model/CreateTerminalActionRequestContent.md)
- [CreateWalletAgreement200Response](docs/Model/CreateWalletAgreement200Response.md)
- [CreateWalletAgreementRequest](docs/Model/CreateWalletAgreementRequest.md)
- [CreateWalletAgreementRequestAgreementData](docs/Model/CreateWalletAgreementRequestAgreementData.md)
- [CreateWalletDiscount200Response](docs/Model/CreateWalletDiscount200Response.md)
- [CreateWalletDiscount200ResponseDiscount](docs/Model/CreateWalletDiscount200ResponseDiscount.md)
- [CreateWalletDiscountRequest](docs/Model/CreateWalletDiscountRequest.md)
- [CreateWalletPayerToken200Response](docs/Model/CreateWalletPayerToken200Response.md)
- [CreateWalletPayerTokenRequest](docs/Model/CreateWalletPayerTokenRequest.md)
- [CurrencyId](docs/Model/CurrencyId.md)
- [Customer](docs/Model/Customer.md)
- [CustomerCreateRequest](docs/Model/CustomerCreateRequest.md)
- [CustomerRequest](docs/Model/CustomerRequest.md)
- [CustomerResponse](docs/Model/CustomerResponse.md)
- [CustomerSearchResult](docs/Model/CustomerSearchResult.md)
- [DigitalWallet](docs/Model/DigitalWallet.md)
- [Error](docs/Model/Error.md)
- [ErrorCause](docs/Model/ErrorCause.md)
- [GetChargeback200Response](docs/Model/GetChargeback200Response.md)
- [GetClaimFile200Response](docs/Model/GetClaimFile200Response.md)
- [GetInstallments200ResponseInner](docs/Model/GetInstallments200ResponseInner.md)
- [GetInstallments200ResponseInnerIssuer](docs/Model/GetInstallments200ResponseInnerIssuer.md)
- [GetInstallments200ResponseInnerPayerCostsInner](docs/Model/GetInstallments200ResponseInnerPayerCostsInner.md)
- [GetPointRefundIntent200Response](docs/Model/GetPointRefundIntent200Response.md)
- [GetQRIntegratorConfig200Response](docs/Model/GetQRIntegratorConfig200Response.md)
- [GetTerminalAction200Response](docs/Model/GetTerminalAction200Response.md)
- [GetWalletAgreement200Response](docs/Model/GetWalletAgreement200Response.md)
- [Identification](docs/Model/Identification.md)
- [ListIdentificationTypes200ResponseInner](docs/Model/ListIdentificationTypes200ResponseInner.md)
- [ListPaymentMethods200ResponseInner](docs/Model/ListPaymentMethods200ResponseInner.md)
- [ListPaymentMethods200ResponseInnerFinancialInstitutionsInner](docs/Model/ListPaymentMethods200ResponseInnerFinancialInstitutionsInner.md)
- [ListPointDevices200Response](docs/Model/ListPointDevices200Response.md)
- [ListPointDevices200ResponseDevicesInner](docs/Model/ListPointDevices200ResponseDevicesInner.md)
- [ListRefunds200Response](docs/Model/ListRefunds200Response.md)
- [ListRefunds200ResponseSource](docs/Model/ListRefunds200ResponseSource.md)
- [ListTerminals200Response](docs/Model/ListTerminals200Response.md)
- [ListTerminals200ResponseTerminalsInner](docs/Model/ListTerminals200ResponseTerminalsInner.md)
- [MediationResolution](docs/Model/MediationResolution.md)
- [MerchantAnalyticsResponse](docs/Model/MerchantAnalyticsResponse.md)
- [MerchantAnalyticsResponseTopCustomersInner](docs/Model/MerchantAnalyticsResponseTopCustomersInner.md)
- [MerchantCreateRequest](docs/Model/MerchantCreateRequest.md)
- [MerchantListResponse](docs/Model/MerchantListResponse.md)
- [MerchantOrder](docs/Model/MerchantOrder.md)
- [MerchantOrderPaymentsInner](docs/Model/MerchantOrderPaymentsInner.md)
- [MerchantResponse](docs/Model/MerchantResponse.md)
- [MerchantUpdateRequest](docs/Model/MerchantUpdateRequest.md)
- [Money](docs/Model/Money.md)
- [Order](docs/Model/Order.md)
- [OrderConfig](docs/Model/OrderConfig.md)
- [OrderConfigOnline](docs/Model/OrderConfigOnline.md)
- [OrderConfigOnlineTransactionSecurity](docs/Model/OrderConfigOnlineTransactionSecurity.md)
- [OrderItem](docs/Model/OrderItem.md)
- [OrderPayer](docs/Model/OrderPayer.md)
- [OrderPayerAddress](docs/Model/OrderPayerAddress.md)
- [OrderPayerIdentification](docs/Model/OrderPayerIdentification.md)
- [OrderPayerPhone](docs/Model/OrderPayerPhone.md)
- [OrderPayment](docs/Model/OrderPayment.md)
- [OrderPaymentMethod](docs/Model/OrderPaymentMethod.md)
- [OrderRefundRequest](docs/Model/OrderRefundRequest.md)
- [OrderRefundRequestTransactionsInner](docs/Model/OrderRefundRequestTransactionsInner.md)
- [OrderRequest](docs/Model/OrderRequest.md)
- [OrderRequestAdditionalInfo](docs/Model/OrderRequestAdditionalInfo.md)
- [OrderRequestAdditionalInfoPayer](docs/Model/OrderRequestAdditionalInfoPayer.md)
- [OrderRequestIntegrationData](docs/Model/OrderRequestIntegrationData.md)
- [OrderSearchResult](docs/Model/OrderSearchResult.md)
- [OrderSearchResultPaging](docs/Model/OrderSearchResultPaging.md)
- [OrderShipment](docs/Model/OrderShipment.md)
- [OrderTransactionPayment](docs/Model/OrderTransactionPayment.md)
- [OrderTransactionPaymentPaymentMethod](docs/Model/OrderTransactionPaymentPaymentMethod.md)
- [OrderTransactionPaymentPaymentMethodTransactionSecurity](docs/Model/OrderTransactionPaymentPaymentMethodTransactionSecurity.md)
- [OrderTransactions](docs/Model/OrderTransactions.md)
- [POS](docs/Model/POS.md)
- [POSRequest](docs/Model/POSRequest.md)
- [Pagination](docs/Model/Pagination.md)
- [Payer](docs/Model/Payer.md)
- [Payment](docs/Model/Payment.md)
- [PaymentAdditionalInfo](docs/Model/PaymentAdditionalInfo.md)
- [PaymentAdditionalInfoPayer](docs/Model/PaymentAdditionalInfoPayer.md)
- [PaymentAdditionalInfoShipments](docs/Model/PaymentAdditionalInfoShipments.md)
- [PaymentAnalyticsResponse](docs/Model/PaymentAnalyticsResponse.md)
- [PaymentAnalyticsResponsePeriod](docs/Model/PaymentAnalyticsResponsePeriod.md)
- [PaymentCard](docs/Model/PaymentCard.md)
- [PaymentFees](docs/Model/PaymentFees.md)
- [PaymentItem](docs/Model/PaymentItem.md)
- [PaymentListResponse](docs/Model/PaymentListResponse.md)
- [PaymentMethod](docs/Model/PaymentMethod.md)
- [PaymentMethodListResponse](docs/Model/PaymentMethodListResponse.md)
- [PaymentMethodStoreRequest](docs/Model/PaymentMethodStoreRequest.md)
- [PaymentPayer](docs/Model/PaymentPayer.md)
- [PaymentRequest](docs/Model/PaymentRequest.md)
- [PaymentResponse](docs/Model/PaymentResponse.md)
- [PaymentSearchResult](docs/Model/PaymentSearchResult.md)
- [PaymentTransactionDetails](docs/Model/PaymentTransactionDetails.md)
- [PaymentUpdateRequest](docs/Model/PaymentUpdateRequest.md)
- [Phone](docs/Model/Phone.md)
- [Preference](docs/Model/Preference.md)
- [PreferenceBackUrls](docs/Model/PreferenceBackUrls.md)
- [PreferenceItem](docs/Model/PreferenceItem.md)
- [PreferencePayer](docs/Model/PreferencePayer.md)
- [PreferencePaymentMethods](docs/Model/PreferencePaymentMethods.md)
- [PreferencePaymentMethodsExcludedPaymentMethodsInner](docs/Model/PreferencePaymentMethodsExcludedPaymentMethodsInner.md)
- [PreferenceRequest](docs/Model/PreferenceRequest.md)
- [PreferenceRequestDifferentialPricing](docs/Model/PreferenceRequestDifferentialPricing.md)
- [PreferenceShipments](docs/Model/PreferenceShipments.md)
- [ProcessTransactionIntentRequest](docs/Model/ProcessTransactionIntentRequest.md)
- [ProcessTransactionIntentRequestPointOfInteraction](docs/Model/ProcessTransactionIntentRequestPointOfInteraction.md)
- [ProcessTransactionIntentRequestTransaction](docs/Model/ProcessTransactionIntentRequestTransaction.md)
- [Refund](docs/Model/Refund.md)
- [RefundListResponse](docs/Model/RefundListResponse.md)
- [RefundRequest](docs/Model/RefundRequest.md)
- [RefundResponse](docs/Model/RefundResponse.md)
- [ReportConfig](docs/Model/ReportConfig.md)
- [ReportConfigColumnsInner](docs/Model/ReportConfigColumnsInner.md)
- [ReportConfigFrequency](docs/Model/ReportConfigFrequency.md)
- [ReportConfigSftpInfo](docs/Model/ReportConfigSftpInfo.md)
- [ReportEntry](docs/Model/ReportEntry.md)
- [ReportListResult](docs/Model/ReportListResult.md)
- [ReportRequest](docs/Model/ReportRequest.md)
- [ReportTask](docs/Model/ReportTask.md)
- [SaveCardRequest](docs/Model/SaveCardRequest.md)
- [SearchPOS200Response](docs/Model/SearchPOS200Response.md)
- [SearchPreferences200Response](docs/Model/SearchPreferences200Response.md)
- [SearchStores200Response](docs/Model/SearchStores200Response.md)
- [SendMessageRequest](docs/Model/SendMessageRequest.md)
- [Store](docs/Model/Store.md)
- [StoreRequest](docs/Model/StoreRequest.md)
- [StoreRequestBusinessHours](docs/Model/StoreRequestBusinessHours.md)
- [StoreRequestBusinessHoursMondayInner](docs/Model/StoreRequestBusinessHoursMondayInner.md)
- [StoreRequestLocation](docs/Model/StoreRequestLocation.md)
- [StoredPaymentMethodResponse](docs/Model/StoredPaymentMethodResponse.md)
- [Subscription](docs/Model/Subscription.md)
- [SubscriptionCreateRequest](docs/Model/SubscriptionCreateRequest.md)
- [SubscriptionPlan](docs/Model/SubscriptionPlan.md)
- [SubscriptionPlanRequest](docs/Model/SubscriptionPlanRequest.md)
- [SubscriptionPlanRequestPaymentMethodsAllowed](docs/Model/SubscriptionPlanRequestPaymentMethodsAllowed.md)
- [SubscriptionRequest](docs/Model/SubscriptionRequest.md)
- [SubscriptionResponse](docs/Model/SubscriptionResponse.md)
- [SubscriptionSearchResult](docs/Model/SubscriptionSearchResult.md)
- [SubscriptionSummarized](docs/Model/SubscriptionSummarized.md)
- [SubscriptionUpdateRequest](docs/Model/SubscriptionUpdateRequest.md)
- [UpdateAdvancedPaymentRequest](docs/Model/UpdateAdvancedPaymentRequest.md)
- [UpdateCardRequest](docs/Model/UpdateCardRequest.md)
- [UpdateCardRequestCardholder](docs/Model/UpdateCardRequestCardholder.md)
- [UpdateChargebackRequest](docs/Model/UpdateChargebackRequest.md)
- [UpdateChargebackRequestFilesInner](docs/Model/UpdateChargebackRequestFilesInner.md)
- [UpdateOrderTransactionRequest](docs/Model/UpdateOrderTransactionRequest.md)
- [UpdateTerminalOperationModeRequest](docs/Model/UpdateTerminalOperationModeRequest.md)
- [UpdateTerminalOperationModeRequestTerminalsInner](docs/Model/UpdateTerminalOperationModeRequestTerminalsInner.md)
- [UploadShippingEvidenceRequest](docs/Model/UploadShippingEvidenceRequest.md)
- [ValidateWalletCoupon200Response](docs/Model/ValidateWalletCoupon200Response.md)
- [ValidateWalletCouponRequest](docs/Model/ValidateWalletCouponRequest.md)
- [ValidationResponse](docs/Model/ValidationResponse.md)
- [ValidationResponseErrorsInner](docs/Model/ValidationResponseErrorsInner.md)
- [WebhookEvent](docs/Model/WebhookEvent.md)
- [WebhookEventListResponse](docs/Model/WebhookEventListResponse.md)
- [WebhookNotification](docs/Model/WebhookNotification.md)
- [WebhookNotificationData](docs/Model/WebhookNotificationData.md)
- [WebhookSignatureHeader](docs/Model/WebhookSignatureHeader.md)

## Authorization

Authentication schemes defined for the API:
### bearerAuth

- **Type**: Bearer authentication

### publicKey

- **Type**: API key
- **API key parameter name**: X-Public-Key
- **Location**: HTTP header


### mercadopagoOAuth

- **Type**: `OAuth`
- **Flow**: `accessCode`
- **Authorization URL**: `https://auth.mercadopago.com/authorization`
- **Scopes**: 
    - **read**: Read access to account data
    - **write**: Write access (create payments, orders)
    - **offline_access**: Issue refresh tokens for long-lived access

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
    - Generator version: `7.27.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
