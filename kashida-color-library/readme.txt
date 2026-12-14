=== Kashida Color Library ===
Contributors: mrwanbg
Tags: colors, color palette, color swatches, color picker, shortcode
Requires at least: 5.8
Tested up to: 7.2
Requires PHP: 8.0
Stable tag: 2.8.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Author URI: https://kashida.ly/

Create, manage, import, export, and display professional color catalogs with responsive layouts, search, filters, sorting, and color discovery tools.

== Description ==

Kashida Color Library is a standalone WordPress plugin for creating and publishing reusable color catalogs.

Organize colors into groups with stable group codes, titles, descriptions, featured images, and custom attributes. Add color names, commercial codes, HEX values, and optional sample images.

Each Color Group can include:
* Color name and commercial code
* HEX, RGB, and HSL values
* A custom group attribute such as Surface, Material, Texture, or Finish
* Optional sample images
* Responsive Desktop, Tablet, and Mobile column settings
* Rectangle, Square, Circle, or Compact card layouts

The frontend can provide text search, attribute filtering, sorting, a color wheel, similar-color discovery, color selection, copy controls, printing, and sharing.

Administrators can import color data from CSV, XLSX, or ZIP files, preview and validate imports, configure duplicate-code handling, and export group data as CSV or XLSX.

The plugin also provides an optional public, read-only REST API for compatible integrations. The Color Library does not depend on an external API and remains fully usable as a standalone plugin.

== Main Shortcode ==

[kashida_colors_showcase group="KCS-0001"]

The namespaced [kashida_colors_showcase] shortcode is recommended.

== Collection Listing ==

Display published Color Groups:

[kashida_collections]

Examples:

[kashida_collections desktop="5" tablet="3" mobile="2" shape="square"]

[kashida_collections groups="KCS-0001,KCS-0002" show_description="true"]

Only published Color Groups are included in the public collection listing.

== Shortcode Attributes ==

* group — One Color Group code.
* groups — Comma-separated Color Group codes for multiple groups.
* desktop — Desktop columns; overrides the group default.
* tablet — Tablet columns; overrides the group default.
* mobile — Mobile columns; overrides the group default.
* columns — Legacy/general column value used as a fallback for Desktop.
* shape — rectangle, square, circle, or compact.
* show_name — Show or hide the color name.
* show_code — Show or hide the commercial color code.
* show_hex — Show or hide HEX and its copy control.
* show_rgb — Show or hide RGB and its copy control.
* show_hsl — Show or hide HSL.
* show_attribute — Show or hide the configured group attribute.
* show_image — Show or hide the sample image overlay.
* show_finish — Legacy alias for show_attribute.
* title — Show or hide the group title and description. Default: true.
* search — Show or hide text and color-family search. Default: true.
* filter — Show or hide the group attribute filter. Default: true.
* sort — Show or hide sorting controls. Default: true.
* similar — Show or hide similar-color controls. Default: true.

== REST API ==

The plugin provides optional public GET-only endpoints for compatible catalog integrations.

List published and enabled color groups:

GET /wp-json/kashida-colors/v1/groups

Retrieve colors from one group:

GET /wp-json/kashida-colors/v1/groups/{group_id}/colors

The group-colors endpoint supports page, per_page (maximum 200), search, and optional lang parameters.

API color rows expose only name, code, hex, and attribute. Sample-image URLs, attachment IDs, and administrative metadata are not exposed. Unpublished groups, disabled groups, and invalid HEX rows are excluded. The endpoints are read-only and do not create, update, or delete catalog data.

== Import Files ==

CSV and XLSX files use these columns:

name, code, hex, attribute, attribute_label, sample_image

name and hex are required.

attribute can contain any group-specific value.

attribute_label is an optional label for the attribute, such as Surface, Material, Texture, or Finish.

sample_image can contain an image URL. In ZIP imports, image filenames can also match the color name or color code.

