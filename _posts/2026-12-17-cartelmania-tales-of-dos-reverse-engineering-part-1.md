---
title: "Cartelmania: Tales of AI-assisted DOS reverse engineering (I)"
topic: AI Coding
translation_key: cartelmania-dos-reverse-engineering-1
redirect_from:
---


This is the first part of a series of posts about my experience reverse engineering a classic 80s DOS application using AI tools in order to complete an old project of mine. The application is called "Cartelmania" and was developed in C++ back in 2017 and left unfinished for a long time until now.
{: .article-lede }


<figure class="article-figure">
  <img src="{{ '/img/960px-Electronic_waste.jpg' | relative_url }}" alt="app screenshots">
  <figcaption>CartelMania and the classic BannerMania side by side.</figcaption>
</figure>
  <p>
  CartelMania was started as a hobby project in 2017, inspired by the classic DOS application Bannermania which was a boom (at least here in Argentina). The idea was to create a clone application with a similar set of features, ported to Windows and offering a lightweight and speedy experience. For this reason I developed it in C++ using the Win32 API and GDI+ for graphics (not raw Win32 but Windows Template Library). Unfortunately, I had to leave the project unfinished for a long time due to other commitments and the lack of time to dedicate to it. Now, with the help of AI tools, I guess I can finally finish it with my desired set of features.
  </p>
  <p>
  Particularly on this post I would like to describe the process of completing the supported banner shapes.  Bannermania for DOS offered 27 shapes for banners that made text to deform over a path, while Cartelmania only had a few shapes implemented (and buggy). My original 2017 implementation was based on a set of basic equations that I guessed and "emulated" the DOS behavior. Basically I tried to approximate the curves by "eye".
</p>

<p>
Let's see some examples of the original Bannermania DOS text shapes, rendered with <b>Cartelmania</b> text.
</p>
<p>
Originally in Cartelmania, every shape effect was originally applied by deforming text along two function-defined paths for the top and the bottom of the banner line.  As you will guess basic shapes were rather easy to mimic, but more complex shapes were a challenge.
</p>

<p>For the unfinished original version see Cartelmania source: <a href="https://github.com/hernandp/CartelMania/blob/76f23acb6218443892ba81233eef967f9bb1121b/src/ShapeTable.cxx#L35">ShapeTable.cxx</a></p>

<p>
<figure class="article-figure">
  <img src="{{ '/img/cartelmania/advancing-wave.png' | relative_url }}" alt="cm-shape-1">
  <figcaption>Bannermania DOS Advancing Wave shape</figcaption>
</figure>
</p>
<p>Advancing Wave was implemented as a sine wave:</p>

~~~cpp
m_table.push_back(std::make_pair(L"Advancing Wave", ShapeFunc(
    [](float x) { return (sinf(2 * PI * x) + 1.0f) / 2.0f; },
    [](float x) { return (sinf(2 * PI * x) + 1.0f) / 2.0f; })));
~~~

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/arch-up.png' | relative_url }}" alt="cm-shape-1">
  <figcaption>Bannermania DOS Archup shape</figcaption>
</figure>


<p>Archup was mimicked with:</p>

~~~cpp
m_table.push_back(std::make_pair(L"Arch Up", ShapeFunc(
    [](float x) { return -sinf(PI * x); },
    [](float x) { return -sinf(PI * x); })));
~~~

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/slash-down.png' | relative_url }}" alt="cm-shape-1">
  <figcaption>Bannermania DOS Slash Down shape</figcaption>
</figure>

<p>Slash down effect was implemented with a simple linear functions:</p>

~~~cpp
m_table.push_back(std::make_pair(L"Slash Down", ShapeFunc(
    [](float x) { return -x; },
    [](float x) { return -x; })));
~~~

<p>For the more complex shapes, sophisticated functions were required. Check the following shapes as examples of the hard ones to get them right:</p>

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/eye.png' | relative_url }}" alt="cm-shape-1">
  <figcaption>Bannermania DOS Eye shape</figcaption>
</figure>
<figure class="article-figure">
  <img src="{{ '/img/cartelmania/over-paisley.png' | relative_url }}" alt="cm-shape-1">
  <figcaption>Bannermania DOS Over Paisley shape</figcaption>
</figure>

<p>It was clear enough that a new approach was needed to get the shapes right. I decided to use AI tools to help me with this task. </p>

<h3>Function-modeling through image samples</h3>

<p>The idea was to provide the AI with the original DOS shapes and ask it to generate the corresponding mathematical functions that would produce similar results in Cartelmania.
I ran Bannermania within <a href="https://github.com/joncampbell123/dosbox-x">DOSBox-X</a>, typed "Cartelmania" as the banner text, selected a black
sans serif font over white background, and proceeded to capture the available DOS-era original
shapes in several PNG files that I stored in the `docs` directory.</p>

<p>I prompted Codex (GPT Sol 6.2) in <b>Plan Mode</b> with the following instructions:</p>

