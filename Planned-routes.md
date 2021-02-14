# Planned routes

Here is the list of planned routes for the application. They are based on the [use-cases](Use-cases) and the [main classes diagram](Main-classes-diagram)

## Simplified version


 - `/accounts`
   - **`POST`**
   - `/:accountId`
     - `/accessPasses`
       - **`POST`**
       - **`GET`**
     - `/bills`
       - **`GET`**
       - `/:billNumber`
         - `/pay`
           - **`POST`**
 - `/elevatorAccess`
   - `/:accessPassCode`
     - `/goUp`
       - **`POST`**
     - `/goDown`
       - **`POST`**
 - `/reports`
   - **`GET`**

## Full version

 - `/accounts`
   - **`POST`**
     - Based on the [user creation use-case](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-User-creation#user-creation)
     - Creates an account and a user for the application
     - Receives user information as JSON
     - Responds 201 CREATED when successful
     - Responds 400 BAD REQUEST when received data is invalid
     - Responds 409 BAD CONFLICT when received data is invalid
     - Responds `/accounts/:accountId` as a header location when successful
   - `/:accountId`
     - `/accessPasses`
       - **`POST`**
         - Based on the [access pass creation use-cases](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Access-pass-creation)
         - Creates an access pass and adds it the user
         - Creates a bill for buying an access pass and adds it to the access pass
         - Receives access pass information as JSON
         - Responds 201 CREATED when successful
         - Responds 400 BAD REQUEST when received data is invalid
         - Responds 404 NOT FOUND when account ID is non existent
         - Responds `/accounts/:accountId/accessPasses/:accessPassCode` as a header location when successful
       - **`GET`**
         - Based on the [access passes listing use-case](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Access-pass-creation#access-passes-listing)
         - Responds 200 OK when successful
         - Responds 404 NOT FOUND when account ID is non existent
         - Responds the list of access passes owned by the user as JSON 
     - `/bills`
       - **`GET`**
         - Based on the [bills listing use-case](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Bill-payment#bills-listing)
         - Responds 200 OK when successful
         - Responds 404 NOT FOUND when account ID is non existent
         - Responds the list of bills owned by the user as JSON 
       - `/:billNumber`
         - `/pay`
           - **`POST`**
             - Based on the [bill payment use-case](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Bill-payment#paying-a-bill)
             - Receives amount to pay as JSON
             - Responds 200 OK when successful
             - Responds 400 BAD REQUEST if given amount to pay is invalid
             - Responds 404 NOT FOUND when account ID or bill number is non existent
             - Responds updated bill as JSON
 - `/elevatorAccess`
   - `/:accessPassCode`
     - `/goUp`
       - **`POST`**
         - Based on the [elevator access use-case to go up](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Elevator-access#going-up)
         - Receives date as JSON
         - Responds 200 OK when successful
         - Responds 400 BAD REQUEST if given date is invalid
         - Responds 403 FORBIDDEN when access pass do not cover given date or user is already up in the station
         - Responds 404 NOT FOUND when access pass code is non existent
     - `/goDown`
       - **`POST`**
         - Based on the [elevator access use-case to go down](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Elevator-access#going-down)
         - Receives date as JSON
         - Responds 200 OK when successful
         - Responds 400 BAD REQUEST if given date is invalid
         - Responds 403 FORBIDDEN when access pass do not cover given date or user is already up down on Earth
         - Responds 404 NOT FOUND when access pass code is non existent
 - `/reports`
   - **`GET`**
     - Based on the [event reporting use-cases](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Event-reporting)
     - Requires authentication
     - Receives metrics, year and scope as obligatory query parameters
     - Receives dimensions, month and aggregations as optional query parameters
     - Responds 200 OK when successful
     - Responds 400 BAD REQUEST when one or many received query parameters are invalid or missing
     - Responds 401 UNAUTHORIZED when authentication is incorrect
     - Responds list of report periods as JSON