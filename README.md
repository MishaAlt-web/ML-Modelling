# Автоматическая верификация видов цветов для онлайн-флористики

## Бизнес-контекст
Для компании работающей в сфере флористики (оптовой продажи цветов) обрабатывать сотни заказов и партий товара трудоёмко. Сотрудники вручную проверяют, что в заказе или на складе присутствует нужный вид цветка: **гвоздика, сирень, фиалка, нарцисс, лилия**. Ошибки пересортицы приводят к возвратам, жалобам клиентов, дополнительным логистическим затратам и потере маржи.

## Проблема
Ручная идентификация пяти видов цветов по фото при сортировке:
- занимает много времени;
- зависит от квалификации сотрудника;
- подвержена ошибкам при похожих оттенках и ракурсах;
- плохо масштабируется при росте заказов.

## Решение
Разработать инструмент, который по фотографии автоматически определяет один из пяти целевых видов цветов и **сигнализирует, если уверенность низкая или объект не относится к целевым классам**.

## Цель
Снизить количество ошибок пересортицы и ускорить проверку заказов/партий за счёт автоматической классификации фотоснимков по пяти целевым видам цветов с последующей передачей спорных случаев на ручную проверку.

## Данные, технологии и модель
- **Модель:** `Sena/flowers` — классификатор изображений.
- **Датасет:** `galilai-group/flowers102` — Фото и изображения из "102 класса цветов". Используется как расширенный набор для валидации, поиска целевых классов и формирования негативных примеров.  Фото с камер склада/телефонов, а также отфильтрованные изображения целевых классов из Flowers102.
- **Область:** Computer Vision (CV).  
- **Подобласть:** классификация изображений — **fine-grained image classification** (классификация цветов по фото) с элементом **selective classification / open-set recognition**.
- **Основной тип:** обучение с учителем, многоклассовая классификация изображений с одной меткой на изображение.
- **Ограничения:** если на одном фото может быть **несколько цветков разных видов**, текущая постановка «одна метка на изображение» становится некорректной.

