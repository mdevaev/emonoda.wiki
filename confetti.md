### Настройка оповещений ###
При обновлении торрентов **emupdate** умеет посылать оповещения. Для включения этой возможности вам нужно [сконфигурировать](config) соответствующие плагины в секции `confetti`. Ниже приведен пример для уведомлений по почте (через [внешний почтовый сервер](https://yandex.ru/support/mail/mail-clients.xml)) и с помощью [push-нотификаций на андроид](http://www.notifymyandroid.com/):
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

### Почта ###
По умолчанию плагин настроен на отправку емейлов через локальный SMTP-релей без SSL на `root@localhost`. Другие параметры со значениями по умолчанию перечислены ниже:
* **`confetti/email/subject='{source} report: you have {affected} new torrents ^_^'`**
  * Тема письма. В фигурных скобках указываются подставляемые параметры: `source` обозначает источник данных (сейчас это всегда `emupdate`), `affected` показывает количество обновленных торрентов.
* **`confetti/email/to=[root@localhost]`**
  * Адрес получателя (один или список) в `To`.
* **`confetti/email/cc=[]`**
  * Кому отправить копию письма в `CC`.
* **`confetti/email/html=true`**
  * Выбор вида письма, по умолчанию оно форматируется в HTML, иначе отправляется в виде плейнтекста.
* **`confetti/email/sender=root@localhost`**
  * Отправитель для поля `From`.
* **`confetti/email/server=localhost`**
  * Адрес SMTP-сервера.
* **`confetti/email/port=0`**
  * Порт подключения серверу, значение по умолчанию определяется автоматически в зависимости от параметра `confetti/email/ssl`. Используется `25` порт для незащищенного соединения и `465` для SSL.
* **`confetti/email/ssl=false`**
  * Использовать ли SSL для SMTP. Так же влияет на номер порта по умолчанию.
* **`confetti/email/user=null`**
  * Имя пользователя для авторизации на сервере.
* **`confetti/email/passwd=null`**
  * Пароль для авторизации на сервере.
* **`confetti/email/timeout=10.0`**
  * Сетевой таймаут в секундах.
* **`confetti/email/retries=5`**
  * Количество попыток повторной отправки емейлов в случае ошибки сети или на сервере.
* **`confetti/email/retries_sleep=1.0`**
  * Пауза в секундах между попытками отправки емейлов.