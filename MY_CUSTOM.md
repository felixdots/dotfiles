# MY_CUSTOM — 내 커스텀 인덱스

`thoughtbot/dotfiles` fork(`origin = felixdots/dotfiles`, `upstream = thoughtbot/dotfiles`)에서
**felix.s가 변경/추가한 항목만** 정리. 다음에 "이거 내가 한 거였나?" 싶을 때 **여기부터** 본다.

설치 방식: `~/dotfiles-local`은 `script/mac` **심볼릭 링크** (`/Users/felix.s/dotfiles-local -> /Users/felix.s/dotfiles/script/mac`).
설치 안내(felix.s 작성 한국어 문서): [`script/README.md`](script/README.md). thoughtbot 원본 안내는 루트 `README.md` 그대로 둠.

felix.s 커밋:
- `d93109f` 2023-12-15 fix bugs (zshrc glob 수정)
- `6ba7f13` 2023-12-15 my custom for mac 추가 (대량 추가 + keybindings.zsh 비활성화)
- `5a0127f` 2023-12-18 gitignore 변경 (gitignore.local 신설 + gitconfig.local에 excludesfile)
- `ed37cc4` 2023-12-18 스크립트 설치 안내서 수정
- `bc1a50f` 2026-05-04 zsh 환경 정비 (pyenv/uv/cargo/Antigravity, asdf 제거, jdk 자동호출 비활성화) ※ Antigravity는 이후 제거
- `493eae7` 2026-05-04 글로벌 gitignore 보강 (대량 패턴 추가, .env 제외)
- `8e99094` 2026-05-04 사내 Homebrew mirror 설정 제거
- `edfd9cd` 2026-05-04 MY_CUSTOM 인덱스 문서 추가
- `b28076d` 2026-05-04 Antigravity 제거 후속 (zshrc PATH 라인 정리)
- `9271d50` 2026-05-04 **Merge upstream/main** (4953269..317ba3a, 1년 5개월치 25 커밋)

**최근 upstream sync**: `9271d50` (2026-05-04, upstream `317ba3a`까지). 다음 sync 시 `git diff 317ba3a...upstream/main`으로 신규분만 확인 가능.

---

## 1) Upstream 파일 직접 수정 (⚠️ rebase/pull 시 충돌 주의)

`upstream/main` 대비 변경된 upstream 파일은 6개. **모두 커밋 완료 — 미커밋 변경 없음.**

| 파일 | 커밋 | 변경 | 이유 |
|---|---|---|---|
| `zshrc` | `d93109f` + `bc1a50f` + `b28076d` + `9271d50` 후처리 | (d93109f) `_load_settings()` glob `*~*.zwc(N-.)` → `*(N-.)` — zwc(컴파일 wordcode) 스킵 로직 제거. (bc1a50f) `pyenv init`, `~/.cargo/env` source 추가. (b28076d) Antigravity bin PATH 두 줄 제거. (9271d50 머지) upstream이 추가한 `${ASDF_DATA_DIR:-$HOME/.asdf}/shims` PATH 라인 **제거**(asdf 미사용 룰). homebrew shellenv 자동 감지(Apple Silicon/Intel)와 `~/.zshrc.local` source는 보존 | glob qualifier `~*.zwc`가 본인 환경에서 매칭 실패해 pre/post 스크립트 로드가 깨졌음. 추가분은 Python(pyenv)·Rust(cargo) 환경. asdf shims는 `zsh/configs/post/path.zsh`와 동일 룰로 일관 제거 |
| `zsh/configs/keybindings.zsh` | `6ba7f13` (`9271d50`에서 ours 유지) | thoughtbot 기본 바인딩 **전부 주석 처리** (`stty -ixon`, `bindkey -v`, `^A/^E/^K/^R/^P/^Y/^N/^Q/^T`, `^F` vi-cmd-mode 등). upstream이 시도한 "Fix Control-R" 1줄 변경은 ours로 거부 | thoughtbot 기본 키바인딩이 평소 흐름과 충돌. 필요한 것만 `script/mac/zsh/configs/keybindings`로 분리 |
| `gitignore` | `493eae7` | `.env` 라인 삭제 | `.env`도 프로젝트별로 추적/ignore 결정하려고 — 글로벌 ignore에서 빼는 게 안전 |
| `git_template/info/exclude` | `493eae7` | thoughtbot 주석만 있던 파일에 대량 ignore 패턴 추가 (이미지 ~30종, 영상 ~20종, 압축/실행파일/DB(orc·parquet·sqlite·mdb 등)/지리데이터(shp·gpkg·kml 등)/로그/IDE 캐시 등) | `git init` 자동 적용 글로벌 ignore. 새 레포마다 `.gitignore` 안 적어도 자주 안 들어가야 할 산출물 차단 |
| `zsh/configs/post/path.zsh` | `bc1a50f` (`9271d50`에서 ours 유지) | ASDF 로딩 블록(`$HOME/.asdf/asdf.sh` 또는 `brew --prefix asdf` 분기) 제거. upstream이 시도한 asdf 0.16.1 호환 fix는 ours로 거부 | asdf 안 씀 — pyenv/nvm/jdk 함수로 대체 |
| `zshenv` | `bc1a50f` | `export PATH="/Users/felix.s/.local/bin:$PATH"` 추가 | uv 설치 경로 |

> ⚠️ `git pull upstream main` 전에 위 파일들 충돌 가능성 확인.

---

## 2) 내 영역 — `script/mac/` (`~/dotfiles-local`로 매핑)

### 2-1. `*.local` 파일

