# Use-cases : Event reporting

Please refer to the [stories](Personas-and-stories) as use-cases are their continuation.

## User creation reporting

<table>
  <tr>
    <th colspan=3>User creation reporting</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A report creator wants to list events of user creation</td>
  </tr>
  <tr>
    <td>Actors</td>
    <td colspan=2>Report creators</td>
  </tr>
  <tr>
    <td>Pre-condition</td>
    <td colspan=2></td>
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
    <td>Authenticate report creator</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>Request "userCreation" as the "metrics" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Request none, one or many of "billPresence", "billPaymentPresence" and "fullyPaidBillPresence" as the "dimensions" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Request a year as the "year" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Request a month as the "month" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>6</td>
    <td>Request one of "daily", "weekly", "monthly", "quarterly" or "yearly" as the "scope" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>7</td>
    <td>Request none, one or many of "maximum", "minimum", "average" and "median" as the "aggregations" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>8</td>
    <td>
      Respond the requested periods data : 
<pre lang="json">
[
  {
    "period": string,
    "data": [
      {
        "dimensions": [
          {
            "name": string,
            "value": string
          }
        ],
        "metrics": [
          {
            "name": string,
            "value": number
          }
        ]
      }
    ]
  }
]
</pre>
      Example : 
<pre lang="json">
[
  {
    "period": "2020",
    "data": [
      {
        "dimensions": [],
        "metrics": [
          {
            "name": "userCreation",
            "value": 140
          }
        ]
      }
    ]
  }
]
</pre>
    </td>
  </tr>
  <tr>
    <td>Extensions</td>
    <td>1a</td>
    <td>
      Report creator is not authenticated. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_AUTHENTICATION",
  "description": "This action requires an authentication"
}
</pre>
    </td>
  </tr>
</table>

TODO : Add extensions

## Access pass creation reporting

TODO

## Bill creation reporting

TODO

## Bill payment reporting

TODO

## Elevator usage reporting

TODO