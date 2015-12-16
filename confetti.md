### Настройка оповещений ###
При обновлении торрентов **emupdate** умеет посылать оповещения. Для включения этой возможности вам нужно [сконфигурировать](config) соответствующие плагины в секции `confetti`. Плагины имеют как обязательные, так и опциональные параметры. Ниже приведен пример для уведомлений по почте (через [внешний почтовый сервер](https://yandex.ru/support/mail/mail-clients.xml)) и с помощью [push-нотификаций на андроид](http://www.notifymyandroid.com/):
```yaml
confetti:
    email:
        to: yarr@example.com
        server: smtp.yandex.ru
        ssl: true
        user: emonodaserver
        passwd: secretword
        sender: emonodaserver@yandex.ru

    nma:
        api_keys: hexkeyfromnotifymyandroid
```