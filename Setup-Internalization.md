# Setup Internalization

## Setup HTML File For Internalization

### Add `i18n` Flag To Tags
```html
<mat-label i18n>Firstname</mat-label>
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/a8844d04-461f-42d5-8e21-e3026f6507f1)

### Extract Files To Locale
```bash
cd Web/
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/a11266c2-982d-4bdb-bf28-88e536dcce13)
```bash
ng extract-i18n --output-path src/locale
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/0a3930da-5a75-4c1a-9a87-9ccb2b4687e8)

> **Make a copy of file and name as per `angular.json`**

![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/67c013ec-ff80-4c21-9500-cd7fc892d537)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/e5354011-5049-407d-9113-d7361a8e29a3)

> **Add `<target></target>` tags to lines that needs to be translated**

```html
<source>Time Zone</source>
<target>Fuseau horaire</target>
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/eeeca419-9e73-476b-8dca-a16ff7b4f7c7)

> **_When there is a `pipe` Angular will handle the conversion_**
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/3736d6e3-fc18-48e6-aa38-701da44b208d)
