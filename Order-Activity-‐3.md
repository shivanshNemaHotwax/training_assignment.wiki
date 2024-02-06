Problem:
Order Id: HWMDEMO1001
Order Status: Cancelled
Order Items: any two products from catalog.
Order Items Status: Cancelled
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: FEDEX Ground
Billing Method: COD
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080

Solution:

```sql
<entity-engine-xml> 

<OrderHeader orderId = "HWMDEMO1002"  orderTypeId ="SALES_ORDER"  orderDate="2024-02-05 16:49:27.392"  entryDate ="2024-02-05 16:49:27.392"  statusId ="ORDER_CANCELLED"  createdBy ="shivansh@21" />

<OrderRole orderId = "HWMDEMO1002" partyId ="PARTY_001" roleTypeId ="CUSTOMER"/>

<OrderItem orderId="HWMDEMO1002" orderItemSeqId="001" productId="FORKLIFT_BATTERY" quantity="2.000000" statusId="ITEM_CANCELLED" unitPrice="100.000"/> 

<OrderItem orderId="HWMDEMO1002" orderItemSeqId="002"  productId="GZ-2644" quantity="2.000000" statusId="ITEM_CANCELLED"  
unitPrice="300.000"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1002"/> 

<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1002"/>

<OrderContactMech contactMechId="CONTACT_MECH_002" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1002"/> 

<OrderContactMech contactMechId="CONTACT_MECH_003" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1002"/> 

<OrderItemShipGroup carrierPartyId="FEDEX" orderId="HWMDEMO1002" shipGroupSeqId="001" shipmentMethodTypeId="GROUND"/>

<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="001" quantity="2.000000" shipGroupSeqId="001"/> 

<OrderItemShipGroupAssoc orderId="HWMDEMO1002" orderItemSeqId="002" quantity="2.000000" shipGroupSeqId="001"/>  
<PaymentMethod partyId="PARTY_001" paymentMethodId="CASH_001" paymentMethodTypeId="CASH"/> 

<OrderPaymentPreference createdByUserLogin="shivansh@21" orderId="HWMDEMO1002" orderPaymentPreferenceId="OPP_02" paymentMethodId="CASH_001" paymentMethodTypeId="CASH" />


</entity-engine-xml>
```