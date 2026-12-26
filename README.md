# Hi, I'm Isa Geriler 👋

I'm a **C++ graphics programmer** based in Leamington Spa, UK. I graduated from the University of Warwick with an **MSc in Games Engineering (Distinction)**.

I build renderers and games. My favourite part is figuring out why an image looks wrong or a frame takes too long to draw.

**Open to graduate and junior roles in graphics, rendering and engine programming across the UK.**

[**Portfolio**](https://isageriler.github.io/) · [**CV (PDF)**](assets/CV-IsaGeriler.pdf) · [**LinkedIn**](https://www.linkedin.com/in/isa-geriler/) · [**Email**](mailto:gerilerisaberk@gmail.com)

<p align="center">
  <a href="https://github.com/IsaGeriler/RayTracer"><img src="assets/Banner.png" width="100%" alt="Four renders from my ray tracer, from a sphere coloured by its normals to a scene of reflective and glass spheres"></a>
  <br>
  <em>Renders from <a href="https://github.com/IsaGeriler/RayTracer">my ray tracer</a>, based on the Ray Tracing in One Weekend series.</em>
</p>

## [Path guiding in primary sample space](https://github.com/IsaGeriler/PathGuidingDissertation)

For my MSc dissertation, supervised by Dr Thomas Bashford-Rogers, I used **BSDF inversion** to guide a C++20 path tracer. When a ray finds a bright surface, the renderer learns which inputs would send a nearby ray in the same direction.

At equal sample counts, guiding reduced perceptual error (HDR-FLIP) by **9.79% on average** across five scenes compared with standard path tracing. The extra work at each bounce increased render times.

## Rendering projects

<table>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/WM9M2Assignment5749205"><img src="assets/AfterRoughnessMapping.png" width="100%" alt="A first-person view through animated grass and banana trees in my DirectX 12 scene"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/WM9M2Assignment5749205">DirectX 12 rendering framework</a></strong><br>
      I used GPU instancing and an HLSL vertex shader to animate <strong>18,496 grass instances</strong>. I also implemented parallax occlusion mapping and inspected frames in RenderDoc. My <a href="https://github.com/IsaGeriler/DX12Engine">DX12 engine rebuild</a> is in progress.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2/tree/master"><img src="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2/blob/master/images/warehouse.png" width="100%" alt="Volumetric lighting in the Level 2 warehouse in Skyfire Uprising"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2/tree/master">Skyfire Uprising</a> · Unreal Engine 5.4</strong><br>
      I led the team of six who built Level 2. I combined four Gerstner waves in HLSL and gave Niagara rain and surface wetness separate timelines so the dock stays wet after the rain stops. <a href="https://github.com/IsaGeriler/Skyfire-Uprising-Level-2/blob/master/README.md">See the material graphs and gameplay effects</a>.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/WM9M4AssignmentRasterizer5749205"><img src="assets/Scene3.png" width="100%" alt="A helix of 1,600 cubes and spheres in the rasterizer benchmark"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/WM9M4AssignmentRasterizer5749205">Multithreaded CPU rasterizer</a></strong><br>
      I optimised a supplied C++20 rasterizer using SIMD, vertex caching and a custom thread pool. With six workers, I cut the runtime of the 1,600-mesh benchmark from <strong>86.4 s to 15.7 s</strong>, a <strong>5.5× speedup</strong> over the original.
    </td>
  </tr>
  <tr>
    <td width="32%"><a href="https://github.com/IsaGeriler/RTBase_5749205"><img src="assets/Kitchen16SPPDenoised.png" width="100%" alt="Kitchen rendered at 16 samples per pixel and denoised with Intel Open Image Denoise"></a></td>
    <td>
      <strong><a href="https://github.com/IsaGeriler/RTBase_5749205">Physically based renderer</a></strong><br>
      I added light tracing and instant radiosity to a C++ path tracer. For this kitchen scene, I rendered <strong>16 samples per pixel</strong> and supplied colour, albedo and normal buffers to Intel Open Image Denoise.
    </td>
  </tr>
</table>

## Games and other C++ projects

- **[FRONTROOMS](https://github.com/IsaGeriler/StealthHorrorGame)** is a UE5 stealth horror game I built in C++ and HLSL. Standing still clears the static so you can see the creatures. It also makes them faster.
- **[TCP chat room](https://github.com/IsaGeriler/WM9M4AssignmentChatRoom5749205)** pairs a multithreaded Winsock server with a Dear ImGui client. A separate receive thread keeps the interface responsive.
- **[My first software rasterizer](https://github.com/IsaGeriler/Rasterizer)** renders the Stanford Bunny using my own vector and matrix library, perspective-correct interpolation and Lambertian shading.
