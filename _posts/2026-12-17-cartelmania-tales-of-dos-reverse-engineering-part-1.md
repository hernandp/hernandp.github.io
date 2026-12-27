---
title: "CartelMania: Tales of AI-assisted DOS reverse engineering (I)"
topic: AI Coding
translation_key: cartelmania-dos-reverse-engineering-1
redirect_from:
---


Back in 2017, I started working on CartelMania, a Windows version of BannerMania, a DOS application that was quite a hit here in Argentina. BannerMania could bend text into 27 different shapes. I managed to implement a few of them by eye, then put the project aside.
{: .article-lede }

Years later, I asked Codex to help me reproduce all 27 shapes from screenshots. The results looked pretty good, but the formulas were getting rather complicated. How did a 16-bit DOS program manage to do this back in 1989? I decided to take a look inside `BANNER.EXE`.

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/1989-bm-archeology.png' | relative_url }}" alt="A BannerMania floppy disk and 8086 assembly instructions unearthed with a brush and a trowel labeled Codex">
  <figcaption>16-bit 8086/8088 archaeology with Codex.</figcaption>
</figure>

I wanted CartelMania to be a lightweight, fast Windows application with much the same set of features as the original. I wrote it in C++ using the Windows Template Library (WTL) for the Win32 interface and GDI+ for graphics. Other commitments got in the way, and even the few shapes I had implemented were rather buggy.

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/ui2.png' | relative_url }}" alt="CartelMania for Windows showing a two-line banner with an orange shadow behind CARTEL and curved turquoise letters spelling MANIA">
  <figcaption>CartelMania in its original incarnation.</figcaption>
</figure>

## How CartelMania renders a banner

CartelMania transforms the vector outlines of an entire line of text before drawing it with GDI+. Here's how it works.

<ol>
  <li>Use <code>GraphicsPath::AddString()</code> to turn the text into a vector path. GDI+ generates the glyph outlines using the selected font and style.</li>
  <li>Flatten and subdivide the path. <code>Flatten()</code> converts curves into straight segments. <code>SubdividePath()</code> adds points so even the straight strokes of a letter can bend smoothly.</li>
  <li>Look up the selected shape. At each horizontal position <code>x</code>, <code>topFunc(x)</code> and <code>bottomFunc(x)</code> tell us how far to move the upper and lower edges vertically.</li>
  <li>
    <p>Normalize each point to coordinates between 0 and 1 using the bounding rectangle of the entire line. Then interpolate between the two displacements using the point's vertical position.</p>
    <pre class="article-code"><code class="language-cpp">pd.Points[i].Y += Lerp(
    shapeFunc.topFunc(pd.Points[i].X),
    shapeFunc.bottomFunc(pd.Points[i].X),
    pd.Points[i].Y);
</code></pre>

    <p>In mathematical terms, the transformation looks like this.</p>
    <pre class="article-code"><code class="language-text">x' = x
y' = y + (1 − y) · topFunc(x) + y · bottomFunc(x)
</code></pre>

    <p>The horizontal coordinate stays the same. A point halfway down the line moves by the average of the two displacements. Finally, scale the coordinates back to the original path dimensions.</p>
  </li>
  <li>Fit the deformed path into the banner with <code>AlignScalePath()</code>, then fill or outline it with GDI+.</li>
</ol>

Here's the whole pipeline at a glance.

<pre><code class="language-cpp">Text + Font
     ↓
GraphicsPath::AddString()
     ↓
Flatten()
     ↓
SubdividePath()
     ↓
ShapePath() ← ShapeTable
     ↓
AlignScalePath()
     ↓
FillPath() / DrawPath()
     ↓
Rendered banner
</code></pre>

## Classic DOS shapes