<blockquote class="codex-quote codex-quote--prompt" markdown="1">
<p class="codex-quote-label">Codex prompt</p>

A first plan for improvement:

- Create a new branch 'shape-support'
- In CartelMania I want to complete the Shapes the program supports from the current one to the original BannerMania for DOS styles.
- Look at docs/dos-shapes for reference of shape of how CartelMania must render the text paths.
- We can do it one by one.
</blockquote>

<p>Codex proposed the following plan:</p>

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

**BannerMania DOS Shape Support — Phase 1**

#### Objective

Bring CartelMania’s text deformation styles into visual agreement with the 27 DOS references in `docs/dos-shapes`, working **one shape at a time**, starting with **Right Pennant**.

#### 1. Branch and workspace

- Create branch `shape-support` from the current local `master`.
- Preserve existing uncommitted changes, including the Visual Studio project modifications, without including them in shape-related commits.
- Keep DOS reference images out of version control.
- Make one focused commit per shape correction or addition.

#### 2. Shape inventory

CartelMania currently implements **16 of 27 styles**.

| Status | Shapes |
|---|---|
| Existing — verify and correct | Rectangle, Right Pennant, Left Pennant, Right Flag, Left Flag |
| Existing — verify and correct | Slash Up, Slash Down, Taper Up, Taper Down, Taper Left, Taper Right |
| Existing — verify and correct | Arch Down, Arch Up, Advancing Wave, Receding Wave, Ribbon |
| Missing — implement later | Concave Up, Concave Down, Convex Up, Convex Down |
| Missing — implement later | Double Concave, Double Convex, Eye, Kinky Ribbon |
| Missing — implement later | Over Paisley, Under Paisley, Teardrop |

Complete the existing-style review before introducing missing styles.

#### 3. First iteration — Right Pennant

DOS Right Pennant reference (`/C:/src/CartelMania/docs/dos-shapes/right-pennant.png`)

The DOS reference shows a triangular deformation with a vertical left edge and a centered point at the right.

The existing implementation in `src/ShapeTable.cxx` defines:

```cpp
top(x)    = x
bottom(x) = 1 - x
```

Since `ShapePath()` adds the interpolated displacement to the original vertical coordinate, the current implementation is mathematically consistent with a centered pennant after scaling. Visual verification will determine whether it needs correction.

##### Implementation approach

1. Capture the current CartelMania rendering using `Cartelmania` as the reference text, a matching bold condensed font, solid black fill, and equivalent proportions.
2. Compare its normalized silhouette against the DOS reference.
3. Evaluate the expected deformation using normalized coordinates:

   ```text
   x' = x
   y' = x/2 + y · (1 − x)
   ```

4. Correct the Right Pennant shape functions only if the comparison reveals a discrepancy.
5. Preserve the existing GDI+ rendering pipeline, XML identifier, and unrelated shapes.

##### Acceptance criteria

| Horizontal position | Top boundary | Bottom boundary |
|---|---:|---:|
| 0% | 0% | 100% |
| 25% | 12.5% | 87.5% |
| 50% | 25% | 75% |
| 75% | 37.5% | 62.5% |
| 100% | 50% | 50% |

Horizontal coordinates remain unchanged, and the vertical centerline remains fixed. Glyphs must taper continuously without inversion or clipping.

#### 4. Verification workflow

Establish a reusable verification process for subsequent shapes.

- Create deterministic geometry fixtures and automated boundary checks.
- Capture before-and-after CartelMania images using identical rendering settings.
- Compare deformation geometry independently of font and rasterization differences.
- Build Debug and Release configurations for x86 and x64.
- Verify that existing documents retain their shape identifiers.

**Manual checklist**

- [ ] Select Right Pennant from the shape tool.
- [ ] Compare the rendered banner with the DOS reference.
- [ ] Test uppercase, lowercase, short, and long text.
- [ ] Check different banner proportions.
- [ ] Verify outline, shadow, and solid effects.
- [ ] Check print preview.
- [ ] Save and reopen the document.
- [ ] Confirm unrelated shapes remain unchanged.

#### 5. Subsequent iterations

Once Right Pennant is verified, continue with Left Pennant, Right Flag, Left Flag, and the remaining existing styles individually. Then implement the eleven missing styles using the same verification process.

**Assumptions:** DOS deformation geometry is the visual target. Exact DOS font rasterization and pixelation are outside scope. Existing shapes that already match will receive verification coverage without unnecessary rendering changes.

</blockquote>

<p>I accepted this plan and started working on every shape, one by one.</p>
<p>Some shapes were already correct and rendered -according to Codex- as the original DOS shape, yielding a response like:</p>

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

**Right Pennant result**

The existing deformation matches the DOS reference. No production rendering changes were necessary.
</blockquote>

<p>Other shapes seemed to be right before inspection but were detected by Codex as needing correction:</p>

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

**Slash Up — Corrected ✅**

The DOS reference revealed that CartelMania’s upward slope was too steep. I reduced the rise from 100% to approximately 61% of the original letter height, preserving vertical proportions.
</blockquote>
