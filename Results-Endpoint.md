# Results Endpoint <a name="top"></a>
The results endpoint returns a JSON file containing the last 50 battles the user participated in. Battles 6 months old are deleted from this endpoint. Battles returned here are not particularly well defined, the specific result endpoint goes more into detail into specific battles.

## Headers

Cookie: this header should contain the user's authentication cookie, in the format "iksm_token={cookie}".

X-Unique-Id: this header should contain the user's unique id. It is not required, however it is recommended to best mimic the official app.

## Response
