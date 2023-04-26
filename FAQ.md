### FAQ

<details>
    <summary>
        How to update the widget without losing my configuration settings 
    </summary>

---

Before you begin, take a look at the changelog for the new version [here](https://github.com/pointofpresence/gittestsimple/releases 'Releases').

You can get the updated code as follows:

- Download [here](https://github.com/pointofpresence/gittestsimple/releases 'Releases') the version that you need
- Download it from the [main page](https://github.com/pointofpresence/gittestsimple) -> click **Code** -> click **Download ZIP**

> **Important!** The widget version must not be higher than the app backend version.

1. Obtain the `threadswidget-5.100500.2.min.js` file and place it in the same directory where the previous chat version was located (it can be the root folder of the site/the site catalog).

2. In the `settings.json` configuration file, change the `filename` value – the difference will only be in the widget version specified in the name.

    **For example:**

    The previous value was as follows:

    ```js
    "filename": "../../threadswidget-3.28.0.min.js",
    ```

    You have downloaded the 5.100500.2 version of the widget, so you change the value as follows:
    
    ```js
    "filename": "../../threadswidget-5.100500.2.min.js",
    ```

In some cases, if specified in [release notes](https://github.com/pointofpresence/gittestsimple/releases), you need to update the widget initialization code. The code is available in the documentation: the **Widget code** section in the **Widget installation** article.

---

</details>

<details>
    <summary>
        How to manage permissions for sending files by clients
    </summary>

---

1. To disable clients' ability to add attachments to messages, change the `buttonsPlacement` setting of the [`ChatInput`](Theme-settings#chatinput) component by removing the `"attach"` element from the list of buttons. 

    **For example:**

    The previous value of the `buttonsPlacement` setting was as follows: 

    ```json
    "buttonsPlacement": [
     ["emoji"],
      ["attach", "send"]
    ]
    ```

    To disable the attachment button, remove the `"attach"` element:

    ```json
    "buttonsPlacement": [
      ["emoji"],
      ["send"]
    ]
    ```
2. To prohibit clients attaching specific types of files and/or to change the maximum allowed size of the files that can be attached, please contact the support team for their assistance with the configuration.

---

</details>

<details>
    <summary>
        What are WebPush notifications and how to check their work
    </summary>

---

Using `WebPush` notifications for the web chat helps you expand the possibilities of communication with your clients. This technology delivers messages to the client even if the tab with the widget is not opened.

For `WebPush`, `service worker` (sw) is used. `service worker` is a script that the browser runs in the background, separate from the page.

You can find the how-to on the WebPush configuration and getting the `service worker` script in the [[Getting started]] article.

To check `WebPush` notifications, do the following:

1. Log into the agent WP and switch to the **Active** status (you get your credentials from your account manager).

2. In another browser, load the page with the widget and send a message in it. You will see this message in the agent WP.

3. Close the page with the widget, but leave the browser running.

4. Reply to the message in the agent WP.

In the browser, you will receive a web notification about a new message from the agent.

---

</details>

<details>
    <summary>
        How to embed the widget into the authorized zone of the website (for example, dashboard, online bank)
    </summary>

---

In the authorized zone of the website, you can pass an identifier that is unique for each user to the chat. This is required to create the "client in WP"-"website user" connection.

Such a user's session can access the chat history on any tab where the website with the chat is opened within the authorized zone. For more details, refer to the [[Widget installation]] article.

---

</details>

<details>
    <summary>
        How to change the image of the chat's standard start button
    </summary>
    
****

You can change the standard image ("cloud") to your own one that matches your website better. To do this:

1. Code the required image in the base64 format using any [online service](http://base64.resampled.ru/).
2. In the `theme` section of the `settings.json` configuration file, configure the `ChatButton` parameter.
3. In the "backgroundImage" value, specify the link to the required image in the base64 format.
4. If necessary, adjust the sizes of the image and the button, their backgrounds and indents.

**For example:**

```json
"theme": {
    "desktop": {
        "ChatButton": {
        "backgroundImage": "data:image/jpeg;base64...."
        "backgroundColor": "#61298a",
        "backgroundSize": "80%",
        "width": "100px",
        "height": "100px",
        "right": "20px",
        "bottom": "72px",
        "borderRadius": "50%",
        "boxShadow": "0 4px 25px 0px rgba(0,0,0,.5)"
        }
    }
},
```

| Default state                          | State after                          |
| -------------------------------------- | ------------------------------------ |
| ![before](assets/ru/custom_before.png) | ![after](assets/ru/custom_after.png) |

---

</details>

<details>
    <summary>
        How to create your own chat button
    </summary>

---

You can use a custom button to open/hide the chat instead of the standard start button. To switch the chat to the mode without the standard start button, set the `isContainerHidden` parameter in the `settings.json` configuration file to `true`. To see the example of the file, go [here](https://github.com/pointofpresence/gittestsimple/tree/main/examples/Custom%20button 'Кастомная кнопка').

When using a custom button, you need to ensure the implementation of standard business cases for the chat users.
To do this, ensure that these methods are called by embedding them in the code of your site page.

A required script is as follows:

1. Open the widget (the container with the chat) when a user clicks the custom button. The `ThreadsWidget.showChat()` method is used.

Optional scripts (use them if you want to apply these features)

1. Show the number of messages unread by the client on your button. The `ThreadsWidget.on(event, callback)` method allows you to subscribe to the `changeUnreadCounter` event. When the even occurs, the `callback` function receives the number of messages that the client hasn't read yet. You can display the resulting number on your button.
2. Hide the button if the widget display rules are configured in the admin WP of the chat platform (for example, during the contact center's non-working hours or for any other reason). The `ThreadsWidget.on(event, callback)` method allows you to subscribe to the `changeOperationMode` event. When the event occurs, parameters on the reason why that chat has become unavailable will be passed to the `callback` function. You can use these parameters to hide the chat button or to warn the client.
3. Forcibly hide the chat at any moment. The `ThreadsWidget.hideChat()` method is used.

See additional descriptions of the API methods in the [[Methods and properties of API]] article.
See the examples of embedding the methods in the code in the `example.html` file [here](https://github.com/pointofpresence/gittestsimple/tree/main/examples/Custom%20button 'Custom button').

---

</details>

<details>
    <summary>
        How to change the widget localization and customize your texts
    </summary>

---

You manage the language localizations in the `settings.json` configuration file using the `locale` and `locales` parameters.
Specify the preferred locale in the `locale` parameter.

You can configure tests in `settings.json` as well. To do this, specify the following in the `locales` parameter:

- The label key
- The language code
- The value for this language

See the example of the file [here](https://github.com/pointofpresence/gittestsimple/tree/main/examples/Locale 'Localization').

For more details on localization processes, refer to the [[Setting up language localization]] article.

---

</details>

<details>
    <summary>
        How to set up advanced widget theming
    </summary>

---

You specify the widget theme in the `theme` section of the `settings.json` file.
See the example of the theme configuration for individual chat components [here](https://github.com/pointofpresence/gittestsimple/tree/main/examples/Theming 'Theming'). In the example, the following settings are shown:

- Size of the chat area
- Chat's background color
- Theme of clients' and agents' messages
- Notification that the agent is typing a message

All themes with components available for configuration are described in the [[Theme settings]] article.

---

</details>

<details>
    <summary>
        How to install the widget via npm or yarn
    </summary>

---

The repository contains the `package.json` file, which allows using the chat widget as a Node.js module.

- To install the chat widget by the rpm package manager, use the following command:
    ```
    npm i git+https://github.com/pointofpresence/gittestsimple.git
    ```

- To install the chat widget by the yarn package manager, use the following command:

    ```
    yarn add git+https://github.com/pointofpresence/gittestsimple.git
    ```

---

</details>

<details>
    <summary>
        How to install the chat code via Google Tag Manager
    </summary>

---

> Note that any issues with Google Tag Manager also effect the chat widget operation. If you have the ability to directly insert code into your website, then it is better to use it.

To install the chat widget on your website via Google Tag Manager, you need to complete the steps similar to the ones described in the [[Getting started]] article, except that the initialization code will be placed not on the page, but on the GTM platform.

1. Before you begin, make sure the Google Tag Manager code is installed on the website where you want to place the chat widget.

2. Complete the steps described in [[Getting started]] up to step 9.

3. Open Google Tag Manager and go to **Workspace** -> **Overview** -> **Add a new tag**.

    ![New tag](assets/en/gtm/1.png)

4. Click **Add a new tag** -> **Tag Configuration** and select **Custom HTML**.

    ![Custom HTML](assets/en/gtm/2.png)

5. Copy the widget initialization code from the [Getting started](Getting-started#user-content-9-Embed-the-widget-on-your-website.) page and insert it into the **HTML** field.

6. At the end of the initialization script, specify the path to the `settings.json` configuration file. Make sure to set the absolute path to the file from the root of your site as the value of the parameter. For more details, refer to the [[Getting started]] article.

7. Scroll down and click anywhere in the **Triggering** section to select a trigger to activate the tag on your website.

    ![Triggers](assets/en/gtm/4.png)

8. Select the **All pages** trigger and leave the rest of the default settings.

    ![Select trigger](assets/en/gtm/5.png)

9. Click **Save** and enter the tag name.

    ![Save](assets/en/gtm/6.png)

10. Click **Submit** in the upper right corner of the workspace.

    ![Submit](assets/en/gtm/7.png)

11. Add the name and the description of the version and click **Publish**.

    ![Publish](assets/en/gtm/8.png)

The chat widget will appear on your website in several minutes.

---

</details>
