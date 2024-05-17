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