| 파일 | 내용 |
|---|---|
| `aliases.local` | `kx=kubectx`, `kn=kubens` |
| `gitconfig.local` | `editor=mate -w` (TextMate), difftool/mergetool=`bc4` (Beyond Compare 4 @ `/usr/local/bin/bcomp`), `excludesfile=~/.gitignore.local`, alias `hist`(graph log)·`br`(branch -vv -a), credential helper=`osxkeychain`, user=`felix.s@kakaoent.com`. ⚠️ `[credentials]` 섹션은 `[credential]`의 **오타 중복** — git이 무시(무해)하지만 정리 후보 |
| `gitignore.local` | OS(`.DS_Store` 등)/패키지 아카이브/IDE(`.idea`, `.classpath`, `.settings`, `*.iml`)/빌드 산출물(`target/`) + `.claude/` (커밋 `493eae7`에서 `.vscode` 제거하고 `.claude/` 추가) |
| `git_template.local/hooks/` | **빈 디렉토리** — 내부 파일이 없어 git 추적 자체가 안 됨(untracked도 아님). rcm 배포 placeholder. 필요하면 hook 추가 후 명시적으로 add |

### 2-2. `zsh/configs/` — rcm으로 `~/.zsh/configs/`에 배포되는 개인 zsh 조각

| 파일 | 역할 |
|---|---|
| `pre/oh_my_zsh` | oh-my-zsh 로드. theme=`agnoster`, plugins=`aliases gcloud kubectl kube-ps1 bgnotify zsh-autosuggestions autojump history-search-multi-word zsh-syntax-highlighting istioctl zsh-gcloud-prompt docker` |
| `post/prompt` | agnoster `prompt_context`를 **랜덤 이모지** 15종(⚡️🔥👑😎🐸🐵🦄🌈🍻🚀💡🎉🔑🚦🌙)으로 교체 + zsh-syntax-highlighting 직접 source + `PROMPT`에 `kube_ps1` 줄 추가 + `RPROMPT`에 `$ZSH_GCLOUD_PROMPT` |
| `post/completion` | oh-my-zsh 모든 플러그인 + homebrew/시스템 zsh site-functions 경로를 한 줄 거대 `fpath=(...)`로 prepend. compinit 시 보조 completion 경로 보장 |
| `frontend` | `node@18` (homebrew Apple Silicon `/opt/homebrew/opt/node@18`) PATH/LDFLAGS/CPPFLAGS, `PNPM_HOME=~/Library/pnpm`, `NVM_DIR=~/.nvm` + homebrew nvm 로더(`/opt/homebrew/opt/nvm/nvm.sh`) |
| `gcloud` | `CLOUDSDK_PYTHON_SITEPACKAGES=1` 한 줄 (gcloud Python SDK가 site-packages 사용하도록) |
| `jdk` | `jdk <버전>` 함수 (`/usr/libexec/java_home -v$1`로 `JAVA_HOME` 세팅). 본문 마지막 `jdk 17` 자동호출은 **주석 처리**됨 (커밋 `bc1a50f`) — 수동 호출 전제로 전환 |
| `keybindings` | iTerm Option+←/→ 워드 이동: `bindkey "[D" backward-word`, `bindkey "[C" forward-word` (1번 keybindings.zsh를 비활성화한 뒤 필요한 것만 부분 복구) |
| `toolbox` | JetBrains Toolbox scripts PATH 추가 (`~/Library/Application Support/JetBrains/Toolbox/scripts`) — IntelliJ 등 CLI 실행용 |
| ~~`homebrew`~~ | (구) 사내 mirror용 `HOMEBREW_*_GIT_REMOTE`(`~/work/stuff/Homebrew/{brew,homebrew-core,homebrew-cask}`) — 커밋 `8e99094`에서 **제거됨**. 이력으로만 남김 |

---

## 3) Linux 환경 — `script/linux/` (커밋 `6ba7f13`에서 추가)

현재 머신은 mac이라 미사용. 다른 환경에서 `~/dotfiles-local`을 `script/linux`로 심링크할 때 사용.

| 파일 | 내용 |
|---|---|
| `aliases.local` | `kx=kubectx`, `kn=kubens` (mac과 동일) |
| `gitconfig.local` | alias `hist`(graph log)·`br`(branch -vv -a), `user.name=felix.s`, `user.email=felix.s@kakaoent.com` (mac처럼 difftool/credential 설정은 없음 — 필요 시 추가) |

---

## 4) 운영 규칙 (잊지 말 것)

- **upstream merge 전**: 위 1)번 표의 파일들 충돌 가능성 확인. `git fetch upstream && git diff upstream/main...HEAD --stat` → 변경 파일 list가 1)·2)·3)과 일치해야 정상.
- **새 커스텀 추가 시**: 가능하면 upstream 파일을 직접 건드리지 말고 `script/mac/zsh/configs/`(새 파일) 또는 `*.local`에 넣기. 1)번 표(=충돌 zone)를 늘리지 않기.
- **이 문서 갱신 트리거**: 1)·2)·3)에 새 파일/라인을 추가/제거할 때 **같은 커밋**에서 이 문서도 함께 갱신.
- **자동 추출 명령**(이 문서가 의심스러울 때):
  ```sh
  # felix.s가 만든 모든 커밋
  git log --author=felix.s --stat --pretty=format:'%h %ad %s' --date=short

  # upstream/main 대비 모든 변경 (1번 + 2번 + 3번을 한 번에 보고 싶을 때)
  git fetch upstream
  git diff upstream/main...HEAD --name-status
  git diff upstream/main...HEAD --stat

  # 현재 working tree의 미커밋 변경 (있어서는 안 됨 — 있다면 이 문서에 반영하거나 커밋)
  git status --short
  ```
