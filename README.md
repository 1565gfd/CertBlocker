# CertBlocker

Утилита для Windows, помечающая выбранный сертификат недоверенным: добавляет его
в системное хранилище **Untrusted Certificates** (`LocalMachine\Disallowed`). После
этого сертификату перестают доверять Windows и приложения, использующие системное
хранилище — Microsoft Edge, Google Chrome, Internet Explorer, .NET. Firefox имеет
собственное хранилище и на эту настройку не влияет.

![platform](https://img.shields.io/badge/platform-Windows%207–11-0078D6?logo=windows&logoColor=white)
![framework](https://img.shields.io/badge/.NET%20Framework-4.x-512BD4)
![admin](https://img.shields.io/badge/admin-required-E67E22)
![license](https://img.shields.io/badge/license-MIT-2ECC71)

![Скриншот](docs/screenshot.png)

## Возможности

- Блокировка сертификата из файла (`.cer`, `.crt`, `.der`, `.pem`).
- Поиск установленных корневых сертификатов и блокировка выбранного.
- Просмотр и разблокировка ранее заблокированных сертификатов.
- Экспорт сертификата в `.cer`.

## Требования

- Windows 7–11.
- Права администратора (запись в хранилище `LocalMachine`).
- .NET Framework 4.x (входит в состав Windows).

## Сборка

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Результат — `build\CertBlocker.exe`. Отдельный SDK не требуется: используется
компилятор `csc.exe` из состава .NET Framework.

## Проверка целостности

```powershell
Get-FileHash -Algorithm SHA256 .\CertBlocker.exe
```

SHA-256 релиза **v1.0.3**:

```
434DCEFD112677ABF40F56250D59C90AAE62E0E38883E8EAA651B5C9090FC8DC
```

## Примечания

- Приложение не подписано сертификатом разработчика — при первом запуске возможно
  предупреждение SmartScreen.
- Единственное изменение в системе — запись в хранилище `Disallowed`, обратимая
  кнопкой «Разблокировать».
- Приложение не использует сеть и не запускает внешних процессов. Защита от подмены
  DLL; при загрузке файла используется только публичная часть сертификата.

## Разблокировка вручную

`certmgr.msc` → «Сертификаты, к которым нет доверия» → удалить запись.

## Версии

- [CertBlocker](https://github.com/1565gfd/CertBlocker) — для всей системы, требуются права администратора.
- [CertBlocker-NoAdmin](https://github.com/1565gfd/CertBlocker-NoAdmin) — для текущего пользователя, без прав администратора.
- [CertBlocker-Lite](https://github.com/1565gfd/CertBlocker-Lite) — минимальная версия без прав администратора.

## English

A Windows utility that marks a selected certificate as untrusted by adding it to the system **Untrusted Certificates** store (`LocalMachine\Disallowed`). Windows and apps that use the system store (Edge, Chrome, Internet Explorer, .NET) then stop trusting it. Firefox has its own store and is not affected.

### Features

- Block a certificate from a file (`.cer`, `.crt`, `.der`, `.pem`).
- Search installed certificates and block the selected one.
- View and unblock previously blocked certificates.
- Export a certificate to `.cer`.

To unblock manually: `certmgr.msc` → Untrusted Certificates → delete the entry.

### Requirements

- Windows 7–11.
- .NET Framework 4.x (included in Windows).
- Administrator rights (writes to the `LocalMachine` store).

### Build

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

### Disclaimer

This software is provided "as is", without warranty. Use it at your own risk and only on devices you own or are authorized to manage. To the extent permitted by law, the author is not liable for users' actions or any resulting damage.

### Отказ от ответственности

Программа предоставляется «как есть», без гарантий. Используйте её на свой риск и только на устройствах, которыми вы владеете или которые вам разрешено администрировать. В пределах, допускаемых законом, автор не несёт ответственности за действия пользователей и возможный ущерб.

## Лицензия

[MIT](LICENSE)
