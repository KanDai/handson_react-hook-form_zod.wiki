Welcome to the handson_react-hook-form_zod wiki!

## イントロダクション

説明

## セットアップ

```
// インストール
npm install

// 開発環境立ち上げ
npm run dev
```

ローカルサーバーが立ち上がって http://localhost:5173/ で以下の画面が表示されればOKです。

![PixelSnap 2023-08-17 at 09 40 43](https://github.com/KanDai/handson_react-hook-form_zod/assets/3655103/b0202edf-112a-48fe-8855-b246ca247539)

## React Hook Formを使ったフォームの作成

### React Hook Formの基本的な使い方

`App.tsx` の先頭にライブラリの読み込みと型定義を追加します。

```App.tsx
import { useForm, SubmitHandler } from 'react-hook-form'

type FormInput = {
    name: string
    email: string
    age?: number
    content: string
    agree: boolean
}
```

`App` 関数の先頭に `useForm` とsubmit時の処理を追加しておきます。

```App.tsx
function App() {
    const { register, handleSubmit } = useForm<FormInput>()

    const onSubmit: SubmitHandler<FormInput> = (data) => console.log(data)

    // 省略
}
```

`form` の `onSubmit` の処理を追加した処理に置き換えます。

```App.tsx
<form
    method="post"
    onSubmit={handleSubmit(onSubmit)}
    className="flex flex-col space-y-10"
>
```

入力項目をReact Hook Formの項目として登録していきます。
`name` 属性のところを `{...register('name')}` のようにします。

```
<input
    type="text"
    {...register('name')}
    className="text-gray-800 mt-4 rounded-md border py-2 px-3"
    placeholder="例）山田 太郎"
/>
```

名前以外の項目も同じように変更してみましょう。

一通り終わったら入力して `送信する` を押してみましょう。以下のようにconsoleに入力した値が表示されていればOKです。

![PixelSnap 2023-08-17 at 10 30 08](https://github.com/KanDai/handson_react-hook-form_zod/assets/3655103/1a8287b5-b7c5-462a-ae24-18b3c8c0d7db)

### バリデーションの設定とエラーメッセージの表示

React Hook Formの基本的な使用法とフォームのセットアップ
フォームフィールドの作成とバリデーションの設定


## Zodを使ったバリデーションスキーマの定義

Zodの導入と基本的な概念の解説
フォームの各フィールドに対するZodスキーマの定義

## バリデーションの統合

React Hook FormとZodの連携方法の解説
フォームの送信ボタンを押した際のバリデーション処理の実装
エラーメッセージの表示

## 時間があれば