#### Table of contents
* [Configuration file parameters responsible for localization](#configuration-file-parameters-responsible-for-localization)
* [Localization application logic](#localization-application-logic)
* [Structure of the `locales` section of the settings.json configuration file](#structure-of-the-locales-section-of-the-settingsjson-configuration-file)
* [Description of localization keys](#description-of-localization-keys)
* [Example of redefining some locales](#example-of-redefining-some-locales)
* [Default structure and values](#default-structure-and-values)

## Widget Language Localization

You can customize your labels and text to match the widget to your website localization. 
The package includes localization for all widget labels in the following languages: Russian (ru), English (en), Indonesian (id), Azerbaijani (az). They are included in the widget code. You can add any number of additional locales or override the settings of the existing ones. 
You manage localizations in the `settings.json` file.
For configuration, specify the label key, the language code, and the value for this language in the `settings.json` file in the `locales` branch. In [this example](../tree/master/examples/Locale), you can see a setting option where some labels have been changed.

### Configuration file parameters responsible for localization

You manage the localization settings in the `settings.json` file.

| Parameter| Data Type    | Default      | Description                                                                                                           |
| -------- | ------------ | ------------ | --------------------------------------------------------------------------------------------------------------------- |
| locale   | string       | "en"         | Preferred locale – a language code in the ISO 639-1 format                                                            |
| locales  | JSON object  | {}           | Object with keys to define locales. Only the keys and language codes whose values you want to override are specified. |

### Localization application logic 

When setting up localization in `settings.json`, you can specify a preferred locale. 
To change the widget locale on the fly, use the [`setLocale`](<methods-and-properties-od-api#`SDK-API-ThreadsWidget.setLocale(locale)`>) method.

The label locale in the widget is defined using the following logic:

1. Current locale: the link specified during widget initialization or specified by the locale change method. If the current one is not set, then:
2. Preferred: the one selected in  `settings.json`. If the preferred locale is not set, then:
3. Default: the `en` locale.

Priority of label display:

1. Redefined (overridden) in the `setting.json`. If they are not set, then:
2. [Default](#user-content-Default-structure-and-values)

### Structure of the `locales` section of the settings.json configuration file

```json
{
  "section": {
    "subsection": {
      "element1": {
        "language1": "value for language 1",
        "language2": "value for language 2"
      }
    }
  }
}
```

### Description of localization keys

The final value of the key is an object that contains `language code`: `values for language` in the properties of the pair (see the [structure](#user-content-Default-structure-and-values))



### Example of redefining some locales

`settings.json`:

```json
{
    "locale": "ru",

    ... // other settings

    "locales": {
        "ChatWelcome": {
            "remained": {
                "ru": "Осталось"
            },
            "identification": {
                "pre": {
                    "notice": {
                        "ru": "Представьтесь, пожалуйста, и начнём.",
                        "en": "Please, introduce yourself."
                    }
                }
            }
        },
        "ChatInput": {
            "placeholder": {
                "en": "Type your message here..."
            }
        }
    }
}
```

### Default structure and values

```json
{}
```
