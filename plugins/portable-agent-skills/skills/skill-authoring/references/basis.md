# どの判断を何で確かめるか

- [OpenAI Developers](https://developers.openai.com/blog/eval-skills) §1：結果・過程・スタイル・効率のうち重要な検査を先に決める。[Cookbook](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) の Existing skill instructions / reference / script で変更先を分ける。
- [Agent Skills 作成](https://agentskills.io/skill-creation/best-practices) は実務の修正からの抽出、[発動](https://agentskills.io/skill-creation/optimizing-descriptions) は似た負例と検証用入力、[品質](https://agentskills.io/skill-creation/evaluating-skills) は旧版との比較。
- [OpenAI の実物](https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md) は作業の壊れやすさに合った具体性。[Anthropic の実物](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) は比較の作り方。各製品に固有のコマンドや委任権限は移植しない。
- [Hermes 公式・Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) の Progressive Disclosure：一覧・本文・参照資料の段階。[Vercel の Next.js 課題](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) は未発動を観測した一例であって、別環境での発動率ではない。
