# Полезные кэмел-артефакты в CPI

## msg.headers.CamelHttpUri
Полный адрес запроса вида https://noway.nohow:1443?azaza=lalkalalka. Если установлен то переопределяет адреса в канале (статические или динамические).

## msg.headers.CamelHttpMethod
Что-то из списка GET, POST, PUT, DELETE, HEAD, etc.

## msg.headers.CamelHttpResponseCode
Обычный код ответа.

## msg.headers.CamelHttpResponseText
Текст ответа в HTTP-заголовке.

## CamelExceptionCaught
Пойманное HTTP-получателем исключение.