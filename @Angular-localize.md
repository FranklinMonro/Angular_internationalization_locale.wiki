# @Angular/localize

## Add Package
```bash
cd Web/
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/cd73da8d-517b-4187-83e9-b4b66cc830a7)
```bash
ng add @angular/localize
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/1c0ba5fb-ba1c-406a-bb48-a82d2cd5598a)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/878b2a7c-2ea3-4eaf-aeb0-d61471f4d059)
> **When package is added on main.ts this line will be added `/// <reference types="@angular/localize" />`**
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/81bb7db5-37ad-4b7a-a902-b39c4bd45703)

## Setup Package
> **Edit `angular.json` file**
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/aef4115b-6a4f-473f-bda5-09563d0a0831)

> **Add follow to project -> web**

```json
 "i18n": {
        "sourceLocale": "en-US",
        "locales": {
          "fr-CA": {
            "translation": "src/locale/messages.fr.xlf",
            "baseHref": "fr-CA/"
          }
        }
      },
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/c8645b67-e0c0-42d5-9904-b90a7599ba24)

> **Add follow to architect -> build --> options**

```json
 "localize": ["fr-CA"],
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/d8b0fe16-81ee-4f23-9eb4-db251a948a04)
