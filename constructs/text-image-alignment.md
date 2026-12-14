---
id: text-image-alignment
title: "Image generation performance: text-image alignment"
aliases: [prompt alignment, image-text consistency]
page_type: construct
template_version: "0.3"
fields: [computer-vision, generative-ai]

broader: [image-generation-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [hessel2021]
---

# Image generation performance: text-image alignment

> Whether an image shows what its text says, or the text describes what the image shows.

## 1. Definition
The correspondence between an image and a text, such as a generated image and its prompt, or an image and its caption [hessel2021].

## 2. Boundaries
Not image quality: a blurry image can match its prompt, and a beautiful one can miss it.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
Usually scored by a model that embeds images and text together.
<!-- generated:metrics:start -->
- [CLIPScore](../metrics/clipscore.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Captioning and text-to-image evaluation [hessel2021].

## 6. Sources
- [hessel2021]: CLIPScore.

## Open questions and review notes
- None yet.
