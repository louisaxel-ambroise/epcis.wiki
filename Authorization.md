# API Authorization

FasTnT EPCIS repository uses HTTP basic auth to authenticate and authorize users requests. 
Thus, any deployment of the EPCIS repository *should* use HTTPS protocol in order for the credentials to be sent in a secure way.

Unauthorized requests *(without `Authorization` header or with invalid credentials)* will return a 401 Unauthorized response with the following header: `WWW-Authenticate: Basic realm="FasTnT"`

When the environment setting is set to `Development`, any request that contains an unknown username will result in the creation of the user. If the user exists but the password is incorrect, the request will return a 401 Unauthorized response.