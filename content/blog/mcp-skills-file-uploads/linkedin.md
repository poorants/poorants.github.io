MCP 서버 하나에 도구 128개를 올려 두고도, 스킬은 플러그인으로 따로 배포하고 파일은 일회용 URL과 curl로 우회해 왔습니다.

11월 24일 Anthropic이 발표한 Skills over MCP, File Uploads, Tasks, Elicitation은 그동안 에이전트에게 맡겨 만든 우회 네 가지와 하나씩 짝이 맞았습니다. 특히 File Uploads 초안은 우리가 쓰던 업로드 우회와 흐름이 거의 같았습니다. 아직 Go SDK에 구현이 없어 업그레이드는 보류했지만, SDK에 들어오는 대로 우회를 걷어내고 서버 하나로 합치면 새 개발자의 환경 준비에서 플러그인 단계가 통째로 빠집니다.

우회별로 무엇을 무엇으로 바꿀지, 왜 지금은 기다리는지 정리했습니다.

👉 https://pelicanlife.dev/blog/mcp-skills-file-uploads/

#MCP #ClaudeCode #AIAgent #DeveloperExperience #AgentSkills
