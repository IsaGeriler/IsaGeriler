# Hi, I'm Isa Geriler 👋

I'm a **software engineer specialising in C++ and graphics programming** based in Leamington Spa, UK. I graduated from the University of Warwick with an **MSc in Games Engineering (Distinction)**. I build renderers and games. My favourite part is figuring out why an image looks wrong or a frame takes too long to draw. **I'm looking for graduate and junior software engineering roles across the UK, with a particular interest in C++, graphics, rendering and game engine development.**

[**Portfolio**](https://isageriler.github.io/) · [**CV (PDF)**](assets/CV-IsaGeriler.pdf) · [**LinkedIn**](https://www.linkedin.com/in/isa-geriler/) · [**Email**](mailto:gerilerisaberk@gmail.com)

<p align="center">
  <a href="https://github.com/IsaGeriler/RayTracer"><img src="assets/Banner.png" width="100%" alt="Four renders from my ray tracer, from a sphere coloured by its normals to a scene of reflective and glass spheres"></a>
  <br>
  <em>Renders from <a href="https://github.com/IsaGeriler/RayTracer">my C++ ray tracer</a>, based on the Ray Tracing in One Weekend series.</em>
</p>

## [Path guiding in primary sample space](https://github.com/IsaGeriler/PathGuidingDissertation)

For my MSc dissertation, supervised by Dr Thomas Bashford-Rogers, I used **BSDF inversion** to guide a C++20 path tracer. When a ray finds a bright surface, the renderer learns which inputs would send a ray in a similar direction from a nearby point.

Across five scenes and three sample counts, my guide achieved the **lowest HDR-FLIP and highest SSIM in all 15 comparisons**. At equal sample counts, average HDR-FLIP was **9.79% lower** than standard path tracing and **11.56% lower** than photon-based guiding. The trade-off was longer render times.

## Rendering projects

<table>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/WM9M2Assignment5749205"><img src="assets/AfterRoughnessMapping.png" width="100%" alt="A first-person view through animated grass and banana trees in my DirectX 12 scene"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/WM9M2Assignment5749205">DirectX 12 rendering framework</a></strong><br>
      I used GPU instancing and an HLSL vertex shader to animate <strong>18,496 grass instances</strong> in the wind. I implemented normal, roughness and parallax occlusion mapping and checked the draw calls in RenderDoc. I'm also <a href="https://github.com/IsaGeriler/DX12Engine">rebuilding the engine</a>.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2"><img src="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2/blob/master/images/warehouse.png" width="100%" alt="Overhead lights cutting through fog in the Level 2 warehouse in Skyfire Uprising"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2">Skyfire Uprising</a> · Unreal Engine 5.4</strong><br>
      I led the team of six responsible for Level 2. I combined four Gerstner waves in an HLSL water shader. Separate Blueprint timelines for Niagara rain and surface wetness let the dock stay wet after the rain stops. <a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2#readme">See the material graphs and gameplay effects</a>.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/WM9M4AssignmentRasterizer5749205"><img src="assets/Scene3.png" width="100%" alt="A helix of 1600 cubes and spheres in the CPU rasteriser benchmark"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/WM9M4AssignmentRasterizer5749205">Multithreaded CPU rasteriser</a></strong><br>
      I optimised a supplied C++20 rasteriser. A camera round trip through 1600 meshes averaged <strong>86.4 seconds</strong> over ten runs. Vertex caching and SIMD cut that to 43.8 seconds. My thread pool brought it down to <strong>15.7 seconds with six workers</strong>, a 5.5-fold speedup overall.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/RTBase_5749205"><img src="assets/Kitchen16SPPDenoised.png" width="100%" alt="Kitchen rendered at 16 samples per pixel and denoised with Intel Open Image Denoise"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/RTBase_5749205">Physically based renderer</a></strong><br>
      I added light tracing, instant radiosity and GGX materials to a C++ path tracer. Multithreaded tile rendering cut one pass through the Kitchen scene from <strong>about 29 to 2 seconds</strong>. I rendered this image at 16 samples per pixel and guided Intel Open Image Denoise with albedo and normal buffers.
    </td>
  </tr>
</table>

## Games and other C++ projects

- **[FRONTROOMS](https://github.com/IsaGeriler/StealthHorrorGame)** is a solo UE5 stealth game. Standing still clears the static around enemies but makes them move faster. I rendered the creatures with HLSL sphere tracing and programmed them in C++ to predict the player's position half a second ahead.
- **[TCP chat room](https://github.com/IsaGeriler/WM9M4AssignmentChatRoom5749205)** routes private messages and broadcasts through a multithreaded Winsock server. The Dear ImGui client stays responsive while a separate thread waits for messages.
- **[My first software rasteriser](https://github.com/IsaGeriler/Rasterizer)** draws the Stanford Bunny using my own C++ vector and matrix library. I implemented triangle rasterisation, depth testing, perspective-correct interpolation and Lambertian shading.
