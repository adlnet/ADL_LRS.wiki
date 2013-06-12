To enable OAuth on the LRS (it is not set by default), make sure the OAUTH_ENABLED flag in settings is set to True. If you aren't yet a registered user on the LRS, you must first register as one to be able to register a client(/XAPI/register). After you do, visit the OAuth client registration page (/XAPI/regclient). You will be asked to supply a client name, description, and the scopes allowed for the client. (For more on scopes, please view the XAPI spec [here](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#oauthscope).) Once your client has been registered, you will be assigned a Consumer Key (Client Identifier) and Consumer Secret Key (Client Shared-Secret) and the OAuth process can begin.

1. With an OAuth library, create a consumer with the Consumer Key and Consumer Secret Key
2. Request (GET) the temporary credentials at the Request Token (/XAPI/OAuth/initiate) endpoint (your headers should contain your Consumer Key and Consumer Secret Key)
3. The LRS will respond with the Request Token Key and Request Token Secret Key
4. Authorize (GET) the Request Token at the authorization (/XAPI/OAuth/authorize) endpoint (your headers should contain the Request Token Key and Request Token Secret Key)
5. If your client's callback URL is OOB, the LRS will respond with a URL for you to retrieve a pin number
6. Go to the URL and register your client. After that, you will be given the pin number
7. Enter the pin number in your client to send back (POST) to the authorization endpoint. (your headers should contain pin number)
8. Once authorized, the LRS will provide an OAuth Verifier to use to retrieve the Access Token
9. Request (GET) the access token at the access (/XAPI/OAuth/token) endpoint (your headers should include the OAuth Verifier)
10. The LRS will respond with the Access Key and and Access Secret Key that you'll include in your headers when trying to access resources on the LRS

View our example of an OAuth oob client at our [examples] (https://github.com/adlnet/experienceapi_client_examples) repo
 