As you can imagine, some shapes were easier to imitate than others. Let's look at a few of the original BannerMania shapes using the word **Cartelmania**. For the first three, I've included my 2017 attempts at reproducing them. You can find the original code in [ShapeTable.cxx](https://github.com/hernandp/CartelMania/blob/76f23acb6218443892ba81233eef967f9bb1121b/src/ShapeTable.cxx#L35).

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/advancing-wave.png' | relative_url }}" alt="Cartelmania lettering dips on the left, rises on the right and curves back down at the end">
  <figcaption>Advancing Wave in BannerMania for DOS.</figcaption>
</figure>

For Advancing Wave, I used a sine wave for both edges.

~~~cpp
m_table.push_back(std::make_pair(L"Advancing Wave", ShapeFunc(
    [](float x) { return (sinf(2 * PI * x) + 1.0f) / 2.0f; },
    [](float x) { return (sinf(2 * PI * x) + 1.0f) / 2.0f; })));
~~~

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/arch-up.png' | relative_url }}" alt="Cartelmania lettering arches upward in the middle and drops toward both ends">
  <figcaption>Arch Up in BannerMania for DOS.</figcaption>
</figure>


For Arch Up, I used half a sine wave.

~~~cpp
m_table.push_back(std::make_pair(L"Arch Up", ShapeFunc(
    [](float x) { return -sinf(PI * x); },
    [](float x) { return -sinf(PI * x); })));
~~~

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/slash-down.png' | relative_url }}" alt="Cartelmania lettering descends diagonally from left to right along two parallel edges">
  <figcaption>Slash Down in BannerMania for DOS.</figcaption>
</figure>

For Slash Down, I used the same linear function for both edges.

~~~cpp
m_table.push_back(std::make_pair(L"Slash Down", ShapeFunc(
    [](float x) { return -x; },
    [](float x) { return -x; })));
~~~

Now, how would you go about reproducing these two by eye?

<figure class="article-figure">
  <img src="{{ '/img/cartelmania/eye.png' | relative_url }}" alt="Cartelmania lettering stretches vertically in the center and tapers to a point at each end">
  <figcaption>Eye in BannerMania for DOS.</figcaption>
</figure>
<figure class="article-figure">
  <img src="{{ '/img/cartelmania/over-paisley.png' | relative_url }}" alt="Cartelmania lettering sweeps up from a sharp point on the left, arches over the middle and rounds off on the right">
  <figcaption>Over Paisley in BannerMania for DOS.</figcaption>
</figure>

## Reconstructing the shapes from screenshots

I ran BannerMania in [DOSBox-X](https://github.com/joncampbell123/dosbox-x), typed “Cartelmania” as the banner text and chose a black sans-serif font on a white background. I saved a PNG of each shape in `docs/dos-shapes` so Codex could compare the DOS screenshots with the results in CartelMania.

I gave Codex (GPT Sol 6.2) the following instructions in **Plan Mode**.

<blockquote class="codex-quote codex-quote--prompt" markdown="1">
<p class="codex-quote-label">Codex prompt</p>

A first plan for improvement:

- Create a new branch 'shape-support'
- In CartelMania I want to complete the Shapes the program supports from the current one to the original BannerMania for DOS styles.
- Look at docs/dos-shapes for reference of shape of how CartelMania must render the text paths.
- We can do it one by one.
</blockquote>

Codex found that CartelMania already had 16 of the 27 shapes. It suggested checking those first, one by one, starting with Right Pennant. Then we'd tackle the 11 missing shapes.

<details markdown="1">
<summary>Read the full plan from Codex</summary>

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

</details>

I accepted the plan. As it turned out, my original implementation of Right Pennant was already a good match.

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

**Right Pennant result**

The existing deformation matches the DOS reference. No production rendering changes were necessary.
</blockquote>

Slash Up looked fine to me until we compared it with the DOS version.

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

**Slash Up — Corrected ✅**

The DOS reference revealed that CartelMania’s upward slope was too steep. I reduced the rise from 100% to approximately 61% of the original letter height, preserving vertical proportions.
</blockquote>


Codex fitted functions to the DOS shapes and checked the results by rendering them in CartelMania. For Arch Down, it used a symmetric polynomial. The expression for `u` is quadratic in `x`, but the final expression includes `u²`, so the polynomial is of degree four.

~~~cpp
// Fit the DOS baseline with a symmetric arch, preserving vertical spans.
	const auto archDown = [](float x) {
		const float u = 4.0f * x * (1.0f - x);
		return (140.0f / 596.0f) * u * (1.25f - 0.25f * u);
	};
~~~

The more complicated shapes looked quite convincing, too. But take another look at Over Paisley. The letters taper to a point on the left and round off on the right. Here's what it took to get that effect.

~~~cpp
	// The DOS tips rise 360 pixels from left to right. The square root
	// rounds the right end while the left tapers to a sharp point.
	const auto overPaisleyEdge = [](float x, float curve) {
		const float envelope = x * sqrtf(x < 1.0f ? 1.0f - x : 0.0f);
		return (envelope * curve - 360.0f*x) / 400.0f;
	};
	m_table.push_back(std::make_pair(L"Over Paisley", ShapeFunc(
		[overPaisleyEdge](float x) {
			const float z = 2.0f*x - 1.0f;
			return overPaisleyEdge(x, -1493 + z*(633 + z*(-298 + z*(323 + z*(-419 + 49*z)))));
		},
		[overPaisleyEdge](float x) {
			const float z = 2.0f*x - 1.0f;
			return overPaisleyEdge(x, -629 + z*(1082 + z*(-279 + z*(188 + z*(-7 + 243*z))))) - 1.0f;
		})));
~~~

I could spend some time simplifying the expressions and normalizing the coefficients. Or I could ask Codex to find out how BannerMania did it with 16-bit integer arithmetic.

Of course, I chose to reverse-engineer `BANNER.EXE`.

## How did BannerMania draw those shapes?

BannerMania came on a single diskette. The fonts and printer definitions were in separate files, but all the program logic was in `BANNER.EXE`, a 16-bit real-mode DOS executable for the 8086/8088 family (remember segments?).

I asked Codex to start with the shapes that had given me the most trouble.

<blockquote class="codex-quote codex-quote--prompt" markdown="1">
<p class="codex-quote-label">Codex prompt</p>

Let's investigate BANNER.EXE to recover the original shape calculations, starting with the Paisley, Teardrop and Ribbon expressions.
</blockquote>

Codex found the answer in the executable. BannerMania used cubic Bézier curves.

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

Discovery — BannerMania uses cubic Bézier curves

I recovered the original shape calculation mechanism from BANNER.EXE. Your intuition about the original program using simpler proportions was correct.

BannerMania uses a shared cubic Bézier evaluator with shape-specific control points. This explains why our higher-degree polynomial approximations became complicated.

Original calculation

The DOS program:

1. Reads the upper and lower Bézier control points.
2. Evaluates each curve at 360 intervals.
3. Resamples the resulting curves at 257 equally spaced horizontal positions.
4. Normalizes the vertical boundaries.
5. Interpolates each glyph's vertical coordinates between those boundaries.

I verified all 718 stored Bézier weights against the mathematical formula.

</blockquote>

This was the breakthrough. Remember those two long expressions for Over Paisley? Here's how BannerMania described the same shape, with six numbers for each edge.

~~~text
Upper edge   20165   63      0   255      0   11974
Lower edge   20165   82      0   255  21741   11974
~~~

The same code could draw an arch, a wave or a ribbon simply by changing the control points. I've included the [complete table of DOS shapes](#complete-dos-shape-table) in the appendix.

Codex suggested the next step.

<blockquote class="codex-quote codex-quote--response" markdown="1">
<p class="codex-quote-label">Codex response</p>

Recommended next step

Implement a shared Bézier envelope evaluator in CartelMania, preserving the existing GDI+ pipeline and XML identifiers.
</blockquote>

## Back to CartelMania

I asked Codex to implement all 27 shapes using the recovered DOS geometry. Twenty use at least one cubic Bézier edge, six have straight edges, and Rectangle needs no deformation at all.

The result was much cleaner. Look at how little code it takes to define Ribbon and Teardrop now.

~~~cpp
	const auto flat = [](float) { return 0.0f; };
	m_table.push_back(std::make_pair(L"Rectangle", ShapeFunc(flat, flat)));

	m_table.push_back(std::make_pair(L"Right Pennant", MakeLinearEnvelope(0.0f, 0.5f, true)));

  m_table.push_back(std::make_pair(L"Taper Up", ShapeFunc(
		flat, MakeBezierEdge({ 16384, 48, 8192, 128, 8192, 8192 }, false))));

  m_table.push_back(std::make_pair(L"Receding Wave", MakeParallelEnvelope(
		{ 4096, 64, 0, 192, 8192, 4096 })));

	// DOS Ribbon control points in y0, x1, y1, x2, y2, y3 order.
	m_table.push_back(std::make_pair(L"Ribbon", MakeBezierEnvelope(
		{ 6144, 80, 0, 176, 8192, 0 },
		{ 16384, 80, 8192, 176, 16384, 10240 })));

  m_table.push_back(std::make_pair(L"Teardrop", MakeReflectedEnvelope(
		{ 18425, 129, 18425, 255, 0, 18425 })));

~~~

It worked like a charm! I finally had the shape calculations I was after. What I enjoyed most was finding out how the original program did it. I hope this encourages you to try Codex or similar tools on an old project of your own.

In Part II, I'll tackle BannerMania's text effects. So far, CartelMania supports only a few of them.

For those of you who enjoy digging into old DOS executables, I asked Codex to write up its findings. You'll find the details in the [appendix](#appendix).

## Appendix — How BANNER.EXE computes the shapes
{: #appendix }

The following is Codex's report. One detail worth keeping in mind as you read it is that CartelMania's `topFunc` and `bottomFunc` give the **displacements** of the two edges. In the report, `top` and `bottom` give their **positions**. In normalized coordinates, the upper edge starts at 0 and the lower edge at 1, so `top = topFunc` and `bottom = 1 + bottomFunc`.

**Scope.** This report covers how the supplied 16-bit BannerMania DOS executable selects and computes text shapes. The analysis was static. We decoded the executable as data and checked the results against screenshots and CartelMania. We did not execute DOS code, capture its live memory, or recover its original source.

**Main finding.** BannerMania uses one common text deformation algorithm. For each horizontal position it supplies a top coordinate and a vertical span. Of the 27 styles, 20 use at least one cubic Bézier edge, six have straight edges, and Rectangle bypasses the record lookup. The same mechanism produces arches, waves, ribbons and asymmetric shapes without a separate polynomial for each style.

| File property | Value |
|---|---|
| Length on disk | 135,296 bytes |
| SHA-256 | `3bf40cbaccc461e26d390b5e707888b92a60feaf8c6e0fc4bbd3060eca7637bc` |
| Format | DOS MZ, little-endian, EXEPACK-style compressed load image |
| Header | 32 paragraphs, 512 bytes |
| MZ declared length | 265 pages with 113 bytes in the last page, 135,281 bytes total |
| Initial CS:IP | `20A0:0010` relative to the load segment |
| Packed-image metadata | File offset `0x20C00`, signature `RB` at +14 |
| Saved CS:IP | `0000:E2F8` |
| Expanded image size | `0x258A` paragraphs, 153,760 bytes |

### Locating the geometry

**File offsets** count from byte zero of BANNER.EXE. **Image offsets** count from the beginning of the expanded load module, before relocation, with the MZ header excluded. The routines below are identified by observed behavior. Their names are descriptive.

The packed stream ends just before the metadata at file offset `0x20C00`. To reproduce the image map, skip trailing FF padding and walk backwards. Each block ends with a little-endian count followed by an opcode. B2/B3 copies literal bytes and B0/B1 expands a repeated byte. Write backwards from the end of the expanded buffer. The low opcode bit marks the final block. The unchanged prefix starts at file byte 512. In this build the reverse pass stopped at file byte 77,806 and image byte 77,294. Both data ranges used by the diagnostic survive as contiguous literal bytes, so extracting the curves requires no unpacker.

| Image offset | Finding |
|---|---|
| `0x1AA7E` | Menu names, 27 entries at a stride of 46 bytes. All match the names below. |
| `0x22F10` | Menu preview descriptors with a far pointer and a 40-byte length. The first points to `1AA4:0518`, image `0x1AF58`. These bitmaps are separate from the geometry. |
| `0x5C20` | Selector computes `DS:1AD6 + 26 * id` for nonzero IDs. ID zero passes a null pointer. |
| `0x22BB0` | First physical shape record, Right Pennant, file byte 124,866. |
| `0x22DB8` | Ribbon, ID 21, file byte 125,386. |
| `0x833C` | Initializes the shape, decodes flags, prepares the two boundaries and calls the normalization routine. |
| `0xDAFC` | Evaluates a parametric cubic by weighted integer sums. |
| `0x1FAC0` | Bernstein weights, file byte 118,098. The 359 pairs occupy 1,436 bytes. |
| `0x1076A` | Resamples each boundary at 257 uniformly spaced horizontal positions. |
| `0x12D06` | Signed multiply and divide used for interpolation. |
| `0x107D6` | Normalizes the edges, stores the top and span, and computes mean span. |
| `0xDC18` | Point transformation. The section near `0xDCC8` uses adjacent table entries to interpolate the deformation. |

The selector also caches the last shape ID. In the setup path near `0x5C4A`, IDs 1, 2 and 24 or higher get a separate value of `0x2800` in the field otherwise populated from the mean span. Its precise effect on layout has not been established. It is separate from the edge samples.

### Record format

For IDs 1 through 26 the address formulas are

```text
file byte  = 124866  + 26 * (id - 1)
image byte = 0x22BB0 + 26 * (id - 1)
```

Each record contains thirteen unsigned 16-bit words. The first six define the upper edge, the next six describe the lower edge, and the last word contains flags. Rectangle's all-zero JSON record is synthetic. Reading the 26 bytes preceding record 1 would give unrelated data.

| Byte offset | Word sequence |
|---|---|
| 0–11 | Upper edge (y0, x1, y1, x2, y2, y3) |
| 12–23 | Lower edge in the same order |
| 24–25 | Flags |

The control points in a common coordinate system are `(0,y0)`, `(64*x1,y1)`, `(64*x2,y2)`, `(16384,y3)`. The x controls are in 256ths. A stored 255 means **255/256**. The y controls use 16,384 units per banner height. Control values above 16,384 are valid and must survive until normalization.

| Bit | Effect |
|---|---|
| `0x04` | Evaluate the upper edge as a cubic. Otherwise interpolate its endpoints. |
| `0x02` | Copy the upper samples to the lower edge. This creates parallel boundaries after normalization. |
| `0x01` | Reflect by taking the 16-bit one's complement of the upper samples. |
| `0x08` | Evaluate the lower cubic when neither override applies. Otherwise use its endpoints if this bit is clear. |

The lower-edge decision order is copy, reflect, cubic, straight. This explains why using both stored cubics literally can yield the wrong shape. In particular, Eye and Teardrop ignore the second stored edge.

### Complete DOS shape table

IDs follow the DOS menu. CartelMania keeps its own selector order and persists English names. Use the **name** when matching a saved document. The table includes unused controls so the raw records can be checked directly. Span is the minimum and maximum normalized height in DOS units.

| ID | Name | Flags | Upper words | Lower words | Span |
|---:|---|---|---|---|---:|
| 0 | Rectangle | Bypass | — | — | 16384 |
| 1 | Right Pennant | 0x01 | 0 0 0 255 8192 8192 | 16384 0 16384 255 8192 8192 | 0–16384 |
| 2 | Left Pennant | 0x01 | 8192 0 8192 255 0 0 | 8192 0 8192 255 16384 16384 | 0–16384 |
| 3 | Right Flag | 0x01 | 0 0 0 255 6144 6144 | 16384 0 16384 255 10240 10240 | 4096–16384 |
| 4 | Left Flag | 0x01 | 6144 0 6144 255 0 0 | 10240 0 10240 255 16384 16384 | 4096–16384 |
| 5 | Slash Up | 0x02 | 6144 0 6144 255 0 0 | 16384 0 16384 255 10240 10240 | 10240 |
| 6 | Slash Down | 0x02 | 0 0 0 255 6144 6144 | 10240 0 10240 255 16384 16384 | 10240 |
| 7 | Taper Up | 0x08 | 0 0 0 255 0 0 | 16384 48 8192 128 8192 8192 | 8192–16384 |
| 8 | Taper Down | 0x08 | 0 0 0 255 0 0 | 8192 128 8192 208 8192 16384 | 8192–16384 |
| 9 | Taper Left | 0x0D | 5120 128 5120 208 5120 0 | 11264 128 11264 208 11264 16384 | 6144–16384 |
| 10 | Taper Right | 0x0D | 0 48 5120 128 5120 5120 | 16384 48 11264 128 11264 11264 | 6144–16384 |
| 11 | Concave Up | 0x08 | 0 0 0 255 0 0 | 16384 64 8192 192 8192 16384 | 10240–16384 |
| 12 | Arch Up | 0x0E | 4096 64 0 192 0 4096 | 16384 64 12288 192 12288 16384 | 13312 |
| 13 | Convex Up | 0x04 | 8192 64 0 192 0 8192 | 16384 0 16384 255 16384 16384 | 10240–16384 |
| 14 | Concave Down | 0x04 | 0 64 8192 192 8192 0 | 16384 0 16384 255 16384 16384 | 10240–16384 |
| 15 | Arch Down | 0x0E | 0 64 4096 192 4096 0 | 12288 64 16384 192 16384 12288 | 13312 |
| 16 | Convex Down | 0x08 | 0 0 0 255 0 0 | 8192 64 16384 192 16384 8192 | 10240–16384 |
| 17 | Double Convex | 0x0D | 4096 64 0 192 0 4096 | 12288 64 16384 192 16384 12288 | 10240–16384 |
| 18 | Double Concave | 0x0D | 0 64 6144 192 6144 0 | 16384 64 10240 192 10240 16384 | 7168–16384 |
| 19 | Receding Wave | 0x0E | 4096 64 0 192 8192 4096 | 12288 64 8192 192 16384 12288 | 14020 |
| 20 | Advancing Wave | 0x0E | 4096 64 8192 192 0 4096 | 12288 64 16384 192 8192 12288 | 14020 |
| 21 | Ribbon | 0x0C | 6144 80 0 176 8192 0 | 16384 80 8192 176 16384 10240 | 8704–10240 |
| 22 | Kinky Ribbon | 0x0C | 6144 176 0 80 12288 0 | 16384 176 4096 80 16384 10240 | 5632–10240 |
| 23 | Eye | 0x0D | 10920 85 0 171 0 10920 | 10852 85 0 171 0 10852 | 4–16384 |
| 24 | Teardrop | 0x0D | 18425 129 18425 255 0 18425 | 18425 129 0 255 0 18425 | 6–16384 |
| 25 | Over Paisley | 0x0C | 20165 63 0 255 0 11974 | 20165 82 0 255 21741 11974 | 39–9553 |
| 26 | Under Paisley | 0x0C | 9767 0 0 173 21741 1576 | 9767 0 21741 192 21741 1576 | 38–9551 |

### From control points to text

#### 1. Evaluate the cubic

DOS generates 361 points at 360 equal parameter intervals. The endpoints are exact. At each interior step `i = 1..359`, let `t = i/360` and `u = 1-t`. The first two weights for step i are the two words at file byte `118098 + 4*(i-1)`. Reading the pair at step `360-i` in reverse order supplies the other two.

```text
A = round(65536 * u³)
B = round(65536 * 3u²t)
C = round(65536 * 3ut²)
D = round(65536 * t³)

coordinate = (A*p0 + B*p1 + C*p2 + D*p3 + 32768) >> 16
```

Apply this to x and y separately. All 718 stored weights match the rounded formulas. Rounding each weight before summation matters. CartelMania computes the weights from the formulas and does not embed the executable's table.

#### 2. Resample by horizontal position

Parameter t does not generally equal normalized x. For each column `j = 0..256`, find the first point with x at least `X = 64*j`. Use its y directly on an exact match. Otherwise use the preceding point L and the current point R.

```text
Y = Ly + truncTowardZero((Ry - Ly) * (X - Lx) / (Rx - Lx))
```

The exact-match branch avoids division by zero at repeated x coordinates. Straight edges skip the cubic stage. Their values interpolate directly between the endpoints at the same 257 columns.

#### 3. Normalize to a top and a span

Let U and L be the raw upper and lower arrays after applying overrides. The sample buffers for x and y are at DS offsets `67FC` and `6BFC`. The final upper and span tables are at `504E` and `7800`.

```text
top[j]    = U[j] - min(U)
bottom[j] = 16384 + L[j] - max(L)
span[j]   = bottom[j] - top[j]
meanSpan  = floor(sum(span) / 257)
```

The JSON diagnostic exposes absolute top and bottom pairs. DOS stores the top and the span. In reflected mode the constant 65535 cancels during normalization, so the lower displacement is exactly the negative of the upper displacement.

#### 4. Transform each outline point

Interpolate adjacent samples at the point's horizontal position. With normalized input coordinates and boundaries divided by 16,384, the mapping is

```text
x' = x
y' = top(x) + y * (bottom(x) - top(x))
```

For example, Ribbon at column 128 has top 3840 and bottom 12544. Its span is 8704. The midpoint of a vertical stroke maps to 8192, exactly half the banner height.
