#### Table of contents
* [The structure of the `webchat.theme` section in the `settings.json` configuration file](#the-structure-of-the-webchattheme-section-in-the-settingsjson-configuration-file)
* [`theme` section structure](#theme-section-structure)
* [Simplified theme customization](#simplified-theme-customization)
	* [**mfms** theme](#mfms-theme)
	* [**threadsim** theme](#threadsim-theme)
	* [**halcyon** theme](#halcyon-theme)
	* [**adaptive** theme](#adaptive-theme)
* [Configuration of component appearance](#configuration-of-component-appearance)
	* [Global](#global)
	* [AttachmentButton](#attachmentbutton)
	* [AudioPlayerClient](#audioplayerclient)
	* [AudioPlayerOperator](#audioplayeroperator)
	* [BackButton](#backbutton)
	* [BadBrowser](#badbrowser)
	* [Button](#button)
	* [Chat](#chat)
	* [ChatBody](#chatbody)
	* [ChatButton](#chatbutton)
	* [ChatHeader](#chatheader)
	* [ChatInput](#chatinput)
	* [ChatInvite](#chatinvite)
	* [ChatMessagesBadge](#chatmessagesbadge)
	* [ChatPoll](#chatpoll)
	* [ChatWelcome](#chatwelcome)
	* [CloseButton](#closebutton)
	* [DateBar](#datebar)
	* [Emoji](#emoji)
	* [EmojiButton](#emojibutton)
	* [InputText](#inputtext)
	* [Link](#link)
	* [MessageClient](#messageclient)
	* [MessageOperator](#messageoperator)
	* [MessageTime](#messagetime)
	* [MicrophoneButton](#microphonebutton)
	* [MicrophonePauseButton](#microphonepausebutton)
	* [Notification](#notification)
	* [Offline](#offline)
	* [Preloader](#preloader)
	* [Preview](#preview)
	* [QuickQuestions](#quickquestions)
	* [ScrollButton](#scrollbutton)
	* [ScrollButtonBadge](#scrollbuttonbadge)
	* [SendButton](#sendbutton)
	* [SocialLinks](#sociallinks)
	* [Typing](#typing)
	* [WebView](#webview)
	* [WebWidget](#webwidget)

### The structure of the `webchat.theme` section in the `settings.json` configuration file

Widget theme settings are located in the `theme` section of the `settings.json` configuration file. The section structure looks as follows:

```json
{
  "skin": {
    "name": "mfms",
    "colorMain": "#008aff",
    "colorSecond": "#05b8ff",
    "colorLines": "#dee4e9",
    "colorSubText": "#6e6e6e",
    "colorText": "#000",
    "colorBackground": "#fff",
    "width": "366px",
    "height": "420px"
  },
  "fonts": ["/font1.css", "https://example.com/font2.css"],
  "desktop": {
    "Global": {},
    "component1": {},
    "component2": {},
    "componentN": {}
  },
  "mobile": {
    "Global": {},
    "component1": {},
    "component2": {},
    "componentN": {}
  },
  "tablet": {
    "Global": {},
    "component1": {},
    "component2": {},
    "componentN": {}
  }
}
```

**Important!**

If you do not need to customize the appearance theme in great detail, and it will be enough to change the colors and size of the widget so that it matches the appearance of the site, we  recommend that you use [simplified theme customization](#user-content-Simplified-theme-customization).

### `theme` section structure

- `skin` - Simplified theme settings. This section allows selecting one of the predefined themes and override basic settings of the theme display. The section is optional. See [simplified theme customization](#user-content-Simplified-theme-customization)
- `fonts` - Array of links to CSS files of web fonts. These can be links to external resources (for example, Google Fonts), links to the files on the same domain (absolute or relative) or embedded data in the `data: URI` format. The section is optional.
- `desktop` - The section is used to customize the widget theme to be displayed in desktop browsers. This section is optional, it inherits the styles of the `skin` section and allows overriding them.
- `mobile` - The styles in this section are used for iOS devices (except for iPad) and Android devices with the screen width less than 768px. This section is optional, it inherits the styles of the `desktop` section and allows overriding them.
- `tablet` - The styles in this section are used for iPad and Android devices with the screen width more than 768px. This section is optional, it inherits the styles of the `mobile` section and allows overriding them.

**Important!**

For convenient use of the widget on mobile devices, the send button is enabled in the `mobile` section, and it is white by default.
We recommend configuring the button to match your guidelines as required (the [ChatInput](#chatinput) component).

### Simplified theme customization

The theme customization settings are located in the `skin` subsection of the `theme` section. The section might look as follows:

```json
{
  "skin": {
    "name": "mfms",
    "colorMain": "#008aff",
    "colorSecond": "#05b8ff",
    "colorLines": "#dee4e9",
    "colorSubText": "#6e6e6e",
    "colorText": "#000",
    "colorBackground": "#fff",
    "width": "366px",
    "height": "420px"
  }
}
```

The `skin` section contains the following fields (none of the fields are required; more detailed description of the fields is available for each of the themes):

| Field             | Description                                                                                   | Default values        |
| ----------------- | --------------------------------------------------------------------------------------------- | --------------------- |
| `name`            | Theme name. The following themes are available:<br>`mfms`, `threadsim`, `halcyon`, `adaptive` | `"threadsim"`         |
| `width`           | Widget width                                                                                  | `"366px"`             |
| `height`          | Widget height                                                                                 | `"420px"`             |
| `colorMain`       | Main base color                                                                               | `"#008aff"`           |
| `colorSecond`     | Additional base color                                                                         | `"#05b8ff"`           |
| `colorLines`      | Color of the lines and operator messages                                                      | `"#dee4e9"`           |
| `colorSubText`    | Additional text color                                                                         | `"#6e6e6e"`           |
| `colorText`       | Text color                                                                                    | `"#000000"`           |
| `colorBackground` | Widget background color                                                                       | `"#ffffff"`           |

#### **mfms** theme

![mfms theme](assets/ru/theme_mfms.png)

| Color             | Elements                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------|
| `colorMain`       | Start button background, client messages background, message input field background, borders and text button background     |
| `colorSecond`     | Background of the attachments preview and quoted messages area, background of the buttons when hovering                     |
| `colorLines`      | Line color, operator message background color, borders of text fields                                                       |
| `colorSubText`    | Color of the chat hide button, color of the replacement text of text fields, color of system messages                       |
| `colorText`       | Text color, text color in the header                                                                                        |
| `colorBackground` | Widget background, text color of the attachments preview and quoted messages area, text color of the message input field, header background|

####  **threadsim** theme

![threadsim theme](assets/ru/theme_threadsim.png)

| Color             | Elements                                                                                                                               |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `colorMain`       | Start button background, client messages background, button background, text color of the attachments preview and quoted messages area |
| `colorSecond`     | Background of the attachments preview and quoted messages area, color of the borders and text of the buttons when hovering             |
| `colorLines`      | Line color, operator message background color, borders of text fields                                                                  |
| `colorSubText`    | Color of the chat hide button, color of the replacement text of text fields, color of system messages                                  |
| `colorText`       | Text color, text color of the message input field, text color in the header                                                            |
| `colorBackground` | Widget background, message input field background, header background                                                                   |

#### **halcyon** theme

![halcyon theme](assets/ru/theme_halcyon.png)

| Color             | Elements                                                                                                                         |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `colorMain`       | Start button background, client messages background, message input field background, borders and color of the button text        |
| `colorSecond`     | Background of the attachments preview and quoted messages area, borders and text color of the buttons when hovering              |
| `colorLines`      | Line color, operator message background color, borders of text fields                                                            |
| `colorSubText`    | Color of the chat hide button, color of the replacement text of text fields, color of system                                     |
| `colorText`       | Text color, text color in the header                                                                                             |
| `colorBackground` | Widget background, color of the attachments preview and quoted messages area, message input field text color, header background  |

####  **adaptive** theme

In this theme, the chat window height corresponds to the height of the browser viewport.

![adaptive theme](assets/ru/theme_adaptive.png)

| Color             | Elements                                                                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `colorMain`       | Start button background, client messages background, button background, text color of the attachments preview and quoted messages area, header background |
| `colorSecond`     | Background color of the attachments preview and quoted messages area, background color of the buttons when hovering                                       |
| `colorLines`      | Line color, operator message background color, borders of text fields                                                                                     |
| `colorSubText`    | color of the replacement text of text fields, system messages color                                                                                       |
| `colorText`       | Text color, text color of the message input field                                                                                                         |
| `colorBackground` | Color of the chat hide button, widget background, input message field background, text color in the header                                                |

### Configuration of component appearance

To fine-tune the appearance of the components, the `theme` section has three child sections with settings for displaying chat components for different types of devices:

- `desktop` - Desktop browsers
- `mobile` - Browsers of iOS and Android devices
- `tablet` - iPad browsers or Android devices with the screen width more than 768px

Each of these sections can contain the `Global` subsection that contains the styles that will be inherited in the styles of the section components (and they can be overridden in the styles of the components). So, if, for example, you set the text color in the `desktop/Global` section (the `color` attribute), then this color will be used by all components in the `desktop` section, if another color is not specified in the component's style. If you set the value of the `color` attribute, for example, for the `desktop/ChatInput` component, the component will use this overridden value. In general, the chain of inheritance and redefinition of styles looks like the following:

![Style inheritance](assets/ru/theme_over.svg)

Most of the settings are usual CSS properties. See the following below:

- A list of components for editing
- Matching properties of component settings with CSS properties

Note: the settings that are not described below will be ignored.

#### Global

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |

#### AttachmentButton

![AttachmentButton](assets/en/AttachmentButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### AudioPlayerClient

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| errorColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| timeColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| speechTextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Color of expanded text |
| speechButtonBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color of speech button |
| speechButtonColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color of speech button |
| speechPreloaderIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to image of speech preloader icon |
| preloaderColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Background color |
| progressThumbBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| progressTrackBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| progressFilledBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| playBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| pauseBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| playIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| pauseIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |

#### AudioPlayerOperator

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| errorColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| timeColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| speechTextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Color of expanded text |
| speechButtonBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color of speech button |
| speechButtonColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color of speech button |
| speechPreloaderIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to image of speech preloader icon |
| preloaderColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Background color |
| progressThumbBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| progressTrackBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| progressFilledBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Background color |
| playBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| pauseBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| playIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| pauseIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |

#### BackButton

![BackButton](assets/en/BackButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Background image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### BadBrowser

![BadBrowser](assets/en/BadBrowser.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| openBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Expanded icon |
| closeBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Collapsed icon |

#### Button

![Button](assets/en/Button.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| maxHeight | [max-height](https://developer.mozilla.org/en-US/docs/Web/CSS/max-height) | Maximum height |
| maxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| backgroundPosition | [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) | background image position |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| fontSizeHover | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size (hover) |
| colorHover | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color (hover) |
| backgroundColorHover | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color (hover) |

#### Chat

![Chat](assets/en/Chat.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| transitionType | - | Transition type (integer number from 0 to 8, 0 by default, without animation) |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius |
| boxShadow | [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) | Shadow |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Height |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width |
| right | [right](https://developer.mozilla.org/en-US/docs/Web/CSS/right) | Distance between the element's right edge and the page's right edge |
| bottom | [bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/bottom) | Distance between the element's bottom edge and the page's bottom edge |
| scrollbarWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Scrollbar width |
| scrollbarBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Scrollbar color |
| scrollbarBorderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Scrollbar border radius |

#### ChatBody

![ChatBody](assets/en/ChatBody.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| boxShadow | [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) | Shadow |

#### ChatButton

![ChatButton](assets/en/ChatButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Button image path |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Button background color |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Button border radius |
| boxShadow | [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) | Button shadow |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Button height |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Button width |
| right | [right](https://developer.mozilla.org/en-US/docs/Web/CSS/right) | Distance between the element's right edge and the page's right edge |
| bottom | [bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/bottom) | Distance between the element's bottom edge and the page's bottom edge |

#### ChatHeader

![ChatHeader](assets/en/ChatHeader.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| welcomeFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size "Welcome to chat!" |
| welcomeFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight "Welcome to chat!" |
| welcomeFontColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color "Welcome to chat!" |
| borderBottom | [border-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom) | Bottom border of the component |
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Height |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image or gradient |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Background image size |
| backgroundPosition | [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) | background image position |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| contentPadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Content block padding |
| contentCentered | - | centered |
| avatarWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Avatar width |
| avatarHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Avatar height |
| searchingFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size "Looking for operator" |
| searchingFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight "Looking for operator" |
| searchingColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color "Looking for operator" |
| spinnerBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Preloader image |
| agentNameColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Agent name font color |
| agentNameFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Agent name font size |
| agentNameFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Agent name font weight |
| agentNameMaxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Agent name maximum width |
| agentInfoColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Additional info font color |
| agentInfoFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Additional info font size |
| agentInfoFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Additional info font weight |
| agentInfoMaxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width of additional info |

#### ChatInput

![ChatInput](assets/en/ChatInput.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| wrapperHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Component height |
| wrapperBorderTop | [border-top](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top) | Component top border style |
| wrapperBorder | [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border) | Component border style |
| wrapperPadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Component padding area |
| wrapperBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Component background color |
| buttonsPlacement | - | Options for placing buttons in the component, button names: “attach”, “send”, “emoji”, `buttonsPlacement: [[buttons on the left side], [buttons on the right side]]`. The array uses only those buttons that should be available to clients. Supported assemblies: no buttons; one right; one, one right left; two right; one on the left, two on the right. Also see examples of setting up the "attach" button in the [[FAQ]] |
| placeholderColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Placeholder text color |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Input field background color |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Input field text color |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight |
| paddingTop | [padding-top](https://developer.mozilla.org/en-US/docs/Web/CSS/padding-top) | Inner top padding of the input field |
| paddingBottom | [padding-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/padding-bottom) | Inner bottom padding of the input field |
| paddingLeft | [padding-left](https://developer.mozilla.org/en-US/docs/Web/CSS/padding-left) | Inner left padding of the input field |
| paddingRight | [padding-right](https://developer.mozilla.org/en-US/docs/Web/CSS/padding-right) | Inner right padding of the input field |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius of input field |
| deleteRecordButtonBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to the image of the delete voice message button |
| playRecordButtonBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to the image of the play voice message button |
| pauseRecordButtonBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to the image of the pause voice message button |
| recordPlayerMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | External margins of the voice message player |
| recordingTimeColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color of the duration of the voice message while recording |
| playbackTimeColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color of the duration of the voice message while playing |
| progressSliderBarColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Color of the voice message progress slider bar |
| progressSliderThumbColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Color of the voice message progress slider thumb |
| progressSliderFilledColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Color of the played part of the voice message slider bar |
| recordingLedColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Recording LED color |
| buttonsContainerTop | [top](https://developer.mozilla.org/en-US/docs/Web/CSS/top) | Positioning relative to the top edge |
| circleButtonBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |

#### ChatInvite

![ChatInvite](assets/en/ChatInvite.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| transitionType | - | Transition type (integer number from 0 to 4, 0 by default) |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| maxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Bubble background color |
| filter | [filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) | Filter |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Height |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width |
| right | [right](https://developer.mozilla.org/en-US/docs/Web/CSS/right) | Distance between the element's right edge and the page's right edge |
| bottom | [bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/bottom) | Distance between the element's bottom edge and the page's bottom edge |
| buttonColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Close button foreground color |
| buttonBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Close button background color |

#### ChatMessagesBadge

![ChatMessagesBadge](assets/en/ChatMessagesBadge.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| lineHeight | [line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height) | Line height |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Bubble background color |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Height |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width |
| right | [right](https://developer.mozilla.org/en-US/docs/Web/CSS/right) | Distance between the element's right edge and the page's right edge |
| bottom | [bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/bottom) | Distance between the element's bottom edge and the page's bottom edge |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius |

#### ChatPoll

![ChatPoll](assets/en/ChatPoll.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| starDisabledOutlineImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Outline disabled star image path |
| starOutlineImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Outline star image path |
| starFilledImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Filled star image path |
| starFilledRatedImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Filled star image path for result output |
| starWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Star width |
| starHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Star height |
| textMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Question text margin area |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Question text font color |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Question text font size |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Question text font family |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Question text font weight |
| thanksFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Thanks text font weight |
| thanksColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Thanks text font color |
| thanksFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Thanks text font size |
| thanksFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Thanks text font family |
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |

#### ChatWelcome

![ChatWelcome](assets/en/ChatWelcome.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width |
| maxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width |
| textAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Text alignment |
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Form margin area |
| headerMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Form header margin area |
| buttonMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Button margin area |
| buttonFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Button font size |
| textColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Main text color |
| textFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Main text font size |
| textFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Main text font family |
| textTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Main text alignment |
| textMarginBottom | [margin-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-bottom) | Main text bottom margin |
| subtextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Main text font |
| subtextFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Additional text color |
| subtextFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Additional text font family |
| subtextTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Additional text alignment |
| subtextMarginBottom | [margin-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-bottom) | Additional text bottom margin |
| greetTextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Main welcome message text color |
| greetTextFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Main welcome message text font size |
| greetTextFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Main welcome message text font family |
| greetTextTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Main welcome message text alignment |
| greetTextMarginBottom | [margin-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-bottom) | Main welcome message text bottom margin |
| greetSubtextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Additional welcome message text color |
| greetSubtextFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Additional welcome message text font size |
| greetSubtextFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Additional welcome message text font family |
| greetSubtextTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Additional welcome message text alignment |
| greetSubtextMarginBottom | [margin-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-bottom) | Additional welcome message text bottom margin |
| greetImageDisplay | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Welcome message image display type |
| greetImageMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Welcome message image margin area |
| greetImageBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Welcome message image path |
| greetImageWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Welcome message image width |
| greetImageHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Welcome message image height |
| feedbackPadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Message text padding area |
| feedbackTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Message text align |
| feedbackFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Message text font weight |
| feedbackColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Message text font color |
| feedbackFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Message text font size |
| feedbackFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Message text font family |
| feedbackPlaceholderColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Message placeholder text color |
| feedbackMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Message text margin area |
| feedbackBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Message text background color |
| feedbackBorderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Message text border radius |
| feedbackBorderTopWidth | [border-top-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-width) | Message text top border width |
| feedbackBorderRightWidth | [border-right-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-right-width) | Message text right border width |
| feedbackBorderBottomWidth | [border-bottom-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-width) | Message text bottom border width |
| feedbackBorderLeftWidth | [border-left-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-left-width) | Message text left border width |
| feedbackBorderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Message text border color |
| feedbackLimiterColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Message text limiter margin area |
| feedbackLimiterMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Message text limiter margin area |

#### CloseButton

![CloseButton](assets/en/CloseButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Background image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| display | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Button display type |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### DateBar

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius |
| boxShadow | [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) | Shadow |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |

#### Emoji

![Emoji](assets/en/Emoji.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |

#### EmojiButton

![EmojiButton](assets/en/EmojiButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### InputText

![InputText](assets/en/InputText.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| placeholderColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Placeholder text color |
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| textAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Text alignment |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| borderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Border radius |
| borderTopWidth | [border-top-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-width) | Top border width |
| borderRightWidth | [border-right-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-right-width) | Right border width |
| borderBottomWidth | [border-bottom-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-width) | Bottom border width |
| borderLeftWidth | [border-left-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-left-width) | Left border width |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| errorBackground | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color on error |

#### Link

![Link](assets/en/Link.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| containerType | - | Type of link preview display: "full" (default), "compact" |
| containerBorder | [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border) | Link preview border style |
| outMarginRight | [margin-right](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-right) | Right margin for preview of incoming message |
| inMarginLeft | [margin-left](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-left) | Left margin for preview of outgoing message |
| titleFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Page title font weight |
| titleFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Page title font size |
| titleColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Page title font color |
| urlFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Link font size |
| urlColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Link font color |
| descriptionFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Description font size |
| descriptionColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Description font color |

#### MessageClient

![MessageClient](assets/en/MessageClient.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| borderTopLeftRadius | [border-top-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-right-radius) | Bottom right border radius |
| blinkBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color of blinking message |
| pointerType | - | Pointer type. Valid values: "1", "2" |
| pointerDisplay | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Pointer display type |
| marginTop | [margin-top](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-top) | Margin top |
| quoteColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Quote font color |
| quoteFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Quote font size |
| quoteBorderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Quote border color |
| addQuoteImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to quote button image |
| addQuoteImageSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Quote button image background size |
| attachmentImageWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Attached image width |
| attachmentImageHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Attached image height |
| attachmentImagePadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area of message with attached image |
| attachmentImagePendingIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment preloading icon |
| attachmentImagePendingIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment preload icon size |
| attachmentImageErrorIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment loading error icon |
| attachmentImageErrorIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment loading error icon size |
| attachmentImageInfoColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Attached image description font color |
| attachmentImageInfoFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Attached image description font size |
| attachmentErrorMessageColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Upload file error description font color |
| attachmentErrorMessageMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Upload file error description margin area |
| statusIconWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | The width of the icon showing message reading status |
| statusIconHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | The heigth of the icon showing message reading status |
| statusIconColor | - | The color of the icon showing message reading status |
| linkFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Link font family |
| linkFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Link font size |
| linkColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Link font color |
| linkFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Link font weight |
| attachmentIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment icon |
| attachmentIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment icon size |
| attachmentIconHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment icon (hover) |
| attachmentPendingIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment preloading icon |
| attachmentPendingIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment preload icon size |
| attachmentErrorIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment error icon |
| attachmentErrorIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment error icon size |

#### MessageOperator

![MessageOperator](assets/en/MessageOperator.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| avatarDisplay | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Avatar display type |
| avatarImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Avatar default image path |
| avatarWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Avatar width |
| avatarHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Avatar height |
| avatarBottom | [bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/bottom) | Avatar bottom offset |
| maxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| borderTopLeftRadius | [border-top-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-right-radius) | Bottom right border radius |
| blinkBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color of blinking message |
| pointerType | - | Pointer type. Valid values: "1", "2" |
| pointerDisplay | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Pointer display type |
| marginTop | [margin-top](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-top) | Margin top |
| quoteColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Quote font color |
| quoteFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Quote font size |
| quoteBorderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Quote border color |
| addQuoteImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Path to quote button image |
| addQuoteImageSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Quote button image background size |
| attachmentImageType | - | Display type of attached image: "compact" (default), "full". |
| attachmentImageWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Attached image width |
| attachmentImageHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Attached image height |
| attachmentImagePadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area of message with attached image |
| attachmentImagePendingIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment preloading icon |
| attachmentImagePendingIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment preload icon size |
| attachmentImageErrorIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment loading error icon |
| attachmentImageErrorIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment loading error icon size |
| attachmentImageInfoColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Attached image description font color |
| attachmentImageInfoFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Attached image description font size |
| attachmentErrorMessageColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Upload file error description font color |
| attachmentErrorMessageMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Upload file error description margin area |
| linkFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Link font family |
| linkFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Link font size |
| linkColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Link font color |
| linkFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Link font weight |
| attachmentIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment icon |
| attachmentIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment icon size |
| attachmentIconHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment icon (hover) |
| attachmentPendingIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment preloading icon |
| attachmentPendingIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment preload icon size |
| attachmentErrorIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Attachment error icon |
| attachmentErrorIconSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Attachment error icon size |

#### MessageTime

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color |
| fontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Font weight |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| marginTop | [margin-top](https://developer.mozilla.org/en-US/docs/Web/CSS/margin-top) | Top offset |

#### MicrophoneButton

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleOpacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| circleBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleBackgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| circleBackgroundPosition | [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) | Circle button background image position |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### MicrophonePauseButton

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleOpacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| circleBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleBackgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| circleBackgroundPosition | [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) | Circle button background image position |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### Notification

![Notification](assets/en/Notification.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| linkColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Link text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| fontStyle | [font-style](https://developer.mozilla.org/en-US/docs/Web/CSS/font-style) | Font style |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| margin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Margin area |
| textAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Text alignment |

#### Offline

![Offline](assets/en/Offline.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| maxWidth | [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width) | Maximum width |
| textAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Text alignment |
| textColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Main text color |
| textFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Main text font size |
| textFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Main text font family |
| textFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Main text font weight |
| subtextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Additional text font color |
| subtextFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Additional text font size |
| subtextFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Additional text font family |
| subtextFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Additional text font weight |
| buttonMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Button margin area |

#### Preloader

![Preloader](assets/en/Preloader.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Overlay background color |
| spinnerBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Preloader image |

#### Preview

![Preview](assets/en/Preview.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| attachmentIcon | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Document attachment icon |
| buttonBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Close button image path |
| buttonWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Close button width |
| buttonHeight | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Close button height |
| quotedMessageBorderLeft | [border-left](https://developer.mozilla.org/en-US/docs/Web/CSS/border-left) | The left border of the quoted message |
| quotedMessageBorderRight | [border-right](https://developer.mozilla.org/en-US/docs/Web/CSS/border-right) | The right border of the quoted message |
| quotedMessageBorderTop | [border-top](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top) | The top border of the quoted message |
| quotedMessageBorderBottom | [border-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom) | The bottom border of the quoted message |
| quotedMessagePadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area of the quoted message |
| quotedMessageWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Quoted message wrapper width |
| quotedMessageMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Quoted message wrapper margin area |
| quotedMessageFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Quoted message font family |
| quotedMessageColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Quoted message font color |
| quotedMessageFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Quoted message font size |
| quotedMessageFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Quoted message font weight |
| linkFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Link font family |
| linkFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Link font size |
| linkColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Link font color |
| linkFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Link font weight |

#### QuickQuestions

![QuickQuestions](assets/en/QuickQuestions.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| direction | [direction](https://developer.mozilla.org/en-US/docs/Web/CSS/direction) | Direction. Valid values: "row" (default value), "column" |
| containerBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Container background color |
| buttonFontWeight | [font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight) | Button font weight |
| buttonFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Button font size |
| buttonFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Button font family |
| buttonBorderRadius | [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) | Button border radius |
| buttonMargin | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin) | Button margin area |
| buttonBorder | [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border) | Button border style |
| buttonBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Button background color |
| buttonColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Button text color |
| buttonBorderHover | [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border) | Button border style (hover) |
| buttonBackgroundHover | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Button background color (hover) |
| buttonColorHover | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Button text color (hover) |
| buttonBorderActive | [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border) | Button border style (pressed) |
| buttonBackgroundActive | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Button background color (pressed) |
| buttonColorActive | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Button text color (pressed) |

#### ScrollButton

![ScrollButton](assets/en/ScrollButton.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Button width |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Button height |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Button image path |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Button background color |

#### ScrollButtonBadge

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Bubble background color |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Height |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width |
| top | [top](https://developer.mozilla.org/en-US/docs/Web/CSS/top) | Positioning relative to the top edge of the scroll button |

#### SendButton

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| borderWidth | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) | Border width |
| borderStyle | [border-style](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style) | Border style |
| borderColor | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color |
| backgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| backgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleOpacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Opacity |
| circleBackgroundImage | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path |
| circleBackgroundSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |
| circleBackgroundPosition | [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) | Circle button background image position |
| borderColorHover | [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color) | Border color (hover) |
| backgroundImageHover | [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image) | Background image path (hover) |

#### SocialLinks

![SocialLinks](assets/en/SocialLinks.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Section padding area |
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Section background color |
| fontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Font family |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Text color |
| cellWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Width of button cell |
| buttonSize | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Button zize |
| buttonBackgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Button background color |
| buttonImageSize | [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size) | Button image size |

#### Typing

![Typing](assets/en/Typing.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| avatarDisplay | [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display) | Avatar display type |
| color | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Font color |
| opacity | [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity) | Text opacity |
| fontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Font size |
| containerPadding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Block padding area |
| containerBackground | [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background) | Block background color |
| containerWidth | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Block Width |
| borderTopLeftRadius | [border-top-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-bottom-right-radius) | Bottom right border radius |
| animationPreset | - | Animation type. Valid values: 1, 2 |

#### WebView

![WebView](assets/en/WebView.png)

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| backgroundColor | [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color) | Background color |
| errorTextColor | [color](https://developer.mozilla.org/en-US/docs/Web/CSS/color) | Error message font color |
| errorTextFontSize | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) | Error message font size |
| errorTextFontFamily | [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) | Error message font family |
| errorTextTextAlign | [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) | Error message text alignment |

#### WebWidget

| Setting name | CSS property | Description |
|----------------------------------|--------------------------------|---------------------------------|
| padding | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding) | Padding area |
| width | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width) | Ширина изображения |
| height | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height) | Высота изображения |


