## Introduction

This repository provides signed distance field typefaces for NiiVue. There are [several approaches to render text in WebGL](https://stackoverflow.com/questions/25956272/better-quality-text-in-webgl) as described [here](https://css-tricks.com/techniques-for-rendering-text-with-webgl/). NiiVue uses
[multi-channel signed distance fields](https://github.com/Chlumsky/msdfgen), read from the JSON and PNG atlases that [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen) writes. To use another typeface, build its atlas as below and load the JSON and PNG pair.

## Atlases

`fonts/` holds the original atlases (distance range 2), unchanged so released NiiVue
versions that load them keep working. `fonts/v2/` holds the same typefaces rebuilt as
below, with the unit symbols added. Each folder has a `manifest.json`.

## Building the atlases in fonts/v2/

The atlases in `fonts/v2/` are built with msdf-atlas-gen 1.4 using the same settings
as the font bundled with `@niivue/uikit` (niivue/mono #901). The distance range
reaches 0.2 em either side of each glyph edge, so that renderer can draw a text
outline as one grown copy of each glyph instead of eight offset copies whenever
the outline fits inside the range: text from about 12.5 px up with the 2 px
ruler and crosshair outline, 7.5 px up with the 1 px widget outline. Smaller text, or a wider outline, still uses eight copies.

```
msdf-atlas-gen -font <font.ttf> -charset charset.txt -type msdf -emrange 0.4 \
  -size 40 -errorcorrection distance-fast -square4 -yorigin bottom -format png -json raw.json -imageout raw.png
jq 'del(.kerning, .atlas.distanceRangeMiddle) | walk(if type == "number" then (. * 1e5 | round) / 1e5 else . end)' raw.json > <Name>.json
zopflipng -y --iterations=15 --filters=01234mepb raw.png <Name>.png
```

`charset.txt` is printable ASCII plus `°±²³µμ`; Poem uses `charset-poem.txt`, which adds `天地玄黄麻雀虽小`.
msdf-atlas-gen ignores variable-font axis settings and uses the default instance, so first make a static instance with fontTools: `fonttools varLib.instancer -o Font-Regular.ttf 'Font[wght].ttf' wght=400` (Roboto also needs `wdth=100`).

| Atlas | Source | Version |
|-------|--------|---------|
| Ubuntu | [Ubuntu-Medium.ttf](https://github.com/google/fonts/blob/bed55e0de5cfa8f5fb94f9a1f49409b5ec504469/ufl/ubuntu/Ubuntu-Medium.ttf) | 0.83 |
| UbuntuBold | [Ubuntu-Bold.ttf](https://github.com/google/fonts/blob/bed55e0de5cfa8f5fb94f9a1f49409b5ec504469/ufl/ubuntu/Ubuntu-Bold.ttf) | 0.83 |
| Garamond | [EBGaramond-Medium.ttf](https://github.com/octaviopardo/EBGaramond12/blob/106a4a6d377987459ae5e68673a4570f13b957fb/fonts/ttf/EBGaramond-Medium.ttf) | 1.002 |
| GaramondBold | [EBGaramond-Bold.ttf](https://github.com/octaviopardo/EBGaramond12/blob/106a4a6d377987459ae5e68673a4570f13b957fb/fonts/ttf/EBGaramond-Bold.ttf) | 1.002 |
| Roboto-Regular | [Roboto[wdth,wght].ttf](https://github.com/google/fonts/blob/1c627bfa375fc51cf86fabeca4f6e08a95f0aa5c/ofl/roboto/Roboto%5Bwdth%2Cwght%5D.ttf), `wght=400` | 3.015 |
| Poem | [NotoSansSC[wght].ttf](https://github.com/google/fonts/blob/a85815a42757630ce188fdad368c2dfc444d4773/ofl/notosanssc/NotoSansSC%5Bwght%5D.ttf), `wght=400` | 2.004 |

SHA-256 of the source files (instances made from them with fontTools 4.61.1 differ in bytes from run to run, but give the same atlases):

```
3cd952b8b52581e48a8fa95b31c8829c2baa41b635042a69587d57f98092961e  Ubuntu-Medium.ttf
679b5c1e09cab3156bb8ef529735f9382bf31ca7ac737382ab959297f8d82ad4  Ubuntu-Bold.ttf
57f9e2a5881ac1a3a7bf02935ceb604ba0ca21961fb161d7a535bae4f74a52b1  EBGaramond-Medium.ttf
0cfed122e51e3fd44ccedaef7637efed6d5bdc4ad89a6117d70241510309a186  EBGaramond-Bold.ttf
d7598e12c5dbef095ff8272cfc55da0250bd07fbdecbac8a530b9b277872a134  Roboto[wdth,wght].ttf
a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da  NotoSansSC[wght].ttf
```

These atlases pad each glyph by 0.2 em. A renderer that sizes text from `planeBounds` should trim that padding (see `parseFont` in `@niivue/uikit`). Older NiiVue releases do not, and draw labels too tall with them: use `fonts/` there.

## Usage

Viktor Chlumský's[GLSL fragment shader](https://github.com/Chlumsky/msdfgen) is easily adapted for WebGL. The uniform screenPxRange is described by Viktor as `the distance field range in output screen pixels. For example, if the pixel range was set to 2 when generating a 32x32 distance field, and it is used to draw a quad that is 72x72 pixels on the screen, it should return 4.5 (because 72/32 * 2 = 4.5).` Note that both distance range and distance field are reported in the JSON file created by msdf-atlas-gen, for example `"distanceRange":16,"size":40`. Therefore, the complete WebGL fragment shader is:

```
#version 300 es
precision highp int;
precision highp float;
uniform highp sampler2D fontTexture;
uniform vec4 fontColor;
uniform float screenPxRange;
in vec2 vUV;
out vec4 color;
float median(float r, float g, float b) {
    return max(min(r, g), min(max(r, g), b));
}
void main() {
	vec3 msd = texture(fontTexture, vUV).rgb;
	//color = vec4(msd, 1.0); return;
    float sd = median(msd.r, msd.g, msd.b);
    float screenPxDistance = screenPxRange*(sd - 0.5);
    float opacity = clamp(screenPxDistance + 0.5, 0.0, 1.0);
	color = vec4(fontColor.rgb , opacity);
}
```
