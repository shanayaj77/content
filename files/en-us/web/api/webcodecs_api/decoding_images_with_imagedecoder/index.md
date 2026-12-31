---
title: Decoding images with ImageDecoder
slug: Web/API/WebCodecs_API/Decoding_images_with_ImageDecoder
page-type: guide
---

{{DefaultAPISidebar("WebCodecs API")}}

The {{domxref("ImageDecoder")}} interface of the [WebCodecs API](/en-US/docs/Web/API/WebCodecs_API) unpacks and decodes encoded image data, giving you access to the individual frames of an animated image as {{domxref("VideoFrame")}} objects that you can draw to a canvas, process, or re-encode.

This guide explains the two concepts you need first — tracks and frames — shows how to create a multi-frame image file you can decode, and walks through inspecting tracks, selecting one, and decoding its frames.

## Tracks and frames

An image file handed to `ImageDecoder` is described as a list of **tracks**, exposed through {{domxref("ImageDecoder.tracks")}}, which returns an {{domxref("ImageTrackList")}}.
Each {{domxref("ImageTrack")}} in the list is one image stream inside the file, and it has:

- {{domxref("ImageTrack.animated", "animated")}} — whether the track is animated, and therefore has multiple frames.
- {{domxref("ImageTrack.frameCount", "frameCount")}} — the number of frames in the track.
- {{domxref("ImageTrack.repetitionCount", "repetitionCount")}} — the number of times the animation repeats (`Infinity` means it loops forever).
- {{domxref("ImageTrack.selected", "selected")}} — whether the track is selected for decoding. Only the selected track's frames can be decoded.

A **frame** is a single picture within a track. The distinction matters because the two are easy to confuse:

- An animated GIF is **one track with many frames**. Each frame is one picture in the animation, shown for the duration stored with the frame.
- A still JPEG or PNG is **one track with one frame**.
- A file with **multiple tracks** is one that bundles several distinct images — the format defines what a track is, and the file marks one of them as the primary track, which is selected by default. Such files are rare in practice: the formats `ImageDecoder` supports (GIF, PNG, JPEG, WebP, AVIF, BMP) almost always expose a single track, Firefox's implementation only exposes a single track, and Chromium does not support ICO files with `ImageDecoder` at all.

So if your goal is the one behind this guide — packaging several assets into a single file instead of a spritesheet, so you can pick them out by index — what you actually want is a **multi-frame image**, not a multi-track one: one animated image whose frames are your assets. The rest of this guide uses that approach.

## Creating a multi-frame image

Any tool that can write an animated image format can produce a file for `ImageDecoder` to decode. Animated GIF is the simplest choice, and it works everywhere `ImageDecoder` does; animated WebP and animated AVIF also work, with better compression.

### With ImageMagick

