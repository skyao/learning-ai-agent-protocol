---
title: "多模态输入"
linkTitle: "多模态输入"
weight: 40
date: 2026-12-02
description: >
  在 @ag-ui/core 中使用带类型化 data/url 来源的、按模态区分的用户输入片段。
---

> 在 @ag-ui/core 中使用带类型化 data/url 来源的、按模态区分的用户输入片段

`UserMessage.content` 接受纯文本，或一个有序的多模态内容片段数组。

```typescript
import { UserMessage } from "@ag-ui/core"

const message: UserMessage = {
  id: "user-1",
  role: "user",
  content: [
    { type: "text", text: "Summarize this PDF and screenshot" },
    {
      type: "image",
      source: {
        type: "url",
        value: "https://example.com/screen.png",
        mimeType: "image/png",
      },
    },
    {
      type: "document",
      source: {
        type: "url",
        value: "https://example.com/report.pdf",
        mimeType: "application/pdf",
      },
    },
  ],
}
```

## 来源类型 {#source-types}

使用 `source.type` 描述载荷的交付方式：

* `data`：内联 base64 载荷，`mimeType` 必填
* `url`：HTTP(S) 或 data URL，`mimeType` 可选

## 常见用例 {#common-use-cases}

### 视觉问答 {#visual-qa}

```typescript
{
  id: "q1",
  role: "user",
  content: [
    { type: "text", text: "What issue do you see in this UI?" },
    {
      type: "image",
      source: { type: "url", value: "https://example.com/ui.png", mimeType: "image/png" },
      metadata: { detail: "high" },
    },
  ],
}
```

### 音频转写 {#audio-transcription}

```typescript
{
  id: "q2",
  role: "user",
  content: [
    { type: "text", text: "Transcribe this recording." },
    {
      type: "audio",
      source: { type: "url", value: "https://example.com/meeting.wav", mimeType: "audio/wav" },
    },
  ],
}
```

### 混合媒体比较 {#mixed-media-comparison}

```typescript
{
  id: "q3",
  role: "user",
  content: [
    { type: "text", text: "Compare the screenshot with the spec." },
    {
      type: "image",
      source: { type: "data", value: "iVBORw0KGgo...", mimeType: "image/png" },
    },
    {
      type: "document",
      source: { type: "url", value: "https://example.com/spec.pdf", mimeType: "application/pdf" },
    },
  ],
}
```

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/js/core/multimodal-inputs)
