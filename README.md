# 3D model video highlights

Turn Tinkercad designs into highlight videos in the browser. Plain shapes fly in one at a time and stretch to fit, fade into the solid model, then print from the bottom layer to the top. Nothing to install, and models are never uploaded: they are read on your own computer.

**Live site:** https://evandevon.github.io/3d-model-video-highlights/

## Exporting from Tinkercad

1. Open the finished design and export it as **STL**, still grouped.
2. Duplicate the design, ungroup everything, and export the duplicate as **OBJ**. Don't move or resize anything.
3. Give both files the same name, such as `Mia-castle.stl` and `Mia-castle.zip`. "Copy of" at the start is ignored.

## Making the videos

1. Drop in all the OBJ zips and STLs together. They pair up by name, and each STL is lined up with its OBJ.
2. Set the view by dragging, or start from a preset such as Front or Corner. **Auto zoom to fit** pulls the camera back once, slowly, during the build, then holds the whole model in shot. The **Auto zoom** slider sets how much it moves. Untick it to zoom with the slider and move with shift-drag.
3. Choose the timing, colours, frame shape and title. **Shuffle** changes the random build.
   The background can be a colour or your own image, with a **Camera blur** slider for an out-of-focus look.
4. Save one video, or **Save all** for an MP4 of each design. Chrome and Edge ask for one folder to save them in.

With **Rotate during video** and **Carry on from video to video** ticked, each video starts at the angle where the last one ended. Join the numbered files in order with hard cuts.

An OBJ on its own also works, but cut-out holes will be missing. An STL on its own skips the build.

## The build

With **Start as basic shapes, then stretch** ticked, every shape arrives as its plain version (cube, ball, cylinder, pyramid and so on), all the same size. It stretches along its length, width and height, turns into place, and then the next shape comes in. **Each shape** sets the pace, and **Longest build** speeds up designs with lots of shapes. Untick it for overlapping, full-size arrivals.

The plain shapes are worked out from the finished ones, so shapes still grouped in the OBJ arrive as one squashed or stretched piece.

## Showing it live

To leave it running, for example while parents arrive:

1. Tick **Play on to the next design** and **Loop**.
2. Press **Fill the window**. The controls hide after a few seconds and come back when the mouse moves. **Full screen** hides the browser too.
3. Press Esc or **Exit** to go back.

Designs fade from one to the next, and the page asks the computer to stay awake while it plays.

## Certificates

**Make certificates** draws an A4 landscape certificate for every design and saves them as one PDF, ready to print. Each has the child's name, their model in its own colours, three build steps, the number of shapes and the size.

1. Name files `Child design`, such as `Mia castle.zip`. The first word becomes the child's name and the rest is what they made. Fix any in the table.
2. Fill in the workshop, teacher and date, and add a logo if you like. All but the names and date are remembered on that computer.
3. Press **Save all certificates**, open the PDF and print it.

To add a QR code, put a web address in **QR code link** and choose the words under it. The same code goes on every certificate, so use a page you can keep updating, and test it with a phone before printing. Leave the link empty for no code.

Flat designs such as nametags are pictured from the front and above so the name can be read. To choose another angle, change the view before saving.

## Good to know

- Use an up-to-date Chrome or Edge on a computer to save videos.
- The print is a preview made for video. Its layers are thicker than a real print's and it doesn't show supports.
- Name files with first names or nicknames only: the file name becomes the title on the video.

The page opens with five example designs, which your own files replace. `examples/` has the same five as OBJ zips and STLs, for trying a class-sized drop.

## How it works

`index.html` is the whole tool, with no build step, and `samples.js` holds the example designs. It uses [three.js](https://threejs.org/), [JSZip](https://stuk.github.io/jszip/), [Clipper](https://www.npmjs.com/package/clipper-lib) [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) and [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) from CDNs, and the browser's own video encoder (WebCodecs). See also [obj-exploder](https://github.com/evandevon/obj-exploder).
