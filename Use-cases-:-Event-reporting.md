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
    <td>Request a month as the "month" query parameter (period for data) (optional)</td>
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      No metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_METRICS",
  "description": "Metrics array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      An invalid metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_METRIC",
  "description": "Metric must be one of {{availableMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      An invalid dimension is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION",
  "description": "Dimension must be one of {{availableDimensions}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
      A dimension not supported for metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION_FOR_METRIC",
  "description": "Dimensions available for given metrics are {{availableDimensionsForMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4f</td>
    <td>
      No year is provided for period data. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_YEAR",
  "description": "A year is required for period data"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4g</td>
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
    <td>5h</td>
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
    <td>6i</td>
    <td>
      No scope is provided. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_SCOPE",
  "description": "A scope is required for event reporting"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>6j</td>
    <td>
      Bad value for scope. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_SCOPE",
  "description": "Scope should be one of {{availableScopes}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>7k</td>
    <td>
      An invalid aggregation type is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_AGGREGATION",
  "description": "Aggregation should be one of {{availableAggregations}}"
}
</pre>
    </td>
  </tr>
</table>

## Access pass creation reporting

<table>
  <tr>
    <th colspan=3>Access pass creation reporting</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A report creator wants to list events of access pass creation</td>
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
    <td>Request "accessPassCreation" as the "metrics" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Request none, one or many of "reportType", "billPaymentPresence" and "fullyPaidBillPresence" as the "dimensions" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Request a year as the "year" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Request a month as the "month" query parameter (period for data) (optional)</td>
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
            "name": "accessPassCreation",
            "value": 54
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      No metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_METRICS",
  "description": "Metrics array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      An invalid metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_METRIC",
  "description": "Metric must be one of {{availableMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      An invalid dimension is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION",
  "description": "Dimension must be one of {{availableDimensions}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
      A dimension not supported for metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION_FOR_METRIC",
  "description": "Dimensions available for given metrics are {{availableDimensionsForMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4f</td>
    <td>
      No year is provided for period data. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_YEAR",
  "description": "A year is required for period data"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4g</td>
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
    <td>5h</td>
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
    <td>6i</td>
    <td>
      No scope is provided. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_SCOPE",
  "description": "A scope is required for event reporting"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>6j</td>
    <td>
      Bad value for scope. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_SCOPE",
  "description": "Scope should be one of {{availableScopes}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>7k</td>
    <td>
      An invalid aggregation type is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_AGGREGATION",
  "description": "Aggregation should be one of {{availableAggregations}}"
}
</pre>
    </td>
  </tr>
</table>

## Bill creation reporting

<table>
  <tr>
    <th colspan=3>Bill creation reporting</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A report creator wants to list events of bill creation</td>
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
    <td>Request "billCreation" as the "metrics" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Request none, one or many of "billReason", "billHasPayments" and "billIsFullyPaid" as the "dimensions" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Request a year as the "year" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Request a month as the "month" query parameter (period for data) (optional)</td>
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
            "name": "billCreation",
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      No metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_METRICS",
  "description": "Metrics array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      An invalid metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_METRIC",
  "description": "Metric must be one of {{availableMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      An invalid dimension is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION",
  "description": "Dimension must be one of {{availableDimensions}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
      A dimension not supported for metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION_FOR_METRIC",
  "description": "Dimensions available for given metrics are {{availableDimensionsForMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4f</td>
    <td>
      No year is provided for period data. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_YEAR",
  "description": "A year is required for period data"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4g</td>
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
    <td>5h</td>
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
    <td>6i</td>
    <td>
      No scope is provided. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_SCOPE",
  "description": "A scope is required for event reporting"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>6j</td>
    <td>
      Bad value for scope. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_SCOPE",
  "description": "Scope should be one of {{availableScopes}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>7k</td>
    <td>
      An invalid aggregation type is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_AGGREGATION",
  "description": "Aggregation should be one of {{availableAggregations}}"
}
</pre>
    </td>
  </tr>
</table>

## Bill payment reporting

<table>
  <tr>
    <th colspan=3>Bill payment reporting</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A report creator wants to list events of bill payment</td>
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
    <td>Request "billPayment" as the "metrics" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Request nothing or "billIsFullyPaid" as the "dimensions" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Request a year as the "year" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Request a month as the "month" query parameter (period for data) (optional)</td>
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
            "name": "billPayment",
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      No metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_METRICS",
  "description": "Metrics array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      An invalid metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_METRIC",
  "description": "Metric must be one of {{availableMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      An invalid dimension is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION",
  "description": "Dimension must be one of {{availableDimensions}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
      A dimension not supported for metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION_FOR_METRIC",
  "description": "Dimensions available for given metrics are {{availableDimensionsForMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4f</td>
    <td>
      No year is provided for period data. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_YEAR",
  "description": "A year is required for period data"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4g</td>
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
    <td>5h</td>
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
    <td>6i</td>
    <td>
      No scope is provided. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_SCOPE",
  "description": "A scope is required for event reporting"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>6j</td>
    <td>
      Bad value for scope. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_SCOPE",
  "description": "Scope should be one of {{availableScopes}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>7k</td>
    <td>
      An invalid aggregation type is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_AGGREGATION",
  "description": "Aggregation should be one of {{availableAggregations}}"
}
</pre>
    </td>
  </tr>
</table>

## Elevator usage reporting

<table>
  <tr>
    <th colspan=3>Elevator usage reporting</th>
  <tr>
    <td>Description</td>
    <td colspan=2>A report creator wants to list events of elevator usage</td>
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
    <td>Request "elevatorUsage" as the "metrics" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>Request nothing or "elevatorDirection" as the "dimensions" query parameter.</td>
  </tr>
  <tr>
    <td></td>
    <td>4</td>
    <td>Request a year as the "year" query parameter (period for data)</td>
  </tr>
  <tr>
    <td></td>
    <td>5</td>
    <td>Request a month as the "month" query parameter (period for data) (optional)</td>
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
            "name": "elevatorUsage",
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
  <tr>
    <td></td>
    <td>2b</td>
    <td>
      No metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "EMPTY_METRICS",
  "description": "Metrics array must not be empty"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>2c</td>
    <td>
      An invalid metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_METRIC",
  "description": "Metric must be one of {{availableMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3d</td>
    <td>
      An invalid dimension is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION",
  "description": "Dimension must be one of {{availableDimensions}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>3e</td>
    <td>
      A dimension not supported for metric is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_DIMENSION_FOR_METRIC",
  "description": "Dimensions available for given metrics are {{availableDimensionsForMetrics}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4f</td>
    <td>
      No year is provided for period data. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_YEAR",
  "description": "A year is required for period data"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>4g</td>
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
    <td>5h</td>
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
    <td>6i</td>
    <td>
      No scope is provided. The following is returned : 
<pre lang=json>
{
  "error": "MISSING_SCOPE",
  "description": "A scope is required for event reporting"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>6j</td>
    <td>
      Bad value for scope. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_SCOPE",
  "description": "Scope should be one of {{availableScopes}}"
}
</pre>
    </td>
  </tr>
  <tr>
    <td></td>
    <td>7k</td>
    <td>
      An invalid aggregation type is provided. The following is returned : 
<pre lang=json>
{
  "error": "INVALID_AGGREGATION",
  "description": "Aggregation should be one of {{availableAggregations}}"
}
</pre>
    </td>
  </tr>
</table>
