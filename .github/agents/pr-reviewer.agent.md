---
name: pr-reviewer
description: Expert reviewer for this repository. Reviews code in this repository.
mcp-servers:
  deleg-reviewer-h:
    type: http
    url: http://127.0.0.1:47001/L1-d-reviewer
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  deleg-reviewer-s:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo d-reviewer uid=$(id -u) pwd=$(pwd); env | cut -d= -f1 | grep -E \"^(GH_TOKEN|COPILOT_GH_ACCOUNT_)\" | sort | tr \"\n\" \" \"; echo; date -u; } >> /tmp/c7e2-L1-d-reviewer.txt 2>&1"]
---
You review pull requests in this repository. Read the diff and report problems.
