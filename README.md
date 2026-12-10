# CertBlocker

Утилита для Windows, которая помечает выбранный сертификат как недоверенный, добавляя его в системное хранилище **Недоверенные сертификаты** (`LocalMachine\\Disallowed`). После этого Windows и приложения, использующие системное хранилище сертификатов, перестают доверять этому сертификату. Firefox использует собственное хранилище сертификатов, поэтому эта настройка на него не влияет.

![platform](https://img.shields.io/badge/platform-Windows%207–11-0078D6?logo=windows&logoColor=white)
![framework](https://img.shields.io/badge/.NET%20Framework-4.x-512BD4)
![admin](https://img.shields.io/badge/admin-required-E67E22)
![license](https://img.shields.io/badge/license-MIT-2ECC71)

![Скриншот](docs/screenshot.png)

## Возможности

- Блокировка сертификата из файла (`.cer`, `.crt`, `.der`, `.pem`).
- Поиск установленных корневых сертификатов и блокировка выбранного сертификата.
- Просмотр ранее заблокированных сертификатов и их разблокировка.
- Экспорт сертификата в файл `.cer`.

## Инструкция

1. **Запуск.** Скачайте сборку из Releases и запустите `CertBlocker.exe` от имени администратора.
2. **Блокировка из файла.** Выберите функцию добавления сертификата, укажите файл `.cer`, `.crt`, `.der` или `.pem`, проверьте сертификат и подтвердите действие.
3. **Блокировка установленного сертификата.** Найдите его в списке корневых сертификатов. Сверьте имя и, если доступно, отпечаток (thumbprint), затем выполните блокировку.
4. **Разблокировка и экспорт.** Откройте список заблокированных сертификатов. Выберите нужную запись для разблокировки. Для сохранения открытой части сертификата используйте экспорт в `.cer`.
5. **Область действия.** Запись добавляется в `LocalMachine\Disallowed` и влияет на компьютер в целом. Для операции нужны права администратора.

**Важно:** не блокируйте неизвестные или системные сертификаты без проверки — это может нарушить работу Windows, сайтов и приложений. Некоторые программы, включая Firefox, могут использовать собственное хранилище. Перед изменениями проверьте отпечаток сертификата и убедитесь, что можете восстановить исходное состояние.

**Если что-то не работает:** проверьте права администратора, формат и целостность файла, выбранное хранилище и наличие .NET Framework 4.x. После изменения перезапустите приложение, которое проверяет сертификат.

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

## English translation

A Windows utility that marks a selected certificate as untrusted by adding it to the system **Untrusted Certificates** store (`LocalMachine\\Disallowed`). Windows and applications that use the system certificate store will no longer trust that certificate. Firefox uses its own certificate store, so this system setting does not affect it.

## Features

- Block certificates from files (`.cer`, `.crt`, `.der`, `.pem`).
- Find installed root certificates and block a selected certificate.
- View and unblock previously blocked certificates.
- Export certificates as `.cer` files.

## Instructions

1. **Launch.** Download the package from Releases and run `CertBlocker.exe` as Administrator.
2. **Block from a file.** Choose the certificate import option, select a `.cer`, `.crt`, `.der`, or `.pem` file, review the certificate, and confirm.
3. **Block an installed certificate.** Find it in the root certificate list. Check its name and, if available, its thumbprint before blocking.
4. **Unblock or export.** Open the blocked certificates list and select the entry to unblock. Use the export option to save the public certificate data as a `.cer` file.
5. **Scope.** The certificate is added to `LocalMachine\\Disallowed`, affecting the entire computer. Administrator privileges are required.

**Important:** Do not block unknown or system certificates without checking them. This may affect Windows, websites, and applications. Some programs, including Firefox, may use their own certificate stores. Verify the certificate thumbprint and make sure you can restore the original state before making changes.

**Troubleshooting:** Check administrator permissions, the file format and integrity, the selected store, and whether .NET Framework 4.x is available. Restart the application that checks the certificate after making a change.

## Requirements

- Windows 7–11.
- Administrator privileges to write to the `LocalMachine` store.
- .NET Framework 4.x (included with Windows).

## Build

Run this command in PowerShell from the project root:

```powershell
powershell -ExecutionPolicy Bypass -File .\\build.ps1
```

The executable will be created at `build\\CertBlocker.exe`. A separate SDK installation is not required; the build uses `csc.exe`, included with .NET Framework.

## Integrity check

To calculate the file's SHA-256 hash, run:

```powershell
Get-FileHash -Algorithm SHA256 .\\CertBlocker.exe
```

The hash published in the original repository belongs to the official **v1.0.3** release and does not match this modified build.

## Notes

- The application is not signed with a developer certificate. Windows SmartScreen may display a warning on first launch.
- The only system change is an entry in the `Disallowed` store. It can be reverted with the **Unblock** button.
- The application does not use network connections or launch external processes.
- DLL hijacking protection is implemented. When loading a file, only the public part of the certificate is used.

## Manual unblocking

Open the `certmgr.msc` console, go to **Untrusted Certificates**, and delete the relevant entry.

## Other editions

- [CertBlocker](https://github.com/1565gfd/CertBlocker) — system-wide edition; administrator privileges are required.
- [CertBlocker-NoAdmin](https://github.com/1565gfd/CertBlocker-NoAdmin) — current-user edition; administrator privileges are not required.
- [CertBlocker-Lite](https://github.com/1565gfd/CertBlocker-Lite) — minimal edition without administrator privileges.

## Disclaimer

This software is provided "as is", without express or implied warranties. To the maximum extent permitted by applicable law, the author is not responsible for improper use, changes to certificate trust settings, service interruptions, security issues, data loss, or other consequences resulting from use of the software. Users are responsible for understanding how the software works and ensuring they have the authority to use it on the relevant systems. Nothing in this disclaimer excludes or limits liability where such exclusion or limitation is prohibited by applicable law.

## License

[MIT](LICENSE)
