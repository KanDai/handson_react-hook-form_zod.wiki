## イントロダクション

ChatGPTに聞いてみた

[React Hook Form](https://react-hook-form.com/)

react-hook-form は、React ベースのフォームを簡単に管理するためのライブラリです。このライブラリは、フォームのデータ管理、バリデーション、およびエラーハンドリングを効率的に実装するのに役立ちます。

[Zod](https://zod.dev/)

Zod は、型安全なスキーマ検証と TypeScript 型の生成を行うためのライブラリです。JavaScript や TypeScript でのデータ検証のニーズに対応することを目的としています。Zod は、データ検証の過程で生成される型を TypeScript の型システムと統合することで、型安全を確保するのが特徴です。

Zod の主な特徴は以下のとおりです：

型安全: Zod のスキーマは TypeScript 型を生成するため、検証されるデータの形状を確実に把握できます。
カスタムバリデータ: 独自のバリデーションロジックを追加することができます。
エラーメッセージ: 人間が読める形式のエラーメッセージを生成します。
柔軟性: オプショナルなフィールド、配列、オブジェクトなど、様々なデータ構造の検証をサポートします。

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

```App.tsx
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

React Hook Formのバリデーションを使ってみます。

useFormの返り値で `formState: { errors }` も受け取るようにします。 `errors` 以外にも色々取れます。

```App.tsx
const {
    register,
    handleSubmit,
    formState: { errors },
} = useForm<FormInput>()
```

`register`　に対してバリデーションルールを設定してエラーの表示も追加します。
例えば、名前は必須で20文字以内というルールだと以下のように書きます。

```App.tsx
<label className="flex flex-col space-y-1">
    <div className="text-sm font-bold mb-1">お名前</div>
    <input
        type="text"
        {...register('name', {
            required: true,
            maxLength: 20,
        })}
        className="text-gray-800 mt-4 rounded-md border py-2 px-3"
        placeholder="例）山田 太郎"
    />
    {errors?.name?.type === 'required' && (
        <div className="text-red-500 pl-1 pt-1 text-xs">
            お名前は必須です
        </div>
    )}
    {errors?.name?.type === 'maxLength' && (
        <div className="text-red-500 pl-1 pt-1 text-xs">
            お名前は20文字以内で入力してください
        </div>
    )}
</label>
```

この状態で、名前を空欄にして送信ボタンを押すとエラーが表示されます。

![PixelSnap 2023-08-17 at 11 13 26](https://github.com/KanDai/handson_react-hook-form_zod/assets/3655103/49707800-6350-4f50-899d-618ea7ec4b1d)

他の項目にも以下のようなルールでバリデーションを設定してみましょう。

* メールアドレス： 必須 / メールアドレス形式(/.+@.+\..+/)
* 年齢：　18-99まで / 数字のみ(/[0-9]+/)
* お問い合わせ内容： 必須
* 個人情報の取り扱いへの同意： 必須

正規表現がとても雑なので実際の案件では真似しないでください。

以下に参考例を記載します。

<details>
  <summary>参考例</summary>
  
```App.tsx
<form
    method="post"
    onSubmit={handleSubmit(onSubmit)}
    className="flex flex-col space-y-10"
>
    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">お名前</div>
        <input
            type="text"
            {...register('name', {
                required: true,
                maxLength: 20,
            })}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
            placeholder="例）山田 太郎"
        />
        {errors?.name?.type === 'required' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                お名前は必須です
            </div>
        )}
        {errors?.name?.type === 'maxLength' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                お名前は20文字以内で入力してください
            </div>
        )}
    </label>
    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">メールアドレス</div>
        <input
            type="text"
            {...register('email', {
                required: true,
                pattern: /.+@.+\..+/,
            })}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
            placeholder="例）mail@example.com"
        />
        {errors?.email?.type === 'required' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                メールアドレスは必須です
            </div>
        )}
        {errors?.email?.type === 'pattern' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                メールアドレスの形式で入力してください
            </div>
        )}
    </label>

    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">年齢</div>
        <input
            type="text"
            {...register('age', {
                min: 18,
                max: 99,
                pattern: /[0-9]+/,
            })}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
        />
        {(errors?.age?.type === 'min' ||
            errors?.age?.type === 'max') && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                18歳以上99歳以下で入力してください
            </div>
        )}
        {errors?.age?.type === 'pattern' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                数字で入力してください
            </div>
        )}
    </label>

    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">
            お問い合わせ内容
        </div>
        <textarea
            {...register('content', {
                required: true,
            })}
            className="h-36 border px-2 py-1"
        ></textarea>
        {errors?.content?.type === 'required' && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                お問い合わせ内容は必須です
            </div>
        )}
    </label>

    <div className="flex flex-col items-center space-y-1">
        <div className="flex flex-row items-center space-x-2">
            <label className="flex flex-row items-center space-x-2">
                <input
                    type="checkbox"
                    {...register('agree', {
                        required: true,
                    })}
                    value="true"
                    className="h-5 w-5"
                />
                <p>個人情報取り扱いに同意する</p>
                {errors?.agree?.type === 'required' && (
                    <div className="text-red-500 pl-1 pt-1 text-xs">
                        個人情報取り扱いに同意する必要があります
                    </div>
                )}
            </label>
        </div>
    </div>
    <button
        type="submit"
        disabled={false}
        className="bg-slate-800 hover:bg-slate-600 rounded px-4 py-2 text-white  disabled:bg-gray-300 md:self-center"
    >
        送信する
    </button>
