1. [Установить последнюю версию Python](https://www.python.org/downloads/)
1. [Скачать архив с кодом](https://github.com/Himura2la/Cosplay2-Automation/archive/refs/heads/master.zip) и распаковать его куда-нибудь
2. Открыть папку с распакованным архивом. Для удобства работы, рекомендуется открыть эту папку в [Visual Studio Code](https://code.visualstudio.com/)
3. Создать рядом с файлом `config.example.yml` файл `config.yml` (можно скопировать первый и переименовать)
4. Открыть файл `config.yml` (если Вы не используете Visual Studio Code, можно открыть его Блокнотом). Стереть из файла всё что идёт до секции `### VK ###`
5. Получить токен приложения: пройти по ссылке [https://oauth.vk.com/authorize?v=5.126&response_type=token&display=page&redirect_uri=https://oauth.vk.com/blank.html&scope=friends,groups&client_id=7728992](https://oauth.vk.com/authorize?v=5.126&response_type=token&display=page&redirect_uri=https://oauth.vk.com/blank.html&scope=friends,groups&client_id=7728992) и скопировать из адресной строки длинный набор букв и цифр между `access_token=` и `&expires_in`. Этот токен даёт доступ к Вашей страничке ВК, надо его хранить в секрете и обращаться с ним как с паролем от ВК. Если Вас пугает предупреждение на странице попросите знакомого программиста глянуть файл [vk_inviter.py](/Himura2la/Cosplay2-Automation/blob/master/etc/vk_inviter.py) (который мы будем запускать) и подтвердить что он не делает ничего опасного.
6. Вставить скопированный токен между апострофами в строку `vk_token: 'сюда'`
7. Вставить в `inviter_source_group` id группы, которая является организатором мероприятия вместо группы YnO
7. Вставить в `inviter_target_group` id мероприятия, в которое надо приглашать участников группы (вместо YnO)
8. Если в рассылку приглашений не нужно добавлять Ваших личных друзей, поменяйте `inviter_add_friends: True` на `inviter_add_friends: False`
9. Если предыдущая рассылка оборвалась на середине, укажите в `inviter_start_at: 0` номер последнего приглашённого вместо нуля.
5. Сохранить файл `config.yml`
6. Запустить терминал в текущей папке:
   * В Visual Studio Code можно нажать `Ctrl+ё`
   * В проводнике Windows можно кликнуть правой кнопкой мыши по пустому пространству папки **с зажатой клавишей Shift** и выбрать `Открыть окно PowerShell здесь`
7. Установить модули, которые используются в скрипте `vk_inviter.py`. Для этого необходимо ввести `py -m pip install --user Pillow vk` и нажать Enter. Эту строчку лучше не переписывать, а скопировать и нажать правой кнопкой мыши в окне терминала для вставки.
8. Если при установке пакетов возникли какие-то ошибки, пришлите скриншот [Химуре](https://vk.com/gl_2la), разберёмся
6. Ввести (скопипастить) `py etc/vk_inviter.py` и нажать Enter, чтобы запустить скрипт [vk_inviter.py](/Himura2la/Cosplay2-Automation/blob/master/etc/vk_inviter.py)
7. Если скрипт не запускается, пришлите скриншот [Химуре](https://vk.com/gl_2la), разберёмся :)

