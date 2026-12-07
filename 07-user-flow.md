# Ключевой User Flow: Разработка цифровой платформы для издательства

## Роль
Автор

## Цель сценария
Отправить рукопись в издательство через цифровую платформу и получить подтверждение о принятии заявки, чтобы в дальнейшем отслеживать её статус и получать обратную связь от редактора.

## Предусловия
- Пользователь зарегистрирован на платформе и имеет роль «Автор».
- Пользователь авторизован в системе.
- У пользователя подготовлена рукопись в формате DOCX или PDF.
- Платформа доступна и функционирует.
- Пользователь имеет доступ к личному кабинету.

## Пошаговый сценарий (Happy Path)
| Шаг | Действие пользователя | Реакция системы | Экран / компонент |
|-----|----------------------|-----------------|-------------------|
| 1 | Автор открывает личный кабинет и выбирает раздел «Мои рукописи» | Система отображает список ранее отправленных рукописей и кнопку добавления новой | Личный кабинет |
| 2 | Нажимает кнопку «Отправить рукопись» | Система открывает форму отправки рукописи | Форма отправки |
| 3 | Вводит название, выбирает жанр, добавляет описание и загружает файл DOCX или PDF | Система проверяет заполнение обязательных полей и формат файла | Форма отправки рукописи |
| 4 | Нажимает кнопку «Отправить» | Система сохраняет данные и файл, создаёт заявку и присваивает ей статус «На рассмотрении» | Подтверждение отправки |
| 5 | Переходит в раздел «Мои рукописи» | Система отображает новую заявку, её дату отправки и текущий статус | Список рукописей |

## Альтернативные потоки
### A1: Автор хочет исправить данные перед отправкой
- **Условие:** Автор обнаружил ошибку в названии, жанре или описании до отправки заявки.
- **Шаги:** 
    - Автор возвращается к соответствующему полю формы.
    - Изменяет введённые данные.
    - Повторно проверяет информацию.
    - Нажимает кнопку «Отправить».
- **Результат:** Система сохраняет исправленные данные и создаёт заявку.

### A2: Автор отправляет несколько рукописей
- **Условие:** Автор хочет отправить в издательство более одной рукописи.
- **Шаги:** 
    - После отправки первой рукописи автор возвращается в раздел «Мои рукописи».
    - Нажимает кнопку «Отправить рукопись».
    - Заполняет форму для следующей рукописи.
    - Отправляет заявку.
- **Результат:** В личном кабинете отображаются все отправленные рукописи с отдельными статусами.


## Обработка ошибок
| Ошибка | Где возникает | Что видит пользователь | Что делает система |
|--------|---------------|------------------------|-------------------|
| Не заполнено обязательное поле | Шаг 3 | «Заполните обязательные поля» | Подсвечивает незаполненные поля и не отправляет форму |
| Неподдерживаемый формат файла | Шаг 3 | «Поддерживаются только файлы DOCX и PDF» | Отклоняет загрузку файла |
| Файл превышает допустимый размер | Шаг 3 | «Размер файла превышает допустимый лимит» | Не загружает файл и предлагает выбрать другой |
| Ошибка загрузки файла | Шаг 3 | «Не удалось загрузить файл. Попробуйте ещё раз» | Не создаёт заявку и позволяет повторить загрузку |
| Ошибка сохранения заявки | Шаг 4 | «Не удалось отправить рукопись. Повторите попытку позже» | Сообщает об ошибке и не создаёт дублирующую заявку |
| Потеря интернет-соединения | Любой шаг | «Нет подключения к интернету» | Сохраняет введённые данные, если это технически возможно, и предлагает повторить действие |
## Постусловия
- В системе создана новая заявка на рассмотрение рукописи.
- Файл рукописи сохранён в системе.
- Данные заявки связаны с учётной записью автора.
- Заявке присвоен статус «На рассмотрении».
- Автор может просматривать заявку и отслеживать изменение её статуса.
- Редактор может получить доступ к рукописи после её назначения ему администратором или другим уполномоченным сотрудником.

## Схема (ссылка)
https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=7.drawio&dark=auto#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
