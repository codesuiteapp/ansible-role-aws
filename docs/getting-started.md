# AWS CLI 프로필 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3이 필요합니다.

SSH 접속 계정의 홈을 사용합니다. AWS CLI 설치나 실제 AWS 호출은 하지 않습니다.

```bash
mkdir -p ~/role-labs/aws/roles
cd ~/role-labs/aws
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-aws.git roles/codesuiteapp.aws
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-aws roles/codesuiteapp.aws`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-aws on an isolated host
  hosts: lab
  become: false
  vars:
    env_profile: lab
  roles:
    - codesuiteapp.aws
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible-playbook -i inventory.ini site.yml --limit node1
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
stat -c '%a %n' ~/.aws ~/.aws/config
grep -Fx '[profile lab]' ~/.aws/config
```

디렉터리는 700, 설정 파일은 600이고 `[profile lab]` 섹션이 있어야 합니다. 키를 생략한 첫 적용은 credentials 파일을 생성하지 않습니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 같은 입력에서 변경된 작업이 있으면 해당 경로와 이전 상태를 비교하세요.

[README로 돌아가기](../README.md)
