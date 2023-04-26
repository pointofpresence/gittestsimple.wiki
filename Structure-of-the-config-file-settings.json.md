#### Table of contents
* [**Chat Files**](#chat-files)
	* [**filename**](#filename)
* [**Connecting to edna Chat Center**](#connecting-to-edna-chat-center)
	* [**webchat/package, webchat/uid**](#webchatpackage-webchatuid)
	* [**webchat/appMarker**](#webchatappmarker)
	* [**webchat/checkURL**](#webchatcheckurl)
	* [**webchat/datastore**](#webchatdatastore)
	* [**webchat/backend/rootUrl**](#webchatbackendrooturl)
	* [**webchat/backend/history**](#webchatbackendhistory)
	* [**webchat/backend/unauthorizedHistory**](#webchatbackendunauthorizedhistory)
	* [**webchat/opengraph**](#webchatopengraph)
	* [**webchat/xhrWithCredentials**](#webchatxhrwithcredentials)
* [**WS Settings**](#ws-settings)
	* [**webchat/websocket**](#webchatwebsocket)
	* [**webchat/wsReconnectType**](#webchatwsreconnecttype)
	* [**webchat/wsMaxRetries**](#webchatwsmaxretries)
	* [**webchat/wsRetryTimeoutMs**](#webchatwsretrytimeoutms)
* [**Chat availability settings**](#chat-availability-settings)
	* [**webchat/isUnavailableOnStart**](#webchatisunavailableonstart)
	* [**webchat/schedule**](#webchatschedule)
	* [**webchat/schedule/interval**](#webchatscheduleinterval)
	* [**webchat/activePages**](#webchatactivepages)
	* [**webchat/isContainerHidden**](#webchatiscontainerhidden)
* [**Chat behavior settings**](#chat-behavior-settings)
	* [**webchat/disableClientValidation**](#webchatdisableclientvalidation)
	* [**webchat/maximizeOnInit**](#webchatmaximizeoninit)
	* [**webchat/disableQuoting**](#webchatdisablequoting)
	* [**webchat/disableFormatSimpleMessages**](#webchatdisableformatsimplemessages)
	* [**webchat/enableInlineMediaPlayers**](#webchatenableinlinemediaplayers)
	* [**webchat/typingInterval**](#webchattypinginterval)
	* [**webchat/enableVoiceMessages**](#webchatenablevoicemessages)
* [**Localization**](#localization)
	* [**webchat/locale**](#webchatlocale)
	* [**webchat/locales**](#webchatlocales)
* [**Chat header settings**](#chat-header-settings)
	* [**webchat/hideBadBrowserWarning**](#webchathidebadbrowserwarning)
	* [**webchat/chatHeader**](#webchatchatheader)
	* [**webchat/chatHeader/hideSearchText**](#webchatchatheaderhidesearchtext)
	* [**webchat/chatHeader/showOrganisationUnit**](#webchatchatheadershoworganisationunit)
* [**Welcome form and feedback form settings**](#welcome-form-and-feedback-form-settings)
	* [**webchat/hideWelcome**](#webchathidewelcome)
	* [**webchat/welcomeForm**](#webchatwelcomeform)
	* [**webchat/inactivityForm**](#webchatinactivityform)
* [**Client's data**](#clients-data)
	* [**webchat/clientId**](#webchatclientid)
	* [**webchat/clientData**](#webchatclientdata)
	* [**webchat/extendedAuth**](#webchatextendedauth)
	* [**webchat/signature**](#webchatsignature)
* [**Settings of web and push notifications**](#settings-of-web-and-push-notifications)
	* [**webchat/webNotification**](#webchatwebnotification)
	* [**webchat/webNotification/title**](#webchatwebnotificationtitle)
	* [**webchat/webNotification/icon**](#webchatwebnotificationicon)
	* [**webchat/disableWebNotification**](#webchatdisablewebnotification)
	* [**webchat/pushNotification**](#webchatpushnotification)
* [**Settings of the social link panel**](#settings-of-the-social-link-panel)
	* [**webchat/socialLinks**](#webchatsociallinks)
	* [**webchat/socialLinks/visible**](#webchatsociallinksvisible)
	* [**webchat/socialLinks/buttons**](#webchatsociallinksbuttons)
* [**WebWidget settings**](#webwidget-settings)
	* [**webchat/WebWidget**](#webchatwebwidget)

| Attribute | Description | Default value |
| --------- | ----------- | ------------- |


### **Chat Files**

#### **filename**

Chat widget core (JavaScript file)

*Default value:*
```
"../../threadswidget-5.100500.0.min.js"
```

---


### **Connecting to edna Chat Center**

#### **webchat/package, webchat/uid**

edna API settings

*Default value:*
```
none
```

---

#### **webchat/appMarker**

Application ID. It is used to work with multiple applications within the same channel.

*Default value:*
```
none
```

---

#### **webchat/checkURL**

Address of the service that checks availability of the network connection and the push platform.

*Default value:*
```
/favicon.ico
```

---

#### **webchat/datastore**

File storage address

*Default value:*
```
none
```

---

#### **webchat/backend/rootUrl**

Address for API requests

*Default value:*
```
none
```

---

#### **webchat/backend/history**

Settings of the chat history loading interface.

*Default value:*
```
{
    "count": 20
}
```

---

#### **webchat/backend/unauthorizedHistory**

The setting for the chat history loading for the unauthorized zone. The parameters are as follows:<br /><br />* `count` - The number of messages uploaded per one history request<br />* `enable` - Enables/disables history storing<br />* `cookie` - The object of setting up the storage of the client ID, used for receiving the message history<br />* `Max-Age` - Time in second of history storing for the site users<br /><br />Some other storage parameters are available as well. For more details on them, refer to the [official documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie).

*Default value:*
```
{
    "count": 20,
    "enable": false,
    "cookie": {
        "Max-Age": 3600
    }
}
```

---

#### **webchat/opengraph**

The setting for the OpenGraph protocol, used to get preview of the inline links in the message text.

*Default value:*
```
<URL_TO_DATASTORE>/opengraph?href=
```

---

#### **webchat/xhrWithCredentials**

Allow XMLHttpRequest.withCredentials

*Default value:*
```
false
```

---


### **WS Settings**

#### **webchat/websocket**

Websocket server address

*Default value:*
```
none
```

---

#### **webchat/wsReconnectType**

A way to reconnect WebSocket in case the connection is lost. The options are:<br /><br />* 0 - Reconnect automatically (default)<br />* 1 - reconnect when a user sends a message

*Default value:*
```
0
```

---

#### **webchat/wsMaxRetries**

Number of WebSocket reconnection attempts

*Default value:*
```
30
```

---

#### **webchat/wsRetryTimeoutMs**

The initial time between WebSocket reconnection attempts (ms). Each new attempt doubles the previous time.

*Default value:*
```
none
```

---


### **Chat availability settings**

#### **webchat/isUnavailableOnStart**

After loading the page, the chat will be hidden, except when the client had an active thread

*Default value:*
```
false
```

---

#### **webchat/schedule**

Chat availability settings

*Default value:*
```
{
    "interval": 1000
}
```

---

#### **webchat/schedule/interval**

The frequency (in milliseconds) with which changes to the **Chat Mode** setting are displayed in the interface (the setting is performed in the admin WP). The changes will be displayed no more than once during the specified period, even if during this period the change to the **Chat Mode** setting occurs several times - all intermediate events will be ignored.

*Default value:*
```
1000
```

---

#### **webchat/activePages**

Array of the website addresses where the chat widget is enabled

*Default value:*
```
[]
```

---

#### **webchat/isContainerHidden**

The value that manages the visibility of the chat start button. For details on managing the visibility of the main chat window, see the **Managing widget visibility** section

*Default value:*
```
false
```

---


### **Chat behavior settings**

#### **webchat/disableClientValidation**

A setting that allows you to disable client id validation.

*Default value:*
```
false
```

---

#### **webchat/maximizeOnInit**

A setting that allows you to automatically expand the chat window when the application is first initialized. The next chat launches will ignore this setting (the last known state will be used). This option only works when using the standard start button. For this, the `isContainerHidden` parameter (see below) must be set to `false`.

*Default value:*
```
false
```

---

#### **webchat/disableQuoting**

A setting that disables message quoting (`true`/`false`)

*Default value:*
```
false
```

---

#### **webchat/disableFormatSimpleMessages**

A setting that disables formatting for messages (all except bot messages that contain markdown) (`true`/`false`)

*Default value:*
```
false
```

---

#### **webchat/enableInlineMediaPlayers**

A setting that enables the built-in player to play media attachments in the chat area (`true`/`false`)

*Default value:*
```
true
```

---

#### **webchat/typingInterval**

Send a notification to the operator about the user typing a message no more often than the specified value (in ms)

*Default value:*
```
3000
```

---

#### **webchat/enableVoiceMessages**

Allow clients to record voice messages (make sure the Send button is enabled)

*Default value:*
```
false
```

---


### **Localization**

#### **webchat/locale**

The chat widget locale. The following options are available: `ru`, `en`, `id`, `az`

*Default value:*
```
"ru"
```

---

#### **webchat/locales**

Redefining [localization texts](Setting-up-language-localization)

*Default value:*
```
locales": {}
```

---


### **Chat header settings**

#### **webchat/hideBadBrowserWarning**

A setting that hides [warnings](Configuration-of-appearance-theme#badbrowser) about a browser that is not supported

*Default value:*
```
false
```

---

#### **webchat/chatHeader**

Chat [header](Configuration-of-appearance-theme#chatheader) settings

*Default value:*
```
{
    "showOrganisationUnit": false,
    "hideSearchText": false
}
```

---

#### **webchat/chatHeader/hideSearchText**

A setting that disables the display of text in the chat header displayed when searching for an operator

*Default value:*
```
false
```

---

#### **webchat/chatHeader/showOrganisationUnit**

A setting that enables displaying the department of the connected operator in the chat header

*Default value:*
```
false
```

---


### **Welcome form and feedback form settings**

#### **webchat/hideWelcome**

A setting that disables the display of the welcome form

*Default value:*
```
false
```

---

#### **webchat/welcomeForm**

Contact form settings in the welcome form. The visibility of the welcome form (the suggestion for the client to introduce themselves) is configured using the `pre.text` and `pre.notice` parameters.<br />For the form, you can use any set of fields available: phone, email, client's name. If you do not configure it otherwise, the form contains the full set of these parameters. For each field, the `visible` and `required` values are set, meaning that the fields are visible and required.<br /><br />You can configure a mask for the phone number as follows:<br />* The Latin symbol `X` is used to determine the position of the digits;<br />* For the digit positions that are optional, the Latin character `Y` is used (the optional positions are only allowed at the end of the mask).<br /><br />For example:<br />* A string "+7 (XXX) XXX-XX-XX" sets the "+7 (___) ___-__-__" mask<br />* A sting "8 (XX) XXX-XX-YY" sets the "8 (__) ___-__-__" mask, where 2 last positions are optional.<br /><br />If the mask is not set, by default, only digits are allowed with no separators. The field length is limited to 15 digits.<br />Errors in filling in fields are highlighted.

*Default value:*
```
{
    "pre": {
        "text": true,
        "notice": true
    },
    "phone": {
        "visible": true,
        "required": false,
        "mask": "+7 (XXX) XXX-XX-XX"
    },
    "email": {
        "visible": true,
        "required": true
    },
    "name": {
        "visible": true,
        "required": false
    }
}
```

---

#### **webchat/inactivityForm**

Settings of the form displayed in the chat unavailability mode (image 2). You can create your own set of fields from the available ones (phone, e-mail, client name). Also, in this section, you can change the text displayed above the form and after submitting the form.

*Default value:*
```
{
    "phone": true,
    "email": true,
    "name": true
}
```

---


### **Client's data**

#### **webchat/clientId**

The name of the property of the `window` object that contains the ID of the authorized user

*Default value:*
```
"clientId"
```

---

#### **webchat/clientData**

The name of the property of the `window` object that contains the client data of the authorized user

*Default value:*
```
"clientData"
```

---

#### **webchat/extendedAuth**

Extended authorization parameters. For more details, refer to the [Widget installation](Widget-installation#extended-authorization-optional) article.

*Default value:*
```
{}
```

---

#### **webchat/signature**

The name of the property of the `window` object that contains a digital signature of the authorized user

*Default value:*
```
"signature"
```

---


### **Settings of web and push notifications**

#### **webchat/webNotification**

Notification settings (image 3)

*Default value:*
```
{
    "title": "",
    "icon": ""
}
```

---

#### **webchat/webNotification/title**

Custom notification header

*Default value:*
```
none
```

---

#### **webchat/webNotification/icon**

Custom notification icon in the base64 format (JPG/PNG)

*Default value:*
```
none
```

---

#### **webchat/disableWebNotification**

Notification request setting (`true`/`false`)

*Default value:*
```
false
```

---

#### **webchat/pushNotification**

Push notification setting. To enable push notifications, set `enable:true` and fill in the `firebaseConfig` section with the details of your project in [Firebase](https://console.firebase.google.com/u/0/). For more details, refer to the **Getting Started** article.

*Default value:*
```
{
    "enable": "false",
    "firebaseConfig": {}
}
```

---


### **Settings of the social link panel**

#### **webchat/socialLinks**

Settings of the social link panel

*Default value:*
```
{
    "visible": false,
    "buttons": [
        {
            "url": "https://vk.com/",
            "tooltip": "VK",
            "image": "http://..."
        }
    ]
}
```

---

#### **webchat/socialLinks/visible**

A setting that enables/disables the social link panel

*Default value:*
```
false
```

---

#### **webchat/socialLinks/buttons**

Social link panel buttons. A collection of objects, each of which contains three properties: `url` (link), `tooltip` (hover hint), and `image` (link to an image or a [data: image](http://base64.resampled.ru/) URL)

*Default value:*
```
[
    {
        "url": "https://vk.com/",
        "tooltip": "VK",
        "image": "http://..."
    }
]
```

---


### **WebWidget settings**

#### **webchat/WebWidget**

Settings of the space in the chat area allocated for WebWidget<br /><br />* `url` - URL that is opened when the widget is clicked (required).<br />* `image` - Image URL or the image's [data: URL](http://base64.resampled.ru/) (required)

*Default value:*
```
none
```

---



![Img. 1. Message after sending contact data](assets/en/WelcomeSend.png)

Img. 1. Message after sending contact data

![Img. 2. Out-of-hours feedback form](assets/en/InactivityForm.png)

Img. 2. Out-of-hours feedback form

![Рис. 3. Browser notification](assets/en/WebNotification.png)

Img. 3. Browser notification
