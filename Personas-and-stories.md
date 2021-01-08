# Personas and stories

Please refer to the [functionalities](Functionalities) as stories and personas are their continuation.

## Personas

### Bob - User of passes

 - Wants to use the space elevator for one-time uses
 - Wants to use the space elevator for periodic uses
 - Wants (?) to pay their bills

### Alice - Administrator of the elevator

 - Wants to create reports of user creation
 - Wants to create reports of access pass creation
 - Wants to create reports of bill payments
 - Wants to create reports of elevator usage
 - Wants nobody else to access reports creation

## Stories

### Adventure 1 : User creation

#### Story 1 : User creation

Bob wants to create a user. They enter the following information : 

 - Email address
 - Full name
 - Height in centimeters
 - Weight in kilograms

Bob wants to receive an email confirming their user creation.

### Adventure 2 : Access pass creation

#### Story 1 : One-time use access pass creation

Bob wants to buy a one-time use access pass. This pass allows Bob to enter and leave the space station using the elevator. To create this pass they need to : 

 - Specify this is a one-time use access pass

Bob then expects to receive an access pass code, which will be used to access the elevator. This action creates a bill to Bob. Bob wants to receive an email confirming their bill creation.

#### Story 2 : Periodic access pass creation for a single date

Bob wants to buy a periodic access pass for a single date. This pass allows Bob to enter and leave the space station using the elevator anytime they want within the given date. They enter the following information : 

 - Date for access pass

Bob then expects to receive an access pass code, which will be used to access the elevator. This action creates a bill to Bob. Bob wants to receive an email confirming their bill creation.

#### Story 3 : Periodic access pass creation for many dates

Bob wants to buy a periodic access pass for a many dates. This pass allows Bob to enter and leave the space station using the elevator anytime they want within the given dates. They enter the following information : 

 - Dates for access pass

Bob then expects to receive an access pass code, which will be used to access the elevator. This action creates a bill to Bob. Bob wants to receive an email confirming their bill creation.

#### Story 4 : Periodic access pass creation for a week

Bob wants to buy a periodic access pass for a week. This pass allows Bob to enter and leave the space station using the elevator anytime they want within the given week. They enter the following information : 

 - Week for access pass

Bob then expects to receive an access pass code, which will be used to access the elevator. This action creates a bill to Bob. Bob wants to receive an email confirming their bill creation.

#### Story 5 : Periodic access pass creation for a month

Bob wants to buy a periodic access pass for a month. This pass allows Bob to enter and leave the space station using the elevator anytime they want within the given month. They enter the following information : 

 - Month for access pass

Bob then expects to receive an access pass code, which will be used to access the elevator. This action creates a bill to Bob. Bob wants to receive an email confirming their bill creation.

#### Story 6 : Listing access passes

Bob wants to know which access passe they own. Access passes that are not available anymore must be at the end. Other access passes must be ordered by date (earliest not-passed date for many dates and start date for week and month).

### Adventure 3 : Elevator access

#### Story 1 : Going up

Bob wants to use their access pass to ascend. They enter only the access pass code.

Of course, Bob can only ascend if they are on Earth.

#### Story 2 : Going down

Bob wants to use their access pass to descend. They enter only the access pass code.

Of course, Bob can only descend if they are up in the station.

### Adventure 4 : Bill payment

#### Story 1 : Paying a bill

Bob wants (?) to pay their bill. To do so, they only enter the bill number. They only need to enter the amount to pay.

#### Story 2 : Listing bills

Bob wants to list their bills. Bills must be ordered by date. Paid bills are placed at the bottom.

### Adventure 5 : Event reporting

Annie wants to report events happening in the app. For this, they want to use a scope-period-metric-dimension style reporting.

All reports can be displayed as : 

 - For a period of given year or month
 - Scoped daily, weekly, monthly, quarterly or yearly
 - Aggregated by maximum, minimum, average and median

#### Story 1 : User creation reporting

Annie wants a report of user creation by date. This can be displayed as : 

 - Dimensioned by if they have a bill or not
 - Dimensioned by if a bill has payment or not
 - Dimensioned by if a bill was fully paid or not

#### Story 2 : Access pass creation reporting

Annie wants a report of access pass creation by date. This can be displayed as : 

 - Dimensioned by period type
 - Dimensioned by if a bill has payment or not
 - Dimensioned by if a bill was fully paid or not

#### Story 3 : Bill creation reporting

Annie wants a report of bill creation by date. This can be displayed as : 

 - Dimensioned by bill reason
 - Dimensioned by if bill has payments or not
 - Dimensioned by if bill is fully paid or not

#### Story 4 : Bill payment reporting

Annie wants a report of bill payment by date. This can be displayed as : 

 - Dimensioned by if bill is fully paid or not

#### Story 5 : Elevator usage reporting

Annie wants a report of elevator usage by date. This can be displayed as : 

 - Dimensioned by if usage is for going up or down