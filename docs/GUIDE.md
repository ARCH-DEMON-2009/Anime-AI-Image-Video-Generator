# Anime AI Image & Video Generator

Create your own anime characters, chat with them and get anime-style pictures. Plus a local route for anime clips with AnimateDiff and Wan 2.2.

> **What this is:** a guide to making anime characters and anime-style pictures and clips with AI.
> **What this is not:** an anime streaming site or a downloader. No episodes or links to episodes are hosted here; the only code is a small prompt builder that prints text. Last checked: December 2026.

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py -n 3
python prompt_builder.py --template clip -n 2
python prompt_builder.py --list
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## From watching to making

| Route | Best for | What you need |
| --- | --- | --- |
| [Hosted](#hosted-route-in-the-browser) | Characters you can talk to, pictures on request, short videos | A browser |
| [Local](#local-route-anime-clips-on-your-gpu) | Full control over models and anime animation | NVIDIA GPU and an evening of setup |

## Hosted route: in the browser

[Joi AI](https://dchai.in/g/github.com/ss) is a browser platform for 18+ AI characters with an **Anime** category and an anime style in its creator.

1. [Open Joi AI](https://dchai.in/g/github.com/ss) and sign up (18+).
2. Browse the **Anime** category, or open **Create AI** and choose the anime style.
3. Pick the look and personality of your character.
4. Chat, then ask for pictures in the chat; the platform also sends short videos.

### Genre presets

Every character is an adult (write 25+ in the description). The same presets are in `prompts.json`.

| Genre | Character idea | Scene for the first picture |
| --- | --- | --- |
| Isekai fantasy | Elf mage who got stuck in your world | Candle-lit library, floating spell circles |
| Cyberpunk | Hacker with neon tattoos | Rainy alley, holographic signs |
| Dark fantasy | Demon queen | Throne room, crimson fire |
| Sci-fi | Starship captain | Bridge window with a nebula |
| Slice of life | Café owner | Sunny café counter, steaming coffee |
| Sports | Pro volleyball player | Beach court at sunset |

## Local route: anime clips on your GPU

| Tool | What it does | Notes |
| --- | --- | --- |
| [AnimateDiff](https://github.com/guoyww/AnimateDiff) | Adds motion to Stable Diffusion image models | Works with anime checkpoints; short, loopable clips |
| [ComfyUI-AnimateDiff-Evolved](https://github.com/Kosinkadink/ComfyUI-AnimateDiff-Evolved) | AnimateDiff nodes for ComfyUI | The usual way to run AnimateDiff today |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) | Open-weight text-to-video and image-to-video | Animate an anime still with image-to-video; TI2V-5B runs on cards like the RTX 4090 |
| [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) | Anime image checkpoint | Make the still first, then animate it |

A simple pipeline: draw the character with an anime checkpoint in [ComfyUI](https://github.com/Comfy-Org/ComfyUI), keep the best frame, then animate it with Wan 2.2 image-to-video or AnimateDiff. Start with short, low-resolution clips; VRAM runs out fast. Read each model's license before use.

## Cost of the hosted route

Free account with limits. Premium about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026), with roughly 1,000 to 1,500 Neurons a month for pictures and videos; extra packs from about $9.99 for 500 Neurons.

## FAQ

<details>
<summary><b>Can I watch or download anime episodes here?</b></summary>

No. This repository is not a streaming site or a downloader. Use licensed streaming services for anime.
</details>

<details>
<summary><b>Can I make pictures of characters from a real anime?</b></summary>

Create original characters. Existing characters belong to their studios, and many are underage, which is never allowed for adult content.
</details>

<details>
<summary><b>Do I need a GPU?</b></summary>

Only for the local route. The hosted route runs in any browser, phone included.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with any anime streaming site. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.
