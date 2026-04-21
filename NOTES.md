# telegram-desktop-no-ads — сборочные заметки

## Цель

Собрать кастомную сборку Telegram Desktop без рекламы, но с сохранением нормальной
функциональности (реакции, звонки, пиннинг и т.д.). Рабочая ветка — `custom_patch`.

## Патчи (remove-ads.patch)

Upstream содержит 18 патчей. Часть из них ломает нужную функциональность — они удалены.

| # | Название | Статус | Причина |
|---|----------|--------|---------|
| 01 | Update gitignore | ✅ оставлен | |
| 02 | Disable sponsored messages | ✅ оставлен | |
| 03 | Disable sponsored ads on videos | ✅ оставлен | |
| 04 | Cannot react | ❌ удалён | ломает реакции |
| 05 | Disable webpage preview on my messages | ❌ удалён | ломает веб-превью |
| 06 | Disable webpage previews on other users messages | ❌ удалён | ломает веб-превью |
| 07 | Disable context menu item N Reacted | ❌ удалён | ломает реакции |
| 08 | Cannot pin messages; disabled PinnedBar | ❌ удалён | ломает пиннинг |
| 09 | Disable record button | ❌ удалён | ломает запись голоса |
| 10 | Disable calls | ❌ удалён | ломает звонки |
| 11 | Disable MUTE/UNMUTE button | ❌ удалён | ломает кнопку mute |
| 12 | Disable stories | ✅ оставлен | |
| 13 | Remove ability to copy monospace text via click | ❌ удалён | ломает удобное копирование кода |
| 14 | Disable background color on replies | ✅ оставлен | |
| 15 | Disable background emoji on replies | ✅ оставлен | |
| 16 | Allow copying text from restricted posts | ✅ оставлен | |
| 17 | Remove top bar suggestions with premium ads | ✅ оставлен | |
| 18 | Remove ai button | ✅ оставлен | |

При обновлении: применить новый `remove-ads.patch` из master, затем вручную удалить
патчи 04–11 и 13 (см. процедуру ниже).

## LTO — проблема и решение

На машине с 16 GB RAM сборка с LTO падает с OOM: процесс `lto1-wpa` потребляет 5–8 GB,
и при линкинге память заканчивается даже при `-j1`.

LTO включается глобально через `/etc/makepkg.conf` (`OPTIONS=(...lto)`), поэтому
недостаточно просто не передавать флаг в cmake — нужно явно отключить в PKGBUILD:

```bash
# В PKGBUILD:
options=('!debug' '!lto')
```

И в секции `build()` передать флаги cmake явно, чтобы перебить глобальные:

```bash
-DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF \
-DCMAKE_C_FLAGS="${CFLAGS/-flto*/}" \
-DCMAKE_CXX_FLAGS="${CXXFLAGS/-flto*/}" \
-DCMAKE_EXE_LINKER_FLAGS="${LDFLAGS/-flto*/}"
```

Если этого не сделать — ninja build файлы будут содержать `-flto=auto` и сборка упадёт.

## Процедура обновления до новой версии

1. **Обновить master:**
   ```bash
   git checkout master
   git pull
   ```

2. **Перебазировать custom_patch:**
   ```bash
   git checkout custom_patch
   git rebase master
   ```
   При конфликтах в `remove-ads.patch` — разрешить вручную (шаги ниже).

3. **Удалить ненужные патчи из remove-ads.patch:**

   Открыть `remove-ads.patch` и найти блоки патчей 04–11 и 13.
   Каждый патч начинается со строки вида:
   ```
   From <hash> Mon Sep 17 00:00:00 2001
   ```
   и заканчивается перед следующим таким блоком.
   Удалить эти блоки целиком, затем перенумеровать заголовки:
   - Строки `[PATCH XX/YY]` в `Subject:` и первой строке тела обновить вручную
   - Итоговое количество патчей изменится (было 18, стало 9 или сколько останется)

4. **Проверить PKGBUILD:**
   - `options=('!debug' '!lto')` присутствует
   - cmake вызывается с `-DCMAKE_INTERPROCEDURAL_OPTIMIZATION=OFF`

5. **Собрать:**
   ```bash
   nice -n 19 makepkg -se 2>&1 | tee build.log
   ```
   Или если хочется продолжить прерванную сборку без повторной распаковки:
   ```bash
   nice -n 19 makepkg -se --noextract --noprepare 2>&1 | tee build.log
   ```
   Сборка занимает ~2 часа при `-j4`.

6. **Установить:**
   ```bash
   sudo pacman -U telegram-desktop-no-ads-*.pkg.tar.zst
   ```

7. **Закоммитить изменения в custom_patch:**
   ```bash
   git add PKGBUILD remove-ads.patch
   git commit -m "Bump to X.Y.Z"
   ```
