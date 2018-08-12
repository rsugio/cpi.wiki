# Парсеры: groovy.util.XmlParser и groovy.util.XmlSlurper
Первый возвращает **Node**, второй **GPathResult**

Вот таблица из *Groovy in action*:

**groovy.util.Node** | **GPathResult** | **пояснения**
------------- | ------------------- | ---------------------
QName name() | String name() | 
String text() | String text() |
Node parent() | GPathResult parent() | есть вариант '..'
List children() | GPathResult children() | есть вариант '*'
Map attributes() | Map attributes() |
Iterator iterator() | Iterator iterator() |
List depthFirst() | Iterator depthFirst() | есть вариант '**'
List breadthFirst() | Iterator breadthFirst() |
['elementName'] | ['elementName'] | все дети с этим именем
.elementName | .elementName | аналогично предыдущей строке, короткий вариант
[index] | [index] | ребёнок по индексу
['@attributeName'] | ['@attributeName'] | один (?) атрибут с именем
.'@attributeName' | .'@attributeName' | аналогично предыдущей строке
.@attributeName | .@attributeName | аналогично предыдущей строке

# Кирпичики общие


## groovy.xml.QName
Это просто обёртка для имени и области имён, с учётом префикса.

## groovy.xml.Node

# Для слёрпера
## groovy.util.slurpersupport.GPathResult, groovy.util.slurpersupport.NodeChild