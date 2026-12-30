# Как получить APK HABLA / RU-ES Translator

## Вариант 1 — GitHub Actions (без установки Android Studio)

1. Создайте новый пустой репозиторий на GitHub.
2. Распакуйте этот архив и загрузите **содержимое папки RuEsTranslator** в корень репозитория (папка `.github` тоже должна попасть в репозиторий).
3. Откройте вкладку **Actions** и разрешите запуск workflows, если GitHub попросит.
4. Выберите **Build Android APK** → **Run workflow**.
5. Дождитесь зелёного статуса сборки.
6. Внизу страницы запуска скачайте artifact **HABLA-debug-apk**. Внутри будет `app-debug.apk`.

Workflow собирает отладочный APK. Для личной установки на Android его можно установить после разрешения установки приложений из выбранного источника. Для публикации в Google Play потребуется отдельная release-сборка и собственная подпись.

## Вариант 2 — Android Studio

1. Откройте папку проекта `RuEsTranslator` в Android Studio.
2. Установите JDK 17 и Android SDK Platform 35.
3. Дождитесь Gradle Sync.
4. В терминале корня проекта выполните:

```bash
gradle assembleDebug
```

5. APK появится здесь:

`app/build/outputs/apk/debug/app-debug.apk`

## Важно о переводе

В текущем исходном проекте `TRANSLATE_PROXY_URL` пустой. Поэтому APK может собраться, но реальный облачный перевод не заработает, пока не будет развёрнута Supabase Edge Function `supabase/functions/translate-proxy` и URL функции не будет передан в `BuildConfig`.

Не помещайте Google API key непосредственно в APK. Настройте секрет на серверной стороне и используйте прокси.
