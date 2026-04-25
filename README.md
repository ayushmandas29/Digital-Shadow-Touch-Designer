# 🌌 Masterclass: The "Digital Shadow" Project (AMD / MediaPipe Edition)

Welcome! As a Technical Creative Technologist, I'm thrilled to guide you through building a real-time "Digital Shadow" in TouchDesigner. Since you are working with an **AMD Radeon Integrated Graphics Card**, we will pivot away from the NVIDIA RTX Face Track and instead harness the power of **MediaPipe**. MediaPipe is incredibly optimized for CPU and integrated GPU execution, making it the perfect engine for your setup.

Let's transform your webcam feed into a glowing, ethereal 3D particle system.

---

## Phase 1: Environment Setup

> [!IMPORTANT]
> The built-in Face Track CHOP in TouchDesigner relies on the NVIDIA AR SDK, which requires an RTX graphics card. For your AMD setup, we will use a community-standard **MediaPipe** plugin.

### 1. Install TouchDesigner
1. Download and install the latest version of [TouchDesigner](https://derivative.ca/download).
2. Create a new project and delete the default network (highlight all nodes and press `Del`).

### 2. Procure the MediaPipe Component
1. Download a TouchDesigner MediaPipe Face Mesh component. The most reliable and widely used version is by Torin Blankensmith and Dom Scott (search for "MediaPipe TouchDesigner Torin Blankensmith" on GitHub or the Derivative forums).
2. Extract the downloaded folder.
3. Drag and drop the `.tox` file (usually named `MediaPipe` or `FaceMesh.tox`) directly into your empty TouchDesigner network.

### 3. Initialize the Engine
1. Connect your webcam by adding a **Video Device In TOP**.
2. Connect the output of the **Video Device In TOP** to the input of your **MediaPipe `.tox`** component.
3. On the MediaPipe component's parameter window, ensure "Face Mesh" is enabled and hit the "Start/Initialize" pulse button.

---

## Phase 2: The Tracking Logic

MediaPipe outputs the 468 facial landmarks as a dense stream of data. We need to wrangle this data into a format suitable for 3D generation.

### 1. Extracting the Data
1. Add a **Select CHOP** and connect it to the output of the MediaPipe component.
2. In the `Channel Names` parameter, type `tx ty tz`. These represent the X, Y, and Z coordinates of your facial landmarks.
3. MediaPipe usually outputs these values sequentially. If the data is combined in a single channel, you may need a **Shuffle CHOP** to split them into three distinct channels (`tx`, `ty`, `tz`), where each channel contains 468 samples (one for each landmark).

### 2. Isolating Facial Features (Optional)
If you only want the eyes or mouth to emit particles:
1. Use a **Trim CHOP** or **Delete CHOP** to slice the channel data based on point indices (e.g., indices 33-133 typically correspond to the eyes in MediaPipe's topology).
2. For the full "Digital Shadow" effect, keeping all 468 points often yields the most striking result.

> [!TIP]
> Add a **Filter CHOP** between your Select CHOP and the next steps. Set the filter type to `De-Spike` or `One-Pole Lowpass` with a very small effect length (e.g., 0.05). This smooths out tracking jitter naturally.

---

## Phase 3: Visual Synthesis

We will use **Geometry Instancing** instead of Particles GPU. Instancing is highly performant and runs beautifully on integrated AMD graphics.

### 1. The Base Geometry
1. Add a **Circle SOP**. Set its radius to something very small, like `0.01`.
2. Connect it to a **Geometry COMP** (`comp` -> `Geometry`).

### 2. Instancing the Cloud
1. Click your **Geometry COMP**. Go to the **Instance** tab in the parameter window.
2. Turn `Instancing` **On**.
3. Drag your CHOP containing the `tx, ty, tz` channels onto the `Translate OP` parameter.
4. Set `Translate X` to `tx`, `Translate Y` to `ty`, and `Translate Z` to `tz`.
*You should now see a 3D point cloud of your face in the geometry viewer!*

### 3. The "Glowing Dust" Aesthetic
1. Add a **Point Sprite MAT**.
2. Drag and drop the **Point Sprite MAT** onto your **Geometry COMP** and select `Material`.
3. In the Point Sprite MAT parameters, go to the **Color** tab and change the RGB values to an ethereal color (e.g., cyan, neon purple, or deep orange). Set alpha to `0.5` for a translucent look.
4. Change `Blending` to **Add** (this ensures the points glow intensely when they overlap).

### 4. Rendering
1. Add a **Camera COMP** and a **Light COMP**.
2. Add a **Render TOP**. Set its resolution to `1920x1080`.
3. Wire the Camera, Light, and Geo into the Render TOP implicitly (just having them in the network is enough for TouchDesigner to render them). Adjust the Camera's Z-translation to frame your face cloud perfectly.

---

## Phase 4: Hero Polish

This is where the magic happens. We elevate the raw point cloud into a cinematic, fluid entity.

### 1. The Feedback Loop (Ethereal Trails)
1. Add a **Feedback TOP** and wire the **Render TOP** into it.
2. Wire the **Feedback TOP** into a **Blur TOP** (set Pre-Shrink to 2, Filter Size to 5).
3. Wire the **Blur TOP** into a **Level TOP** (reduce `Opacity` to `0.9` to let trails fade over time).
4. Wire the **Level TOP** into a **Transform TOP** (scale to `1.01` to make trails expand slightly outward).
5. Wire the **Transform TOP** and your original **Render TOP** into a **Composite TOP** (set operation to `Add`).
6. **Crucial:** Drag the **Composite TOP** onto the **Feedback TOP** to complete the loop!

### 2. Organic Movement (Noise)
To make the shadow feel "alive", we’ll displace the points:
1. Add a **Noise CHOP**. Set its length to match your number of landmarks (468) and check `Time Slice` to off. Make sure the channels are named `nx ny nz`.
2. Animate the noise by typing `absTime.seconds * 0.5` into the `Translate Z` parameter of the Noise CHOP.
3. Add a **Math CHOP** to scale the noise down (multiply by `0.05`).
4. Add a **Math CHOP** after your facial data CHOP and add the noise channels to your tracking data before it hits the Geometry COMP. Now the particles will gently drift and swarm around your actual facial position!

### 3. Post-Processing Bloom
1. Add a **Luma Blur TOP** after your Feedback composite.
2. Wire your composite into both inputs.
3. Tweak the white point and black point so that only the brightest intersecting points blur, creating an optical bloom effect. Add an **RGB Key TOP** or **Lookup TOP** with a custom color ramp to map the grayscale intensities to fiery or spectral colors.

---

## 🛑 Common Pitfalls & Troubleshooting

> [!WARNING]
> Running real-time computer vision on integrated graphics requires optimization. Keep an eye on these bottlenecks:

1. **FPS Lag (The Framerate Killer)**
   - *Cause:* MediaPipe processing an overly high-resolution webcam feed.
   - *Fix:* Insert a **Resolution TOP** directly after your Video Device In TOP. Downscale your webcam feed to `640x480` or `1280x720` *before* it hits MediaPipe. The tracking AI doesn't need 4K; it needs speed.
2. **Tracking Jitter / Shaking Particles**
   - *Cause:* The webcam sensor has noise in low light, causing the AI to guess landmarks differently frame-by-frame.
   - *Fix:* As mentioned in Phase 2, the **Filter CHOP** is your best friend. Alternatively, add a **Lag CHOP** to the tracking data to give the movement a deliberate, underwater drag. Provide good, even lighting on your actual face.
3. **Washed Out Glow**
   - *Cause:* Too many particles stacking with `Add` blending causes pure white clusters with no color.
   - *Fix:* In your Point Sprite MAT, lower the base alpha to `0.1` or `0.05`. This forces the points to stack much more densely before hitting pure white, preserving your chosen hue.

By following this architecture, you bypass the need for an RTX card, utilizing the elegant efficiency of MediaPipe paired with lightweight Geometry Instancing to create a stunning, fluid piece of interactive art.