ZIP imports can contain one CSV or XLSX data file plus supported PNG, JPG, WebP, or GIF sample images.

== Import Security ==

Imports are validated before processing. The plugin applies limits to upload size, row count, column count, cell size, color count, image size, ZIP contents, ZIP paths, and ZIP compression ratios.

Color values are sanitized and HEX values are validated before they are saved. ZIP images are checked as supported image files before being added to the Media Library.

Import and export actions require WordPress permissions and nonces.

== Search and Display ==

Visitors can search by color name, commercial code, HEX, RGB, HSL, and configured attribute. They can filter by the group attribute and sort by name, code, attribute, or HEX.

The color wheel helps visitors explore nearby colors. Selected colors can be copied, printed, or shared from the frontend interface.

== Administration ==

The administration interface provides:
* Color Groups and group editing
* Responsive display settings
* Display-field controls
* Custom attribute configuration
* CSV, XLSX, and ZIP import with preview
* Duplicate handling
* CSV/XLSX export
* Group duplication as Draft
* Shortcode Generator

Group publishing uses the standard WordPress Draft/Published workflow.

== Translation ==

The plugin is translation-ready and includes a POT template. It supports WordPress gettext translations and multilingual integrations with Polylang and WPML.

== Compatibility ==

Requires WordPress 5.8 or later.

Tested up to WordPress 7.2.

Requires PHP 8.0 or later.

The core plugin does not require an external API or third-party service.

== Installation ==

1. Upload the kashida-color-library folder to /wp-content/plugins/, or install the ZIP from Plugins → Add New Plugin → Upload Plugin.
2. Activate Kashida Color Library.
3. Open Kashida → Color Library or Color Groups.
4. Create a Color Group and add colors manually or import CSV/XLSX/ZIP data.
5. Configure the group attribute and display options.
6. Copy the generated shortcode and place it in a page or post.

== Frequently Asked Questions ==

= Does the plugin require an API? =

No. The core plugin works with WordPress data and does not require an external API. The optional read-only REST API is available for compatible integrations.

= Can I use it for products other than paint? =

Yes. The plugin is generic. The group attribute can represent Surface, Material, Texture, Finish, or any other value appropriate to the collection.

= Can I use multiple Color Groups in one shortcode? =

Yes. Use the groups attribute with comma-separated group codes.

= Can I change a Color Group name without changing its shortcode? =

Yes. The group code is fixed and is independent of the group name.

= Are Draft groups visible on the public website? =

No. Public shortcodes and Collection Listing only render published groups.

= What happens to existing data when the plugin is updated? =

The plugin is designed to retain existing Color Groups and their associated data during updates. Back up your database before updating.

== Changelog ==

= 2.8.0 =
* Refined frontend typography, text hierarchy, button styling, and component spacing.
* Improved circular color-card spacing and rectangular-card copy icon alignment.
* Strengthened frontend CSS isolation to reduce conflicts with global theme styles.
* Improved responsive presentation and RTL/LTR behavior.
* Improved translation handling while preserving WPML and Polylang integration.
* Refined database query handling and frontend stylesheet cache versioning.
* Preserved existing catalog data, shortcodes, and core plugin workflows.

= 2.7.0 =
* Added optional public, read-only REST API endpoints for compatible integrations.
* Added pagination and search by color name, commercial code, and HEX value.
* Limited API output to documented public color fields.
* Excluded unpublished groups, disabled groups, invalid HEX values, sample-image URLs, attachment IDs, and administrative metadata from API responses.

= 2.6.14 =
* Redesigned the Help page to match the Settings page layout.
* Expanded Help and Settings to use the available WordPress admin content width.
* Improved spacing, alignment, responsive behavior, and RTL/LTR presentation.
* Improved the layout of import templates, tables, and shortcode examples.

== External Services ==

This plugin does not connect to external services for its core functionality. Its optional REST API serves the site's own published color catalog to integrations that request it.
