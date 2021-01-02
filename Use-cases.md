# Use-cases

Please refer to the [stories](Personas-and-stories) as use-cases are their continuation.

## User creation

### User creation

<table>
  <tr>
    <th colspan=3>User creation</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A non-user creates a user to access the users' functionalities of the application</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The user's email must not already be in use</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>After a successful user creation, an email is sent to the user containing their account id.</td>
  </tr>
  <tr>
    <th>Main Scenarios</th>
    <th>Serial No</th>
    <th>Steps</th>
  <tr>
  <tr>
    <td>Actors/Users</td>
    <td>1</td>
    <td>
      Enter email, full name, weight and height : 
<pre lang=json>
{
  "email": string,
  "fullName": string,
  "weight": number,
  "height": number
}
</pre>
      Example : 
<pre lang=json>
{
  "email": "jean.paul@email.com",
  "fullName": "Jean Paul",
  "weight": 77.1,
  "height": 183
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>
      Validate email does not already exist
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>
      Respond newly created account id as a location header.
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Missing or invalid email format. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_EMAIL_FORMAT",
  "description": "Email must be of a valid format, such as email@domain.com"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>1b</td>
    <td>
      Missing, empty or bad type for full name. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_FULL_NAME",
  "description": "Full name must be a non-empty string"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>1c</td>
    <td>
      Missing or non-positive weight. The following is returned : 
<pre lang=json>
{
  "error": "NON_POSITIVE_WEIGHT",
  "description": "Weight (in kilograms) must be a positive number"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>1d</td>
    <td>
      Missing or non-positive height. The following is returned : 
<pre lang=json>
{
  "error": "NON_POSITIVE_HEIGHT",
  "description": "Height (in centimeters) must be a positive number"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2e</td>
    <td>
      Already existing email. The following is returned : 
<pre lang=json>
{
  "error": "ALREADY_EXISTING_EMAIL",
  "description": "This email already exists in the system : please choose another one or use the associated account ID"
}
</pre>
    </td>
  </tr>
</table>

## Access pass creation

### One-time use access pass creation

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
    <td>
      Enter account ID
    </td>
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
    <td>
      Respond newly created access pass code as a location header.
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "NOT_FOUND_ACCOUNT",
  "description": "Account for given account ID not found"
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

### Dates access pass creation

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
    <td>
      Enter account ID
    </td>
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
    <td>
      Validate the user do not already have an access pass for given dates (with dates, week or month access passes)
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>
      Respond newly created access pass code as a location header.
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "NOT_FOUND_ACCOUNT",
  "description": "Account for given account ID not found"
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

### Week access pass creation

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
    <td>
      Enter account ID
    </td>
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
    <td>
      Validate the user do not already have an access pass for given week (with week or month access passes)
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>
      Respond newly created access pass code as a location header.
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Non existent account ID. The following is returned : 
<pre lang=json>
{
  "error": "NOT_FOUND_ACCOUNT",
  "description": "Account for given account ID not found"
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
