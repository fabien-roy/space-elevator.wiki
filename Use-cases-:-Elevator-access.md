# Use-cases : Elevator access

Please refer to the [stories](Personas-and-stories) as use-cases are their continuation.

## Going up

<table>
  <tr>
    <th colspan=3>Going up</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user takes the elevator up using their access pass</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account and access pass must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>The elevator is located at the space station</td>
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
    <td>Enter access pass code</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>
      Enter date : 
<pre lang=json>
{
  "date": string
}
</pre>
      Example : 
<pre lang=json>
{
  "date": "2021-12-01"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Validate user not already up in the space station</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Validate access pass for given date</td>
  </tr>
  <tr>
    <td></td>
    <td>6</td>
    <td>Respond that the action was a success</td>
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
      Non existent access pass code for account. The following is returned : 
<pre lang=json>
{
  "error": "ACCESS_PASS_NOT_FOUND",
  "description": "Access pass with code {{code}} not found for account with ID {{accountId}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3c</td>
    <td>
       Missing or invalid format for date. The following is returned : 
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
    <td>4c</td>
    <td>
       User already up in the space station. The following is returned : 
<pre lang=json>
{
  "error": "USER_ALREADY_UP",
  "description": "User with account ID {{accountId}} is already up in the space station"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>5d</td>
    <td>
       Access pass do not cover given date. The following is returned : 
<pre lang=json>
{
  "error": "UNCOVERED_DATE",
  "description": "Access pass {{code}} do not cover the given date"
}
</pre>
    </td>
  </tr>
</table>

## Going down

<table>
  <tr>
    <th colspan=3>Going down</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user takes the elevator down using their access pass</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account and access pass must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>The elevator is located on Earth</td>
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
    <td>Enter access pass code</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>
      Enter date : 
<pre lang=json>
{
  "date": string
}
</pre>
      Example : 
<pre lang=json>
{
  "date": "2021-12-01"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Validate user not already down on Earth</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Validate access pass for given date</td>
  </tr>
  <tr>
    <td></td>
    <td>6</td>
    <td>Respond that the action was a success</td>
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
      Non existent access pass code for account. The following is returned : 
<pre lang=json>
{
  "error": "ACCESS_PASS_NOT_FOUND",
  "description": "Access pass with code {{code}} not found for account with ID {{accountId}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3c</td>
    <td>
       Missing or invalid format for date. The following is returned : 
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
    <td>4c</td>
    <td>
       User already down on Earth. The following is returned : 
<pre lang=json>
{
  "error": "USER_ALREADY_DOWN",
  "description": "User with account ID {{accountId}} is already down on Earth"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>5d</td>
    <td>
       Access pass do not cover given date. The following is returned : 
<pre lang=json>
{
  "error": "UNCOVERED_DATE",
  "description": "Access pass {{code}} do not cover the given date"
}
</pre>
    </td>
  </tr>
</table>
