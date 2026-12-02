---
title: 'Graphics: Behind the frames of Frostfall'
date: 2026-11-30
draft: false
description: 'A frame-by-frame look at Frostfall engine rendering, from scene preparation and culling to lighting and tone mapping.'
---

> Frostfall is a custom engine written by me and released as open source: https://github.com/marcusnessemadland/frostfall. The code discussed in this post lives in the engine's graphics plugin.

# 1. Scene setup

The editor constructs and previews the scene, then supplies the entities, lights, meshes, and configuration values used by the renderer. Those authored values determine which objects are static, which meshes can cast shadows, and which lighting and visibility optimizations can be used. The example application also exposes runtime graphics settings through [Dear ImGui](https://github.com/ocornut/imgui).

| Scene overview | Vertex budget | Light view | Light budget |
| --- | --- | --- | --- |
| ![Frostfall editor scene overview](/images/editor.png) | ![Frostfall vertex-budget editor view](/images/editor-vertex-budget.png) | ![Frostfall editor light view](/images/editor-light.png) | ![Frostfall light-budget editor view](/images/editor-light-budget.png) |

# 2. Preparation

Before rendering begins, the renderer prepares the data needed at runtime. These steps keep the later visibility and rendering passes efficient.

## 2.1 Beginning the frame

Frostfall begins the frame by updating the graphics backend. Graphics APIs differ across platforms, and each API has its own resource model and shader-language details. Frostfall uses [bgfx](https://github.com/bkaradzic/bgfx) as its graphics API abstraction, Google's [shaderc](https://github.com/google/shaderc) for shader compilation, and [SDL](https://github.com/libsdl-org/SDL) for operating-system and window-system access. These low-level abstractions keep the engine portable while preserving control over the rendering work.

## 2.2 Transforms and views

At the start of each frame, the transform cache advances to a new frame number. This makes previously calculated world transforms invalid for the new frame while still allowing the same entity hierarchy to be resolved only once when it is needed. The renderer then finds the active camera, resolves its world transform through its parents, and builds the view matrix, projection matrix, inverse view-projection matrix, and six frustum planes. These camera values are shared by the later culling and rendering passes.

## 2.3 LODs and batches

The mesh renderer collects the visible mesh components and turns them into render items. For each item it stores the resolved model matrix, world-space bounds, mesh and material references, winding state, and the current LOD. When the mesh set or shadow configuration changes, it rebuilds the cached batches by grouping compatible sections, materials, render states, shadow variants, and mirrored winding variants. Static bounds can be kept between frames, while dynamic bounds are updated from the current transforms. The model matrices are also uploaded to a floating-point transform texture so that compatible instances can be drawn together.

## 2.4 BVH and frustum culling

The renderer keeps separate BVHs for static and dynamic mesh instances. A changed scene is rebuilt, while unchanged topology is usually refit from updated bounds; if refitting makes the tree too inefficient, it is rebuilt. The camera frustum first removes whole BVH branches, then the renderer performs finer per-mesh and per-section tests. Visible meshes choose an LOD from their projected screen size, with hysteresis to avoid rapidly switching between levels. Large scenes split visibility and draw-list preparation across up to three graphics worker threads, and the resulting draws are grouped into cached batches before submission. If mesh assets or scene instances changed, the ray-tracing scene buffer is repacked or incrementally updated with BVH data, inverse transforms, and instance descriptors.

# 3. Rendering

Modern rendering pipelines become complicated quickly. This section keeps the explanation focused on Frostfall's current frame path. The image below is a representative RenderDoc capture from the courtyard scene:

![Final rendered courtyard frame](/images/final.png)

## 3.1 Geometry (G-buffer generation)

The renderer first writes the scene into G-buffers. Meshes are instanced where possible, and LODs are selected from their projected screen size relative to the camera. In framebuffer attachment order, depth sits between the normal and material attachments, so the names below describe the data more clearly than numeric labels alone.

| G-buffer 0 `RGB` | G-buffer 0 `A` |
| --- | --- |
| ![Base-color G-buffer capture](/images/albedo.png) | Constant `1.0` |

- `RGBA8_SRGB` - Base color is stored in the RGB channels. The alpha channel is currently set to `1.0`.

| G-buffer 1 `RGB` | G-buffer 1 `A` |
| --- | --- |
| ![Encoded normal-buffer capture](/images/normal.png) | Constant `1.0` |

- `RGBA8_UNORM` - The RGB channels contain the encoded world-space normal. The alpha channel is currently set to `1.0`.

| G-buffer 2 `Depth` |
| --- |
| ![Depth-buffer capture](/images/depth.png) |

- `D32F` or `D24` - The depth attachment uses `D32F` when supported by the graphics device and falls back to `D24` otherwise.

| G-buffer 3 `RGB` | G-buffer 3 `A` |
| --- | --- |
| ![Material-buffer capture](/images/roughness.png) | Constant `0.0` |

- `RGBA8_UNORM` - Metallic is stored in R, roughness in G, and ambient occlusion in B. The alpha channel is currently set to `0.0`.

| G-buffer 4 `RGB` | G-buffer 4 `A` |
| --- | --- |
| ![Missing emissive-buffer export placeholder](/images/missing-image.jpg) | Constant `0.0` |

The bright placeholder marks the one capture still missing from this set: export the emissive buffer to replace it. The material buffer's channels are unpacked below from the same target:

| Metallic `R` | Roughness `G` | Ambient occlusion `B` |
| --- | --- | --- |
| ![Metallic-buffer capture](/images/metallic.png) | ![Roughness-buffer capture](/images/roughness.png) | ![Ambient-occlusion buffer capture](/images/ao.png) |

- `RGBA16F` - Emissive color is stored in the RGB channels. The alpha channel is currently set to `0.0`.

## 3.2 Shadow-map generation

After the G-buffer stage, the renderer generates the shadow data needed by the lighting passes. Frostfall uses one cascaded shadow atlas for the directional light and cached or dynamic shadow maps for local lights. The shadow work is submitted before the lighting passes sample these textures.

This is a useful place to compare Frostfall with [the RDR2 frame study](https://imgeself.github.io/posts/2020-06-19-graphics-study-rdr2/), which also describes four-cascade directional shadows and local-light shadow arrays. The similarity is at the level of common real-time rendering techniques; the implementation and resource formats here are Frostfall-specific.

### Directional light
Global light entities include the sky light and the directional light, but only the directional light produces a shadow map. The sky light is captured separately and does not cast a conventional shadow or contribute to the current direct-lighting pass.

The directional shadow system uses four cascades. The cascade split distances are calculated from the camera near and far planes using a configurable blend between linear and logarithmic spacing. The split ranges can overlap slightly so that shadows transition smoothly between cascades.

For each cascade, the renderer builds a stable light-space projection from the camera frustum. The projected center is snapped to shadow texels to reduce shimmering as the camera moves. Receiver bounds from the visible scene are combined with the scene caster bounds so the cascade contains the objects that can contribute shadows without wasting depth range on unrelated geometry.

![Directional shadow atlas capture](/images/directional-shadowmap.png)

- Directional shadow atlas: `D32F`

All four cascades are rendered into one atlas. With the default `1024` resolution, the atlas is `4096x1024`, with one `1024x1024` tile per cascade. The mesh BVHs and cascade frusta are used to cull shadow casters, and the depth pass supports both regular and alpha-masked materials. Static and dynamic meshes can both contribute to the directional shadow map.

### Local lights

Local lights include point lights, spot lights, and rectangular lights. Rectangular lights do cast shadows in this renderer, but their shadow visibility is sampled from the rectangle's center and they use the point-style six-face shadow representation.

Local shadows are rendered into a shared `D16` depth atlas and then copied into shader-readable shadow arrays. Point and rectangular lights use six views—one for each cubemap face—while spot lights use one perspective view. The atlas is arranged into a grid whose number of tiles is calculated from the configured point/rect and spot-light capacities. The combined point/rect capacity and spot capacity are limited to thirty local shadow entries.

The copied results are stored in four resources: a point-light cubemap array, a spot-light 2D texture array, and matching arrays for cached static shadows. These resources use `R32F` values, while the temporary rasterization atlas uses `D16`. The shadow resolution is configurable, clamped to the device limits, and defaults to `512` in the local-shadow settings.

Static shadow casters are cached per light. A cached entry is invalidated when the light moves or changes type, when the local-shadow settings change, or when a changed mesh overlaps the light's range. Only invalidated static casters are rendered again. This avoids redrawing unchanged geometry into every local shadow map.

Dynamic casters are rendered every frame when a visible shadow-casting light needs them. If a light has a valid static cache, only dynamic casters are gathered; otherwise the pass gathers all relevant casters. The same BVH and frustum-culling path used for the main geometry pass is reused for each point-light face or spot-light projection.

After rasterization, a compute pass copies each atlas tile into the appropriate point or spot shadow-array slice. The local-light shader then samples both the current dynamic arrays and the cached static arrays, combining them according to the light's shadow state.

The local-shadow atlas is not included in the exported captures. Unlike a spotlight, a point or rectangular light covers all directions through its six cubemap faces. The atlas itself is only an intermediate depth target; the lighting pass samples the copied array textures.

## 4. Lighting 

### 4.1 Directional and emissive lighting

The lighting pass reads the G-buffer and reconstructs the scene one pixel at a time. The normal, base color, material parameters, emissive color, and depth textures are bound to a fullscreen triangle. Depth is converted back into a world-space position using the inverse view-projection matrix, so the lighting pass does not need to redraw the scene geometry.

The first fullscreen draw adds the emissive term to the HDR scene color. Emissive material is independent of the scene lights: it represents light emitted by a surface, rather than light reflected from a light source.

The direct-lighting pass currently evaluates the directional and local lights; the sky light is not added here. A valid sky-light capture can, however, feed the diffuse-GI trace as an environment source. The capture still does not illuminate the scene as a separate direct-light pass.

The renderer then evaluates each visible directional light with additive blending. Frostfall uses a compact metallic-roughness [PBR](https://learnopengl.com/PBR/Theory) model. PBR describes material response through parameters such as base color, metallic, and roughness instead of storing a finished lighting result in the material.

The [BRDF](https://pbr-book.org/4ed/Reflection_Models/Specular_Reflection_and_Transmission) describes how incoming light is reflected toward the camera. Frostfall combines Lambert diffuse for non-metals with a microfacet specular term: roughness broadens the highlight, while metallic shifts the response from dielectric toward colored metal. The shader uses GGX-style distribution, geometry, and Schlick-style Fresnel terms, following the techniques discussed in the [Disney BRDF notes](https://disney-animation.s3.amazonaws.com/library/s2012_pbs_disney_brdf_notes_v2.pdf) and [Epic's PBR notes](https://blog.selfshadow.com/publications/s2013-shading-course/karis/s2013_pbs_epic_notes_v2.pdf).

Directional shadow visibility is evaluated from the reconstructed position and normal. The shadow atlas, cascade splits, bias values, and filtering settings are supplied to the shader, so a shadowed pixel receives less of the directional light while emissive light remains unaffected.

![Direct diffuse lighting capture](/images/light-diffuse.png)

![Lighting composition capture](/images/combine-light.png)

### 4.2 Local lighting

Local lights are collected from point, spot, and rectangular light entities before the rendering passes begin. Each light is rejected if it is invalid or outside the camera frustum. During lighting, its world-space range is projected to a screen-space rectangle and used as a scissor region. This keeps the fullscreen triangle from running over pixels that cannot be affected by the light.

The local-light shader reconstructs the same position, normal, base color, metallic, and roughness data from the G-buffer. Its distance attenuation is inverse-square-style where applicable, with an additional range fade. Spot lights add a smooth cone falloff between their inner and outer angles, while rectangular lights integrate sixteen stratified samples across the emitting rectangle for an area-light response instead of treating the source as a point light.

Local lighting is accumulated with additive blending. The shader also performs filtered shadow comparisons against the dynamic and cached shadow arrays. The shadow lookup uses the light type to choose either a spot-light 2D-array slice or a point/rectangular-light cubemap-array slice, then applies the configured depth and normal bias.

| Diffuse | Specular |
| --- | --- |
| ![Diffuse lighting capture](/images/light-diffuse.png) | ![Specular lighting capture](/images/light-specular.png) |

## 5. Sky and atmosphere

### 5.1 Capture environment map

Visible sky-light entities can capture the current sky into an HDR cubemap using a compute shader. The shader launches work for all six cubemap faces and evaluates the atmosphere in each face direction, storing the result in an `RGBA16F` texture cube. Static sky lights capture once; dynamic sky lights capture again each frame, and changing the requested resolution recreates the cubemap.

The capture is deliberately limited at the moment: it contains the atmospheric sky, not a full scene render with geometry and local lights. Sky-light color and intensity are passed to the diffuse-GI system when a valid capture is available. The environment cubemap is still not a direct contribution to the ordinary lighting pass: diffuse GI samples it while tracing probe rays.

![Sky-light capture](/images/sky.png)

The RenderDoc export also includes the six cubemap faces used by the capture:

| +X | -X | +Y | -Y | +Z | -Z |
| --- | --- | --- | --- | --- | --- |
| ![Positive X sky cubemap face](/images/sky_capture_x+.png) | ![Negative X sky cubemap face](/images/sky_capture_x-.png) | ![Positive Y sky cubemap face](/images/sky_capture_y+.png) | ![Negative Y sky cubemap face](/images/sky_capture_y-.png) | ![Positive Z sky cubemap face](/images/sky_capture_z+.png) | ![Negative Z sky cubemap face](/images/sky_capture_z-.png) |

### 5.2 Drawing sky atmosphere

Frostfall's atmosphere implementation is adapted from Sébastien Hillaire's [A Scalable and Production Ready Sky and Atmosphere Rendering Technique](https://doi.org/10.1111/cgf.14050). The approach precomputes small lookup textures rather than tracing a long atmospheric ray for every final pixel.

When the atmosphere parameters change, compute passes rebuild the transmittance and multiple-scattering lookup tables. Transmittance describes how much light survives a path through the atmosphere; multiple scattering approximates light that has scattered more than once. The sky-view lookup is recomputed every frame because the camera position and sun direction can change.

The final atmosphere pass draws a fullscreen triangle into the HDR lighting target. It reconstructs a view direction from the inverse view-projection matrix and evaluates the atmosphere from the sky-view data. It uses an equal-depth test, so the background is written behind the geometry already placed in the G-buffer without overwriting the scene depth.

![Sky atmosphere capture](/images/draw-sky.png)

## 6 Global Illumination

Frostfall's current global-illumination implementation is a diffuse form of [NVIDIA DDGI](https://gdcvault.com/play/1026182/). It uses a cascaded probe volume and compute passes, while the ray queries themselves use Frostfall's software BVH path. The implementation is designed to scale through authored probe counts, cascade count, probe spacing, ray count, and maximum ray distance. Hardware ray tracing is not used by this implementation.

### Diffuse GI

Diffuse GI is controlled by the `diffuseGi` graphics setting. When it is enabled and the software ray-scene resource is ready, Frostfall updates a cascaded 3D probe lattice around the camera. The number of cascades is clamped to one through four. Each cascade has its own origin and spacing; the next cascade expands by a configurable scale, so the probe volume covers more distance without putting every probe at the same resolution.

Each probe traces a configurable number of rays, rounded to groups of 64. The compute trace pass reads the packed software ray-scene buffer, which contains scene BVHs, mesh geometry, transforms, and material data. It evaluates direct lighting from visible directional and local lights, and it can also sample the diffuse environment from a captured sky light. The resulting ray radiance and hit distance are written to a ray-data texture.

The remaining compute passes relocate probes away from invalid geometry, then blend the ray results into double-buffered irradiance and distance-moment atlases. Irradiance is stored in octahedral tiles with borders; distance moments provide the visibility estimate used when sampling a probe. History is blended in probe space, while all probes still trace rays each frame, so this is not temporal anti-aliasing.

During the lighting stage, a fullscreen diffuse-GI pass reconstructs the world position, normal, albedo, metallic value, and ambient-occlusion value from the G-buffer. It interpolates the cascaded probe data with normal and view bias, visibility weighting, and cascade blending, then adds the resulting indirect diffuse term to the HDR lighting target. The `giIndirectOnly` setting can restrict the pass to indirect lighting for inspection.

![Diffuse GI result](/images/gi-result-1.png)

The probe data is stored in octahedral atlases. These captures show the probe representation and the indirect result at different points in the GI pipeline:

| Probe atlas | Probe visualization | Indirect result |
| --- | --- | --- |
| ![Octahedral probe atlas](/images/octahedral-probes-1.png) | ![Octahedral probe visualization](/images/octahedral-probes-2.png) | ![Second diffuse GI result](/images/gi-result-2.png) |

### Glossy GI

Glossy GI is currently in development.

## 7. Finishing the frame

### 7.1 Bloom

Frostfall's local graphics code now includes an HDR bloom pass, although this work is not yet pushed to the public repository. Bloom runs after lighting and sky composition, before tone mapping. It is enabled through `BloomSettings` and is skipped for disabled bloom, non-positive intensity, or debug views other than the normal lit view.

The implementation builds a six-level downsample pyramid. Each level is an `RGBA16F` render target at roughly half the previous level's width and height, down to a maximum of `1/64` resolution. The first reduction uses a Karis-style luminance-weighted average to reduce isolated bright fireflies while preserving the overall radiance of the image. This is not a separate hard threshold extraction pass: the weighting happens while the HDR scene is reduced.

The pyramid is then reconstructed from coarse to fine with five upsample passes. Each pass applies a small nine-tap filter and alpha blending; the alpha channel carries the configurable scatter amount. The finest bloom level is sampled by the tone-mapping shader, which mixes it with the scene according to the clamped bloom intensity before applying the Uncharted 2 curve. Bloom therefore remains in HDR space and is combined before tone mapping, rather than being added as a display-space overlay. The approach is adapted from [bgfx's bloom example](https://github.com/bkaradzic/bgfx/tree/master/examples/38-bloom) and the [Call of Duty: Advanced Warfare post-processing presentation](https://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare/).

![Bloom pyramid, coarse level](/images/blur-0.png)

| Intermediate bloom level | Reconstructed bloom |
| --- | --- |
| ![Intermediate bloom blur](/images/blur-3.png) | ![Bloom recombined with the scene](/images/blur-back-bloom-1.png) |

### 7.2 Tone mapping

The scene has been accumulated in an HDR `RGBA16F` target, so it cannot be copied directly to a normal display. Tone mapping compresses the wide range of scene luminance into the displayable range while trying to preserve useful contrast in shadows, mid-tones, and highlights.

Frostfall currently uses John Hable's [Uncharted 2 filmic tone-mapping operator](https://filmicworlds.com/blog/filmic-tonemapping-operators/). The curve has a toe for dark values, a mostly linear mid-range, and a shoulder that rolls bright values toward white instead of hard-clipping them. The shader applies the camera exposure first, evaluates the curve in linear space, and normalizes it against a white point of `11.2`.

After tone mapping, Frostfall optionally adds a small display-space dither to reduce visible banding in low-precision output. The result is clamped and passed through the project's accurate transfer functions before the sRGB swap-chain encoding.

![Tone-mapped final frame](/images/tonemapping.png)

### 7.3 Presenting the frame

Finally, Frostfall submits the frame and synchronizes with the rendering thread.

The frame is not presented by each individual draw call. The systems first record view state, resource bindings, dispatches, and draw submissions through bgfx. At the end of the ECS frame, `bgfx::frame()` submits the encoded work and synchronizes the API thread with bgfx's rendering thread. This separation lets the engine describe the frame from the engine's main thread while bgfx handles backend-specific command processing. The [bgfx internals documentation](https://github.com/bkaradzic/bgfx/blob/master/docs/internals.rst) describes the submit-buffer and render-buffer model behind this handoff.