[ImageMagick](https://imagemagick.org/) can combine a set of still images into an animated GIF with its `convert` command. Given frames named `frame1.png`, `frame2.png`, and so on:

```bash
convert frame*.png -delay 100 -loop 0 animation.gif
```

Each frame is shown for 100 hundredths of a second (1 second), and `-loop 0` makes the animation repeat forever. The order of the frames in the file is the order of the frames in the animation, so name them so they sort in the order you want.

### With ffmpeg

[ffmpeg](https://ffmpeg.org/) can do the same thing from a numbered sequence of images:

```bash
ffmpeg -framerate 2 -i frame%d.png animation.gif
```

This reads `frame1.png`, `frame2.png`, and so on at 2 frames per second and writes an animated GIF. For animated WebP, add `-c:v libwebp_anim` and change the output extension to `.webp`:

```bash
ffmpeg -framerate 2 -i frame%d.png -c:v libwebp_anim animation.webp
```

For animated AVIF, use an AVIF encoder that supports image sequences; see the encoder's documentation for the exact flags.

You can also build animated images in a GUI editor such as GIMP, or with an online tool such as ezgif.com.

## Checking support and inspecting tracks

`ImageDecoder` is only available in [secure contexts](/en-US/docs/Web/Security/Defenses/Secure_Contexts), and in dedicated workers as well as windows. Before decoding, check that the format you want to use is supported with {{domxref("ImageDecoder.isTypeSupported_static", "ImageDecoder.isTypeSupported()")}}:

```js
if (!(await ImageDecoder.isTypeSupported("image/gif"))) {
  console.log("This browser can't decode GIF images.");
}
```

Then create a decoder from the image data — an `ArrayBuffer` (or other `BufferSource`), or a `ReadableStream` such as `fetch()`'s response body — and wait for the track list to be ready:

```js
const response = await fetch("animation.gif");
const decoder = new ImageDecoder({
  data: response.body,
  type: "image/gif",
});

await decoder.tracks.ready;

console.log(`Tracks: ${decoder.tracks.length}`);
for (let i = 0; i < decoder.tracks.length; i++) {
  const track = decoder.tracks[i];
  console.log(
    `Track ${i} — animated: ${track.animated}, frames: ${track.frameCount}, ` +
      `repetitions: ${track.repetitionCount}, selected: ${track.selected}`,
  );
}
```

For the animated GIF created above, this prints one track: `animated: true`, `frameCount` equal to the number of frames you packaged, and `repetitionCount: Infinity`.

> [!NOTE]
> When the decoder is fed from a stream, `frameCount` isn't stable until all the data has arrived. Wait for {{domxref("ImageDecoder.completed")}} before relying on it, or pass a complete `ArrayBuffer` instead of a stream.

## Selecting a track

`decode()` only works on the selected track, and decoding with no track selected rejects with an `InvalidStateError`. The file's primary track is selected by default, so for the single-track files you will normally meet, there is nothing to do. If a file ever does expose several tracks, select the one you want by setting its `selected` property:

```js
await decoder.tracks.ready;

// Select the second track, if there is one.
if (decoder.tracks.length > 1) {
  decoder.tracks[1].selected = true;
}

console.log(decoder.tracks.selectedTrack === decoder.tracks[1]);
```

Selecting a track deselects the previously selected one.

## Decoding frames

Call {{domxref("ImageDecoder.decode", "decode()")}} with a `frameIndex` to decode one frame. It resolves with an object containing the decoded frame as a {{domxref("VideoFrame")}} in `image`, and a `complete` flag. Each frame also carries a `duration` in microseconds — how long the frame should be displayed — which is how you reproduce the animation's timing:

```js
const { image } = await decoder.decode({ frameIndex: 0 });
const canvas = document.querySelector("canvas");
const context = canvas.getContext("2d");
context.drawImage(image, 0, 0);

// Release the frame when you're done with it.
image.close();
```

To play the animation, decode the next frame ahead of display and schedule it with the current frame's duration, wrapping back to frame 0 at the end. This is the same pattern as the example on the {{domxref("ImageDecoder")}} page.

When you're finished with the decoder, call {{domxref("ImageDecoder.close", "close()")}} to release its resources. If you need to abandon pending decodes — for example because the user picked a different file — call {{domxref("ImageDecoder.reset", "reset()")}}.

## Complete example: list every frame of a chosen image

This example lets the user pick an image file, then lists its tracks and draws every frame of the selected track as a thumbnail. It works with any animated GIF, APNG, animated WebP, or animated AVIF the browser can decode, and it shows the track/frame structure directly — so you can verify what a file you created actually contains.

### HTML

```html
<label for="file-picker">Choose an animated image:</label>
<input id="file-picker" type="file" accept="image/*" />
<p id="track-info"></p>
<div id="frames"></div>
```

```css hidden
#frames {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

#frames canvas {
  border: 1px solid black;
}
```

### JavaScript

```js
const filePicker = document.querySelector("#file-picker");
const trackInfo = document.querySelector("#track-info");
const framesContainer = document.querySelector("#frames");

filePicker.addEventListener("change", async () => {
  const file = filePicker.files[0];
  if (!file) {
    return;
  }

  if (!(await ImageDecoder.isTypeSupported(file.type))) {
    trackInfo.textContent = `This browser can't decode ${file.type} images.`;
    return;
  }

  const decoder = new ImageDecoder({
    data: await file.arrayBuffer(),
    type: file.type,
  });
  try {
    await decoder.tracks.ready;
    await decoder.completed;

    const track = decoder.tracks.selectedTrack;
    trackInfo.textContent =
      `${file.name}: ${decoder.tracks.length} track(s), ` +
      `${track.frameCount} frame(s), ` +
      `animated: ${track.animated}, ` +
      `repetitions: ${track.repetitionCount}.`;

    framesContainer.replaceChildren();
    for (let i = 0; i < track.frameCount; i++) {
      const { image } = await decoder.decode({ frameIndex: i });
      const canvas = document.createElement("canvas");
      canvas.width = image.displayWidth;
      canvas.height = image.displayHeight;
      canvas.title = `Frame ${i} — ${image.duration / 1000} ms`;
      canvas.getContext("2d").drawImage(image, 0, 0);
      framesContainer.appendChild(canvas);
      image.close();
    }
  } catch (error) {
    trackInfo.textContent = `Could not decode ${file.name}: ${error.message}`;
  } finally {
    decoder.close();
  }
});
```

### Result

Pick an animated image file to see its tracks and frames.

{{EmbedLiveSample("Complete example: list every frame of a chosen image", "100%", "300")}}

## See also

- {{domxref("ImageDecoder")}}
- {{domxref("ImageTrackList")}}
- {{domxref("ImageTrack")}}
- [WebCodecs API](/en-US/docs/Web/API/WebCodecs_API)
- [Using the WebCodecs API](/en-US/docs/Web/API/WebCodecs_API/Using_the_WebCodecs_API)
