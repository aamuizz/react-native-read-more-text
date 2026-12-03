# React Native Read More Text

[![npm version](https://img.shields.io/npm/v/@amuizz/read-more-text?color=0e75b6)](https://www.npmjs.com/package/@amuizz/read-more-text)
[![npm downloads](https://img.shields.io/npm/dm/@amuizz/read-more-text?color=0e75b6)](https://www.npmjs.com/package/@amuizz/read-more-text)
[![GitHub stars](https://img.shields.io/github/stars/aamuizz/react-native-read-more-text?style=flat&color=0e75b6)](https://github.com/aamuizz/react-native-read-more-text/stargazers)
![TypeScript](https://img.shields.io/badge/TypeScript-ready-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-iOS%20%7C%20Android-lightgrey)

A lightweight, inline **"read more / read less"** text component for React Native. It truncates long text to the number of lines you choose and adds a tappable toggle at the end of the last line, so users can expand and collapse the text in place.

Written in TypeScript, works with both TypeScript and JavaScript, and runs on React Native CLI and Expo projects.

<p align="center">
  <img src="https://user-images.githubusercontent.com/33664562/184545189-81c3baa3-f59d-4228-975f-23409274e2b8.gif" alt="Read more text demo" width="320" />
</p>

## ✨ Features

- **Inline toggle:** the "more" / "less" link sits at the end of the text, not on a separate line
- **Any number of lines:** collapse to 1, 2, 3 or more lines with `numberOfLines`
- **Fully customizable:** set your own labels, styles and spacing for both states
- **Only when needed:** the toggle appears only if the text actually overflows
- **iOS and Android:** handles each platform's text layout behavior for you
- **TypeScript types included**, and works with Expo out of the box
- **No extra native dependencies:** built only on React Native's `Text`

## 📦 Installation

```bash
npm install @amuizz/read-more-text
```

or with yarn

```bash
yarn add @amuizz/read-more-text
```

No linking or native setup is needed.

## 🚀 Usage

### Basic

```tsx
import React from 'react';
import { View } from 'react-native';
import ReadMoreText from '@amuizz/read-more-text';

export default function Example() {
  return (
    <View>
      <ReadMoreText numberOfLines={2}>
        Lorem Ipsum is simply dummy text of the printing and typesetting industry.
        Lorem Ipsum has been the industry's standard dummy text ever since the 1500s,
        when an unknown printer took a galley of type and scrambled it to make a type specimen book.
      </ReadMoreText>
    </View>
  );
}
```

### Custom labels and styles

```tsx
<ReadMoreText
  numberOfLines={3}
  style={{ fontSize: 15, lineHeight: 22, color: '#333' }}
  readMoreText="Read more"
  readLessText="Show less"
  readMoreStyle={{ color: '#0e75b6', fontWeight: '600' }}
  readLessStyle={{ color: '#888' }}
  readMoreSpace={2}
>
  {post.description}
</ReadMoreText>
```

### Passing `Text` props

Any other prop is passed to the underlying React Native `Text` component:

```tsx
<ReadMoreText numberOfLines={2} selectable testID="post-body">
  {longText}
</ReadMoreText>
```

## ⚙️ Props

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `string` | — | **Required.** The text to display. Must be a plain string. |
| `numberOfLines` | `number` | `1` | Number of lines to show while collapsed. |
| `style` | `StyleProp<TextStyle>` | — | Style for the main text. |
| `readMoreText` | `string` | `"more"` | Label shown while the text is collapsed. |
| `readLessText` | `string` | `"less"` | Label shown while the text is expanded. |
| `readMoreStyle` | `StyleProp<TextStyle>` | `{ color: "black" }` | Style for the "more" label. |
| `readLessStyle` | `StyleProp<TextStyle>` | `{ color: "black" }` | Style for the "less" label. |
| `readMoreSpace` | `number` | `1` | Number of spaces before the "more" label. |
| `readLessSpace` | `number` | `1` | Number of spaces before the "less" label. |
| `...props` | `TextProps` | — | Any other prop is passed to the underlying `Text`. |

## 🛠️ How it works

The component measures the rendered text with React Native's `onTextLayout`. If the text needs more lines than `numberOfLines`, it cuts it to fit, adds an ellipsis and appends the "more" label. Tapping the label shows the full text with a "less" label to collapse it again. On iOS, a hidden zero-height copy of the text is rendered to measure the full line count.

## 📝 Notes

- `children` must be a plain string. Nested `Text` elements or other components are not supported.
- If the text fits within `numberOfLines`, no toggle is shown.

## 🤝 Contributing

Issues and pull requests are welcome. If you find a bug or want a feature, please [open an issue](https://github.com/aamuizz/react-native-read-more-text/issues).

## 📄 License

ISC © [Abdul Muizz](https://www.abdulmuizz.com)

---

If this package helps you, please give the repo a ⭐. It really helps!
