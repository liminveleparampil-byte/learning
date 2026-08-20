# Camera Physics: Lenses, Sensor Optics & The Exposure Triangle

How does light traveling through glass get focused onto a silicon chip and converted into a digital JPEG image?

---

## 1. Why Do Cameras Use Glass Lenses Instead of Pinholes?

A pinhole camera projects an image, but the pinhole is so tiny that it lets in almost **zero light photons**, requiring seconds of exposure to capture a dark image.

A **Glass Lens** collects **trillions of light photons** across a large area and bends (**refracts**) them so they all converge sharply onto a single focal point on the image sensor.

```
Incoming Parallel Light Rays ---> [ Curved Glass Lens ] ---> Converge to Focal Point on Sensor
```

### Focal Length (mm)
- **Short Focal Length (e.g. 16mm)**: Wide-angle field of view (captures wide landscapes).
- **Long Focal Length (e.g. 200mm)**: Narrow, zoomed-in telephoto view (captures distant wildlife).

---

## 2. The Exposure Triangle (Controlling Image Brightness)

To capture a perfectly lit photograph, a camera balances three controls known as the **Exposure Triangle**:

```
                       [ Aperture (Lens Iris) ]
                                  / \
                                 /   \
                                /     \
       [ Shutter Speed (Time) ] ------- [ ISO (Sensor Gain) ]
```

### 1. Aperture (Lens Opening - $f$-stop)
- **What it is**: The mechanical iris inside the lens that expands or shrinks to let in more or less light.
- **Measured in**: $f$-numbers (e.g., $f/1.4, f/2.8, f/8, f/16$).
  - **Large Opening ($f/1.4$)**: Lets in lots of light; creates a blurry background (**shallow Depth of Field**).
  - **Small Opening ($f/16$)**: Lets in less light; keeps everything from front to back sharp.

### 2. Shutter Speed (Exposure Time)
- **What it is**: How long the sensor is exposed to incoming light.
- **Fast Speed ($1/2000\text{ sec}$)**: Freezes fast-moving action (sports, flying birds).
- **Slow Speed ($1/2\text{ sec}$)**: Lets in lots of light in dark scenes, but creates motion blur if objects move.

### 3. ISO (Digital Sensor Gain)
- **What it is**: The electronic amplification gain applied to the silicon sensor's signals.
- **Low ISO (ISO 100)**: Cleanest image quality in bright sunlight.
- **High ISO (ISO 6400)**: Amplifies weak signals in dark night scenes, but introduces digital noise/grain.

---

## 3. How Digital Sensors Capture Color (The Bayer Filter)

Silicon image sensors are **completely colorblind**! Silicon pixels only measure the *number of photons* hitting them (brightness/intensity), producing a black-and-white image.

To capture color images, engineers place a tiny color filter grid over the sensor called the **Bayer Filter Pattern**:

```
[ G ] [ R ] [ G ] [ R ]
[ B ] [ G ] [ B ] [ G ]
[ G ] [ R ] [ G ] [ R ]
[ B ] [ G ] [ B ] [ G ]
```

- **50% Green Filters**: Human eyes are most sensitive to green light, so half the pixels filter for green.
- **25% Red Filters**: One-quarter of pixels filter for red light.
- **25% Blue Filters**: One-quarter of pixels filter for blue light.

### Demosaicing (ISP Reconstruction)
The camera's **Image Signal Processor (ISP)** chip reads the raw mosaic pattern and mathematically interpolates neighboring Red, Green, and Blue pixel values to construct a full 24-bit RGB color photo!
