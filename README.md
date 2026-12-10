# CertBlocker

Утилита для Windows, которая помечает выбранный сертификат как недоверенный, добавляя его в системное хранилище **Недоверенные сертификаты** (`LocalMachine\\Disallowed`). После этого Windows и приложения, использующие системное хранилище сертификатов, перестают доверять этому сертификату. Firefox использует собственное хранилище сертификатов, поэтому эта настройка на него не влияет.

![platform](https://img.shields.io/badge/platform-Windows%207–11-0078D6?logo=windows&logoColor=white)
![framework](https://img.shields.io/badge/.NET%20Framework-4.x-512BD4)
![admin](https://img.shields.io/badge/admin-required-E67E22)
![license](https://img.shields.io/badge/license-MIT-2ECC71)

> **Версия RU/EN.** Это модификация оригинального [CertBlocker](https://github.com/1565gfd/CertBlocker) v1.0.3 (коммит `5f2e488`): добавлено переключение языка интерфейса между русским и английским. Работа с сертификатами не менялась.

![Скриншот](docs/screenshot.png)

*Скриншот — из оригинальной версии; в этой сборке справа от кнопок добавлен список выбора языка.*

## Возможности

- Интерфейс на русском и английском с переключением без перезапуска.
- Блокировка сертификата из файла (`.cer`, `.crt`, `.der`, `.pem`).
- Поиск установленных корневых сертификатов и блокировка выбранного сертификата.
- Просмотр ранее заблокированных сертификатов и их разблокировка.
- Экспорт сертификата в файл `.cer`.

## Подробная инструкция по использованию

### 1. Подготовка и запуск
1. Скачайте исполняемый файл из раздела Releases этого репозитория. По возможности сверяйте SHA-256 с хешем, опубликованным именно для выбранного файла и релиза.
2. Убедитесь, что используете доверенный источник файла. Не запускайте неизвестные сборки с непроверенных сайтов.
3. Запустите `CertBlocker.exe` от имени администратора. Это необходимо для изменения системного хранилища сертификатов.
4. Если Windows показывает предупреждение SmartScreen, сначала проверьте происхождение файла и его хеш. Не обходите предупреждение, если подлинность файла не подтверждена.

### 2. Выбор языка
Интерфейс доступен на русском и английском языках. Язык можно переключить в списке выбора в верхней части окна. Также поддерживаются параметры запуска `--lang=ru` и `--lang=en`. Выбор языка не сохраняется между запусками.

### 3. Блокировка сертификата из файла
1. Подготовьте файл сертификата в формате `.cer`, `.crt`, `.der` или `.pem`.
2. В программе выберите действие добавления/блокировки сертификата из файла.
3. Укажите нужный файл и внимательно проверьте сведения о сертификате, если они отображаются.
4. Подтвердите операцию только в том случае, если уверены, что выбран именно тот сертификат.
5. Программа добавит сертификат в системное хранилище `LocalMachine\Disallowed`. Это изменение затрагивает компьютер в целом, а не только текущую учётную запись.

### 4. Поиск и блокировка установленного сертификата
1. Откройте список установленных корневых сертификатов в программе.
2. Найдите нужную запись и проверьте её имя, издателя и другие доступные сведения.
3. Не ориентируйтесь только на похожее имя: при наличии возможности сравните отпечаток (thumbprint) с данными из надёжного источника.
4. Выберите сертификат и выполните блокировку.
5. Учитывайте, что блокировка системного сертификата может повлиять на Windows, браузеры и приложения, использующие системное хранилище.

### 5. Просмотр и разблокировка
1. Откройте список ранее заблокированных сертификатов.
2. Найдите нужную запись и проверьте её отпечаток и остальные доступные сведения.
3. Выберите именно ту запись, которую требуется восстановить.
4. Выполните разблокировку и подтвердите действие, если программа запросит подтверждение.
5. После операции проверьте, что сертификат больше не отображается в списке заблокированных.

### 6. Экспорт сертификата
Выберите сертификат и используйте функцию экспорта в файл `.cer`. Экспорт сохраняет открытую часть сертификата и не предназначен для экспорта закрытого ключа.

### 7. Важные ограничения и безопасность
- Эта версия изменяет хранилище компьютера `LocalMachine`; для операции нужны административные права.
- Изменение влияет на всех пользователей компьютера и приложения, которые используют системное хранилище.
- Firefox может использовать собственное хранилище сертификатов, поэтому системная блокировка не обязательно повлияет на него.
- Не блокируйте корневые сертификаты Windows, организаций, антивирусов или корпоративной инфраструктуры без понимания последствий.
- Перед изменениями убедитесь, что у вас есть разрешение администратора системы и способ восстановить исходное состояние.
- Программа не заменяет антивирус, средство аудита PKI или инструмент управления корпоративными политиками.

### 8. Если возникла проблема
- **Недостаточно прав:** запустите программу от имени администратора.
- **Файл не открывается:** проверьте формат и целостность файла сертификата.
- **Сертификат не найден:** убедитесь, что он установлен в просматриваемом хранилище и что выбран правильный контекст.
- **Изменение не заметно в приложении:** приложение может использовать собственное хранилище или кэш; перезапустите его и проверьте используемое им хранилище.
- **Не удаётся запустить EXE:** проверьте совместимость Windows, наличие .NET Framework 4.x и системные политики запуска приложений.

## Требования

- Windows 7–11.
- Права администратора для записи в системное хранилище `LocalMachine`.
- .NET Framework 4.x (входит в состав Windows).

## Сборка

Выполните команду в PowerShell из корневой папки проекта:

```powershell
powershell -ExecutionPolicy Bypass -File .\\build.ps1
```

Готовый файл будет создан по пути `build\\CertBlocker.exe`. Отдельная установка SDK не требуется: используется компилятор `csc.exe`, входящий в состав .NET Framework.

## Язык интерфейса

- При запуске язык выбирается по языку интерфейса Windows: русский — для русской системы, английский — для остальных.
- Переключить язык можно в любой момент в списке «Русский / English» справа от кнопок в верхней части окна.
- Язык можно задать параметром запуска: `CertBlocker.exe --lang=en` или `CertBlocker.exe --lang=ru` (например, в свойствах ярлыка).
- Выбор не сохраняется между запусками: программа не записывает настройки ни в реестр, ни в файлы.
- Системные диалоги (выбор файла, кнопки «Да/Нет») и тексты ошибок Windows отображаются на языке системы.

## Проверка целостности

Чтобы вычислить SHA-256 хеш файла, выполните:

```powershell
Get-FileHash -Algorithm SHA256 .\\CertBlocker.exe
```

Хеш, опубликованный в оригинальном репозитории, относится к официальному релизу **v1.0.3** и с этой модифицированной сборкой не совпадает.

## Примечания

- Приложение не подписано сертификатом разработчика. При первом запуске Windows SmartScreen может показать предупреждение.
- Единственное изменение в системе — добавление записи в хранилище `Disallowed`. Его можно отменить кнопкой «Разблокировать».
- Приложение не использует сетевое подключение и не запускает внешние процессы.
- Предусмотрена защита от подмены DLL. При загрузке файла используется только открытая (публичная) часть сертификата.

## Ручная разблокировка

Откройте оснастку `certmgr.msc`, перейдите в раздел «Сертификаты, к которым нет доверия» и удалите нужную запись.

## Другие версии

- [CertBlocker](https://github.com/1565gfd/CertBlocker) — системная версия; требуются права администратора.
- [CertBlocker-NoAdmin](https://github.com/1565gfd/CertBlocker-NoAdmin) — версия для текущего пользователя; права администратора не требуются.
- [CertBlocker-Lite](https://github.com/1565gfd/CertBlocker-Lite) — минимальная версия без прав администратора.

## Отказ от ответственности

Программа предоставляется «как есть», без каких-либо явных или подразумеваемых гарантий. Автор не несёт ответственности за действия пользователей при работе с программой, включая её ненадлежащее использование, изменение настроек доверия к сертификатам, перебои в работе служб, проблемы безопасности, потерю данных и любые другие последствия — в максимально допустимой применимым законодательством степени. Пользователь самостоятельно отвечает за понимание принципов работы программы и наличие полномочий на её использование в соответствующих системах. Ничто в этом отказе от ответственности не исключает и не ограничивает ответственность в случаях, когда такое исключение или ограничение запрещено применимым законодательством.

## Лицензия

[MIT](LICENSE)

---

## English version

# CertBlocker

A Windows utility that marks a selected certificate as untrusted by adding it to the system **Untrusted Certificates** store (`LocalMachine\\Disallowed`). Windows and applications that rely on the system certificate store will no longer trust that certificate. Firefox uses its own certificate store and is therefore not affected by this system setting.

> **RU/EN edition.** This is a modification of the original [CertBlocker](https://github.com/1565gfd/CertBlocker) v1.0.3 (commit `5f2e488`) that adds switching of the interface language between Russian and English. Certificate handling is unchanged.

## Features

- Russian and English interface, switchable without a restart.
- Block a certificate from a file (`.cer`, `.crt`, `.der`, `.pem`).
- Find installed root certificates and block a selected certificate.
- View and unblock previously blocked certificates.
- Export a certificate to a `.cer` file.

## Detailed Usage Guide

### 1. Preparation and launch
1. Download the executable from this repository's Releases page. If a SHA-256 checksum is published, compare it with the checksum for the exact file and release you downloaded.
2. Make sure the file comes from a trusted source. Do not run unknown builds obtained from unverified websites.
3. Run `CertBlocker.exe` as Administrator. Administrator privileges are required to modify the system certificate store.
4. If Windows SmartScreen displays a warning, verify the file's origin and checksum first. Do not bypass the warning unless the file's authenticity has been established.

### 2. Interface language
The interface is available in Russian and English. Use the language selector near the top of the window to switch languages. The `--lang=ru` and `--lang=en` launch parameters are also supported. The selection is not saved between launches.

### 3. Block a certificate from a file
1. Prepare a certificate file in `.cer`, `.crt`, `.der`, or `.pem` format.
2. Choose the action for adding/blocking a certificate from a file.
3. Select the file and review the certificate details shown by the application, if available.
4. Confirm the operation only after verifying that the selected certificate is the intended one.
5. The certificate will be added to the system `LocalMachine\Disallowed` store. This affects the computer as a whole, not just the current account.

### 4. Find and block an installed certificate
1. Open the list of installed root certificates in the application.
2. Locate the intended entry and review its name, issuer, and other available details.
3. Do not rely on the display name alone. Where possible, compare the thumbprint with information from a trusted source.
4. Select the certificate and invoke the blocking action.
5. Blocking a system certificate may affect Windows and applications that rely on the system certificate store.

### 5. Review and unblock certificates
1. Open the list of previously blocked certificates.
2. Locate the intended entry and verify its thumbprint and other available details.
3. Select only the certificate you intend to restore.
4. Use the unblock action and confirm it if the application asks for confirmation.
5. Verify that the certificate is no longer listed as blocked.

### 6. Export a certificate
Select a certificate and use the export function to save it as a `.cer` file. Export saves the public certificate data; it is not an export of the private key.

### 7. Important limitations and safety
- This edition modifies the computer-wide `LocalMachine` store and therefore requires administrator privileges.
- The change affects all users of the computer and applications that use the system certificate store.
- Firefox may use its own certificate store, so a system-level block may not affect it.
- Do not block Windows, organizational, antivirus, or enterprise root certificates unless you understand the consequences.
- Make sure you are authorized to administer the computer and have a recovery plan before changing certificate trust.
- This application is not a replacement for antivirus software, PKI auditing, or enterprise policy management.

### 8. Troubleshooting
- **Access denied:** run the application as Administrator.
- **The file cannot be opened:** verify the certificate format and file integrity.
- **The certificate is not listed:** make sure it is installed in the store being viewed and that the correct context is selected.
- **An application appears unaffected:** it may use a separate certificate store or cache. Restart it and verify which store it uses.
- **The EXE will not start:** check Windows compatibility, .NET Framework 4.x availability, and application execution policies.

## Requirements

- Windows 7–11.
- Administrator privileges to write to the `LocalMachine` certificate store.
- .NET Framework 4.x (included with Windows).

## Build

Run the following command in PowerShell from the project root directory:

```powershell
powershell -ExecutionPolicy Bypass -File .\\build.ps1
```

The output file will be created at `build\\CertBlocker.exe`. A separate SDK installation is not required; the project uses `csc.exe`, which is included with .NET Framework.

## Interface language

- At startup the language follows the Windows display language: Russian on a Russian system, English otherwise.
- The language can be switched at any time with the "Русский / English" list to the right of the buttons at the top of the window.
- The language can also be set with a launch parameter: `CertBlocker.exe --lang=en` or `CertBlocker.exe --lang=ru` (for example, in a shortcut's properties).
- The choice is not remembered between launches: the application writes no settings to the registry or to files.
- System dialogs (file picker, Yes/No buttons) and Windows error messages appear in the system language.

## Integrity verification

To calculate the file's SHA-256 hash, run:

```powershell
Get-FileHash -Algorithm SHA256 .\\CertBlocker.exe
```

The hash published in the original repository refers to the official **v1.0.3** release and does not match this modified build.

## Notes

- The application is not signed with a developer certificate. Windows SmartScreen may display a warning on first launch.
- The only system change is an entry in the `Disallowed` store. It can be reversed using the "Unblock" button.
- The application does not use network connections or launch external processes.
- DLL hijacking protection is implemented. When a certificate file is loaded, only its public certificate data is used.

## Manual unblocking

Open the `certmgr.msc` management console, navigate to **Untrusted Certificates**, and delete the relevant entry.

## Other editions

- [CertBlocker](https://github.com/1565gfd/CertBlocker) — system-wide edition; administrator privileges are required.
- [CertBlocker-NoAdmin](https://github.com/1565gfd/CertBlocker-NoAdmin) — current-user edition; administrator privileges are not required.
- [CertBlocker-Lite](https://github.com/1565gfd/CertBlocker-Lite) — minimal edition without administrator privileges.

## Disclaimer

This software is provided **"as is"**, without warranty of any kind, express or implied. The author is not responsible for actions taken by users with this software, including improper use, changes to certificate trust settings, service interruptions, security issues, data loss, or other consequences, to the maximum extent permitted by applicable law. Users are responsible for ensuring that they understand the software's operation and have the authority to use it on the systems concerned. Nothing in this disclaimer excludes or limits liability where such exclusion or limitation is prohibited by applicable law.

## License

[MIT](LICENSE)
