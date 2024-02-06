Problem:

Order Id: HWMDEMO1000
Order Status: Created
Order Items: any two products from catalog.
Order Items Status: Created
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - Visa 4111 1111 1111 1111
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080



Solution:

`<entity-engine-xml>`
`<Party partyId = "PARTY_001" partyTypeId = "PERSON"/>`

`<Person partyId ="PARTY_001" firstName="Mark" lastName ="Tailor" />`

`<PartyRole partyId="PARTY_001" roleTypeId="CUSTOMER"/> `

`<userLogin currentPassword="!@#$%^&*" disabledDateTime="2024-02-29 00:00:00.0" enabled="Y"  partyId="PARTY_001" passwordHint="12345678" requirePasswordChange="N" userLoginId="shivansh@21"/> `

`<OrderHeader orderId = "HWMDEMO1000" `
`orderTypeId ="SALES_ORDER" `
`orderDate="2024-02-05 16:49:27.392" `
`entryDate ="2024-02-05 16:49:27.392" `
`statusId ="ORDER_CREATED" `
`createdBy ="shivansh@21" />`

`<OrderRole orderId = "HWMDEMO1000" partyId ="PARTY_001" roleTypeId ="CUSTOMER"/>`

`<OrderItem orderId="HWMDEMO1000" orderItemSeqId="001" productId="FORKLIFT_BATTERY" quantity="2.000000" statusId="ITEM_CREATED" unitPrice="100.000"/> `

`<OrderItem orderId="HWMDEMO1000" orderItemSeqId="002" `
`productId="GZ-2644" quantity="2.000000" statusId="ITEM_CREATED"  unitPrice="300.000"/> `

`<ContactMech contactMechId="CONTACT_MECH_001" contactMechTypeId="POSTAL_ADDRESS"/> `

`<PostalAddress address1="HotWax Media Inc." city="Salt Lake City" cityGeoId="UT" contactMechId="CONTACT_MECH_001" countryGeoId="USA" countyGeoId="USA" postalCode="84101"/> `

`<PartyContactMech contactMechId="CONTACT_MECH_001" fromDate="2024-02-05 00:00:00.0" partyId="PARTY_001"/> `

`<PartyContactMechPurpose contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="SHIPPING_LOCATION" fromDate="2024-02-05 18:21:34.841" partyId="PARTY_001" /> `

`<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="SHIPPING_LOCATION" orderId="HWMDEMO1000"/> `

`<PartyContactMechPurpose contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="BILLING_LOCATION" fromDate="2024-02-05 00:00:00.0" partyId="PARTY_001"/> `

`<OrderContactMech contactMechId="CONTACT_MECH_001" contactMechPurposeTypeId="BILLING_LOCATION" orderId="HWMDEMO1000"/>`

`<ContactMech contactMechId="CONTACT_MECH_002" contactMechTypeId="TELECOM_NUMBER" /> `

`<PartyContactMech contactMechId="CONTACT_MECH_002" fromDate="2024-02-05 00:00:00.0" partyId="PARTY_001"/> `

`<TelecomNumber areaCode="736" contactMechId="CONTACT_MECH_002" contactNumber="4080" countryCode="877" /> `

`<PartyContactMechPurpose contactMechId="CONTACT_MECH_002" contactMechPurposeTypeId="PHONE_SHIPPING" fromDate="2024-02-05 00:00:00.0" partyId="PARTY_001"/> `

`<OrderContactMech contactMechId="CONTACT_MECH_002" contactMechPurposeTypeId="PHONE_SHIPPING" orderId="HWMDEMO1000"/> `

 `<ContactMech contactMechId="CONTACT_MECH_003" contactMechTypeId="EMAIL_ADDRESS" infoString="mark.tailor@hotwaxmedia.com" lastUpdatedStamp="2024-02-05 20:06:19.421" lastUpdatedTxStamp="2024-02-05 20:06:19.42"/> `

`<OrderContactMech contactMechId="CONTACT_MECH_003" contactMechPurposeTypeId="ORDER_EMAIL" orderId="HWMDEMO1000"/> `

`<PartyContactMech contactMechId="CONTACT_MECH_003" fromDate="2024-02-04 00:00:00.0" partyId="PARTY_001"/>`

`<OrderItemShipGroup carrierPartyId="UPS" orderId="HWMDEMO1000" shipGroupSeqId="001" shipmentMethodTypeId="GROUND"/>`

`<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="001" quantity="2.000000" shipGroupSeqId="001"/> `

`<OrderItemShipGroupAssoc orderId="HWMDEMO1000" orderItemSeqId="002" quantity="2.000000" shipGroupSeqId="001"/> `

`<PaymentMethod partyId="PARTY_001" paymentMethodId="CREDIT_001" paymentMethodTypeId="CREDIT_CARD"/> `

`<CreditCard cardNumber="4111111111111111" cardType="CCT_VISA" expireDate="02/2100" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="CREDIT_001"/>`

`<OrderPaymentPreference createdByUserLogin="shivansh@21" orderId="HWMDEMO1000" orderPaymentPreferenceId="OPP_001" paymentMethodId="CREDIT_001" paymentMethodTypeId="CREDIT_CARD" statusId="PAYMENT_AUTHORIZED"/>`

`</entity-engine-xml>`