## Результаты тестирования предобученной модели с корректными и негативными ответами
**Роза**
Сылка: "https://roseline.ru/img/work/nomencl/1316.jpeg"
**Фиалка**
Ссылка: "https://foni.papik.pro/uploads/posts/2024-10/foni-papik-pro-0kml-p-kartinki-tsvetok-fialka-na-prozrachnom-fon-5.png"
**Гвоздика**
Ссылка: "https://flowers-nadym.ru/assets/cache_image/products/771/2_1000x0_94b.jpg"
**Ирис**
ССылка: "https://thumbs.dreamstime.com/b/%D0%BE%D0%B4%D0%B8%D0%BD%D0%BE%D1%87%D0%BD%D1%8B%D0%B9-%D0%BA%D1%80%D0%B0%D1%81%D0%BD%D1%8B%D0%B9-%D1%86%D0%B2%D0%B5%D1%82%D0%BE%D0%BA-%D0%B8%D1%80%D0%B8%D1%81%D0%B0-%D1%81-%D0%B3%D0%BE%D1%84%D1%80%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%BC%D0%B8-%D0%BB%D0%B5%D0%BF%D0%B5%D1%81%D1%82%D0%BA%D0%B0%D0%BC%D0%B8-485420540.jpg?w=768"
"https://thumbs.dreamstime.com/b/%D0%BE%D0%B4%D0%B8%D0%BD-%D1%86%D0%B2%D0%B5%D1%82%D0%BE%D0%BA-%D0%BD%D0%B0-%D0%B7%D0%B5%D0%BB%D0%B5%D0%BD%D0%BE%D0%BC-%D1%84%D0%BE%D0%BD%D0%B5-iris-%D0%B2%D0%B5%D1%81%D0%BD%D0%B0-211146683.jpg?w=576"
**Хризантема**
Ссылка: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRAE_93ePChfgfK907RJRYequts1_z5KESALWQfy25WA&s"
"https://xn----7sbbobg3c8a6fva.xn--p1ai/images/cms/data/Zvetochki/hrizantema/hrizantema_2026/03681_hrizantema_mul_tiflora_dzhi-dzhi_oranzh_001.jpg"
"https://img.garshinka.ru/small_square/product-content-images/308742/1372861-dzhi-dzhi_oranzh1.jpg"
**Лилия**
""https://media.istockphoto.com/id/1189927552/ru/%D1%84%D0%BE%D1%82%D0%BE/%D0%BB%D0%B8%D0%BB%D0%B8-%D0%BE%D0%B4%D0%B8%D0%BD-%D1%80%D0%BE%D0%B7%D0%BE%D0%B2%D1%8B%D0%B9-%D1%86%D0%B2%D0%B5%D1%82%D0%BE%D0%BA-%D1%81-%D1%82%D1%8B%D1%87%D0%B8%D0%BD%D0%BA%D0%B0%D0%BC%D0%B8-%D0%BB%D0%B8%D1%81%D1%82%D1%8C%D1%8F%D0%BC%D0%B8-%D0%B8-%D1%81%D1%82%D0%B5%D0%B1%D0%BB%D0%B5%D0%BC-%D0%B8%D0%B7%D0%BE%D0%BB%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D1%8B-%D0%BD%D0%B0-%D0%B1%D0%B5%D0%BB%D0%BE%D0%BC-%D1%84%D0%BE%D0%BD%D0%B5-%D1%81-%D0%BE%D1%82%D1%81%D0%B5%D1%87%D0%B5%D0%BD%D0%B8%D0%B5%D0%BC.jpg?s=2048x2048&w=is&k=20&c=UTgczi43fMtGIVS9RQwHlzg4UB4T77VDKaNtqW0VCxA="
"https://media.istockphoto.com/id/1161214055/ru/%D1%84%D0%BE%D1%82%D0%BE/%D0%BE%D0%B4%D0%BD%D0%B0-%D0%BA%D1%80%D0%B0%D1%81%D0%BD%D0%B0%D1%8F-%D0%BB%D0%B8%D0%BB%D0%B8%D1%8F.jpg?s=2048x2048&w=is&k=20&c=QoKM5mduiQd1Ez-MfFS5gXzRYnXL3S1HUr4ia_jkfFI=
**Сирень**
Ссылка: "https://s3.sadurala.com/sadurala/images/%D0%A1%D0%B8%D1%80%D0%B5%D0%BD%D1%8C-%D0%94%D0%B6%D0%B5%D0%B2%D0%B5%D1%85%D0%B0%D1%80%D0%BB%D0%B0%D0%BB-%D0%9D%D0%B5%D1%80%D1%83.jpg"
"https://aogarden.ru/upload/resize_cache/webp/upload/medialibrary/8bd/2qrhdja2jgi3j3jwf2yya2ddl8gol2t3.webp"
"https://lh3.googleusercontent.com/WsEzAhEEyZkl9mw8opLEoDyp8ZMz3BY6zKwW9eEgxRqtJy9mab4YZF1HAPq3tjCLz2ZjEsZqCvSHsHq0NB0A-6gt_ygaI0PhpNSVKarwVNbGTJZY4q9W53RD00RUFtij-mqY9jzZ"
**Каранфил**
Ссылка: "https://i.pinimg.com/originals/63/dd/7b/63dd7b71de208f4cd2b53143a6d47a7e.jpg"
"https://i.pinimg.com/736x/0c/a1/2e/0ca12ea774fca870afe7d1ca960bfbf4.jpg"
"https://i.pinimg.com/736x/67/84/50/67845027b6fd661f92d3c3c920e6ce6a.jpg"
"https://i.pinimg.com/originals/4e/b8/ec/4eb8ec0d37c4af9be64ce24937571f76.jpg"
**Нарцисс**
Ссылка: "https://img.goodfon.ru/wallpaper/big/8/3a/narciss-makro-vesna.webp"
"https://media.istockphoto.com/id/2018392274/ru/фото/желтые-нарциссы-на-клумбе-весной-в-солнечную-погоду.jpg?s=612x612&w=0&k=20&c=4ADBsYFrhjN6ol_RUW8xS-wpaobxnJjMOTDclVNbzY8="
"https://i.pinimg.com/originals/2e/25/ac/2e25acc73120af5f526c092abf678a35.jpg"
"https://i.pinimg.com/originals/ea/70/3e/ea703e2ade98515e0690fb94433b2f67.jpg?nii=t"
