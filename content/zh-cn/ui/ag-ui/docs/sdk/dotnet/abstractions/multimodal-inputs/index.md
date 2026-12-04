---
title: "多模态输入"
linkTitle: "多模态输入"
weight: 40
date: 2026-12-02
description: >
  在 AGUI.Abstractions 中使用带类型化 data 和 URL 来源的、按模态划分的用户输入片段。
---

> 在 AGUI.Abstractions 中使用带类型化 data 和 URL 来源的、按模态划分的用户输入片段


`AGUIUserMessage.Content` 通过 `AGUIContent` 联合接受纯文本，或有序的多模态内容片段数组。

```csharp
using System.Text.Json;
using AGUI.Abstractions;

var message = new AGUIUserMessage
{
    Id = "user-1",
    Content =
    [
        new AGUITextInputContent
        {
            Text = "Summarize this PDF and screenshot"
        },
        new AGUIImageInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/screen.png",
                MimeType = "image/png"
            }
        },
        new AGUIDocumentInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/report.pdf",
                MimeType = "application/pdf"
            }
        }
    ]
};
```

## 用户消息内容 {#user-message-content}

用户消息的 AG-UI 传输模型是 `content: string | InputContent[]`。在 .NET 中，这由 `AGUIContent` 表示。

```csharp
var plainText = new AGUIUserMessage
{
    Id = "user-1",
    Content = "Hello"
};

var parts = new AGUIUserMessage
{
    Id = "user-2",
    Content =
    [
        new AGUITextInputContent { Text = "Describe this image." },
        new AGUIImageInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/image.png",
                MimeType = "image/png"
            }
        }
    ]
};
```

`AGUIContent` 支持从 `string`、`List<AGUIInputContent>` 和 `AGUIInputContent[]` 的隐式转换，支持集合表达式，并实现 `IReadOnlyList<AGUIInputContent>` 以提供规范化读取。当存储值是字符串时，只读列表外观会将其作为单个 `AGUITextInputContent` 暴露。

## 输入内容类型 {#input-content-types}

所有内容片段都派生自 `AGUIInputContent`，并使用 JSON `type` 鉴别符。

| C# 类型 | JSON `type` | 属性 |
| - | - | - |
| `AGUITextInputContent` | `text` | `text` |
| `AGUIImageInputContent` | `image` | `source`、可选 `metadata` |
| `AGUIAudioInputContent` | `audio` | `source`、可选 `metadata` |
| `AGUIVideoInputContent` | `video` | `source`、可选 `metadata` |
| `AGUIDocumentInputContent` | `document` | `source`、可选 `metadata` |
| `AGUIBinaryInputContent` | `binary` | `mimeType`、可选 `id`、`url`、`data`、`filename` |

### 文本 {#text}

```csharp
var text = new AGUITextInputContent
{
    Text = "What issue do you see in this UI?"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"text"` | 内容鉴别符 |
| `Id` | `id` | `string?` | 可选的片段标识符 |
| `Text` | `text` | `string` | 文本内容 |
| `Metadata` | `metadata` | `JsonElement?` | 可选元数据，例如搜索命中的来源和标题 |

### 媒体片段 {#media-parts}

图像、音频、视频和文档都派生自 `AGUIMediaInputContent`。

```csharp
var image = new AGUIImageInputContent
{
    Source = new AGUIInputContentUrlSource
    {
        Value = "https://example.com/ui.png",
        MimeType = "image/png"
    },
    Metadata = JsonDocument.Parse("""{"detail":"high"}""").RootElement.Clone()
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"image"`、`"audio"`、`"video"` 或 `"document"` | 内容鉴别符 |
| `Id` | `id` | `string?` | 可选的片段标识符 |
| `Source` | `source` | `AGUIInputContentSource` | 数据、URL 或提供方文件来源 |
| `Metadata` | `metadata` | `JsonElement?` | 可选的按模态划分的元数据 |

当服务端将 AG-UI 请求适配到 Microsoft.Extensions.AI 时，`AGUIChatMessageExtensions.AsChatMessages()` 会将数据来源映射为 `DataContent`，URL 来源映射为 `UriContent`，文件来源映射为 `HostedFileContent`（句柄变为 `FileId`；`Provider` 在那里没有对应项，会在此转换中丢弃，但它可以通过 JSON 和 protobuf 往返）。来源 MIME 类型会保留；当 URL 来源省略 `mimeType` 时，`UriContent` 会从 URL 推断。如果 URL 没有可识别的扩展名，规范鉴别符会提供 `image/*`、`audio/*` 或 `video/*`，以免丢失模态信息。

完整的 `metadata` 值会保留在 MEAI 内容的 `AdditionalProperties["metadata"]` 键下，包括对象形状的值。对于内联数据，字符串形式的 `metadata.filename` 属性也会赋给 `DataContent.Name`，以便支持文件的提供方接收到文件名。

