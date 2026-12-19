# Tin MTN

Plan, create, edit, and package Tin MTN music videos, meditation videos, Shorts, thumbnails, and social posts. Use for Tin MTN projects or when the user requests the channel’s style, from research and scripting through final export and publishing copy.

[Open the Tin MTN skill](tin-mtn/SKILL.md) · [Browse 49 optional companion skills](tin-mtn/references/skill-map.md) · [Thumbnail guide](THUMBNAIL_STYLE.md)

## Install Tin MTN

Copy the [tin-mtn folder](tin-mtn/) into your Codex skills directory so the entry point is `~/.codex/skills/tin-mtn/SKILL.md`. If you use a custom `CODEX_HOME`, use its `skills` directory. Keep the references folder beside the entry point. Back up local edits before updating.

The skill works on its own for planning and writing. It chooses relevant companions when available. External skills, renderers, fonts and service accounts are installed separately. The workflow includes Vietnamese production guidance and supports English or Vietnamese deliverables.

## Try it

> $tin-mtn Turn this approved music video into a 45-second vertical Short. Keep the original audio, add Vietnamese captions and suggest two title and cover pairs.

> $tin-mtn Build a six-card carousel from this article. Give each card a headline, one supporting fact and a visual direction. Flag any claim that needs a source.

## General YouTube workflow

The [root skill](SKILL.md) remains available separately as `youtube-video-production`. The instructions below apply to that version.

A reusable Codex skill for planning, editing, and packaging YouTube videos and Shorts. It adapts to each channel's language, audience, brand assets, and preferred tools.

## Install in Codex

Download or clone this repository. Name the resulting directory `youtube-video-production` and copy it into `~/.codex/skills/` or `$CODEX_HOME/skills/` if configured. The installed path should end in `skills/youtube-video-production/SKILL.md`. Reopen Codex if the skill does not appear.

From the directory containing the downloaded folder:

```sh
skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_root"
if [ ! -e "$skill_root/youtube-video-production" ]; then
  cp -R youtube-video-production "$skill_root/youtube-video-production"
else
  printf '%s\n' "Skill already installed. Review the existing copy before updating."
fi
```

Editing or design apps are optional. Connect or install the app you want to use when the task calls for it.

## Examples

> $youtube-video-production edit this tutorial into a 45-second Short. Keep the original narration and use the attached brand guide for captions.

> $youtube-video-production làm thumbnail, tiêu đề và mô tả tiếng Việt cho MV này. Ưu tiên tông màu trong bộ nhận diện đính kèm.

Share your source video or outline, the audience and language, the requested deliverables, and any restrictions on audio or visuals. Add your brand guide or an approved example when you have one.

## Files

- [SKILL.md](SKILL.md) defines the workflow.
- [references/production.md](references/production.md) gives editing and thumbnail examples by format.
- [references/short-video-workflow.md](references/short-video-workflow.md) provides eight Vietnamese prompt templates, from topic research to a 30-day publishing plan.
