---
title: 'Graphics: Behind the frames of Frostfall'
date: 2026-11-30
draft: false
description: 'A frame-by-frame look at Frostfall engine rendering, from scene preparation and culling to lighting and tone mapping.'
---

> [Frostfall](https://github.com/marcusnessemadland/frostfall) is a custom engine written by me and released as open source. The code discussed in this post lives in the engine's [Graphics Plugin](https://github.com/marcusnessemadland/frostfall/tree/main/plugins/graphics).

![Showcase](/images/tonemapping.jpg) TODO: Replace with GIF

# 1. Scene setup

The editor serves as an asset authoring and debug tool only, it is an optional part of the engine. It allows for editing assets visually instead of in text and invokes plugins cli tools for compiling. Those authored values determine which objects are static, which meshes can cast shadows, and which lighting and visibility optimizations can be used. The example game also exposes runtime settings through [imgui](https://github.com/ocornut/imgui). More about the editor will come in a seperate blog about the game engine architecture.

<div class="editor-grid">
  <img src="/images/editor.png" alt="">
  <img src="/images/editor-vertex-budget.png" alt="">
  <img src="/images/editor-light.png" alt="">
  <img src="/images/editor-light-budget.png" alt="">
</div>

# 2. Preparation

Before rendering begins, the renderer prepares the runtime data needed. These steps keep the later visibility and rendering passes efficient.

## 2.1 Beginning the frame

I use [bgfx](https://github.com/bkaradzic/bgfx) for graphics API abstraction, [shaderc](https://github.com/google/shaderc) for shaders, and [sdl](https://github.com/libsdl-org/SDL) for the operating-system layer. These help keep Frostfall portable while leaving the rendering up to me.

## 2.2 Transforms and views

First, the renderer works out where objects and the active camera are in the world. Those transforms and camera values are reused throughout the frame.

## 2.3 LODs and batches

Meshes get a level of detail based on how large they appear on screen. Compatible meshes are grouped into batches so they can be drawn together, reducing the number of draw calls.

## 2.4 BVH and frustum culling

BVHs let the renderer skip whole groups of objects outside the camera's view. Static and moving objects are kept separately, so unchanged parts of the scene need less work. For larger scenes, visibility checks and draw preparation are shared across worker threads.

# 3. Rendering

Modern rendering pipelines become very complicated quickly. This section keeps the explanation focused on Frostfall's current frame:

![Final](/images/tonemapping.jpg)

## 3.1 Geometry (G-buffer generation)

The renderer first writes the scene into G-buffers. Meshes are instanced where possible, and LODs are selected from their projected screen size relative to the camera. 

| G-buffer 0 `RGB` 
| --- | --- |
| ![Base-color G-buffer capture](/images/gbuffer-basecolor.png) 

| G-buffer 1 `RGB` 
| --- | --- |
| ![Encoded normal-buffer capture](/images/gbuffer-normal.png) 

| G-buffer 2 `Depth` |
| --- | --- |
| ![Depth-buffer capture](/images/gbuffer-depth.png) 

| G-buffer 3 `RGB` 
| --- | --- |

Metallic, roughness and ambient occlusion share the last buffer's RGB channels.

| Metallic `R` | Roughness `G` | Ambient occlusion `B` |
| --- | --- | --- |
| ![Metallic-buffer capture](/images/gbuffer-metallic.png) | ![Roughness-buffer capture](/images/gbuffer-roughness.png) | ![Ambient-occlusion buffer capture](/images/gbuffer-occlusion.png) |

## 3.2 Shadow-map generation

After the G-buffer stage, the renderer generates the shadow data needed by the lighting passes. Frostfall uses one cascaded shadow atlas for the directional light and cached or dynamic shadow maps for local lights, similar to shadow techniques used in [RDR2](https://imgeself.github.io/posts/2020-06-19-graphics-study-rdr2/)

### Global shadows
Global light entities include the sky light and the directional light, but only the directional light produces a shadow map. The sky light is captured separately and does not cast a conventional shadow or contribute to the current direct-lighting pass.

Four cascades share one shadow atlas, keeping more detail close to the camera and less in the distance.

![Directional shadow atlas capture](/images/shadow-global.png)

### Local shadows

Local lights include point lights, spot lights, and rectangular lights. Rectangular lights do cast shadows in this renderer, but their shadow visibility is sampled from the rectangle's center and they use the point-style six-face shadow representation.

Point and rectangular lights use six shadow views, one in each direction. Spot lights only need one.

| +X | -X | +Y | -Y | +Z | -Z |
| --- | --- | --- | --- | --- | --- |
| ![Positive X sky cubemap face](/images/shadow-local-point-x+.jpg) | ![Negative X sky cubemap face](/images/shadow-local-point-x-.jpg) | ![Positive Y sky cubemap face](/images/shadow-local-point-y+.jpg) | ![Negative Y sky cubemap face](/images/shadow-local-point-y-.jpg) | ![Positive Z sky cubemap face](/images/shadow-local-point-z+.jpg) | ![Negative Z sky cubemap face](/images/shadow-local-point-z-.jpg) |

## 4. Lighting 

### 4.1 Global light

With the G-buffers ready, lighting can be added without drawing the geometry again. Emissive surfaces contribute their own light, while the directional light adds the diffuse and specular contributions shown below.

| Diffuse | Specular |
| --- | --- |
| ![Diffuse lighting capture](/images/light-global-diffuse.jpg) | ![Specular lighting capture](/images/light-global-specular.jpg) |


The sky is also captured into a cubemap. This feeds the GI probes, giving the scene diffuse sky lighting.

![Sky-light capture](/images/sky.png)

| +X | -X | +Y | -Y | +Z | -Z |
| --- | --- | --- | --- | --- | --- |
| ![Positive X sky cubemap face](/images/sky_capture_x+.png) | ![Negative X sky cubemap face](/images/sky_capture_x-.png) | ![Positive Y sky cubemap face](/images/sky_capture_y+.png) | ![Negative Y sky cubemap face](/images/sky_capture_y-.png) | ![Positive Z sky cubemap face](/images/sky_capture_z+.png) | ![Negative Z sky cubemap face](/images/sky_capture_z-.png) |

### 4.2 Local light

Point, spot and rectangular lights use the same G-buffers. Each light only shades the part of the screen it can affect. Rectangular lights are sampled across their surface to give them an area-light response.

| Diffuse | Specular |
| --- | --- |
| ![Diffuse lighting capture](/images/light-local-diffuse.jpg) | ![Specular lighting capture](/images/light-local-specular.jpg) |


## 5 Global Illumination

For diffuse GI, I use NVIDIA's [Ray-Traced Irradiance Fields](https://gdcvault.com/play/1026182/). I chose software ray tracing because I want Frostfall to run across platforms without depending on dedicated ray-tracing hardware. Moving to hardware ray tracing later could improve performance and quality.

### 5.1 Diffuse GI

The probes capture lighting around the scene, which is then used to light nearby surfaces.

<figure>
  <img src="/images/ddgi-probe-positions-validity.jpg" alt="DDGI atlas encoding probe positions and validity" width="98" height="97" loading="lazy">
  <figcaption>Probe positions and validity.</figcaption>
</figure>

The probe data is stored in octahedral atlases.

| Distance | Irradiance Bounce | Irradiance Sky |
| --- | --- | --- |
| ![Octahedral probe distance atlas](/images/ddgi-probe-distance.jpg) | ![Octahedral probe atlas of bounced irradiance](/images/ddgi-probe-irradiance-bounced.jpg) | ![Octahedral probe atlas of sky irradiance](/images/ddgi-probe-irradiance-sky.jpg) |

Below are the sky and indirect contributions, followed by the lighting put together.

<figure>
  <a href="/images/ddgi-diffuse-sky.jpg"><img src="/images/ddgi-diffuse-sky.jpg" alt="Courtyard lit by the DDGI diffuse sky contribution" width="1280" height="720" loading="lazy"></a>
  <figcaption>DDGI result: diffuse sky lighting.</figcaption>
</figure>

<figure>
  <a href="/images/ddgi-diffuse-indirect.jpg"><img src="/images/ddgi-diffuse-indirect.jpg" alt="Courtyard showing the DDGI diffuse indirect lighting contribution" width="1280" height="720" loading="lazy"></a>
  <figcaption>DDGI result: diffuse indirect lighting.</figcaption>
</figure>

<figure>
  <a href="/images/light-composition.jpg"><img src="/images/light-composition.jpg" alt="Courtyard after light composition" width="1280" height="720" loading="lazy"></a>
  <figcaption>Combined lighting.</figcaption>
</figure>

### 5.2 Glossy GI

Glossy GI is currently in development.

## 7. Finishing the frame

### 7.1 Drawing sky atmosphere

The sky is based on Sébastien Hillaire's [atmosphere rendering technique](https://doi.org/10.1111/cgf.14050). It uses small lookup textures to keep the atmosphere affordable to draw. Here it fills in the background behind the scene.

![Sky atmosphere capture](/images/sky-background.jpg)

### 7.2 Bloom

Bloom gives bright areas a soft glow. I downsample the image six times, then work back up through five passes to spread that light before tone mapping. The approach comes from [Call of Duty: Advanced Warfare's post-processing presentation](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/).

This part is working locally but isn't in the public repository yet.

<figure class="bloom-pipeline">
  <p class="bloom-label">Downsample: fine to coarse</p>
  <ol class="bloom-stages">
    <li><a href="/images/bloom-downsample-1.jpg"><img src="/images/bloom-downsample-1.jpg" alt="Bloom downsample stage 1" width="640" height="360" loading="lazy">1 <span>640 × 360</span></a></li>
    <li><a href="/images/bloom-downsample-2.jpg"><img src="/images/bloom-downsample-2.jpg" alt="Bloom downsample stage 2" width="320" height="180" loading="lazy">2 <span>320 × 180</span></a></li>
    <li><a href="/images/bloom-downsample-3.jpg"><img src="/images/bloom-downsample-3.jpg" alt="Bloom downsample stage 3" width="160" height="90" loading="lazy">3 <span>160 × 90</span></a></li>
    <li><a href="/images/bloom-downsample-4.jpg"><img src="/images/bloom-downsample-4.jpg" alt="Bloom downsample stage 4" width="80" height="45" loading="lazy">4 <span>80 × 45</span></a></li>
    <li><a href="/images/bloom-downsample-5.jpg"><img src="/images/bloom-downsample-5.jpg" alt="Bloom downsample stage 5" width="40" height="23" loading="lazy">5 <span>40 × 23</span></a></li>
    <li><a href="/images/bloom-downsample-6.jpg"><img src="/images/bloom-downsample-6.jpg" alt="Bloom downsample stage 6" width="20" height="12" loading="lazy">6 <span>20 × 12</span></a></li>
  </ol>
  <p class="bloom-label">Upsample: coarse to fine</p>
  <ol class="bloom-stages">
    <li><a href="/images/bloom-upsample-1.jpg"><img src="/images/bloom-upsample-1.jpg" alt="Bloom upsample stage 1" width="40" height="23" loading="lazy">1 <span>40 × 23</span></a></li>
    <li><a href="/images/bloom-upsample-2.jpg"><img src="/images/bloom-upsample-2.jpg" alt="Bloom upsample stage 2" width="80" height="45" loading="lazy">2 <span>80 × 45</span></a></li>
    <li><a href="/images/bloom-upsample-3.jpg"><img src="/images/bloom-upsample-3.jpg" alt="Bloom upsample stage 3" width="160" height="90" loading="lazy">3 <span>160 × 90</span></a></li>
    <li><a href="/images/bloom-upsample-4.jpg"><img src="/images/bloom-upsample-4.jpg" alt="Bloom upsample stage 4" width="320" height="180" loading="lazy">4 <span>320 × 180</span></a></li>
    <li><a href="/images/bloom-upsample-5.jpg"><img src="/images/bloom-upsample-5.jpg" alt="Bloom upsample stage 5, the reconstructed bloom before tone mapping" width="640" height="360" loading="lazy">5 <span>640 × 360</span></a></li>
  </ol>
  <figcaption>Bloom stages in pass order, with each target's resolution. Click to view at native size.</figcaption>
</figure>

### 7.3 Tone mapping

Finally, exposure and John Hable's [Uncharted 2 tone-mapping curve](https://filmicworlds.com/blog/filmic-tonemapping-operators/) bring the HDR lighting into a range the display can show. A little optional dithering helps reduce banding.

![Tone-mapped final frame](/images/tonemapping.jpg)

### 7.4 Presenting the frame

Finally, Frostfall submits the frame and synchronizes with the rendering thread.

###

Thank you for reading :)
