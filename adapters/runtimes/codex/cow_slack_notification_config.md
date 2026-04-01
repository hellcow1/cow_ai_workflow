# Codex Slack Notification Config

## 목적

Codex 런타임에서 v2 Jira 워크플로가 Slack 알림을 보낼 때의 기본 대상을 정의한다.

## 기본 대상

- Slack 채널: `#ai-codex`
- Channel ID: `C0AP088707M`

## 발송 원칙

- Jira 코멘트를 먼저 남긴다.
- 사용자가 직접 확인해야 하는 상태일 때만 짧게 알림을 보낸다.
- 자동 진행 가능한 상태에는 알림을 보내지 않는다.
- 메시지는 길게 쓰지 않고, 이슈 키와 확인 필요 사항만 짧게 적는다.

## 현재 운영 메모

- 현재는 개인 DM이 아니라 채널 알림 기준으로 둔다.
- 나중에 사용자별 DM으로 전환하려면 `cow_user_attention_notification_policy`와 runtime notifier 구현을 함께 조정한다.
