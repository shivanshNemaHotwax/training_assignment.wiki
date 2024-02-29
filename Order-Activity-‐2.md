Problem:
Order Id: HWMDEMO1001
Order Status: Approved
Order Items: any two products from catalog.
Order Items Status: Approved
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT,USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - Discover
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080

Solution:
```xml
<entity-engine-xml> 

<OrderHeader orderId = "HWMDEMO1001"  orderTypeId ="SALES_ORDER"  orderDate="2024-02-05 16:49:27.392"  entryDate ="2024-02-05 16:49:27.392"  statusId ="ORDER_APPROVED"  createdBy ="shivansh@21" />

<OrderRole orderId = "HWMDEMO1001" partyId ="PARTY_001" roleTypeId ="CUSTOMER"/>

<OrderItem orderId="HWMDEMO1001" orderItemSeqId="001" productId="FORKLIFT_BATTERY" quantity="2.000000" statusId="ITEM_APPROVED" unitPrice="100.000"/> 

<OrderItem orderId="HWMDEMO1001" orderItemSeqId="002"  productId="GZ-2644" quantity="2.000000" statusId="ITEM_APPROVED"  
unitPrice="300.000"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1001"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1001"/>

<OrderContactMech contactMechId="CONTACT_MECH_002" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1001"/> 

<OrderContactMech contactMechId="CONTACT_MECH_003" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1001"/> 

<OrderItemShipGroup carrierPartyId="UPS" orderId="HWMDEMO1001" shipGroupSeqId="001" shipmentMethodTypeId="GROUND"/>

<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="001" quantity="2.000000" shipGroupSeqId="001"/> 

<OrderItemShipGroupAssoc orderId="HWMDEMO1001" orderItemSeqId="002" quantity="2.000000" shipGroupSeqId="001"/>  
<CreditCard cardType="DISCOVER" expireDate="02/2100" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CREDIT_001"/>

<OrderPaymentPreference createdByUserLogin="shivansh@21" orderId="HWMDEMO1001" orderPaymentPreferenceId="OPP_001" paymentMethodId="CREDIT_001" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>

</entity-engine-xml>
```