在客户端方向，`AsAGUIMessages(jsonSerializerOptions)` 会根据 MIME 类型将 `DataContent` 和 `UriContent` 映射为规范的媒体片段，并把它们的 `AdditionalProperties` 序列化为片段的 `metadata`。当 `metadata.filename` 尚不存在时，`DataContent.Name` 会作为 `metadata.filename` 包含在内。

### 二进制 {#binary}

`AGUIBinaryInputContent` 表示任意二进制输入片段。

```csharp
var binary = new AGUIBinaryInputContent
{
    MimeType = "application/octet-stream",
    Data = "AAECAwQ=",
    Filename = "payload.bin"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"binary"` | 内容鉴别符 |
| `MimeType` | `mimeType` | `string` | MIME 类型 |
| `Id` | `id` | `string?` | 可选的二进制标识符 |
| `Url` | `url` | `string?` | 可选的二进制 URL |
| `Data` | `data` | `string?` | 可选的内联 base64 数据 |
| `Filename` | `filename` | `string?` | 可选的文件名 |

## 来源类型 {#source-types}

媒体输入片段使用 `AGUIInputContentSource`，这是一个基于鉴别符的层次结构，JSON 字段为 `type`。

### 数据来源 {#data-source}

对内联 base64 负载使用 `AGUIInputContentDataSource`。`mimeType` 必填。

```csharp
var source = new AGUIInputContentDataSource
{
    Value = "iVBORw0KGgo...",
    MimeType = "image/png"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"data"` | 来源鉴别符 |
| `Value` | `value` | `string` | 内联 base64 负载 |
| `MimeType` | `mimeType` | `string` | 负载 MIME 类型 |

### URL 来源 {#url-source}

对 HTTP(S) URL 或 data URL 使用 `AGUIInputContentUrlSource`。`mimeType` 可选。

```csharp
var source = new AGUIInputContentUrlSource
{
    Value = "https://example.com/meeting.wav",
    MimeType = "audio/wav"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"url"` | 来源鉴别符 |
| `Value` | `value` | `string` | URL 或 data URL |
| `MimeType` | `mimeType` | `string?` | 可选的 MIME 类型 |

### 文件来源 {#file-source}

对已经存在于模型提供方那里的字节使用 `AGUIInputContentFileSource`——OpenAI 或 Anthropic 的文件 ID、Gemini 的文件 URI。不会获取任何内容，`Value` 是不透明的：将它交给签发它的提供方，或丢弃该片段。`provider` 和 `mimeType` 是可选的。

```csharp
var source = new AGUIInputContentFileSource
{
    Value = "file-abc123",
    Provider = "openai",
    MimeType = "application/pdf"
};
```

| C# 属性 | JSON 字段 | 类型 | 描述 |
| - | - | - | - |
| `Type` | `type` | `"file"` | 来源鉴别符 |
| `Value` | `value` | `string` | 提供方的句柄，与签发时完全一致 |
| `Provider` | `provider` | `string?` | 签发者，例如 `"openai"`、`"anthropic"`、`"google"` |
| `MimeType` | `mimeType` | `string?` | 可选的 MIME 类型 |

## 常见用例 {#common-use-cases}

### 视觉问答 {#visual-qa}

```csharp
var message = new AGUIUserMessage
{
    Id = "q1",
    Content =
    [
        new AGUITextInputContent
        {
            Text = "What issue do you see in this UI?"
        },
        new AGUIImageInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/ui.png",
                MimeType = "image/png"
            },
            Metadata = JsonDocument.Parse("""{"detail":"high"}""").RootElement.Clone()
        }
    ]
};
```

### 音频转写 {#audio-transcription}

```csharp
var message = new AGUIUserMessage
{
    Id = "q2",
    Content =
    [
        new AGUITextInputContent
        {
            Text = "Transcribe this recording."
        },
        new AGUIAudioInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/meeting.wav",
                MimeType = "audio/wav"
            }
        }
    ]
};
```

### 混合媒体比较 {#mixed-media-comparison}

```csharp
var message = new AGUIUserMessage
{
    Id = "q3",
    Content =
    [
        new AGUITextInputContent
        {
            Text = "Compare the screenshot with the spec."
        },
        new AGUIImageInputContent
        {
            Source = new AGUIInputContentDataSource
            {
                Value = "iVBORw0KGgo...",
                MimeType = "image/png"
            }
        },
        new AGUIDocumentInputContent
        {
            Source = new AGUIInputContentUrlSource
            {
                Value = "https://example.com/spec.pdf",
                MimeType = "application/pdf"
            }
        }
    ]
};
```

> [!TIP]
>
> 对于仅含文本的简单轮次，使用纯字符串 `Content`。当顺序很重要，或用户消息在文本之外还包含媒体时，使用多模态片段。

---

> 原文：[AG-UI 官方文档](https://docs.ag-ui.com/sdk/dotnet/abstractions/multimodal-inputs)
