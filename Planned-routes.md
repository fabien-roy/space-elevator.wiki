# Planned routes

Here is the list of planned routes for the application. They are based on the [use-cases](Use-cases) and the [main classes diagram](Main-classes-diagram)

## Simplified version


 - `/accounts`
   - **`POST`**
   - `/:accountId`
     - `/accessPasses`
       - **`POST`**
       - **`GET`**
       - `/:accessPassCode`
         - `/use`
           - **`POST`**
     - `/bills`
       - **`GET`**
       - `/:billNumber`
         - `/pay`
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
         - Responds 404 BAD REQUEST when account ID is non existent
         - Responds `/accounts/:accountId/accessPasses/:accessPassCode` as a header location when successful
       - **`GET`**
         - Based on the [access passes listing use-case](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Access-pass-creation#access-passes-listing)
         - Responds 200 OK when successful
         - Responds 404 BAD REQUEST when account ID is non existent
         - Responds the list of access passes owned by the user as JSON 
       - `/:accessPassCode`
         - `/use`
           - **`POST`**
             - Based on the [elevator access use-cases](https://github.com/ExiledNarwal28/space-elevator/wiki/Use-cases-:-Elevator-access)
             - TODO
     - `/bills`
       - **`GET`**
         - TODO
       - `/:billNumber`
         - `/pay`
           - **`POST`**
             - TODO
 - `/reports`
   - **`GET`**
     - TODO