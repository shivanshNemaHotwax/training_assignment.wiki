Problem:
Order Id: HWMDEMO1001
Order Status: Completed
Order Items: any two products from catalog.
Order Items Status: Completed
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
307 W 200 S
Suite 4003
Salt Lake City, UT
Zip: 84101
Phone: 888.405.2667
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - AMEX
Billing Address:
HotWax Media Inc.
307 W 200 S
Suite 4003
Salt Lake City, UT
Zip: 84101
Phone: 888.405.2667

OrderShipment:

shipmentId: HwmDemo1000


Solution:

```xml
<entity-engine-xml> 

<OrderHeader orderId = "HWMDEMO1003"  orderTypeId ="SALES_ORDER"  orderDate="2024-02-05 16:49:27.392"  entryDate ="2024-02-05 16:49:27.392"  statusId ="ORDER_COMPLETED" />

<OrderRole orderId = "HWMDEMO1003" partyId ="PARTY_001" roleTypeId ="CUSTOMER"/>

<OrderItem orderId="HWMDEMO1003" orderItemSeqId="001" productId="FORKLIFT_BATTERY" quantity="1" statusId="ITEM_COMPLETED" unitPrice="100.000"/> 

<OrderItem orderId="HWMDEMO1003" orderItemSeqId="002"  productId="GZ-2644" quantity="1" statusId="ITEM_COMPLETED"  
unitPrice="300.000"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1003"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1003"/>

<OrderContactMech contactMechId="CONTACT_MECH_002" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1003"/> 

<OrderContactMech contactMechId="CONTACT_MECH_003" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1003"/> 

<OrderItemShipGroup carrierPartyId="UPS" orderId="HWMDEMO1003" shipGroupSeqId="001" shipmentMethodTypeId="GROUND"/>

<OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="001" quantity="1" shipGroupSeqId="001"/> 

<OrderItemShipGroupAssoc orderId="HWMDEMO1003" orderItemSeqId="002" quantity="1" shipGroupSeqId="001"/>  

<CreditCard cardType="AMEX" expireDate="02/2100" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CREDIT_001"/>

<OrderPaymentPreference orderId="HWMDEMO1003" orderPaymentPreferenceId="OPP_03" paymentMethodId="CREDIT_001" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_SETTLED"/>

<Shipment destinationContactMechId="CONTACT_MECH_001" partyIdTo="PARTY_001" primaryOrderId="HWMDEMO1003" primaryShipGroupSeqId="001" shipmentId="HwmDemo1000" shipmentTypeId="OUTGOING_SHIPMENT" statusId="SHIPMENT_SHIPPED"/> 

<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="001" quantity="1" shipGroupSeqId="001" shipmentId="HwmDemo1000" shipmentItemSeqId="001"/>

<OrderShipment orderId="HWMDEMO1003" orderItemSeqId="002" quantity="1" shipGroupSeqId="001" shipmentId="HwmDemo1000" shipmentItemSeqId="002"/>

<ShipmentItem shipmentId="HwmDemo1000" shipmentItemSeqId="001" productId="FORKLIFT_BATTERY" quantity=”1”/>

<ShipmentItem shipmentId="HwmDemo1000" shipmentItemSeqId="002" productId="GZ-2644"  quantity=”1”/>

</entity-engine-xml>

```