# Вернуться с Кокпита на GWM Install

Если Кокпит не подошёл, вернуть GWM Install можно с телефона, без компьютера и без нового подключения телефона по QR. Подключённые телефоны и разрешённые приложения GWM Install заберёт у Кокпита, а Кокпит удалит.

## Что пропадёт

- Настройки Кокпита и его сценарии. Перенести их в GWM Comfort нельзя.
- Приложения, которые Кокпит заменил (GWM Comfort, «Внедорожье», «Яркость день/ночь» и другие). Их нужно поставить заново: GWM Install → «Каталог gwm-apps».

## Что понадобится

- Телефон с Android 10 или новее.
- Клиент GWM Install 0.4.4 или новее: [gwm-install-phone-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-phone-0.4.4.apk) или облегчённый [gwm-install-lite-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-lite-0.4.4.apk). Кокпитовский клиент на телефоне удалите.
- Приёмник GWM Install для ГУ: [gwm-install-hu-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-hu-0.4.4.apk) (все файлы в [релизе 0.4.4](https://github.com/theKomix/gwm-apps/releases/tag/gwm-install-v0.4.4)), либо каталог в клиенте (шаг 4).
- [Кокпит 1.2.1](https://github.com/theKomix/gwm-apps/releases/tag/cockpit-v1.2.1) или новее на ГУ.

## Шаги

1. Убедитесь, что на ГУ стоит [Кокпит 1.2.1](https://github.com/theKomix/gwm-apps/releases/tag/cockpit-v1.2.1) или новее. Если версия старше, сначала обновите Кокпит.
2. Удалите на телефоне клиент Кокпита и поставьте клиент GWM Install 0.4.4 ([gwm-install-phone-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-phone-0.4.4.apk) или [gwm-install-lite-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-lite-0.4.4.apk)).
3. Подключите телефон к Кокпиту на ГУ: «Настройки → Общие», группа «Телефон», наведите камеру на QR. Откроется GWM Install.
4. В GWM Install откройте ГУ → «Каталог gwm-apps» → «Вернуться на GWM Install» → «Установить». Если каталога нет или нужна другая версия, нажмите «Выбрать APK» и выберите [gwm-install-hu-0.4.4.apk](https://github.com/theKomix/gwm-apps/releases/download/gwm-install-v0.4.4/gwm-install-hu-0.4.4.apk).
5. Подтвердите на телефоне «Заменить Кокпит на GWM Install?». Если на ГУ появится окно «Установить?», нажмите «Установить».
6. Через несколько секунд на ГУ появится вопрос «Заменить Кокпит на GWM Install?». Нажмите «Заменить» в течение двух минут. «Отмена» или молчание оставляют Кокпит на месте; вопрос повторится при следующем запуске Кокпита.
7. Подождите около минуты: GWM Install удалит Кокпит и займёт его место. На ГУ придёт уведомление «GWM Install снова на ГУ», на телефоне появится «Менеджер заменён». Телефон остаётся подключённым, QR заново не нужен.
8. Поставьте нужные приложения: GWM Install → «Каталог gwm-apps».

## Если не получилось

- Уведомление «Возврат с Кокпита не удался» с причиной: Кокпит остался на месте, ничего не потеряно. Повторите с шага 4.
- На телефоне «GWM Install не отвечает»: откройте GWM Install на ГУ и подключитесь заново из «Мои ГУ». Если ГУ в списке с ошибкой «Сертификат ГУ не совпадает», нажмите «Забыть» и подключите телефон по QR с экрана ГУ.
- Если возврат не идёт совсем, удалите Кокпит через adb с компьютера и поставьте приёмник GWM Install заново по инструкции «Как установить менеджер на ГУ» в клиенте. Телефон придётся подключить заново.
