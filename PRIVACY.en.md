# Maria 6.95 data and permissions

[Українська](PRIVACY.md) · [User guide](USER-GUIDE.en.md) · [Downloads](README.en.md)

**Grant access as you need it.** For a first test, type a question about battery charge. This needs no access to your microphone, files, calendar or other apps’ screens.

## Access on the phone

| Feature | What Maria uses | How to limit access |
|---|---|---|
| Voice input | Microphone and Android speech recognition. The recognition service may use the network. | Type commands instead. |
| Search | Accessible photos, videos, shared storage and selected folders. All-files access broadens the search. | Select individual files or folders. Other apps’ private caches remain inaccessible. |
| Calendar and reminders | Reading events, writing events with reminders, the system clock and notifications. | Local commitments and drafts remain available without calendar access. |
| Routes and charging stations | Approximate or precise location on request. | Other features remain available without location access. |
| Screen actions | An accessibility service reads available labels, scrolls and taps controls. | Enable it only when needed. Turn it off under “Действия на телефоне” → “Безопасность и доступ” or in Android settings. |

Other apps can be controlled only on an unlocked screen. Turning the screen off stops control. Manually locking Maria requires a device code or biometrics to reopen it. Maria does not accept network commands for screen control.

## What stays on the device

- **History.** When enabled, the private database can store up to 500 recent requests, replies, sources, errors, navigation, taps, gestures and technical control identifiers. Bank names, addresses, stations and prices can appear. Pause logging or clear records under “История запросов”. Maria does not store raw recordings in the log.
- **Conversation context.** Up to two completed question and answer pairs stay in memory for up to three minutes. Request history has separate retention settings.
- **Files and documents.** Selected cloud items can become private copies. Maria can also retain a photo index, property records, notes, drafts and the last successful PDF answer with its question and page references. The original document must be accessible to open the pages. Clearing app data removes private copies.
- **Charging stations.** Comparisons, check times and route links can include starting coordinates. Named destinations and stops provide context for two hours. An operator follow-up can recover the route from history within that period. Result notifications hide details on the lock screen.
- **Preferences.** Avatar position and visibility, room names and their corresponding vacuum map numbers are stored locally.

## When data leaves the phone

| Service | What is transmitted or happens |
|---|---|
| Google Photos, Drive, Calendar and Tasks | Photos opens the query in the active account. Drive searches and downloads use Google. Account-wide Drive search requires read-only `drive.readonly` consent. The phone manages calendar sync. |
| OpenAI or a private relay | Once configured, requests can include the question, context indicators, earlier online exchanges, selected PDF text and the previous exchange about that document. Local exchanges are excluded from online conversation context. Sending a screenshot for image description requires separate confirmation. Online voice may transmit reply and commentary text. Charges may apply. |
| Open-Meteo | City name and public city-centre coordinates. Maria does not request the phone’s GPS location for weather. |
| Android geocoder, FOSSGIS and Google Maps | Geocoding may use an external service. To calculate a route and detours, `routing.openstreetmap.de` receives start, destination, waypoint and candidate station coordinates. Maps may receive the selected route and starting point. Maria draws the diagram locally. |
| Charging operators | Operators receive catalogue requests. The FLASH guest map receives a city or street name. Maria can read a GO TO-U unit quote. Sign-in and payment remain in the operator app. |
| Xiaomi Home | Maria opens the app and reads accessible labels. On Android 14+, it processes a screenshot in memory to locate a room number. You do not need to enter your Xiaomi password or token in Maria. |
| Google Play and Galaxy Store | The service reads visible store screens. A separate command can tap an update button. The store manages downloads and installation. |

Charging searches start on request. A single location request waits up to 15 seconds. A separate operator app check is limited to 20 seconds. There is no continuous station monitoring. The search does not send coordinates to Maria’s author.

## Bank data

The owner signs in personally. Maria reads accessible fields on the visible screen and navigates product sections. Current and previously confirmed readings stay in the private app directory, excluded from Android backup. Logs may contain section names, statuses and row counts.

**Delete exported Excel files separately.** The file in `Download/Мария/` may include amounts, due dates and the last four digits of a card. The selected viewer and other apps with suitable permissions can read it. Android screenshot protection on the balance and report screens does not encrypt the XLSX.

The report feature does not upload tables to the cloud. If you choose the file for analysis or sharing, the selected service or recipient receives it. The separate balance screen keeps the amount out of that feature’s log, Android Intent and speech service. The filter for amounts and account details cannot detect every piece of personal data.

## Debugging and publication

When ADB is enabled and authorized, the Android `shell` user can use the diagnostic interface to read history and device information, request limited actions or capture an accessible window once. Protected windows remain protected. Authorize only trusted computers.

Keep `.env` files, keys, connection JSON profiles, logs, private screenshots and reports out of public posts. The bundled XLSX is a blank template. [Release verification](VERIFICATION.en.md) describes the tests performed. There has been no independent security audit.
