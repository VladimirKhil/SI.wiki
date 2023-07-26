File of .siq format represents a SIGame questions package. It is actually a zip-archive with files containing questions and embedded multimedia content.

File name inside archive may be encoding in URI-forma (for example, file _Снимок6.PNG_ can be stored _%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA6.PNG_). This encoding is applied for backward compatibility and it is not mandatory.

## Folder and file structure inside archive

* **content.xml**: main XML file which contains package description and questions text
* **[Content_Types].xml**: auxiliary file which exists only for backward compatibility. There is no nee to use it
* **Texts**: folder which contains information about global package authors and sources:
  * **authors.xml**: XML file with global authors info
  * **sources.xml**: XML file with global sources info
* **Images**: folder for storing images
* **Audio**: folder for storing audio
* **Video**: folder for storing video

## content.xml file format

See [XSD schema](https://github.com/VladimirKhil/SI/blob/master/ygpackage3.1.xsd) for full information.

Common file structure if the hierarchy of Package **(package)** - Round **(round)** - Theme **(theme)** - Question **(question)**, where each top-level element could contain arbitrary amount of low-level elements. Each item could contain some information (tag **info**) containing authors (**authors**), sources (**sources**) and comments (**comments**) info. Authors and sources are inherited in hierarchy so, for example, if round does not contain authors information, package-level authors are considered to be the authors of this round.

Each author and source could be represented as common text or as a link to an entry in files authors.xml/sources.xml. A link starts with symbol **@** followed by item id.

Example: `<author>@ae9f7eb2-6091-4b34-97a1-0f74ad193d57</author>`

Moreover, a source could contain specification after the link id (for example, page number). Specification is denoted by symbol **#** placed after source id. After **#** goes specification text.

Example: `<source>@7ab08cfa-7f68-4fd4-a400-f4ac26b33a9d#с.256</source>`

Package item contains following additional attributes:

* **id**: unique package id
* **name**: package name
* **version**: package schema version
* **restriction**: package restrictions
* **date**: package creation date
* **publisher**: package publisher
* **difficulty**: package difficulty (from 1 to 10)
* **logo**: package logo link (symbol **@** and then a file name from Images folder)
* **language**: package language

Also package entry could contain tags entry (**tags**), where each element (**tag**) describe some package theme ("Cinema", "Games", "Books" etc).

Question entry contains type description (**type**), scenario (**scenario**), right (**right**) and wrong (**wrong**) answers.

Тип вопроса обозначается именем, которое может быть одним из стандартных, либо произвольным текстом (собственным типом), и имеет набор параметров. Спецификация типов вопроса находится [здесь](http://vladimirkhil.com/si/qtypes).

Сценарий содержит некоторое количество атомов (**atom**). Атом - это единица проигрывания вопроса, имеющая тип и время проигрывания (необязательный параметр). Имеется также специальный тип атома - **marker**, который означает, что все атомы, следующие после него, относятся к ответу, а не к вопросу. При помощи такого маркера описываются сложные (нетекстовые) ответы.

Атомы типа **image**, **voice** и **video** могут содержат либо внутреннюю ссылку на соответствующий файл изображения, аудио и видео соответственно (такая ссылка начинается с символа **@**, за которым следует имя файла), либо ссылку на внешний файл (при отсутствии @ в начале).

## Формат файла authors.xml

Содержит набор записей **Author** с полями:

* **id**: уникальный идентификатор автора (Guid). Используется для ссылок на автора
* **Name**: имя
* **SecondName**: отчество
* **Surname**: фамилия
* **Country**: страна
* **City**: город

## Формат файла sources.xml

Содержит набор записей **Source** с полями:

* **id**: уникальный идентификатор источника (Guid). Используется для ссылок на источник
* **Author**: автор
* **Title**: название
* **Year**: год издания/записи/выпуска
* **Publish**: издательство/кинокомпания
* **City**: город издания

## Недостатки нынешнего формата

1. Формат XML плохо подходит для браузерной части. В настоящее время контент удобнее представлять в JSON-формате, благодаря чему можно будет легко работать с пакетами на стороне JavaScript. Но при таком количестве уже написанных пакетов сложновато перейти на JSON. Можно сохранять одновременно content.xml и content.json, благо они небольшие.
2. Хранить авторов и источников на уровне пакета, без использования сторонних файлов.
3. Названия scenario и atom не очень удачные. Лучше использовать body и fragment.
4. Ненормализованные ссылки (с символом @). Лучше представлять их в виде объекта, который можно иметь простое значение (value), значение-ссылку (link) и значение-ссылку с значением-уточнением (link + anchor).
5. Больше умолчаний для элементов, чтобы не хранить пустые теги.
6. Сложный формат стоимости Обобщённого вопроса с секретом.
7. Маркер ответа выглядит как костыль. Возможно, стоит разделить сценарий на части вопроса и ответа.