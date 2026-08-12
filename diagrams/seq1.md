```mermaid
sequenceDiagram
  participant レビューAPI
  participant 審査
  participant 顧客
  participant Web
  participant 通知

  レビューAPI->>審査: 禁止語を判定する
  顧客->>Web: レビューを投稿する
  Web->>レビューAPI: POST /reviews
  レビューAPI->>通知: 著者へ通知する
```
