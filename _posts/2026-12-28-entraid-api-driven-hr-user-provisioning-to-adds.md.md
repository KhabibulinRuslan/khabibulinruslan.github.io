---
title: "Entra ID: автоматизация создания аккаунтов AD DS (источник HR)"
image:
  path: /assets/img/hrdp-pic0.png
  alt: "HR Driven Provisioning"
date: 2026-12-28 09:00:00 +0500
permalink: /posts/entraid-api-driven-hr-user-provisioning-to-adds/
description: "Автоматизация создания объектов в AD DS на базе HR источника данных."
categories: [Microsoft, Entra ID, Microsoft 365]
tags: [entra id, active directory]
---
Исходя из опыта взаимодействия с множеством организаций, вижу, что всё еще процессы создания и управления учетными записями сотрудников у многих не автоматизированы. Одни ведут учет в Excel, другие созрели до HR-систем. Но основная проблема в том, что HR создает аккаунты в своих системах, а ИТ по прежнему после этого в ручную создают аккаунты в AD DS. Долго, не удобно, риск ошибок, опечаток и прочего - весь этот кошмар не должен преследовать нового сотрудника, которого вы с таким трудом схантили. На вопрос: "Почему бы не автоматизировать процесс создания учетных записей?", получаю ответы что либо нет HR-системы вообще и учет у HR/кадровиков ведется в чем придется (Excel, БД), либо HR система есть, но никто не знает как и с чем её интегрировать, а у некоторых это SaaS решения и даже не возникало мыслей о автоматизации. При этом, почти у всех есть подписки O365/M365. И одна общая мысль - аккаунты должны создаваться в локальном каталоге AD DS и никак иначе. Принимаем это за факт и начинаем работу.

Что делаем? Ну во-первых, вспоминаем, что у нашей организации есть подписка O365/M365 или любая другая подписка включающая в себя такой продукт как Entra ID. В Entra ID существует интересный механизм управления данными идентификаторов на базе API. В нашем сценарии это HR Driven Provisioning, т.к. мы собираемся получать информацию от HR источника данных.  Механизм управления данными о пользователях на базе API позволяет управлять всем жизненным циклом сотрудника (прием/увольнение/перемещение) в нашей среде, используя при этом практически любой источник достоверной информации, при условии что мы можем получить данные из системы управления удобном для нашей работы формате, например CSV или то, что может отдать нам наш HR.

![HR Provisioning](/assets/img/hrdp-pic0.png "HR Provisioning")

В этой статье рассмотрим как настроить создание учетных записей в AD DS через API Microsoft Entra Provisioning Service. 

В общих чертах, все наши манипуляции сводятся к следующим трем основным этапам:
1 - Настройка корпоративного приложения и разрешений
2 - Установка агента подготовки для AD DS
3 - Cоздание учетной записи

## 1 - Настройка корпоративного приложения и разрешений
Первым шагом настраиваем корпоративное приложение в Entra ID. Нам не надо ничего выдумывать, для данного сценария можно выбрать подготовленное приложение из галереи. Как видно на следующей картинке, в каталоге Enterprise Apps уже существуют 2 подготовленных приложения, одно для создания объектов в локальном каталоге AD DS, второе в Entra ID:

* API-driven provisioning to on-premises Active Directory
* API-driven provisioning to Microsoft Entra ID

![Каталог приложений](/assets/img/hrdp-pic1.png "Каталог приложений")

Выбираем API-driven provisioning to on-premises Active Directory и нажимаем кнопку создать. Через пару секунд наше приложение готово к настройке. Чтобы приложение могло работать и выполнять необходимые нам действия ему делегируем ему следующие права: 

* AuditLod.Read.All
* SynchronizationData-User.Upload2

![Разрешения приложения](/assets/img/hrdp-pic2.png "Разрешения приложения")

Обратите внимание, что это разрешения GraphAPI для контекста приложения. После выбора разрешений, обязательно предоставляем согласие администратора нажатием одноименной кнопки.

![Утверждение](/assets/img/hrdp-pic3.png "Утверждение")

# 2 - Установка агента подготовки для AD DS

Далее переходим в параметры подготовки (Provisioning), загружаем агент подготовки Microsoft Entra и устанавливаем его на машине Windows имеющей прямой доступ к контроллерам домена. 

![Агент подготовки](/assets/img/hrdp-pic4.png "Агент подготовки - загрузка")

В продуктивной среде не стоит устанавливать агент на контроллер домена или сервер Entra Sync, но т.к. у эта среда лабораторная - я делаю это на контроллере домена представленном в виде виртуальной машины Azure. В ходе установки создается служебный gMSA аккаунт для подключения к AD DS и указываем Entra ID для работы с конфигурацией Entra, а так же выбираем наш локальный домен, с которым будем работать (m365.kz в моем случае).

![Агент подготовки](/assets/img/hrdp-pic6.png "Агент подготовки -установка")

Завершив установку агента возвращаемся на портал Entra ID в свойства провижининга нашего приложения и создаем новую конфигурацию. Как видим, после установки агента, в параметрах конфигурации появился наш домен и мы видим активного агента. Указываем в строке "Подразделение по умолчанию для новых пользователей" OU в которой будут создаваться новые пользователи, у меня это "OU=ProvisioningUsers,DC=m365,DC=kz" и производим проверку подключения путем нажатия соответствующей кнопки. Если все в порядке - нажимаем кнопку "Создать".

