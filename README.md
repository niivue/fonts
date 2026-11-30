## Introduction

This repository provides signed distance field typefaces for NiiVue. There are [several approaches to render text in WebGL](https://stackoverflow.com/questions/25956272/better-quality-text-in-webgl) as described [here](https://css-tricks.com/techniques-for-rendering-text-with-webgl/). NiiVue uses
[multi-channel signed distance fields](https://github.com/Chlumsky/msdfgen), read from the JSON and PNG atlases that [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen) writes. To use another typeface, build its atlas as below and load the JSON and PNG pair.

## Building the atlases in fonts/

The atlases in `fonts/` are built with msdf-atlas-gen 1.4 using the same settings
as the font bundled with `@niivue/uikit` (niivue/mono #901). The distance range
reaches 0.2 em either side of each glyph edge, so that renderer can draw a text
outline as one grown copy of each glyph instead of eight offset copies whenever
the outline fits inside the range: with the default 1.5 px outline, text from
about 12 px up. Smaller text, or a wider outline, still uses eight copies.

```
msdf-atlas-gen -font <font.ttf> -charset charset.txt -type msdf -emrange 0.4 \
  -size 40 -errorcorrection distance-fast -square4 -yorigin bottom -format png -json raw.json -imageout raw.png
jq 'del(.kerning, .atlas.distanceRangeMiddle) | walk(if type == "number" then (. * 1e5 | round) / 1e5 else . end)' raw.json > <Name>.json
zopflipng -y --iterations=15 --filters=01234mepb raw.png <Name>.png
```

`charset.txt` is printable ASCII plus `°±²³µμ`; Poem uses `charset-poem.txt`, which adds `天地玄黄麻雀虽小`.
msdf-atlas-gen ignores variable-font axis settings and uses the default instance, so first make a static instance with fontTools: `fonttools varLib.instancer -o Font-Regular.ttf Font[wght].ttf wght=400` (Roboto also needs `wdth=100`).

| Atlas | Source | Version |
|-------|--------|---------|
| Ubuntu | [Ubuntu Medium](https://github.com/google/fonts/tree/main/ufl/ubuntu) | 0.83 |
| UbuntuBold | Ubuntu Bold | 0.83 |
| Garamond | [EB Garamond Medium](https://github.com/octaviopardo/EBGaramond12) | 1.002 |
| GaramondBold | EB Garamond Bold | 1.002 |
| Roboto-Regular | [Roboto](https://github.com/google/fonts/tree/main/ofl/roboto), `wght=400` | 3.015 |
| Poem | [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc), `wght=400` | 2.004 |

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
