---
id: paint-boolean-ops
---

**Boolean shape operations** adds tools to Scratch's vector editor for joining shapes, cutting holes, making stickers and editing outlines.

Enable the addon in Scratch Addons settings. Open **Costumes** or **Backdrops** and switch to vector mode. If the shape buttons don't fit on the toolbar, look in **More**.

## Features

Draw two overlapping circles with different fill colors and no outlines. Use **Select** to drag a box around both. Try one operation at a time, using **Undo** between examples. The pink circle is in front in the illustration.

- **Unite** joins the circles into one shape with the back circle's color.
- **Subtract** cuts the front circle out of the back one, leaving a crescent.
- **Intersect** keeps only the area the circles share.
- **Divide** splits the circles into three pieces. Hold **Alt** (**Option** on macOS) and click **Intersect**. The pieces are shown slightly apart below.
- **Combine** makes the overlap transparent. Select the result and click **Release** to separate the paths. Both keep the combined shape's color. Use **Undo** instead to restore the original colors.

<img src="/assets/img/addons/paint-boolean-ops/operations.svg" width="510" alt="Two circles and the five results. The three pieces from Divide are shown slightly apart.">

## Usage

<img class="d-block mx-auto float-sm-right ml-sm-3 mb-3" width="138" src="/assets/img/addons/paint-boolean-ops/more-ui.png" alt="The five shape tools in the More menu, below Front and Back.">

### Unite and Subtract shortcuts

On macOS, use **Command** for **Ctrl** and **Option** for **Alt**.

- **Ctrl-click Unite** to include open lines and outlines in the silhouette. For example, this includes a cat's whiskers. Ordinary Unite leaves open lines separate.
- **Alt-click Unite** to keep the front shape as well as the joined result.
- **Subtract** uses the front shape, including its outline, to cut through every selected shape behind it.
- **Shift-click Subtract** to cut only the back shape. Try selecting a rectangle with two smaller circles on top to punch both holes at once.
- **Alt-click Subtract** to keep the cutting shapes.

To edit the curves of letters, select a single text object and click **Unite**. This converts the text to paths. Duplicate it first if you want a copy you can still type in.

<div class="clearfix"></div>

### Offset

Select a closed shape and click **Offset**. Drag the slider or enter a distance. The dashed line shows the original edges. Choose **Keep original** to keep both versions.

- **Pixels (px)** move each edge out for positive values or in for negative values. At 5 px, a rectangle grows by 10 px in both width and height.
- **Percent (%)** uses the shorter side of each shape's bounding box. At 100% the edges stay put. At 150%, a 120 × 60 rectangle grows to 150 × 90.

<div class="d-flex flex-wrap align-items-center justify-content-around">
  <img width="290" src="/assets/img/addons/paint-boolean-ops/offset-ui.png" alt="Offset with Distance set to 5 px and Keep original highlighted.">
  <img width="400" class="my-2" src="/assets/img/addons/paint-boolean-ops/offset.svg" alt="Each edge moves out by 5 pixels. The dashed line marks the original rectangle.">
</div>

Click **Done** to apply the amount you entered. To cancel, press **Escape** while using the slider or distance field. Clicking outside the panel applies the last completed preview, even if a newer one is still being calculated.

### Sticker Border

Select all the parts of your design, including any lines or text. Click **Offset**, then **Sticker Border**. Choose a border color and width in pixels. Click **Done** to add a filled shape behind the selection. You can still edit the original artwork.

<div class="d-flex flex-wrap align-items-center justify-content-around">
  <img width="290" src="/assets/img/addons/paint-boolean-ops/sticker-ui.png" alt="Sticker Border with a width of 6 px and a white border color.">
  <img width="400" class="my-2" src="/assets/img/addons/paint-boolean-ops/sticker.svg" alt="A white border joins the rays of a smiling sun into one sticker.">
</div>

### Outline Stroke

**Outline Stroke** turns a line or outline into a filled shape. You can then edit both edges of the stroke with **Reshape**.

Select a line or a shape with a solid outline. Open the **Outline** color picker and click **Outline Stroke**, the curved line icon beside the eyedropper. If the shape already had a fill, it stays underneath as a separate shape.

<div class="d-flex flex-wrap align-items-center justify-content-around">
  <img width="196" src="/assets/img/addons/paint-boolean-ops/outline-ui.png" alt="Outline Stroke highlighted at the bottom of the Outline color picker.">
  <img width="450" class="my-2" src="/assets/img/addons/paint-boolean-ops/outline.svg" alt="A line with two endpoints becomes a filled shape with points along both edges.">
</div>

For example, to taper a line, use **Reshape** to move the points on either side of one end closer together.

### Open Shape and Close Shape

<img class="mb-3" width="367" src="/assets/img/addons/paint-boolean-ops/reshape-ui.png" alt="The button beside Curved and Pointed changes from Open Shape to Close Shape.">

With **Reshape**, select a point on a closed path and click **Open Shape**. The two ends start in the same place. Drag the selected end away to see the gap.

Select an open path and click **Close Shape**. Nearby ends merge. Ends farther apart are joined by a straight line.

### If an operation cannot finish

Try selecting fewer shapes at a time. Some imported SVGs use a clipping mask to hide parts of a group. An operation may stop if it would reveal the hidden artwork.

If an Offset preview fails, the last completed preview may still be visible. Press **Escape** while the panel has focus to cancel. If **Outline Stroke** converts only some of the selected outlines, the others stay as they were. Use **Undo** to reverse an applied edit.

## Credit

[griffpatch](https://github.com/griffpatch) developed the addon.

## Related

- [Offset, Sticker Border and Outline Stroke on GitHub](https://github.com/ScratchAddons/ScratchAddons/pull/9239)
