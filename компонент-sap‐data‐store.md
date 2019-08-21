# Компонент sap‐data‐store

## Отправитель
Таких нет

## Получатель
* Для Write, Get, Delete имя записи берётся из **header.SapDataStoreId**
* Параметр qualifier везде указывает идентификатор локальной области видимости или в случае отсутствия означает глобальность
* encrypt - видимо шифрует


### Write, он же PUT
sap-data-store://DSNAME?operation=put&amp;encrypt=false&amp;alert=172800&amp;expires=7776000&amp;overwrite=true&amp;qualifier=io.rsug.cpi.camel

### Get
sap-data-store://DSBANE?operation=get&amp;delete=false&amp;qualifier=io.rsug.cpi.camel

### Select
sap-data-store://DSNAME?operation=select&amp;xml=true&amp;delete=true&amp;maxResults=1

### Delete
sap-data-store://DSNAME?operation=delete&amp;qualifier=io.rsug.cpi.camel
