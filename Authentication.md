Before sending requests to the BMC API, you need to [create a BMC account](https://bmc.phoenixnap.com/) and generate API tokens.

When you log into the BMC portal, navigate to the **API Credentials** tab on the left.

Click on the Create Credentials button and fill in the credential name and description. Also, specify the permission scope by selecting *bmc*. This option will allow you to use all BMC API calls without limitations.

From the pop-up, copy the `client_id` and `client_secret` values and paste them into a file called `credentials.conf`.

The credentials file should look like this:

```json
{
"client_id": "PASTE YOUR CLIENT ID HERE",
"client_secret": "PASTE YOUR CLIENT SECRET HERE"
}
```