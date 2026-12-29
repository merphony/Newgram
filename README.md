# Newgram

Неофициальный клиент Telegram для Windows. Автор: [@ouiexq](https://t.me/ouiexq).

Newgram основан на [exDesktop](https://github.com/metawka/exDesktop), а exDesktop на [Telegram Desktop](https://github.com/telegramdesktop/tdesktop). Клиент использует [Telegram API](https://core.telegram.org/api) и не связан с компанией Telegram.

## Установка

Скачайте `Newgram-setup-x64` со страницы [последнего выпуска](https://github.com/merphony/Newgram/releases/latest) и запустите. Дальше клиент обновляется сам.

## Чем отличается от exDesktop

- другое имя и иконка, цвет иконки меняется в настройках Newgram;
- плавная прокрутка чатов с сохранением скорости между щелчками колеса;
- домашний экран: выбор чатов в «Ждут ответа», раскрывающийся список «Рекомендуем»;
- меню сообщения в виде списка;
- нет режима призрака, сохранения исчезающих сообщений и скрытия рекламы: это запрещают [условия Telegram API](https://core.telegram.org/api/terms).

## Исходный код

Код каждой версии выкладывается архивом в канале [@NewgramDesktop](https://t.me/NewgramDesktop), здесь лежат только установщики. Для сборки запустите из архива `release_Newgram.bat`: нужны Windows 10 или 11, около 100 ГБ свободного места и свои `api_id` и `api_hash` с [my.telegram.org](https://my.telegram.org).

## Лицензия

[GPL-3.0](LICENSE) с [дополнительными условиями exDesktop](ADDITIONAL-TERMS.md).
