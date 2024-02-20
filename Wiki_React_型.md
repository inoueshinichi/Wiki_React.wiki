# 型
+ React TypeScript CheatSheetで検索
+ 

## 参考
+ 
+ 

## イベント型
| 型 | 内容 |
| :-- | :-- |
| AnimationEvent | CSS Animation |
| ChangeEvent | `<input>`,`<select>`,`<textarea>` |
| ClipEvent | copy, paste, cut |
| CompositionEvent | ユーザ以外のイベント. e.g. ブラウザ, PC, ポップアップ |
| DragEvent | drag & drop |
| FocusEvent | フォーカス ON/OFF |
| FormEvent | フォームへの値の変化, フォーカス, submitなど |
| InvalidEvent | Inputの入力失敗 |
| KeyboardEvent | キーボードイベント |
| MouseEvent | マウスイベント |
| PointerEvent | 様々なデバイスからの入力、タッチなどのイベント |
| TouchEvent | タッチデバイス限定の入力イベント |
| TransitionEvent | CSS Transition イベント |
| UIEvent | 次の基底クラス. MouseEvent, TouchEvent, PointerEvent |
| WheelEvent | マウススクロールイベント |
| SyntheticEvent | すべてのイベントの基底クラス |
+ TypeScriptではInputEventが存在しない. 代わりにKeyboardEventを利用する.

## React.ReactMouseEvent 
+ `React.ReactMouseEvent<T, NativeMouseEvent>`の型定義

ラッパーマウスイベント
```
// index.d.ts

interface MouseEvent<T=Element, 
                     E=NativeMouseEvent> extends UIEvent<T, E> 
{
  altKey: boolean;
  button: number;
  buttons: number;
  clientX: number;
  clientY: number;
  ctrlKey: boolean;

  getModifierState(key: string): boolean;
  
  metaKey: boolean;
  movementX: number;
  movementY: number;
  pageX: number;
  pageY: number;
  relatedTarget: EventTarget | null;
  screenX: number;
  screenY: number;
  shiftKey: boolean;
} 
```

ネイティブマウスイベント
```
// lib.dom.d.ts

interface MouseEvent extends UIEvent
{
  readonly altKey: boolean;
  readonly button: number;
  readonly buttons: number;
  readonly clientX: number;
  readonly clientY: number;
  readonly ctrlKey: boolean;
  readonly metaKey: boolean;
  readonly movementX: number;
  readonly movementY: number;
  readonly offsetX: number;
  readonly offsetY: number;
  readonly pageX: number;
  readonly PageY: number;
  readonly relatedTarget: EventTarget | null;
  readonly screenX: number;
  readonly screenY: number;
  readonly shiftKey: boolean;
  readonly x: number;
  readonly y: number;

  getModifierState(keyArg: string): boolean;

  /@ deplicated @/
  init MouseEvent(~)
}  
```

