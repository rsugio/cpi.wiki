# Полезные кэмел-артефакты в CPI

## msg.headers.CamelHttpUri
Полный адрес запроса вида https://noway.nohow:1443/resource/path?azaza=lalkalalka. Если установлен то переопределяет адреса в канале (статические или динамические).

`String __next = js?.d?.__next`

`if (__next) msg.setHeader('CamelHttpUri', __next)`

## msg.headers.CamelHttpUrl
Это https://noway.nohow:1443/resource/path

## msg.headers.CamelHttpQuery
Это azaza=lalkalalka


## msg.headers.CamelHttpMethod
Что-то из списка GET, POST, PUT, DELETE, HEAD, etc.

## msg.headers.CamelHttpResponseCode
Обычный код ответа.

## msg.headers.CamelHttpResponseText
Текст ответа в HTTP-заголовке.

## CamelExceptionCaught
Пойманное HTTP-получателем исключение.