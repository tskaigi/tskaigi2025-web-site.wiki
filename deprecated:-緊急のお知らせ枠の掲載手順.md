> [!CAUTION]
> 緊急のお知らせ枠の掲載手順は現在メンテナンスされていません。

## 概要

何か緊急でWebサイトにお知らせを掲載する必要がある場合は以下の手順で公開してください。

## 作業手順

### 1. 緊急のお知らせ枠を表示する

[/src/components/OnTheDaySection/index.tsx](https://github.com/tskaigi/tskaigi2025-web-site/blob/develop/src/components/OnTheDaySection/index.tsx)の[18行目あたり](https://github.com/tskaigi/tskaigi2025-web-site/blob/c091d928bd6a550d0c63604fe6e4ce5254156e40/src/components/OnTheDaySection/index.tsx#L18-L19C29)の`isVisible`を`true`に変更する。

### 2. 緊急のお知らせの内容を更新する

[/src/components/OnTheDaySection/index.tsx](https://github.com/tskaigi/tskaigi2025-web-site/blob/develop/src/components/OnTheDaySection/UrgentAnnouncement/index.tsx)の内容を更新してください。

現在はダミーのテキストが仮で入っているため、掲載する時には削除してください。

お知らせしたいテキスト情報をCautionコンポーネントで囲んでください。

```ts
<Caution>
  ダミーの緊急のお知らせです。
</Caution>
```

文章の中でリンクを使用したい場合、LinkTextコンポーネントを使用します。

```ts
<Caution>
  ダミーの緊急のお知らせです。詳細は
  <LinkText href="https://example.com" target="_blank">
    こちら
  </LinkText>
  をご覧ください。
</Caution>
```

文章を全てリンクとして扱う場合もCautionコンポーネントで囲む必要がある点に注意してください。

```ts
<Caution>
  <LinkText href="https://example.com" target="_blank">
    ダミーの緊急のお知らせです。
  </LinkText>
</Caution>
```
