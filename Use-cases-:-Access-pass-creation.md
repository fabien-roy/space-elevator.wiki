# Use-cases : Access pass creation

Please refer to the [stories](Personas-and-stories) as use-cases are their continuation.

## One-time use access pass creation

<table>
  <tr>
    <th colspan=3>One-time use access pass creation</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user creates a one-time use access pass to use the elevator</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>After a successful access pass creation, an email is sent to the user containing their access pass code. Also, an associated bill is added to the account.</td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>Enter account ID</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Enter period type : 
<pre lang=json>
{
  "periodType": string
}
</pre>
      Example : 
<pre lang=json>
{
  "periodType": "oneTimeUse"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Respond newly created access pass code as a location header.</td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "ACCOUNT_NOT_FOUND",
  "description": "Account with ID {{accountId}} not found"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      Bad value for period type. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_PERIOD_TYPE",
  "description": "Period type must be one of : oneTimeUse, dates, week or month"
}
</pre>
    </td>
  </tr>
</table>

## Dates access pass creation

<table>
  <tr>
    <th colspan=3>Dates access pass creation</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user creates an access pass for given dates to use the elevator</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>After a successful access pass creation, an email is sent to the user containing their access pass code. Also, an associated bill is added to the account.</td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>Enter account ID</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Enter period type and dates : 
<pre lang=json>
{
  "periodType": string,
  "dates": array of strings
}
</pre>
      Example : 
<pre lang=json>
{
  "periodType": "dates",
  "dates": [
    "2021-12-01",
    "2021-12-02",
  ]
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Validate the user do not already have an access pass for given dates (with dates, week or month access passes)</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Respond newly created access pass code as a location header.</td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "ACCOUNT_NOT_FOUND",
  "description": "Account with ID {{accountId}} not found"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      Bad value for period type. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_PERIOD_TYPE",
  "description": "Period type must be one of : oneTimeUse, dates, week or month"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      Empty array for dates. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_DATES",
  "description": "Dates array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2d</td>
    <td>
       Invalid date format. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DATE_FORMAT",
  "description": "Date must be of format yyyy-MM-dd, such as 2021-12-01"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2e</td>
    <td>
       Repeated dates in array. The following is returned : 
<pre lang=json>
{
  "error": "REPEATED_DATES",
  "description": "Dates in array must not be unique"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2f</td>
    <td>
       One of the dates is in the past. The following is returned : 
<pre lang=json>
{
  "error": "DATE_IN_THE_PAST",
  "description": "Dates in array must not be in the past."
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3g</td>
    <td>
       An access pass associated to the account already covers one of the given dates. The following is returned : 
<pre lang=json>
{
  "error": "PERIOD_ALREADY_COVERED",
  "description": "Access pass {{accessPassCode}} already covers the given period"
}
</pre>
    </td>
  </tr>
</table>

## Week access pass creation

<table>
  <tr>
    <th colspan=3>Week access pass creation</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user creates an access pass for given week to use the elevator</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>After a successful access pass creation, an email is sent to the user containing their access pass code. Also, an associated bill is added to the account.</td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>Enter account ID</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Enter period type, week number and year : 
<pre lang=json>
{
  "periodType": string,
  "weekNumber": integer,
  "year": integer
}
</pre>
      Example : 
<pre lang=json>
{
  "periodType": "week",
  "weekNumber": 30,
  "year": 2021
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Validate the user do not already have an access pass for given week (with week or month access passes)</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Respond newly created access pass code as a location header.</td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "ACCOUNT_NOT_FOUND",
  "description": "Account with ID {{accountId}} not found"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      Bad value for period type. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_PERIOD_TYPE",
  "description": "Period type must be one of : oneTimeUse, dates, week or month"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      Invalid week for given week number and year. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_WEEK",
  "description": "Week number and year are not valid : refer to ISO week date format"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2d</td>
    <td>
       Week is in the past. The following is returned : 
<pre lang=json>
{
  "error": "WEEK_IN_THE_PAST",
  "description": "Week must not be in the past."
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
       An access pass associated to the account already covers one of the given week. The following is returned : 
<pre lang=json>
{
  "error": "PERIOD_ALREADY_COVERED",
  "description": "Access pass {{accessPassCode}} already covers the given period"
}
</pre>
    </td>
  </tr>
</table>

## Month access pass creation

<table>
  <tr>
    <th colspan=3>Month access pass creation</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user creates an access pass for given month to use the elevator</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>After a successful access pass creation, an email is sent to the user containing their access pass code. Also, an associated bill is added to the account.</td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>Enter account ID</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Enter period type, month and year : 
<pre lang=json>
{
  "periodType": string,
  "month": string,
  "year": integer
}
</pre>
      Example : 
<pre lang=json>
{
  "periodType": "month",
  "month": "july",
  "year": 2021
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Validate the user do not already have an access pass for given week (with month access passes)</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Respond newly created access pass code as a location header.</td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "ACCOUNT_NOT_FOUND",
  "description": "Account with ID {{accountId}} not found"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      Bad value for period type. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_PERIOD_TYPE",
  "description": "Period type must be one of : oneTimeUse, dates, week or month"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      Bad value for month. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_MONTH",
  "description": "Month should be one of {{availableMonths}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2d</td>
    <td>
      Invalid year. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_YEAR",
  "description": "Invalid year number"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2e</td>
    <td>
      Month is in the past. The following is returned : 
<pre lang=json>
{
  "error": "MONTH_IN_THE_PAST",
  "description": "Month must not be in the past."
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3f</td>
    <td>
       An access pass associated to the account already covers one of the given month. The following is returned : 
<pre lang=json>
{
  "error": "PERIOD_ALREADY_COVERED",
  "description": "Access pass {{accessPassCode}} already covers the given period"
}
</pre>
    </td>
  </tr>
</table>

## Access passes listing

<table>
  <tr>
    <th colspan=3>Access passes listing</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user wants to list their access passes</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2></td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>Enter account ID</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Respond access passes for given account ID : 
<pre lang=json>
[
  {
    "code": string,
    "periodType": string,
    "dates": array of strings (optional),
    "week": integer (optional),
    "month": string (optional),
    "year": integer (optional)
  }
]
</pre>
      Example : 
<pre lang=json>
[
  {
    "code": "PASS-123456",
    "periodType": "oneTimeUse"
  },
  {
    "code": "PASS-234567",
    "periodType": "month",
    "month": "january",
    "year": 2022
  }
]
</pre>
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "ACCOUNT_NOT_FOUND",
  "description": "Account with ID {{accountId}} not found"
}
</pre>
    </td>
  </tr>
</table>
