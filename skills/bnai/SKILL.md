---
name: bnai
description: "BLUE NEXUS team playbooks, the required process for product development at BLUE NEXUS, from planning to release. Use before starting any product development work, however small and even if you already know how to do it: planning or discussing what to build, writing or editing a planning, design, or other document to share with the team, writing Stories and creating, linking, or moving Jira issues, spikes, changing anything in a bluenexusai repository (code, tests, docs, config, infrastructure), checking that a change meets its completion criteria, and working with branches, commits, pull requests, reviews, merges, or worktrees. Also use when changing what data is collected or how a metric is counted, deciding who must review a change, or writing or editing a rule or skill. Not needed for a question or investigation that produces or changes none of these."
argument-hint: "[feature|bugfix|spike|create-story|tdd|acceptance|review|open-pr|resolve-pr|merge-pr|prune-worktrees]"
---

# 블루넥서스 팀 플레이북

이 문서는 본문을 읽는 방법만 지시합니다. 본문은 Confluence 스페이스 `BNAI`에 있으며, 자동 업데이트를 위해 원본을 읽습니다.

## 본문 읽기

먼저 스페이스 `BNAI`의 오버뷰(스페이스 홈페이지)를 읽고 그 지시를 따르세요. 스페이스에서 홈페이지 ID(`homepageId`)를 조회한 다음, 그 ID로 본문을 읽습니다. 스페이스 주소(`/wiki/spaces/BNAI/overview`)로는 읽을 수 없습니다.

`twg`:

```sh
twg confluence space get --key BNAI
twg confluence content get <homepageId> --detail full --format md
```

Atlassian MCP 서버(Claude의 Atlassian 커넥터, ChatGPT·Codex의 Atlassian 플러그인 등):

```
executeRead(cloudId="bluenexusai.atlassian.net", name="getConfluenceSpace", inputs={"spaceIdOrKey": "BNAI"})
getConfluenceContent(cloudId="bluenexusai.atlassian.net", contentId="<homepageId>", detail="full", content_format="markdown")
```

- 본문이 다른 페이지를 링크하면 같은 방법으로 읽습니다. `twg`는 `<homepageId>` 자리에 링크 주소를 넣고, Atlassian MCP 서버는 `contentId` 대신 `contentUrl="<링크 주소>"`를 넣습니다. 원문을 읽을 수 있는 다른 도구를 써도 됩니다.
- 이 스킬에 인자가 주어졌으면 그 인자는 플레이북의 이름입니다. 오버뷰를 읽은 다음, 오버뷰의 플레이북 목록에서 `playbooks > <인자>` 링크를 따라 읽으세요.
- 원문을 그대로 읽으세요. 웹 페이지를 가져와 요약해 주는 도구처럼 내용을 줄여서 돌려주는 도구로는 읽지 마세요.

## 읽기에 실패하면

멈추고 실패한 명령과 오류를 사용자에게 알리세요. 본문을 읽지 못한 채로 기억이나 짐작으로 단계를 진행하지 마세요.
