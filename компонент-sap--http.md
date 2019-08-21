# Компонент sap-http
Обычный HTTP-адаптер.

Типовым отправителем является sap-http:foo?maximumBodySize=40&urlPath=/ZZZ&xsrfProtection=false&userRole=ESBMessaging.send&senderAuthType=RoleBased

## Параметры отправителя:
* maximumBodySize - лимит в мегабайтах
* urlPath - шаблон адреса вызова. Результат будет вида https://d012345678-iflmap.hcisbt.eu1.hana.ondemand.com/http/ZZZ
* userRole - имя роли пользователя
* senderAuthType - вид аутентификации

## Параметры получателя:
//TODO