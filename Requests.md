This endpoint is used to place a new delivery request in our forward delivery system. It takes customer, pickup address, rto/rts and product specific details as parameters.

# Sample Request

	{  
		"client_order_id": "66967604933444",  
		"awb_number": "SFXE220250035SK",  
		"pincode": 110009,  
		"customer_name": "javed",  
		"customer_phone": "909090990",  
		"customer_address": "5811 Jones Street Londonderry, NH 03053",  
		"c_city": "Okhla",  
		"c_state": "New Delhi",  
		"declared_value": 1000,  
		"cod_amount": 800,  
		"deliver_type": "COD",  
		"pickup_address_attributes": {  
		"address": "Khasra No. 93/5 94/1 Phirni Road Vill- Mundka New Delhi  
		Delhi",  
			"pincode": 411026  
		},  
		"rto_attributes": {  
			"name": "Rishav Telecom",  
			"city": "Ludhiana",  
			"state": "Punjab",  
			"contact_no": "9089898789",  
			"address": "sec-24 poc-25 Hno-76 Shiv mandir",
			"pincode": 110009
		},
		"rts_attributes": {
			"name": "Rishav Telecom",
			"city": "Ludhiana",
			"state": "Punjab",
			"contact_no": "9089898789",
			"address": "sec-24 poc-25 Hno-76 Shiv mandir",
			"pincode": 110009
		},
		 "return_type_if_not_delivered": "return_to_origin"
		"skus_attributes": [{
			"product_name": "xyz",
			"client_sku_id": "SC45634"
		}]
	}


# Sample Response

	{
		"message": "Success",
		"client_request": {
			"id": 29318,
			"client_order_id": "66967604933444",
			"awb_number": "SFXE220250035SK",
			"customer_name": "javed",
			"pincode": 110009,
			"customer_phone": "909090990",
			"customer_address": "5811 Jones Street Londonderry, NH 03053",
			"c_city": "Okhla",
			"c_state": "New Delhi",
			"declared_value": 1000,
			"cod_amount": 800,
			"deliver_type": "COD",
			"client": 8,
			"pickup_address": {
			"pincode": 411026,
				"id": 26269,
				"address": "Khasra No. 93/5 94/1 Phirni Road Vill- Mundka New Delhi Delhi"
			},
			"rto": {
				"city": "Ludhiana",
				"name": "Rishav Telecom",
				"pincode": "110009",
				"contact_no": "9089898789",
				"address": "sec-24,",
				"id": 26269
			},
			"skus": [{
				"client_sku_id": "SC45634",
				"price": null,
				"id": 26267,
				"product_name": "xyz"
			}],
			"delivery_request_state_histories": [{
				"comment": null,
				"scan": "Assigned to Shadowfax",
				"scan_time": "11:13",
				"created_at": "2016-04-15T11:50:13Z",
				"scan_date": "2016-04-15",
				"delivery_request_id": 29318,
				"updated_at": "2016-04-15T11:50:13Z",
				"state": "New",
				"attempt_number": 0,
				"id": 420835
			}]
		}
	}


# Details

	● client_order_id​(String) : Order Number (Mandatory)
	● awb_number​(String) : Awb Number provided by you (Mandatory , Assigned
	to you from shadowfax.)
	● pincode​ (Integer) : 6 digit valid pincode (Mandatory)
	● customer_name ​(string) :
	● customer_phone​ (String) : 10(minimum) digit phone number
	● customer_address​ (String) : (Mandatory)
	● c_city​ (String) : customer city (Mandatory)
	● c_state​ (String) : customer state (Mandatory)
	● declared_value​ (Integer) : (Mandatory)
	● cod_amount ​(Integer) : (Mandatory)
	● deliver_type​ (String) : either COD or Prepaid (Mandatory)
	● rto_attributes​ (Json Object): OPTIONAL Object containing following fields
		o address (String) : (Mandatory)
		o city (string) : (Mandatory)
		o pincode (Integer) : 6 digit valid pincode (Mandatory)
		o name (String) : (Mandatory)
		o contact_no (String): 10(minimum) digit phone number (Mandatory)
		o state (String) : (Mandatory)
	● rts_attributes​ (Json Object): OPTIONAL Object containing following fields
		o address (String) : (Mandatory)
		o city (string) : (Mandatory)
		o pincode (Integer) : 6 digit valid pincode (Mandatory)
		o name (String) : (Mandatory)
		o contact_no (String): 10(minimum) digit phone number (Mandatory)
		o state (String) : (Mandatory)
	● return_type_if_not_delivered ​(String): String containing either of these 2
	values (Mandatory)
		o return_to_origin
		o return_to_seller
		If return_to_origin is specified, rto_attributes object is Mandatory.
		Conversely, if return_to_seller is specified, rts_attributes object is
		Mandatory.
	● pickup_address_attributes​ (Json Object) : Object containing following fields
		o address (String) : (Mandatory)
		o pincode (Integer) : 6 digit valid pincode (Mandatory)
	● skus_attributes ​(Array) : Array of json objects. This can have multiple skus
	but the array should contain atleast one valid sku object. Sku object has
	following fields
		o product_name (String): Name of the product to be deliver
		o client_sku_id (String): Sku Id provided by you if any (not mandatory)

# Sample Error Response
	 {"message": "Invalid Client"} (if token is not valid)
	 {"errors": "awb_number: [This field must be unique]”} (in case of errors in
	delivery request details, field name with error description)
