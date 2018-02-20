# Home Endpoint
The Home Endpoint (https://app.splatoon2.nintendo.net/), is not exactly an endpoint but instead a webpage. Making a request to this address returns the HTML document that is loaded in the Nintendo Online app. This endpoint could previously be used to obtain a cookie after going through the Nintendo Login APIs, and obtaining a Game Web Token, However with the advent of the mystery parameter "f" in the login request, this is no longer possible.

## Headers
X-GameWebToken: should contain the Game Web Token, if going through the Nintendo Login APIs in order to get a cookie.  

Cookie: should contain the cookie in the format "iksm_token={cookie}" if you do not have a Game Web Token.