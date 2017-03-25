## API Details

* Place a new Delivery Request  
******POST****** - /api/v2/clients/requests

* Cancel Delivery Request  
******PUT******  - /api/v2/clients/requests/cancel_order 

* Get details of Delivery Request  
******GET******  - /api/v2/clients/requests/:awb_number

* Get details of Bulk Delviery Requests  
******POST****** - /api/v2/clients/requests/bulk_query

* Check If Pincode is Serviceable  
******GET******  - /api/v2/clients/requests/check_serviceable_pincodes/:pincode

* List of All Serviceable Pincodes  
******GET******  - /api/v2/clients/requests/serviceable_pincodes