</form>
```
</details>

## Zodを使ったバリデーションスキーマの定義

Zodを使ってみます。

`src/schema/form.ts` というファイルを作って以下のように定義します

```form.ts
import { z } from 'zod'

export const FormInputSchema = z.object({
    name: z
        .string()
        .min(1, { message: 'お名前は必須です' })
        .max(20, { message: 'お名前は20文字以内で入力してください' }),
    email: z
        .string()
        .min(1, { message: 'メールアドレスは必須です' })
        .email({ message: 'メールアドレスの形式で入力してください' }),
    age: z
        .number({
            invalid_type_error: '年齢は数値で入力してください',
        })
        .min(18, { message: '18歳以上99歳以下で入力してください' })
        .max(99, { message: '18歳以上99歳以下で入力してください' }),
    content: z.string().min(1, { message: 'お問い合わせ内容は必須です' }),
    agree: z.literal('true', {
        errorMap: () => ({
            message: '個人情報取り扱いに同意する必要があります',
        }),
    }),
})
export type FormInputType = z.infer<typeof FormInputSchema>
```

## バリデーションの統合

React Hook Formと統合します。
`App.tsx` で以下を読み込みます。

```App.tsx
import { zodResolver } from '@hookform/resolvers/zod'
import { FormInputSchema, FormInputType } from './schema/form'
```

`useForm` を以下のようにします。

```App.tsx
const {
    register,
    handleSubmit,
    formState: { errors },
} = useForm<FormInputType>({
    resolver: zodResolver(FormInputSchema),
})
```

`register` に書いていたバリデーションルールを削除します。エラーもタイプ毎に書いていたものが必要なくなるのでスッキリかけます。

```App.tsx
<label className="flex flex-col space-y-1">
    <div className="text-sm font-bold mb-1">お名前</div>
    <input
        type="text"
        {...register('name')}
        className="text-gray-800 mt-4 rounded-md border py-2 px-3"
        placeholder="例）山田 太郎"
    />
    {errors.name && (
        <div className="text-red-500 pl-1 pt-1 text-xs">
            {errors.name.message}
        </div>
    )}
</label>
```

他の項目も修正して試してみましょう。

※　年齢のところをオプショナルにするのが上手くいかなかったのでわかる人教えてください

<details>
  <summary>参考例</summary>

```App.tsx
<form
    method="post"
    onSubmit={handleSubmit(onSubmit)}
    className="flex flex-col space-y-10"
>
    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">お名前</div>
        <input
            type="text"
            {...register('name')}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
            placeholder="例）山田 太郎"
        />
        {errors.name && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                {errors.name.message}
            </div>
        )}
    </label>
    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">メールアドレス</div>
        <input
            type="text"
            {...register('email')}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
            placeholder="例）mail@example.com"
        />
        {errors.email && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                {errors.email.message}
            </div>
        )}
    </label>

    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">年齢</div>
        <input
            type="text"
            {...register('age', { valueAsNumber: true })}
            className="text-gray-800 mt-4 rounded-md border py-2 px-3"
        />
        {errors.age && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                {errors.age.message}
            </div>
        )}
    </label>

    <label className="flex flex-col space-y-1">
        <div className="text-sm font-bold mb-1">
            お問い合わせ内容
        </div>
        <textarea
            {...register('content')}
            className="h-36 border px-2 py-1"
        ></textarea>
        {errors.content && (
            <div className="text-red-500 pl-1 pt-1 text-xs">
                {errors.content.message}
            </div>
        )}
    </label>

    <div className="flex flex-col items-center space-y-1">
        <div className="flex flex-row items-center space-x-2">
            <label className="flex flex-row items-center space-x-2">
                <input
                    type="checkbox"
                    {...register('agree')}
                    value="true"
                    className="h-5 w-5"
                />
                <p>個人情報取り扱いに同意する</p>
                {errors.agree && (
                    <div className="text-red-500 pl-1 pt-1 text-xs">
                        {errors.agree.message}
                    </div>
                )}
            </label>
        </div>
    </div>
    <button
        type="submit"
        disabled={false}
        className="bg-slate-800 hover:bg-slate-600 rounded px-4 py-2 text-white  disabled:bg-gray-300 md:self-center"
    >
        送信する
    </button>
</form>
```

</details>

## 時間があれば

色々いじってみてください