<a id="top"></a>

# **General**

This is a reference guide to all the functions used by the Apple Sign In Extension,
along with any constants that they may use or return and examples of code that use them.
Some of the examples also show code from callbacks in the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

## Functions

These are the functions of the Apple Sign In extension:

* [AppleSignIn_AddScope](general#applesignin_addscope)
* [AppleSignIn_ClearScopes](general#applesignin_clearscopes)
* [AppleSignIn_AuthoriseUser](general#applesignin_authoriseuser)
* [AppleSignIn_GetCredentialState](general#applesignin_getcredentialstate)
* [AppleSignIn_LoginOAuth](general#applesignin_loginoauth)

## Constants

These are the constants available in the Apple Sign In extension:

* [applesignin_scope](general#applesignin_scope)
* [applesignin_response](general#applesignin_response)
* [applesignin_realuserstatus](general#applesignin_realuserstatus)
* [applesignin_state](general#applesignin_state)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_AddScope

This function adds a scope for the sign in request to request additional pieces of user data.

The additional data you can request are for an email address and the user's full name. These are requested using the [applesignin_scope](general#applesignin_scope) constants.

<br>

**Syntax:**

> ```gml
> AppleSignIn_AddScope(scope)
> ```

|Argument|Type|Description|
|----|----|----|
|scope|[applesignin_scope](general#applesignin_scope)|One of the scope constants|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

The following code example would go in the [Step Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm) of a button object to check for a user wanting to sign in using the Apple Sign In API:

```gml
if (mouse_check_button_pressed(mb_left))
{
    if (instance_position(mouse_x, mouse_y, id))
    {
        AppleSignIn_AddScope(applesignin_scope_fullname);
        AppleSignIn_AddScope(applesignin_scope_email);
        AppleSignIn_AuthoriseUser();
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_ClearScopes

This function clears the scope(s) set for the user when requesting Sign In authorisation.

In general this is not required at any time, but may be useful if you wish to – for example – have a sign in with email and full name permissions.
The user may cancel this as they don't want to share that data, so you can clear the permissions using this function and then let them sign in again with only basic permission scopes.

<br>

**Syntax:**

> ```gml
> AppleSignIn_ClearScopes()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

The code below shows an example of the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) after the user has pressed a button to sign in to your app and the function [AppleSignIn_AuthoriseUser](general#applesignin_authoriseuser) has been called:

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_signin_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if (_json != "")
        {
            var _response = json_parse(_json);
            if (_response.success)
            {
                show_debug_message("Apple Sign In Succeeded");
                global.appleSignInState = applesignin_state_authorized;
            }
        }
        if (global.appleSignInState == -1)
        {
            AppleSignIn_ClearScopes();
        }
        break;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_AuthoriseUser

This function authorises a user using the Apple Sign In API and their Apple ID credentials.

The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) map will contain the key `"response_json"`, which can be parsed into a struct using [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AppleSignIn_AuthoriseUser()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The following keys are always present:

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This contains whether authorisation was granted or not. If this is `false`, none of the other keys listed will be present.|
|identityToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique identity token string for the session.|
|userIdentifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique user identifier string.|
|realUserStatus|[applesignin_realuserstatus](general#applesignin_realuserstatus)|This holds the real user status of the user.|
|authCode|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique authorisation code string.|

<br>

If you have used the [AppleSignIn_AddScope](general#applesignin_addscope) function before calling the authorise function, then you may have the following additional keys – first, for the `applesignin_scope_email` scope:

|Key|Type|Description|
|----|----|----|
|email|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This will be the user's email address|

<br>

For the `applesignin_scope_fullname` scope (note that all of these contain an empty string `""` if not available):

|Key|Type|Description|
|----|----|----|
|namePrefix|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's name prefix|
|phoneticRepresentation|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A phonetic representation of the name|
|givenName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The first name of the user|
|middleName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The middle name of the user|
|nameSuffix|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Any suffix that may be applicable to the name|
|nickname|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's nickname|
|familyName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's family (second) name|

<br>

**Example:**

The authorise function would normally be called from a button or a controller object in your game, and would generate an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) that can be dealt with in the following way:

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_signin_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if (_json != "")
        {
            var _response = json_parse(_json);
            if (_response.success)
            {
                show_debug_message("Apple Sign In Succeeded");
                global.appleSignInState = applesignin_state_authorized;
            }
        }
        break;
}
```

A global variable stores the sign in state for future reference, where -1 means not signed in / no action has been taken. You can use one of the [applesignin_state](general#applesignin_state) extension constants to check for other states as required.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_GetCredentialState

This function retrieves the credential sign in state for your game.

You supply the identity token string for the session (returned as part of the callback when you use the function [AppleSignIn_AuthoriseUser](general#applesignin_authoriseuser) and the function will trigger an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) where the {var.async_load} DS map `"id"` key will be `applesignin_credential_response`.

The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) map will then have a further key `"response_json"`, which will hold a JSON string which can be parsed into a struct using the function [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This map will have the key `"status"`, which will be one of the [applesignin_state](general#applesignin_state) constants.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AppleSignIn_GetCredentialState(token)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session identity token|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The event of `applesignin_credential_response`. It contains the following:

|Key|Type|Description|
|----|----|----|
|status|[applesignin_state](general#applesignin_state)|The authorisation status of the user|

<br>

**Example:**

The following code shows an example of how the callback response for this function would be parsed in the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm):

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_credential_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if (_json != "")
        {
            var _response = json_parse(_json);
            global.appleSignInState = _response.state;
        }
        break;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_LoginOAuth

This function triggers the OAuth process for logging in with an Apple account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AppleSignIn_LoginOAuth(state, scopes=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|state|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique state string used for security and validation during the OAuth process.|
|scopes|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The scopes that will be requested when performing the OAuth authorisation. Defaults to `"name email"`.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"AppleSignIn_LoginOAuth"`|
|nonce|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The nonce sent with the request|
|client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The client ID|
|redirect_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The redirect URI|

<br>

**Example:**

```gml
AppleSignIn_LoginOAuth(state);
```
The above code starts the login process for logging in using Apple credentials. Since the optional `scopes` parameter isn't provided, the default scopes are requested.
The function call will bring up a browser window in which the user can grant your game access to the requested scopes on the user's behalf.

The function finally triggers a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm):
```gml
/// Async - Social Event
if (async_load[? "type"] == "apple_signin_login_oauth") {
    nonce = async_load[? "nonce"];
    client_id = async_load[? "client_id"];
    redirect_uri = async_load[? "redirect_uri"];

    // Start querying the token from the server
    alarm[0] = game_get_speed(gamespeed_fps);
}
```

If the user confirms, an authorization code is sent to the URL that you've set under **OAuth Redirect URL** in the [Extension Options](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Extensions.htm#extension_options).
The Redirect URL is a URL on your own server to which the authorisation code is sent. Your server code needs to handle receiving the code and then send a POST request to the following endpoint to exchange the code for the access token: `https://appleid.apple.com/auth/token`. See the demo project for more information on what to include in the request to this endpoint.

If all went well, at one point your server will have received the access token. It is then up to your game to periodically (e.g., using an [Alarm Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm)) send a POST request to the same server (to the search URL) to check if it has the token. The code to do this might look as follows:

```gml
/// Alarm 0 Event
var _headers = ds_map_create();
ds_map_add(_headers, "Content-Type", "application/json");

var _body = json_stringify({ state: state })

search_request = http_request(search_url, "POST", _headers, _body);
ds_map_destroy(_headers);
```

The HTTP request will either return a valid token or no token (e.g., when the server hasn't received the token yet) in the [Http Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/HTTP.htm).
If no valid token was received, a new HTTP request can be made after a certain amount of time (e.g., after 1 second).
To limit the number of HTTP requests sent to your server this can be limited to a maximum number of tries.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# applesignin_scope

These constants specify the scope. The scope determines which information the user has access to.

These constants are referenced by the following functions:

* [AppleSignIn_AddScope](general#applesignin_addscope)

<br>

|Member|Description|
|----|----|
|`applesignin_scope_fullname`|Requests the user's full name.|
|`applesignin_scope_email`|Requests the user's e-mail address.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# applesignin_response

These constants specify the type of response.

<br>

|Member|Description|
|----|----|
|`applesignin_signin_response`|Requests the user's full name.|
|`applesignin_credential_response`|Requests the user's e-mail address.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# applesignin_realuserstatus

These constants specify a user status.

These constants are referenced by the following functions:

* [AppleSignIn_AuthoriseUser](general#applesignin_authoriseuser)

<br>

|Member|Description|
|----|----|
|`applesignin_realuserstatus_likelyreal`|The user is likely a real person.|
|`applesignin_realuserstatus_unknown`|The system hasn't determined whether the user might be a real person.|
|`applesignin_realuserstatus_unsupported`|This indicates that the IAP product ID has already been added to the internal product list.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# applesignin_state

These constants specify the user's authorisation state.

These constants are referenced by the following functions:

* [AppleSignIn_GetCredentialState](general#applesignin_getcredentialstate)

<br>

|Member|Description|
|----|----|
|`applesignin_state_authorized`|The user has been authorised and has a valid session.|
|`applesignin_state_revoked`|The user's credentials have been revoked and the session terminated.|
|`applesignin_state_not_found`|The user doesn't appear to have a session with your app.|

<br>