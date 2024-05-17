# Postgres DB

## Creating of DB
### Automatic DB creation
> **_The DB should create automaticlly with this script_**
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/1703296e-57f6-4484-8d1b-df85bd8e50c9)
### Manually DB creation
> **_If you have to create DB manually please follow these steps_**
```bash
docker ps -a
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/9b06aea3-e14b-4da2-80a7-e96e9a65bace)
```bash
docker exec -it angular_internationalization_locale_devcontainer-db-1 bash
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/6cfe3be5-975f-4ff7-9446-0051f85e9953)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/2e74970f-98cf-4f81-8b98-c5ba2e3764ef)
```bash
psql -U postgres -f ./docker-entrypoint-initdb.d/create_db.sql
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/daa898bf-4d00-467c-be3a-b3c83178acf8)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/16130d79-5b4d-412f-a8ff-98f2890ba83e)

# PGAdmin
## Create server on PGAdmin
### Login into PGAdmin
> **_Dev Container must run_**
```url
http://localhost:5050/
```
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/82b1e1af-533e-4aa4-b6d2-4f36ec470bc7)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/1c18448d-4b3d-4af7-83ab-463f7c719f93)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/2e353bf3-5576-4553-9bb7-1c21612b5b1b)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/07ffd8c4-3389-4d18-b79a-dd1f71420af8)
### Add DB to server
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/1734398b-b9d2-4d64-b859-aea8839eb6dd)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/442595fa-5cd6-42de-8842-39dc47d411c6)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/ea6df302-2d0f-4f13-a063-11991397ddb5)
![image](https://github.com/FranklinMonro/Angular_internationalization_locale/assets/34055502/fe42a37b-82b4-4f9a-bf97-67ed35b3a959)
