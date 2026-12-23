# Maria 6.95 user guide

[Українська](USER-GUIDE.md) · [Download an APK](README.en.md) · [Data and permissions](PRIVACY.en.md) · [Verification](VERIFICATION.en.md)

**Prerelease for Android 10 or later.** The interface and command examples are in Russian. Some screens still use the name Jarvis. Type or speak the quoted phrases.

## Install and try a first command

1. Choose one APK. **Portable** (about 19 MB) uses Android’s system voice and does not require ARM64. **Full** (about 191 MB) requires ARM64 and adds local speech, text recognition in images and content search.
2. [Verify the file and signature](VERIFICATION.en.md). Open the APK on the phone and confirm installation in Android. If Android requests permission for an installation source, grant it only to an app you trust.
3. Open Maria and type “Сколько памяти свободно и какой заряд?” to check available memory and battery charge. For voice input, tap “Говорить”, grant microphone access and wait for “Слушаю…”. Use the keyboard if recognition is unavailable.
4. Enable only the data sources you need for the next query. File name search works without OpenAI or a separate language model.

Both variants share package `local.jarvis.search` and version code 112. To switch, install the other APK with the same signature over the current one. If Android rejects an update, check the certificate and version. Uninstalling may remove local data and the model.

## Everyday commands

| Task | Example and result |
|---|---|
| Find a file | “Открой последний PDF” opens the newest accessible PDF. “Открой второй” selects the second result. |
| Refine a search | After “Найди фото за вчера” (yesterday’s photos), add “Красный диван” (red sofa). Image matching requires Full. |
| Check the weather | “Какая погода в Киеве?” → “А завтра?” asks about Kyiv and then tomorrow. Open-Meteo needs a connection. Current conditions and forecasts for today and the following two days are available. |
| Open a route | “Проложи маршрут на Пролески через Выжгород” opens a route with an intermediate stop in Google Maps. |
| Find videos | “Какие видео я вчера скачивал?” looks at dates added and accessible download folders. Private messenger caches are inaccessible. |
| Stop an action | Tap “Стоп” or say “Мария, остановись”. This also cancels a pending location request. |

## Search the phone and Google services

Tap the folder icon, open “Источники поиска” and select folders. Without broad file access, Maria uses accessible Android records, selected folders and connected sources. Each result shows its source. Tap a tile to open the file or use ⋮ to preview, save a copy or share. You select the recipient.

- **Photos and videos.** With 12 or more matches, refine by date or description. “Не помню” keeps the current results. Full samples 3 to 21 frames depending on video length when searching for a scene. It can miss brief events. Android schedules background indexing while charging and idle with sufficient battery charge.
- **Google Photos.** “Покажи в Google Фото” sends the topic and date range to the active account. Back returns to Maria. Use “Добавить снимки из Google Фото” to import private copies for local search. Import changed photos again.
- **Google Drive.** Use the system picker for individual files. “Подключить Google Диск целиком” requires read-only consent and Drive API access for this build. If connection is unavailable, search in the Drive app. “Google Диск · онлайн” uses Google’s index. Image search can compare up to 30 thumbnails of recently modified files. For videos it uses the cover image.

## Documents and PDF questions

Try “Найди PDF со словами договор аренды” to find a lease. Open ⋮ → “Посмотреть в Jarvis” → “Спросить о договоре”. Ask about a clause number or phrase. Tap a quotation to check the source page. “Что ещё?” continues through the excerpts. Full uses Tesseract with Russian, Ukrainian and English data for scans. Image quality affects accuracy.

**Cloud analysis is optional.** With a connection configured, “Спросить у OpenAI” sends the question, page text and previous exchange about that PDF. The limit is 250,000 extracted characters per request. Check that you can share the document before sending it. If a request fails, choose “Повторить вопрос” to retry or “Найти цитаты на телефоне” for local excerpts. “Покажи последний ответ по договору” opens the last saved answer. Viewing the pages requires the original file.

See “Инструменты” → “Ответы OpenAI по договору” for connection options. The public 6.95 archive excludes personal profiles, keys and the older helper scripts for transferring keys and starting a relay. Do not use another person’s profile. Local quotation search remains available without a connection.

## Calendar, reminders and property viewings

