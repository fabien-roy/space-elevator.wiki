# Use cases : Bill payment

Please refer to the [stories](Personas-and-stories) as use-cases are their continuation.

## Paying a bill

<table>
  <tr>
    <th colspan=3>Paying a bill</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user wants to pay their bill</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Elevator users</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2>The account and bill must be created</td>
  </tr>
  <tr>
    <td>Post-condition</td>
    <td colspan=2>The amount to pay is removed from the bill</td>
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
    <td>Enter bill number</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Enter amount to pay : 
<pre lang=json>
{
  "amountToPay": number
}
</pre>
      Example : 
<pre lang=json>
{
  "amountToPay": 20.00
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>
      Respond updated bill : 
<pre lang=json>
{
  "number": integer,
  "reason": string,
  "description": string,
  "dateTime": string,
  "amountDue": number,
  "amountPaid": number,
  "amountTotal": number
}
</pre>
      Example : 
<pre lang=json>
{
  "number": 42,
  "reason": "ACCESS_PASS_CREATION",
  "description": "Creation of access pass PASS-123456",
  "dateTime": "2021-04-04 12:00:00",
  "amountDue": 80.00,
  "amountPaid": 20.00,
  "amountTotal": 100.00
}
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      Non existent bill number for account. The following is returned : 
<pre lang=json>
{
  "error": "BILL_NOT_FOUND",
  "description": "Bill with number {{number}} not found for account with ID {{accountId}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3c</td>
    <td>
      Missing or non-positive amount to pay. The following is returned : 
<pre lang=json>
{
  "error": "NON_POSITIVE_AMOUNT_TO_PAY",
  "description": "Amount to pay must be a positive number"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      Amount to pay exceeds amount due. The following is returned : 
<pre lang=json>
{
  "error": "AMOUNT_DUE_EXCEEDED",
  "description": "Amount to pay ({{amountToPay}}) exceeds amount due ({{amountDue}})"
}
</pre>
    </td>
  </tr>
</table>

## Bills listing

<table>
  <tr>
    <th colspan=3>Bills listing</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A user wants to list their bills</td>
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
      Respond bills for given account ID : 
<pre lang=json>
[
  {
    "number": integer,
    "reason": string,
    "description": string,
    "dateTime": string,
    "amountDue": number,
    "amountPaid": number,
    "amountTotal": number
  }
]
</pre>
      Example : 
<pre lang=json>
[
  {
    "number": 42,
    "reason": "ACCESS_PASS_CREATION",
    "description": "Creation of access pass PASS-123456",
    "dateTime": "2021-04-04 12:00:00",
    "amountDue": 80.00,
    "amountPaid": 20.00,
    "amountTotal": 100.00
  },
  {
    "number": 53,
    "reason": "ACCESS_PASS_CREATION",
    "description": "Creation of access pass PASS-234567",
    "dateTime": "2021-05-12 08:30:12",
    "amountDue": 50.00,
    "amountPaid": 0.00,
    "amountTotal": 50.00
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
