# R Store — Direct Upload
IPAStudio 1.1.1 · Build 40 · Release · iOS 16+

[Релизный трейлер](https://youtu.be/PJw2ippwb8U?si=pfQM6TkLuAEPFzzO)

## Публикация
Cloudflare Dashboard → Workers & Pages → Create → Pages → Direct Upload. Загрузите ZIP. GitHub не требуется.

## OTA (itms-services)
Текущий IPA не подписан, кнопка установки отключена. Подпишите приложение своим действующим сертификатом Apple и подходящим профилем для устройства, замените IPA по тому же пути. Проверьте bundle identifier и версию подписанного приложения и обновите manifest.plist при необходимости. Замените YOUR-PROJECT.pages.dev в manifest.plist на фактический HTTPS-домен сайта. Установите otaReady: true в js/catalog-data.js и повторно опубликуйте сайт. Откройте его в Safari на iPhone.

Обычный iTunes не устанавливает произвольные unsigned IPA. Для личного устройства можно использовать Xcode или AltStore/Sideloadly с собственной подписью.

В архиве только IPAStudio: исходный IPA iDeviceCheck отсутствует.
