# UI icons

## Visual language

Historically Organic Maps app used Material and Material-inspired icon designs for both Android and iOS. While being native to one platform and easily available, these icons could be stylistically questionable at their best and weird or foreign-looking at their worst. 

To provide a consistent signature Organic Maps look, this icon guideline was prepared. All UI icons must conform to it. 

* Icons are SVG files of 24px × 24px size.
* They use transparent background and black color. 
* All shapes must be aligned on a pixel grid to achieve sharp look. 
* Similar to Material, icons consist of outlined shapes drawn with 2px strokes.
* In contrast to Material, rounded shapes are usually preferred to sharper angles.
* Because of 2px strokes, spacing between shapes should be at least than 2px.
* For optical adjustments of dense and complex shapes 1.5px strokes/spacing is allowed.
* Padding is important for the visual balance of the icons placed next to each other:
    * 3px for square shapes;
    * 2px for longer/wider and round shapes;
    * 1px rarely used for balancing asymmetric shapes.

> Pixel grid alignment is very important, because Organic Maps strives to support older devices with lower resolution screens (mdpi), and icons should be crisp.
>
> Consistent stroke width, open forms, and sufficient spacing ensure icon legibility for all sizes. 

In general, these requirements make sure that for some cases [rounded Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons&icon.style=Rounded) or [rounded Material Symbols](https://fonts.google.com/icons?icon.set=Material+Symbols&icon.style=Rounded) are a good starting point. 

If desired metaphors are not discovered there, an [Iconify search tool](https://icon-sets.iconify.design/?palette=false&grid=24) with 24px grid filter could also help.

> Nevertheless many real use cases require drawing an icon from scratch, or at least tweaking an existing one. 

When drawing/editing an icon, you can use [Material Icons guidelines](https://m2.material.io/design/iconography/system-icons.html#system-icon-metrics):

![ic_system_icon_24px](https://github.com/organicmaps/organicmaps/assets/11754264/3ced171d-f4cb-45ec-92b4-9c2e1efe4a18)


## Technical tips

For drawing icons, Inkscape is the recommended open source vector image editor. 

* In the Document Properties window… 
    * Make sure that Format and Display units are in px.
    * Set up Width and Height to be 24px each.
    * In a Grids tab, add a new rectangular grid with 1 px X/Y spacing.
* When designing an icon…
    * Use grid snapping to achieve pixel-perfect design.
    * Prefer simpler shapes, but do not be afraid of curved lines.
    * When rounding corners, keep the visual width of the shape constant.
* To check the result, export a few PNGs: 24×24 (mdpi), 36×36 (hdpi), and 48×48 (xhdpi).
* When preparing an SVG to a developer, optimize it using https://svgomg.net or similar tools.

## Samples

These icons conform to this guideline. They are already in use on both iOS and Android.

![1-faq](https://github.com/organicmaps/organicmaps/assets/11754264/3a229f9b-d20f-4bd4-b836-911032ca95ab)
![2-mail](https://github.com/organicmaps/organicmaps/assets/11754264/23b8d006-c21d-4685-a2d3-6c2475d06062)
![3-error](https://github.com/organicmaps/organicmaps/assets/11754264/d0944622-2598-41c5-a167-02f7de687518)
![4-volunteer](https://github.com/organicmaps/organicmaps/assets/11754264/7ff26a8d-b74f-46ff-8b42-1a670c187e3c)
![5-news](https://github.com/organicmaps/organicmaps/assets/11754264/1c434e60-c3eb-4a6d-aaab-4618049caf87)
![6-rate](https://github.com/organicmaps/organicmaps/assets/11754264/4bb52d23-39a2-44f5-ac5b-c3fa9acc8856)
![1-eye-off](https://github.com/organicmaps/organicmaps/assets/11754264/aa9d4661-06a3-4c98-bdc7-2338ce13a550)
![1-eye-on](https://github.com/organicmaps/organicmaps/assets/11754264/9023260f-f32b-486d-82a6-a6733de4fb73)
![1-plus](https://github.com/organicmaps/organicmaps/assets/11754264/8a05fa8e-c080-422c-b635-564271ec376a)
![3-export](https://github.com/organicmaps/organicmaps/assets/11754264/61c382d1-9e3e-41c9-8d70-f084dda81405)
![3-import](https://github.com/organicmaps/organicmaps/assets/11754264/227501b7-5dba-4cb4-a8a9-2fa8eca372b0)
![1-open-in](https://github.com/organicmaps/organicmaps/assets/11754264/29f79b49-ce01-4e36-99fe-a6ce3fea4ba1)


# Map icons

## Visual language

Historically Organic Maps uses round icons for businesses and similar POIs, square icons for transport infrastructure, and doesn't use background for smaller features and natural objects. See https://github.com/organicmaps/organicmaps/wiki/Icons 

Dark mode icons are derived from light mode icons by changing them in several ways depending on original design. Check discussion in [#7195](https://github.com/organicmaps/organicmaps/issues/7268) and see https://github.com/organicmaps/organicmaps/wiki/Icons:-dark-vs.-night-and-size-comparison 

## Technical tips

For drawing icons, Inkscape is the recommended open source vector image editor. 

* When creating a new icon, start with redrawing one of the existing images.
* Be careful with the outline shape, rounded corners, and other conventions.
* The width and height is generally 18px, but in some cases smaller images are OK.
* Filled shapes are preferred, since outlines aren't legible in small sizes. 
* Color is of great importance, use existing conventions for light and dark.
* Pixel grid is still helpful, even if perfect alignment is not achievable. 
* Check legibility by exporting PNGs at 1x (mdpi), 1.5x (hdpi), 2x (xhdpi).
