# AWS CLI 프로필 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `env_profile` | default | 영문자, 숫자, 점, 밑줄, 하이픈 조합입니다. 기본 프로필의 섹션은 [default], 그 외는 [profile 이름]입니다. |
| `aws_id` / `aws_key` | 미정의 | 비어 있지 않은 두 값을 Vault로 함께 전달합니다. 생략하면 기존 키를 보존합니다. |
| `dev_aws_id` / `stg_aws_id` / `prd_aws_id` | 빈 문자열 | 값이 있을 때만 zshenv의 환경별 export 행을 root 권한으로 갱신합니다. |
| `zshenv` | 미정의 | 환경별 ID를 사용하면 대상에 존재하는 파일의 절대 경로를 명시합니다. |

[기본 변수](../defaults/main.yml)

[README로 돌아가기](../README.md)
