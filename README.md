# Kashida Color Library

<div align="center">
  <img src="assets/banner-772x250.png" alt="Kashida Color Library banner" width="772">
  <br>
  <img src="assets/icon-256x256.png" alt="Kashida Color Library icon" width="112">
</div>

**Build and publish professional color catalogs in WordPress.** Create reusable color groups, manage color values and custom attributes, import and export catalog data, and display responsive color guides with search, filters, sorting, and color discovery tools.

Kashida Color Library is a standalone WordPress plugin designed for paint brands, interior materials, textiles, plastics, wood, ceramics, printing, automotive, cosmetics, product catalogs, and any business that needs to organize and present color collections.

[![Plugin page](https://img.shields.io/badge/Plugin%20page-Kashida.ly-F15D41?style=for-the-badge)](https://kashida.ly/wp-plugins/kashida-color-library/colors-showcase/)
[![WordPress.org](https://img.shields.io/badge/WordPress.org-Kashida%20Color%20Library-21759B?style=for-the-badge&logo=wordpress&logoColor=white)](https://wordpress.org/plugins/kashida-color-library/)
[![Latest release](https://img.shields.io/github/v/release/mrwan-bg/kashida-color-library?style=for-the-badge)](https://github.com/mrwan-bg/kashida-color-library/releases)

[Download the latest release](https://github.com/mrwan-bg/kashida-color-library/releases/latest) · [View all releases](https://github.com/mrwan-bg/kashida-color-library/releases) · [Report a bug](https://github.com/mrwan-bg/kashida-color-library/issues) · [Kashida Media Services](https://kashida.ly/)

> **Current release:** 2.8.0 · **License:** GPL-2.0-or-later

## Features

### Color groups and catalog management
- Create reusable color groups with a stable group code, title, description, featured image, and custom attribute.
- Add color names, commercial codes, HEX values, and optional sample images.
- Define group-specific attribute labels and values, such as Finish, Surface, Material, Texture, or Category.
- Publish individual groups or combine multiple published groups in a collection listing.
- Keep group codes stable when titles are changed.

### Four responsive display styles
Choose the presentation that best fits the catalog:
- **Rectangle** — detailed rectangular color cards.
- **Square** — balanced square swatches.
- **Circle** — circular color swatches.
- **Compact** — space-efficient color listings.

Configure desktop, tablet, and mobile column counts independently. Display options can be controlled globally through the group settings or overridden in shortcodes.

### Color information and discovery
- Display color names, commercial codes, HEX, RGB, HSL, custom attributes, and optional sample images.
- Search the displayed catalog by color name, code, HEX, RGB, HSL, or configured attribute.
- Filter by group attributes and sort by name, code, attribute, or HEX.
- Explore colors with the interactive color wheel.
- Find similar and nearby colors within the available catalog.

### Select, copy, print, and share
Visitors can select colors, review their selection, copy available color information, and print or share selected colors from the frontend interface.

### Import and export
- Import color data from **CSV**, **XLSX**, or **ZIP** files.
- Preview and validate imported data before completing the import.
- Configure duplicate-code handling.
- Include supported sample images in ZIP imports; images can be matched using color names or codes.
- Export color group data to CSV or XLSX.

Import processing validates file types, sizes, data rows, image files, and ZIP paths before processing.

### Shortcode Generator
Generate display shortcodes without writing code. Select one or more groups, choose a card shape, configure responsive columns, and control which color details, search, filters, sorting, and tools are displayed.

### Optional read-only REST API
Kashida Color Library provides public, read-only REST API endpoints for compatible integrations, including Kashida Paint Visualizer. The API is optional: the Color Library remains fully functional as a standalone plugin.

**List published color groups**

`GET /wp-json/kashida-colors/v1/groups`

Returns published and enabled color groups, ordered alphabetically by title. Each group includes its ID, stable group code, title, attribute label, and count of valid colors.

**Retrieve colors from a group**

`GET /wp-json/kashida-colors/v1/groups/{group_id}/colors`

Supported parameters:
- `page` — page number; defaults to 1.
- `per_page` — results per page; defaults to 100 and is limited to 200.
- `search` — searches color name, commercial code, and HEX value.
- `lang` — optional language filter where a matching language is available.

The response contains group details, color rows, and pagination metadata. Public color rows expose only the documented fields: `name`, `code`, `hex`, and `attribute`. Sample-image URLs, attachment IDs, and administrative metadata are not exposed. Unpublished or disabled groups and invalid HEX rows are excluded.

Both routes are GET-only. They do not create, update, or delete catalog data.

### Standalone and privacy-conscious
- Catalog management and frontend display run within WordPress.
- No external database, analytics service, or telemetry is required.
- Imported catalog data and sample images are managed by the WordPress site.
- The optional REST API exposes only the documented public catalog fields.

## Shortcodes

Display one color group:

```text
[kashida_colors_showcase group="KCS-0001"]
```

Display published color collections:

```text
[kashida_collections]
```

Customize collection layout:

```text
[kashida_collections desktop="5" tablet="3" mobile="2" shape="square"]
```

Display multiple groups:

```text
[kashida_colors_showcase groups="KCS-0001,KCS-0002" desktop="6" tablet="4" mobile="2"]
```

Hide search, filters, or sorting:

```text
[kashida_colors_showcase group="KCS-0001" search="false" filter="false" sort="false"]
```

Control visible color information:

```text
[kashida_colors_showcase group="KCS-0001" show_code="false" show_hex="true" show_rgb="true" show_hsl="true"]
```

The namespaced `[kashida_colors_showcase]` shortcode is recommended. The legacy `[paint_colors]` shortcode is retained for compatibility with existing installations.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%"><strong>Plugin overview</strong><br><img src="assets/screenshot-0.png" alt="Kashida Color Library overview" width="100%"></td>
    <td align="center" width="50%"><strong>Color group management</strong><br><img src="assets/screenshot-1.png" alt="Color groups management" width="100%"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><strong>Frontend color displays</strong><br><img src="assets/screenshot-2.png" alt="Color display styles" width="100%"></td>
    <td align="center" width="50%"><strong>Color discovery tools</strong><br><img src="assets/screenshot-3.png" alt="Color discovery and tools" width="100%"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><strong>Import and data management</strong><br><img src="assets/screenshot-4.png" alt="Import and color management" width="100%"></td>
    <td align="center" width="50%"><strong>Display configuration</strong><br><img src="assets/screenshot-5.png" alt="Responsive display configuration" width="100%"></td>
  </tr>
  <tr>
    <td align="center" width="50%"><strong>Additional interface</strong><br><img src="assets/screenshot-6.png" alt="Additional plugin interface" width="100%"></td>
    <td align="center" width="50%"><strong>Additional interface</strong><br><img src="assets/screenshot-7.png" alt="Additional plugin interface" width="100%"></td>
  </tr>
</table>

## Installation

1. Download the latest ZIP from the [GitHub Releases page](https://github.com/mrwan-bg/kashida-color-library/releases/latest).
2. In WordPress, open **Plugins → Add New Plugin → Upload Plugin**.
3. Select the downloaded ZIP and click **Install Now**.
4. Activate **Kashida Color Library**.
5. Open **Kashida → Color Library** or **Color Groups** in the administration menu.
6. Create a group and add colors manually or import CSV, XLSX, or ZIP data.
7. Configure the group attributes and display options.
8. Use the Shortcode Generator to publish the color guide on a page or post.

## Requirements and compatibility

- WordPress **5.8 or later**.
- PHP **8.0 or later**.
- Tested with WordPress **7.2** and PHP **8.6**.

The core plugin does not require an external API, database, or third-party service. The REST API is an optional read-only integration interface.

## Plugin information

| Property | Value |
|---|---|
| Current version | 2.8.0 |
| Requires WordPress | 5.8 or later |
| Tested up to | WordPress 7.2 |
| Requires PHP | 8.0 or later |
| License | GPL-2.0-or-later |
| Text domain | `kashida-color-library` |
| Display styles | Rectangle, Square, Circle, Compact |
| Import formats | CSV, XLSX, ZIP |
| Export formats | CSV, XLSX |
| Color values | Name, code, HEX, RGB, HSL, custom attributes |
| Responsive layouts | Desktop, tablet, mobile |
| Integration API | Optional public read-only REST API |
| External services required | None |
| Tracking / telemetry | None |

## Translation and multilingual support

The plugin is translation-ready and includes a POT template. Its interface supports WordPress gettext translations and multilingual integrations with Polylang and WPML.

## Privacy

Color groups and color information are stored in the WordPress website. The plugin does not send catalog data to Kashida servers and does not require external analytics. The optional REST API makes only the documented public catalog fields available to compatible integrations.

## Changelog

### 2.8.0
- Refined frontend typography, text hierarchy, button styling, and component spacing.
- Improved circular color-card spacing and rectangular-card copy icon alignment.
- Strengthened frontend CSS isolation to reduce conflicts with global theme styles.
- Improved responsive presentation and RTL/LTR behavior.
- Improved translation handling while preserving WPML and Polylang integration.
- Refined database query handling and frontend stylesheet cache versioning.
- Preserved existing catalog data, shortcodes, and core plugin workflows.

### 2.7.0
- Added optional public, read-only REST API endpoints for compatible integrations.
- Added pagination and search by color name, commercial code, and HEX value.
- Limited API output to documented public color fields.
- Excluded unpublished groups, disabled groups, invalid HEX values, sample-image URLs, attachment IDs, and administrative metadata from API responses.

See [CHANGELOG.md](CHANGELOG.md) for the release history.

## Contributing and support

Bug reports and feature requests are welcome through the repository's [Issues](https://github.com/mrwan-bg/kashida-color-library/issues) page. Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## Developer

**Kashida Media Services** — [kashida.ly](https://kashida.ly/)  
**Developer:** Mrwan elGobee — [Behance](https://www.behance.net/Mrwan_elgobee)

## License

Distributed under the **GNU General Public License v2.0 or later**. See [LICENSE](LICENSE).

---

# الوصف باللغة العربية

## مكتبة الألوان من كشيدة – Kashida Color Library

إضافة WordPress لإدارة كتالوجات ومجموعات الألوان وعرضها بطريقة احترافية ومتجاوبة. تتيح إنشاء مجموعات مستقلة، وإضافة أسماء الألوان وأكوادها التجارية وقيم HEX، وتحديد خصائص مخصصة، ثم نشر أدلة الألوان على الموقع باستخدام أنماط عرض متعددة وأدوات البحث والتصفية والاستكشاف.

تناسب الإضافة شركات الدهانات والأقمشة والديكور والمواد الداخلية والبلاستيك والخشب والسيراميك والطباعة وقطاعات المنتجات التي تحتاج إلى كتالوج ألوان منظم.

### المميزات الرئيسية

- **إدارة مجموعات الألوان:** إنشاء مجموعات برمز تعريفي ثابت وعنوان ووصف وصورة مميزة.
- **إدارة بيانات الألوان:** إضافة اسم اللون والكود التجاري وقيم HEX وRGB وHSL وصور العينات الاختيارية.
- **خصائص مخصصة:** تحديد تسمية وقيم لكل مجموعة، مثل نوع التشطيب أو الخامة أو الملمس أو الفئة.
- **أربعة أنماط عرض:** المستطيل والمربع والدائرة والعرض المختصر، مع التحكم في عدد الأعمدة للكمبيوتر والأجهزة اللوحية والهواتف.
- **البحث والتصفية والترتيب:** البحث بالاسم والكود وقيم الألوان والخصائص، مع تصفية النتائج وترتيبها.
- **أدوات استكشاف الألوان:** عجلة ألوان تفاعلية للعثور على الألوان القريبة والمتشابهة.
- **تحديد الألوان ونسخها:** اختيار الألوان ومراجعتها ونسخ بياناتها وطباعتها ومشاركتها.
- **الاستيراد والتصدير:** استيراد CSV وXLSX وZIP، وتصدير CSV وXLSX.
- **منشئ الأكواد المختصرة:** إعداد طريقة العرض والخصائص دون الحاجة إلى كتابة الأكواد يدوياً.

### التكامل مع محاكي الدهانات

توفر الإضافة واجهة REST API عامة للقراءة فقط، تتيح للإضافات المتوافقة مثل **Kashida Paint Visualizer** قراءة مجموعات الألوان المنشورة والمفعّلة واستخدام بياناتها داخل المحاكي.

يظل معرض الألوان إضافة مستقلة، والتكامل اختياري. وتقتصر بيانات API على الحقول العامة الموثقة، ولا تشمل صور العينات أو معرّفات المرفقات أو البيانات الإدارية.

### الاستقلالية والخصوصية

تُدار بيانات كتالوج الألوان داخل موقع WordPress، ولا تتطلب الإضافة خدمة خارجية أو قاعدة بيانات مستقلة أو أدوات تتبع وتحليلات. ولا ترسل بيانات الكتالوج إلى خوادم كشيدة.

### المتطلبات

- WordPress 5.8 أو أحدث.
- PHP 8.0 أو أحدث.

**الإصدار الحالي:** 2.8.0  
**المطور:** Kashida Media Services  
**الموقع:** [kashida.ly](https://kashida.ly/)  
**الترخيص:** GPL-2.0-or-later
