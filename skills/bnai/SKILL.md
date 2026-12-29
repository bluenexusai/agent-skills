---
name: bnai
description: BLUE NEXUS team playbooks, the required process for work in bluenexusai repositories. Use before changing anything in a bluenexusai repository (code, tests, docs, config, infrastructure), however small and even if you already know how to do it, and before planning or discussing a change that will be built. Also use whenever you create a branch, choose a PR base, commit, open or review a pull request, handle review comments or failing checks on a PR, merge, clean up worktrees, do spike work, write a Jira Story, create, link, or move Jira issues, write tests first, check that a change meets its completion criteria, change what data is collected or how a metric is counted, decide who must review a change, or write or edit a rule or skill. Not needed for questions or investigation that will not change a repository.
argument-hint: "[feature|bugfix|spike|create-story|tdd|acceptance|review|open-pr|resolve-pr|merge-pr|prune-worktrees]"
---

# 블루넥서스 팀 플레이북

이 문서는 본문을 읽는 방법만 지시합니다. 본문은 비공개 저장소 `bluenexusai/agent-skills`의 `docs/bnai/`에 있으며, 자동 업데이트를 위해 원본을 읽습니다.

## 본문 읽기

먼저 `docs/bnai/README.md`를 읽고 그 지시를 따르세요.

```sh
gh api repos/bluenexusai/agent-skills/contents/docs/bnai/README.md -H "Accept: application/vnd.github.raw"
```

- 본문의 지침이 `bluenexusai/agent-skills` 저장소 내부 파일을 가리키면 같은 방법으로 읽습니다. 설명은 `gh`를 기준으로 작성했지만, 원문을 읽을 수 있는 다른 도구를 써도 됩니다.
- 이 스킬에 인자가 주어졌으면 그 인자는 플레이북의 이름입니다. `docs/bnai/README.md`를 읽은 다음 `docs/bnai/playbooks/<인자>.md`를 읽으세요.
- 원문을 그대로 읽으세요. 웹 페이지를 가져와 요약해 주는 도구처럼 내용을 줄여서 돌려주는 도구로는 읽지 마세요.

## 읽기에 실패하면

멈추고 실패한 명령과 오류를 사용자에게 알리세요. 본문을 읽지 못한 채로 기억이나 짐작으로 단계를 진행하지 마세요.
