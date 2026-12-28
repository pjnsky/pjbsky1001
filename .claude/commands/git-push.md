---
description: 변경사항을 확인한 뒤 커밋하고 GitHub에 푸시
argument-hint: "[커밋 메시지 (선택)]"
disable-model-invocation: true
---

현재 저장소의 변경사항을 커밋하고 푸시한다. 사용자가 준 커밋 메시지(비어 있으면 직접 작성): $ARGUMENTS

## 1. 상태 확인

- `git status --short --branch`, `git remote -v`, `git log --oneline -5`를 실행한다.
- Git 저장소가 아니거나 `origin`이 없으면 멈추고, 리포 URL을 물어본다. 임의로 `git init`이나 `git remote add`를 하지 않는다.
- detached HEAD 상태이거나 merge/rebase가 진행 중이면 멈추고 알린다.
- 푸시 대상은 현재 브랜치다. 브랜치를 바꾸지 않는다.

## 2. 커밋 (변경사항이 있을 때만)

1. `git diff HEAD`와 추적되지 않은 파일 목록으로 변경 내용을 확인한다. 아직 커밋이 없는 저장소라면 `git diff`와 `git diff --cached`를 쓴다.
2. 비밀 정보로 보이는 파일(`.env*`, `*.pem`, `*.key`, `id_ed25519*`, `id_rsa*`, `.ssh_temp/`, `credentials*.json` 등)이나 코드에 적힌 토큰·비밀번호가 있으면 커밋하지 말고 멈춘 뒤, `.gitignore` 추가를 제안한다. 비밀 값 자체는 출력하지 않는다.
3. `git add -A` 대신 확인한 파일만 경로를 지정해 `git add -- <파일>`로 추가한다.
4. `git diff --cached --stat`으로 확인하고 커밋한다. 메시지는 아래 컨벤션을 따르고, 사용자가 준 메시지가 있으면 그대로 쓴다.

## 3. 푸시

변경사항이 없었더라도, 이전에 푸시하지 못한 커밋이 있으면 푸시한다.

- 업스트림이 있으면: `git log --oneline @{u}..HEAD`로 확인하고, 커밋이 있으면 `git push`
- 업스트림이 없으면: `git push -u origin HEAD`
- 커밋할 것도 푸시할 것도 없으면 "변경사항 없음"이라고 알리고 끝낸다.

푸시가 실패하면:

- **원격에 새 커밋이 있어 거부됨:** 강제 푸시하지 않는다. 상황을 설명하고 `git pull --rebase`를 할지 물어본다.
- **인증 실패:** 아래 SSH 설정을 안내한다.
- `--force`, `--no-verify`, `StrictHostKeyChecking=no`는 쓰지 않는다.

## 4. 결과 보고

브랜치, 커밋 해시와 메시지, 푸시 성공 여부를 짧게 알린다. 실패했으면 오류 내용을 그대로 보여준다.

## 커밋 메시지 컨벤션

`<이모지> <변경 내용 요약>` 형식으로, 실제 변경 내용을 구체적으로 쓴다.

| 이모지 | 용도 |
|--------|------|
| ✨ | 새 기능 |
| 🐛 | 버그 수정 |
| 🎨 | UI/스타일 |
| 🔧 | 설정/기타 |
| 📝 | 문서 |
| 🚀 | 배포 |
| ♻️ | 리팩토링 |
| 🗑️ | 삭제 |

## SSH 설정 안내 (인증 실패 시, macOS)

사용자가 직접 실행하도록 안내한다. 키는 프로젝트 폴더가 아닌 `~/.ssh/`에 둔다. 이미 `~/.ssh/id_ed25519`가 있으면 새로 만들지 않고 기존 키를 쓴다.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub
```

1. 복사된 공개키를 GitHub > Settings > SSH and GPG keys에 등록한다.
2. `~/.ssh/config`에 아래 내용을 추가한다.

   ```
   Host github.com
     AddKeysToAgent yes
     UseKeychain yes
     IdentityFile ~/.ssh/id_ed25519
   ```

3. `ssh -T git@github.com`으로 접속을 확인한다. 처음 접속할 때 나오는 지문은 GitHub 공식 문서의 값과 비교한 뒤 승인한다.
4. 원격 주소가 HTTPS라면 `git remote set-url origin git@github.com:<사용자>/<리포>.git`으로 바꾼다.
