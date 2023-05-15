<a id="top"></a>

# **General**

This is a reference guide to all the functions used by the Apple Sign In Extension,
along with any constants that they may use or return and examples of code that use them.
Some of the examples are Extended Examples that also show code from callbacks in the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [AppleSignIn_CrossPlatform_AddScope](general#applesignin_crossplatform_addscope)
* [AppleSignIn_CrossPlatform_ClearScopes](general#applesignin_crossplatform_clearscopes)
* [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser)
* [AppleSignIn_CrossPlatform_GetCredentialState](general#applesignin_crossplatform_getcredentialstate)
* [Mac_AppleSignIn_RegisterWindow](general#mac_applesignin_registerwindow)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [applesignin_scope](general#applesignin_scope)
* [applesignin_response](general#applesignin_response)
* [applesignin_realuserstatus](general#applesignin_realuserstatus)
* [applesignin_state](general#applesignin_state)
* [mac_applesignin_scope](general#mac_applesignin_scope)
* [mac_applesignin_response](general#mac_applesignin_response)
* [mac_applesignin_realuserstatus](general#mac_applesignin_realuserstatus)
* [mac_applesignin_state](general#mac_applesignin_state)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_CrossPlatform_AddScope

This function adds a scope for the sign in request to request additional pieces of user data.

The additional data you can request are for an email address and the user's full name. These are requested using the [applesignin_scope](general#applesignin_scope) or [mac_applesignin_scope](general#mac_applesignin_scope) constants.

<br>

**Syntax:**

> ```gml
> AppleSignIn_CrossPlatform_AddScope(scope)
> ```

|Argument|Type|Description|
|----|----|----|
|scope|[applesignin_scope](general#applesignin_scope) or [mac_applesignin_scope](general#mac_applesignin_scope)|One of the scope constants|

<br>

**Returns:**

> N/A

<br>

**Example:**

The following code example would go in the [Step Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Object_Events.htm) of a button object to check for a user wanting to sign in using the Apple Sign In API:

```gml
if mouse_check_button_pressed(mb_left)
{
    if instance_position(mouse_x, mouse_y, id)
    {
        AppleSignIn_CrossPlatform_AddScope(applesignin_scope_fullname);
        AppleSignIn_CrossPlatform_AddScope(applesignin_scope_email);
        AppleSignIn_CrossPlatform_AuthoriseUser();
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_CrossPlatform_ClearScopes

This function clears the scope(s) set for the user when requesting Sign In authorisation.

In general this is not required at any time, but may be useful if you wish to – for example – have a sign in with email and full name permissions.
The user may cancel this as they don't want to share that data, so you can clear the permissions using this function and then let them sign in again with only basic permission scopes.

<br>

**Syntax:**

> ```gml
> AppleSignIn_CrossPlatform_ClearScopes()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

The code below shows an example of the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) after the user has pressed a button to sign in to your app and the function [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser) has been called:

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_signin_response:
    case mac_applesignin_signin_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if _json != ""
        {
            var _map = json_decode(_json);
            if _map[? "success"] == true
            {
                show_debug_message("Apple Sign In Succeeded");
                global.appleSignInState = applesignin_state_authorized;
            }
            ds_map_destroy(_map);
        }
        if global.appleSignInState == -1
        {
            AppleSignIn_CrossPlatform_ClearScopes();
        }
        break;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_CrossPlatform_AuthoriseUser

This function authorises a user using the Apple Sign In API and their Apple ID credentials.

The [async_load](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) map will contain the key "response_json", which can then be decoded into another DS map using the function [json_decode](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_decode.htm) or into a struct using [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AppleSignIn_CrossPlatform_AuthoriseUser()
> ```

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The following keys are always present:

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|This contains whether authorisation was granted or not. If this is `false`, none of the other keys listed will be present.|
|identityToken|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique identity token string for the session.|
|userIdentifier|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique user identifier string.|
|realUserStatus|[applesignin_realuserstatus](general#applesignin_realuserstatus) or [mac_applesignin_realuserstatus](general#mac_applesignin_realuserstatus)|This holds the real user status of the user.|
|authCode|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This holds the unique authorisation code string.|

<br>

If you have used the [AppleSignIn_CrossPlatform_AddScope](general#applesignin_crossplatform_addscope) function before calling the authorise function, then you may have the following additional keys – first, for the `applesignin_scope_email` / `mac_applesignin_scope_email` scope:

|Key|Type|Description|
|----|----|----|
|email|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This will be the user's email address|

<br>

For the `applesignin_scope_fullname` / `mac_applesignin_scope_fullname` scope (note that all of these contain an empty string `""` if not available):

|Key|Type|Description|
|----|----|----|
|namePrefix|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's name prefix|
|phoneticRepresentation|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A phonetic representation of the name|
|givenName|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The first name of the user|
|middleName|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The middle name of the user|
|nameSuffix|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Any suffix that may be applicable to the name|
|nickname|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's nickname|
|familyName|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's family (second) name|

<br>

**Example:**

The authorise function would normally be called from a button or a controller object in your game, and would generate an [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) that can be dealt with in the following way:

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_signin_response:
    case mac_applesignin_signin_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if _json != ""
        {
            var _map = json_decode(_json);
            if _map[? "success"] == true
            {
                show_debug_message("Apple Sign In Succeeded");
                global.appleSignInState = applesignin_state_authorized;
            }
            ds_map_destroy(_map);
        }
        break;
}
```

A global variable stores the sign in state for future reference, where -1 means not signed in / no action has been taken. You can use one of the [applesignin_state](general#applesignin_state) or [mac_applesignin_state](general#mac_applesignin_state) extension constants to check for other states as required.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AppleSignIn_CrossPlatform_GetCredentialState

This function retrieves the credential sign in state for your game.

You supply the identity token string for the session (returned as part of the callback when you use the function [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser) and the function will trigger an [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) where the {var.async_load} DS map **"id"** key will be `applesignin_credential_response` or `mac_applesignin_credential_response`.

The [async_load](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) map will then have a further key "response_json", which will hold a JSON string which can be parsed into a DS map using the function [json_decode](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_decode.htm). This map will have the key **"status"**, which will be one of the [applesignin_state](general#applesignin_state) or [mac_applesignin_state](general#mac_applesignin_state) constants.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> AppleSignIn_CrossPlatform_GetCredentialState(token)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session identity token|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

The event of `applesignin_credential_response`. It contains the following:

|Key|Type|Description|
|----|----|----|
|status|[applesignin_state](general#applesignin_state) or [mac_applesignin_state](general#mac_applesignin_state)|The authorisation status of the user|

<br>

**Example:**

The following code shows an example of how the callback response for this function would be parsed in the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm):

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case applesignin_credential_response:
    case mac_applesignin_credential_response:
        global.appleSignInState = -1;
        var _json = async_load[? "response_json"];
        if _json != ""
        {
            var _map = json_decode(_json);
            global.appleSignInState = _map[? "state"];
            ds_map_destroy(_map);
        }
        break;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Mac_AppleSignIn_RegisterWindow

This **macOS only** function must be used before calling any other function to register the game window for authorisation UI overlays.

> **:information_source: NOTE**
>
>  You don't need to call this yourself if you use the `_CrossPlatform` versions of the functions. The function [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser) calls this function on iOS and tvOS.

<br>

**Syntax:**

> ```gml
> Mac_AppleSignIn_RegisterWindow()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

The following code example would go in the [Step Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Object_Events.htm) of a button object to check for a user wanting to sign in using the Apple Sign In API:

```gml
Mac_AppleSignIn_RegisterWindow();
Mac_AppleSignIn_AuthoriseUser();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# applesignin_scope

These constants specify the scope.

These constants are referenced by the following functions:

* [AppleSignIn_CrossPlatform_AddScope](general#applesignin_crossplatform_addscope)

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

* [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser)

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

* [AppleSignIn_CrossPlatform_GetCredentialState](general#applesignin_crossplatform_getcredentialstate)

<br>

|Member|Description|
|----|----|
|`applesignin_state_authorized`|The user has been authorised and has a valid session.|
|`applesignin_state_revoked`|The user's credentials have been revoked and the session terminated.|
|`applesignin_state_not_found`|The user doesn't appear to have a session with your app.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mac_applesignin_scope

These constants specify the scope.

These constants are referenced by the following functions:

* [AppleSignIn_CrossPlatform_AddScope](general#applesignin_crossplatform_addscope)

<br>

|Member|Description|
|----|----|
|`mac_applesignin_scope_fullname`|Requests the user's full name.|
|`mac_applesignin_scope_email`|Requests the user's e-mail address.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mac_applesignin_response

These constants specify the type of response.

<br>

|Member|Description|
|----|----|
|`mac_applesignin_signin_response`|Requests the user's full name.|
|`mac_applesignin_credential_response`|Requests the user's e-mail address.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mac_applesignin_realuserstatus

These constants specify a user status.

These constants are referenced by the following functions:

* [AppleSignIn_CrossPlatform_AuthoriseUser](general#applesignin_crossplatform_authoriseuser)

<br>

|Member|Description|
|----|----|
|`mac_applesignin_realuserstatus_likelyreal`|The user is likely a real person.|
|`mac_applesignin_realuserstatus_unknown`|The system hasn't determined whether the user might be a real person.|
|`mac_applesignin_realuserstatus_unsupported`|This indicates that the IAP product ID has already been added to the internal product list.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mac_applesignin_state

These constants specify the user's authorisation state.

These constants are referenced by the following functions:

* [AppleSignIn_CrossPlatform_GetCredentialState](general#applesignin_crossplatform_getcredentialstate)

<br>

|Member|Description|
|----|----|
|`mac_applesignin_state_authorized`|The user has been authorised and has a valid session.|
|`mac_applesignin_state_revoked`|The user's credentials have been revoked and the session terminated.|
|`mac_applesignin_state_not_found`|The user doesn't appear to have a session with your app.|

<br>