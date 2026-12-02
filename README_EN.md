# CINEMA DNA — Cinematic Image Generation and Storyboard Skill

**FANTASY / 梵想美学 · AI directing, cinematography, film look and video-generation planning**

[中文说明](README.md) · [Original repository](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3) · [Skill instructions](SKILL.md) · [Examples](#examples)

CINEMA DNA is an Agent Skill that turns a story, character, scene or reference image into cinematic stills, storyboards, shot lists and complete Chinese video prompts. It helps plan camera placement, blocking, lighting, color, film texture and continuity before organizing image or video generation through the tools available in your agent environment.

The original creator is **FANTASY / 梵想美学**. The maintained source and installation target are **[dacnay816y62-hub/cinema-dna-21x9x3](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3)**. Third-party directories may show older snapshots or copies from other collections.

## What you can make

| Your task | What the skill provides |
| --- | --- |
| **AI image generation / text-to-image** | Cinematic frame design and image-generation orchestration using an available image tool |
| **Storyboarding / shot lists** | One still, a three-shot triptych, or a nine-shot storyboard, with separately editable source frames |
| **AI directing / cinematography** | Camera placement, framing, character blocking, camera paths, focus and motivated lighting |
| **Video generation / image-to-video planning** | Complete Chinese video prompts with actions, reference roles, shot transitions, sound and ending states |
| **Film look / cinematic filters / color grading** | A visual brief for color, grain, lighting and material texture; no bundled LUT files or standalone filter engine |
| **Filmmaking / film production** | Preproduction planning that connects story, character and scene assets, shot continuity and reusable prompt handoff |

Image and video generation depend on the actual tools, accounts and capabilities available in your environment. The skill does not include a generation model, API key or video-generation service. A prompt-only request stays prompt-only.

The current workflow emphasizes Seedance 2.5 for video prompting. Other backends require capability-specific adaptation. This English guide explains the skill; the existing default delivery of video prompts remains Chinese unless the user specifies another format or language.

## Output modes

- **Single still:** one independent cinematic frame.
- **Triptych:** three independent shots plus a vertical triptych.
- **Nine-shot storyboard:** nine independent shots, three triptychs and one 3×3 overview.
- **Video-prompt package:** complete prompts grouped by story needs, with TXT and an optional copyable HTML workspace.
- **Storyboard rehearsal workspace:** an optional Beta tool for arranging assets, shot groups and prompts before generation.

The default cinematic framing target is approximately **2.39:1**. The repository name retains “21x9” as a historical identifier; exact 21:9 and 2.39:1 are different ratios. Specify exact dimensions when needed.

## Install

With the skills CLI:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

You can also [download the repository ZIP](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3/archive/refs/heads/main.zip) and install the folder containing `SKILL.md` using your agent's documented skills workflow.

The installation and invocation identifier stays **`cinema-dna-21x9x3`**. Keep the scripts, references and assets together. The [Chinese guide](README.md#安装与调用) includes the existing installation instructions and platform-specific runtime requirements.

## Quick start

After installing, try:

```text
Use $cinema-dna-21x9x3.
Turn this premise into a three-shot cinematic sequence:
“A traveler sees their hometown through the window as the train prepares to leave.”
Give complete Chinese prompts first. Define framing, camera motion, light,
film texture and continuity. Do not generate media for this prompt-only request.
```

For a storyboard:

```text
Use $cinema-dna-21x9x3 to plan a nine-shot storyboard.
A storm approaches while a village actor insists on finishing the final scene.
Keep character identity, wardrobe, props and stage geometry consistent.
Generate the independent frames using the image tool available in this environment,
then assemble the overview. Preserve each source frame for targeted revisions.
```

For a film look:

```text
Use $cinema-dna-21x9x3 to design a film look for this scene.
Describe motivated lighting, color relationships, highlight roll-off,
grain and texture in actionable terms. Keep the approved composition and identity.
Give a visual brief and prompts; no LUT file is required.
```

The agent follows your requested outputs. Having nine storyboard frames does not require nine video-generation jobs, a single long take or a fixed number of clips.

## How the workflow is organized

1. Preserve the supplied story, references and asset facts.
2. Define each shot's action, viewing position and information change.
3. Track character identity, props, spatial relationships and changing states.
4. Generate independent frames when image generation is requested and available.
5. Check continuity and revise the affected shots.
6. Write complete video prompts with reference roles, actions, camera movement, light, sound and ending states.
7. Package the requested outputs, optionally using the existing HTML workspace.

Continuity plans and text checks do not prove that the generated images or motion passed review. Actual outputs need inspection.

## Examples

- [Racing short-film case study](cases/赛车短片实战案例/README.md)
- [Triptych gallery](README.md#示例图库)
- [Storyboard rehearsal workspace](分镜预演台/README.md)
- [Video-prompt HTML workspace example](examples/分镜与提示词.html)

Download the relevant files to open local HTML workspaces; GitHub's file view displays source code.

## Source and rights

This guide points to the original project by **FANTASY / 梵想美学**. See the source repository for the current release, examples, distribution terms and asset-specific notices. The repository currently does not attach a license; no additional redistribution rights are asserted here.
