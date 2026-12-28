# Установка dsh-valera-admin-preset — режим «Валера Админ»

Пакет: `dsh-valera-admin-preset` · версия `1.0.0` · совместимость с DSH `^0.4.0-rc.1`. Для DSH 0.4 требуется Node.js 24.22.3+ (или 26.13.1+).

## Требования

- DSH `^0.4.0-rc.1`.
- Для полноценного режима рекомендуется установленный `dsh-plugin-valera`; для ReasoningBank-инструментов — `dsh-reasoning-bank`.

## 1. Установка из GitHub Release (рекомендуется)

1. Скачайте на странице релизов
   [`dsh-valera-admin-preset-1.0.0.tgz`](https://github.com/alexeybratilov-hub/dsh-valera-admin-preset/releases/latest) и файл
   `SHA256SUMS` из того же релиза.
2. Проверьте целостность архива. В PowerShell:

   ```powershell
   $file = '.\dsh-valera-admin-preset-1.0.0.tgz'
   (Get-FileHash $file -Algorithm SHA256).Hash.ToLower()
   Select-String -Path .\SHA256SUMS -Pattern ([regex]::Escape('dsh-valera-admin-preset-1.0.0.tgz'))
   ```

   Строка в `SHA256SUMS` должна содержать тот же SHA-256 (сравнение без учёта регистра).
   В Linux/macOS: `sha256sum -c SHA256SUMS`.
3. Установите пакет в профиль DSH (обычно `desktop`):

   ```powershell
   dsh plugin --profile desktop add .\dsh-valera-admin-preset-1.0.0.tgz
   ```

   Для другого профиля замените `desktop` на его имя. Если команда `dsh` недоступна в PATH, используйте Plugin Manager в DSH (Plugins → добавить плагин → локальный путь) или `plugin_manager` `action: install_bundle` с абсолютным путём к распакованной папке/архиву.
4. Перезапустите DSH (для клиентских плагинов также обновите страницу). В Plugins или через `plugin_manager list_plugins` убедитесь, что строка плагина активна (`active`).
5. Проверьте работу:
   - В списке пресетов DSH есть «Валера Админ»; после выбора режима создаётся сессия с нужным набором инструментов и навыков.

## 2. Установка из исходников

```powershell
git clone https://github.com/alexeybratilov-hub/dsh-valera-admin-preset.git
cd dsh-valera-admin-preset
dsh plugin --profile desktop add .
```

Для разработки/сборки: Проверка: `dsh --profile <profile> --dump-config | Select-String preset-valera-admin`; unit-тестов в репозитории нет.

## 3. Что нужно знать после установки

- После установки в селекторе режимов появится «Валера Админ» (`agentPreset: 'valera-admin'`).
- Пресет содержит персону, инструменты, планирование, субагентов и навыки; каталог `skills/` подключается автоматически из установленного пакета.
- Поведение и ожидания описаны в README; персональные данные в пакет не входят.

## 4. Обновление и удаление

- **Обновление из релиза:** скачайте новый `.tgz` и `SHA256SUMS`, проверьте хеш. Если DSH не предлагает обновить пакет сам, удалите старую версию и установите новую:

  ```powershell
  dsh plugin --profile desktop remove dsh-valera-admin-preset
  dsh plugin --profile desktop add .\dsh-valera-admin-preset-1.0.0.tgz
  ```

  Пользовательские данные плагина при этом обычно сохраняются (см. раздел «Безопасность и данные»).
- **Обновление из git:** `git pull` в каталоге плагина, затем `dsh plugin --profile desktop add .` или перезагрузка профиля.
- **Удаление:** `dsh plugin --profile desktop remove dsh-valera-admin-preset`; при необходимости удалите данные плагина вручную (см. ниже).

## 5. Безопасность и данные

- Пресет предоставляет расширенный набор инструментов, включая файловые и командные; права доступа определяются вашим профилем и правилами DSH.
- Не добавляйте в `skills/` личные токены/секреты; плагин не отправляет данные сам по себе.

## 6. Проверка и разработка

- В списке пресетов DSH есть «Валера Админ»; после выбора режима создаётся сессия с нужным набором инструментов и навыков.
- Проверка: `dsh --profile <profile> --dump-config | Select-String preset-valera-admin`; unit-тестов в репозитории нет.

## Лицензия

MIT. См. файл [LICENSE](LICENSE) в репозитории.
