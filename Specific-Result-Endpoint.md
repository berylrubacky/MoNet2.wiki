<a name="top"></a>
The Specific Result endpoint returns a JSON file containing details on a specific battle. Only the last 50 battles can be accessed, as long as they are younger than 6 months.

## Parameters
ID: this parameter must be the id of the battle to look up.

## Headers

Cookie: this header must contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response
The response contains at most twenty one fields, with the actual amount being dependent on the battle
``` json
```
