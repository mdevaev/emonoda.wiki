### Оглавление ###
* [Базовая настройка](config)
  * [Интеграция с торрент-клиентом](clients)
  * [Настройка трекеров для обновления торрентов](fetchers)
  * [Настройка оповещений об обновлениях](confetti)
* Команды
  * [emupdate](emupdate) - обновление торрентов
  * [emfile](emfile) - просмотр информации о торрент-файле
  * [emdiff](emdiff) - сравнение торрент-файлов
  * [emload](emload) - добавление торрента в клиент
  * [emrm](emrm) - удаление торрента из клиента
  * [emfind](emfind) - запросы к клиенту для обслуживания коллекции
* Спецкостыли
  * [emhook-manage-trackers](emhook-manage-trackers) - Групповое управление трекерами в rTorrent

### Quickstart ###
Для работы программы вам потребуется Python версии 3.4 или выше.

##### Локальная установка из PyPI ####
Вы можете поставить **emonoda** в свой домашний каталог из [PyPI](https://pypi.python.org/pypi/emonoda), при этом программы будут доступны в `~/.local/bin`, например - `~/.local/bin/emupdate`. Для установки введите:
```
pip install --user --upgrade emonoda
```

##### Пакет для Arch Linux ####
Актуальный PKGBUILD находится в [AUR`е](https://aur4.archlinux.org/packages/emonoda/):
```
packer -S emonoda
```

#### Запуск ####
**Emonoda** - очень развесистая система, имеющая тонну параметров для тонкой настройки под конкретные цели и юзкейсы. Чтобы начать эффективно пользоваться всеми ее возможностями, рекомендуется изучить [базовые принципы настройки](config), а затем перейти к рассмотрению каждой команды, например [emupdate](emupdate).
  В самом простом случае вам потребуется лишь минимальная настройка. Например, если у вас большинство торрентов скачано с рутрекера, а в качестве клиента вы используете связку [rTorrent](https://github.com/rakshasa/rtorrent) + [ruTorrent](https://github.com/Novik/ruTorrent), будет достаточно создать файл `~/.config/emonoda.yaml` примерно такого содержания:
```yaml
core:
    client: rtorrent
    torrents_dir /путь/к/торрент-файлам

fetchres:
    rutracker.org:
        user: pirate
        passwd: yarr
```