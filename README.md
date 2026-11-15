# XrOS — репозиторий обновлений безопасности

Это официальный репозиторий обновлений безопасности **XrOS 1.0 Diamond**.

Установленная система XrOS скачивает отсюда обновления собственных
пакетов XrOS через pacman (репозиторий `xros`):

```
[xros]
SigLevel = Required
Server = https://artemkrytoi111.github.io/XrOS-Security-Updates/xros/os/$arch
```

## Что здесь лежит

```
xros/os/x86_64/
  *.pkg.tar.zst        — пакеты XrOS (xros-installer, xros-welcome,
                         xros-branding, xros-cli, xros-keyring)
  *.pkg.tar.zst.sig    — подписи пакетов (production-ключ XrOS)
  xros.db.tar.gz       — база данных репозитория (pacman)
  xros.db              — то же, без суффикса (так запрашивает pacman)
  xros.db.sig          — подпись базы (копия xros.db.tar.gz.sig)
  xros.files.tar.gz    — список файлов пакетов
  xros.files           — то же, без суффикса
  xros.files.sig       — подпись списка файлов
  xros-sources.manifest      — manifest исходников
  xros-sources.manifest.sig  — подпись manifest
```

Текущие версии: xros-installer 1.0-6, xros-welcome 1.0-3,
xros-branding 1.0-2, xros-cli 1.0-2, xros-keyring 1.0-1.

## Переход production-ключа (важно для установленных систем)

Production-ключ подписи репозитория меняется со старого
`B16629E8B17270764AED33013D1718A6EE45C94C` на новый
`9E71EDB1A341779B7F0B99EAD1A3963AA4E45CEB`.

Переходный пакет `xros-keyring` (подписан старым ключом) доставляет
новый публичный ключ в установленные системы. Установите его вручную,
если ваша система ещё не получила новый ключ:

```
sudo pacman -Sy
sudo pacman -S xros-keyring
```

Подробнее — в документе ручного восстановления:
[XROS-PRODUCTION-KEY-ROTATION-MANUAL-RECOVERY.md](XROS-PRODUCTION-KEY-ROTATION-MANUAL-RECOVERY.md).

Публичный ключ нового production-ключа:
[xros-public-new.key](xros-public-new.key)
(отпечаток `9E71EDB1A341779B7F0B99EAD1A3963AA4E45CEB`,
SHA-256 `3ffb45e5bf500c51590088621632a48b0c7ab0ba84eb846f295b624f128e5d5e`).

## Как обновить систему

На установленной XrOS:

```
sudo pacman -Syu
```

## Что обновляется отсюда, а что нет

- **Отсюда** — только собственные пакеты XrOS (установщик, приветствие,
  брендинг, команда `xros`). Когда в них исправляется уязвимость или
  ошибка, новая версия публикуется здесь, и система подхватывает её
  через обычное `pacman -Syu`.
- **Не отсюда** — обновления самой Arch Linux (ядро, системные
  библиотеки и программы): они приходят из официальных репозиториев
  Arch (core/extra/multilib), которые уже настроены в системе.

## Как публикуется обновление (для разработчика)

1. Собрать новый пакет в проекте XrOS (`~/workspace/xros/packages/...`).
2. Обновить базу репозитория в проекте: `repo-add`
   `repo/xros/os/x86_64/xros.db.tar.gz <новый пакет>`
   (без опции `-f` — Pacman 7.1.0 её не поддерживает).
3. Подписать пакеты и базу production-ключом
   (`scripts/sign-repo-offline.sh`); создать aliases `xros.db.sig` /
   `xros.files.sig` как побайтовые копии `.tar.gz.sig`.
4. Скопировать новые файлы в этот репозиторий
   (`xros/os/x86_64/`), обновить копии `xros.db` / `xros.files`.
5. Сделать коммит и push в `main` — GitHub Pages публикует
   изменения автоматически (обычно за 1–2 минуты).

Репозиторий публичный намеренно: pacman на установленной системе
скачивает обновления без входа в GitHub, поэтому закрытым он быть
не может. Секретов здесь нет — только пакеты и база репозитория.

## Подпись пакетов (GPG)

Пакеты XrOS подписываются production-ключом проекта (Ed25519):

- Отпечаток действующего ключа: `B16629E8B17270764AED33013D1718A6EE45C94C`
- Владелец: `XrOS Project (XrOS Security Updates) <xros@xros.example>`
- Публичный ключ действующего ключа: в пакете `xros-keyring` и в
  основном репозитории XrOS (`xros-gpg-prod/xros-public.key`).
- Публичный ключ нового ключа (переход): [xros-public-new.key](xros-public-new.key).

Все пакеты и база репозитория подписаны; в системе
`SigLevel = Required` — неподписанные пакеты отклоняются.
Приватный ключ никогда не публикуется и не попадает в ISO или git.

Файл [xros-public.key](xros-public.key) в этом репозитории — старый
тестовый ключ (`0EC935D2…`), оставлен для истории; production-подписи
им не выполняются.

## Лицензия

GNU General Public License v3 — как в основном проекте XrOS.
Полный текст: [LICENSE](LICENSE).

## Ссылки

- Основной проект XrOS: https://github.com/Artemkrytoi111/XrOS (закрытый)
- Сайт обновлений: https://artemkrytoi111.github.io/XrOS-Security-Updates/