- “Что мне сегодня нужно сделать?” opens “Сегодня” with visible calendars, overdue and current commitments and drafts. Dates use the phone’s time zone. Check date ranges and weekends in the calendar.
- “Напомни завтра в 10:30 позвонить” creates a short calendar event with a reminder when access is available. Say “напомни локально” for a local reminder or “добавь в Google Задачи” for Google Tasks. Alarms go to the system clock. Check each confirmation separately.
- “Через пять минут найди файл договор” schedules a one-time search in five minutes. “Покажи мои задачи” lets you review or cancel tasks. Timing depends on Android. Notifications require permission.
- Under “Инструменты” → “Мои объекты”, create a property record. Long-press a search result to attach a file. “Подборка” lets you select material to share through Android.
- “Итог показа” opens a record for the client, property, note and commitment. Review the fields before saving. “Позже” keeps a draft and “Отменить” discards it. After “Обещал Анне завтра прислать планировку” (promised to send Anna a floor plan tomorrow), specify a time. Maria can use a manually started viewing or an event from the past three hours. Select the property if more than one matches.
- Under “Управление обещаниями”, select an item and say “уже отправил” (already sent) or “напомни через час” (remind me in an hour). A delivered reminder leaves the task open. You send the file to the client yourself.

## Assistant panel and screen control

On Android 10–11, use the app or widget. Android 12+ also supports assigning Maria as the system assistant on compatible phones. The shortcut depends on the manufacturer. The arrow expands the panel and the cross closes it. Move or hide the avatar and bring it back with “Показать аватар Марии”.

Unlock the phone before controlling an open app. “Открой специальные возможности на телефоне” opens accessibility settings. Enable “Действия Jarvis на экране”, then say “Проверь доступ в специальных возможностях” to check the connection. This service can read visible text and interact with other apps. Disable it when you no longer need access.

“Прочти мне пост” reads accessible text in sections. “Продолжай читать” resumes. “Расскажи мне, что на экране” uses accessible labels. “Опиши изображение на экране” requires separate confirmation before sending a screenshot to OpenAI.

Use the precise control label, for example “Прокрути вниз и нажми „Подробнее“” (scroll down and tap Details). Finding a label can take up to 15 seconds per step. Duplicate labels may require manual selection. Automatic GPS switching and some split-screen actions depend on a known Samsung layout. Complete the step manually on other devices if needed.

## Charging stations and routes

Try “Еду в Бровары, найди по пути зарядку до 20 гривен, с отклонением 1 км”. This asks for charging on the way to Brovary with a UAH 20 limit and a 1 km deviation. Specify “километр по прямой от дороги” for straight-line distance from the route or “не больше километра за весь заезд” for total extra driving. Maria compares driving routes with and without the stop. “Самую дешёвую” prioritizes price and “только свободные” excludes occupied ports.

1. Check the networks covered and the search time. Route searches use TOKA, 220 км and Ladergy catalogues. Nearby searches can also use the FLASH guest map. Coverage is partial. Without an exact match, up to five alternatives may appear with the limits they exceed.
2. “Проверь ещё Экофактор” requests a separate check of the installed operator app for up to 20 seconds. This requires an unlocked screen and the accessibility service. “Допроверь остальные сети” returns incomplete checks to the queue. Repeat the search if Android has stopped the process.
3. “Добавь вторую в маршрут” selects the second result. Maria rechecks the GB/T DC port and opens a Google Maps preview. The FOSSGIS/OpenStreetMap estimate excludes traffic and charging time. Maps may choose another route.

Check connector type, port availability, tariff and currency with the operator before travelling. Confirm the UAH value of GO TO-U units separately. Maria does not pay for or start charging.

## Xiaomi Home, banks and stores

**Vacuum.** Set up the X20 Max in Xiaomi Home first. Match room names to numbers on your own map. Reading a number from a screenshot requires Android 14+. Testing covered a specific Russian Xiaomi Home interface. Other models and maps are unverified. Stop the action if the room is wrong.

**Banks.** “Собери отчёт по моим банкам” requires an unlocked screen and the accessibility service. Sign in personally. Maria does not enter your PIN, make payments or apply for products. You can recheck selected banks. “Открой банковский отчёт” opens the XLSX in a viewer you select.

The five sheets cover summary, details, cards, loans and instalments. Distinguish current and earlier readings on “Детали”. An empty field means the value is unconfirmed. A credit limit does not establish debt. Verify amounts and payment dates with your bank. See [report storage and deletion](PRIVACY.en.md).

**Updates.** “Проверь обновления приложений” lists available updates. “Обнови приложение Telegram” starts an action in Google Play or Galaxy Store. Check the installed version afterwards. A queued update does not confirm installation.

## Local model and troubleshooting

Full looks for a separate Qwen2.5-3B file in the app-specific external directory returned by `getExternalFilesDir(null)`. The expected name is `qwen2.5-3b-instruct-q4_k_m.experiment.gguf` and the size is 2,104,932,768 bytes. At least 2.5 GiB of free RAM above the system threshold is required. This check cannot guarantee successful loading. The public archive includes neither the weights nor a model installer. Built-in commands remain available without them.

“История запросов” lists sources, steps and errors. Remove private information before reporting an issue. Include the APK variant, Android version, command, expected result and actual result. The [build instructions](README.en.md) and [verification limits](VERIFICATION.en.md) apply to release 6.95.