![Конфигурация подготовки](/assets/img/hrdp-pic7.png "Конфигурация подготовки")

После, настоятельно рекомендую зайти в свойства конфигурации и добавить email для уведомлений и настраиваем пороговые значения для защиты от случайных удалений при массовых операциях.

![Свойства конфигурации](/assets/img/hrdp-pic71.png "Свойства конфигурации")

Ну и финальный шаг - запускаем подготовку (Provisioning). Чтобы перейти к тестированию и иметь возможность подключения к API нам нужен секрет приложения и информация о конечных точках API. Секрет создаем в свойствах приложения, а на странице обзора конфигурации находим URL конечной точки API. 

# 3 - Cоздание учетной записи

Теперь запускаем скрипт в PS для старта провижининга и создания объекта. Важный нюанс, этот скрипт используется "как есть", без каких-либо гарантий и не является лучшей рекомендацией Microsoft, использование в статье приведено исключительно в целях демонстрации работоспособности сценария. Если вы планируете реализовать это в продуктиве, пожалуйста, обратитесь к официальной документации и рекомендация м Microsoft. Не забудьте указать переменные в начале.

```
# Get the infomation from the Azure AD app registration
$ClientID = ""
$ClientSecret = ""
$TenantID = ""

# Define the API endpoint for the inbound provisioning - Can be found on the provisioning configuration page in the Azure portal
$InboundProvisioningAPIEndpoint = ""

# Define the location of the JSON file to upload
$JsonContent = @"
{
    "schemas": ["urn:ietf:params:scim:api:messages:2.0:BulkRequest"],
    "Operations": [
        {
            "method": "POST",
            "bulkId": "897401c2-2de4-4b87-a97f-c02de3bcfc62",
            "path": "/Users",
            "data": {
                "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User",
                "urn:ietf:params:scim:schemas:extension:enterprise:2.0:User"],
                "externalId": "701985",
                "userName": "rk@m365.kz",
                "name": {
                    "formatted": "Khabibulin Ruslan",
                    "familyName": "Ruslan",
                    "givenName": "Khabibulin",
                    "middleName": ""
                },
                "displayName": "Khabibulin Ruslan",
                "nickName": "RK",
                "emails": [
                    {
                        "value": "rk@m365.kz",
                        "type": "work",
                        "primary": true
                    }
                ],
                "addresses": [
                    {
                        "type": "work",
                        "streetAddress": "Konaev str",
                        "locality": "Astana",
                        "region": "Astana",
                        "postalCode": "",
                        "country": "KZ",
                        "formatted": "Astana, KZ",
                        "primary": true
                    }
                ],
                "phoneNumbers": [
                    {
                        "value": "555-555-5555",
                        "type": "work"
                    }
                ],
                "userType": "HR-provisioned user",
                "title": "User cycle automatization",
                "preferredLanguage": "en-US",
                "locale": "en-US",
                "timezone": "Almaty",
                "active":true,
                "urn:ietf:params:scim:schemas:extension:enterprise:2.0:User": {
                    "employeeNumber": "701985",
                    "costCenter": "888",
                    "organization": "M365",
                    "division": "IT",
                    "department": "Microsoft"
                }
            }
        }
    ],
    "failOnErrors": false
}
"@

$JsonPayload = $JsonContent | ConvertTo-Json

# Code execution starts here

# Define the parameters for getting the access token
$tokenParams = @{
    Uri         = "https://login.microsoftonline.com/$TenantID/oauth2/v2.0/token"
    Method      = 'POST'
    Body        = @{
        client_id     = $ClientID
        scope         = 'https://graph.microsoft.com/.default'
        client_secret = $ClientSecret
        grant_type    = 'client_credentials'
    }
    ContentType = 'application/x-www-form-urlencoded'
}

# Get the access token
$accessTokenResponse = Invoke-RestMethod @tokenParams

# Parameters for JSON upload to API-driven provisioning endpoint
$bulkUploadParams = @{
    Uri         = $InboundProvisioningAPIEndpoint
    Method      = 'POST'
    Headers     = @{
        'Authorization' = "Bearer " +  $accessTokenResponse.access_token
        'Content-Type'  = 'application/scim+json'
    }
    Body        = ([System.Text.Encoding]::UTF8.GetBytes($JsonPayload))
    Verbose     = $true
}

# Send the JSON payload to the API-driven provisioning endpoint
$response = Invoke-RestMethod @bulkUploadParams
$response
```

Проверяем, в каталоге AD DS появился новый пользователь. Задача выполнена. 

![Новый пользовател](/assets/img/hrdp-pic11.png "Новый пользователь")

Ну и конечно же как правильные ИТ-шники, идем и проверяем журнал провижининга.

![Журнал подготовки](/assets/img/hrdp-pic12.png "Журнал подготовки")

Видим что все хорошо и радуемся, мы сделали это! Вот так, относительно легко и просто мы можем подготовить среду для провижининга учетных записей и вы полнить первую передачу объекта.


