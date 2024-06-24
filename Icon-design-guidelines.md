# UI icons

## Visual language

Historically Organic Maps app used Material and Material-inspired icon designs for both Android and iOS. While being native to one platform and easily available, these icons could be stylistically questionable at their best and weird or foreign-looking at their worst. 

To provide a consistent signature Organic Maps look, this icon guideline was prepared. All UI icons must conform to it. 

* Icons are SVG files of 24px × 24px size.
* They use transparent background and black color. 
* All shapes must be aligned on a pixel grid to achieve sharp look. 
* Similar to Material, icons consist of outlined shapes drawn with 2px strokes.
* In contrast to Material, rounded shapes are always preferred to sharp angles.
* Because of 2px strokes, spacing between shapes should be at least than 2px.
* There are no hard requirements on margins, the overall visual balance is a priority.

> Pixel grid alignment is very important, because Organic Maps strives to support older devices with lower resolution screens (mdpi), and icons should be crisp.
>
> Consistent 2px stroke width, open forms, and sufficient spacing ensure icon legibility for all sizes. 

In general, these requirements make sure that for some cases [rounded Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons&icon.style=Rounded) or [rounded Material Symbols](https://fonts.google.com/icons?icon.set=Material+Symbols&icon.style=Rounded) are a good starting point. 

If desired metaphors are not discovered there, an [Iconify search tool](https://icon-sets.iconify.design/?palette=false&grid=24) with 24px grid filter could also help.

Nevertheless many real use cases require drawing an icon from scratch, or at least tweaking an existing one. 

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
* To check the result, export a few PNGs: 24×24 (mdpi), 36×36 (hdpi), and 48×24 (xhdpi).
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
![check-empty](https://github.com/organicmaps/organicmaps/assets/11754264/18a73e47-b874-4909-b270-509432f081e9)
![check-fill](https://github.com/organicmaps/organicmaps/assets/11754264/c9858c4c-1d50-45c7-b22b-0915bd5db5c6)

