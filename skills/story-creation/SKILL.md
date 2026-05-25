---
name: story-creation
description: This skill should be used when the user asks to "写小说", "编剧本", "故事创作", "帮我写个故事", "创作一个短篇", "设计故事结构", "写对白", "设计人物", or requests story creation based on Robert McKee's methodology.
---

# 故事创作工程化管道

本 skill 是一个**三 Agent 协作的故事创作管道**，基于罗伯特·麦基虚构艺术三部曲（《故事》《对白》《人物》）的完整方法论。

## 管道架构

```
用户需求
    ↓
┌──────────────────────────────┐
│  Agent 1: story-designer     │  前期设计
│  输入：用户的故事需求          │
│  输出：设计概要 (design-brief) │
└──────────┬───────────────────┘
           ↓ 设计概要
┌──────────────────────────────┐
│  Agent 2: story-writer       │  中期写作
│  输入：设计概要                │
│  权限：可读取 ${CLAUDE_PLUGIN_ROOT}/references/
│  输出：完整故事稿本            │
└──────────┬───────────────────┘
           ↓ 设计概要 + 稿本
┌──────────────────────────────┐
│  Agent 3: story-reviewer     │  验收评审
│  输入：设计概要 + 稿本         │
│  输出：验收报告 + 修改指令     │
│  不合格 → 打回 Agent 1 或 2  │
└──────────────────────────────┘
```

## Pipeline Execution

### Step 1: Gather requirements

Confirm with the user:
- Story direction/type/theme (e.g., family reconciliation, suspense, romance, coming-of-age)
- Length (micro <1000 words / short 1000-5000 words / medium 5000+)
- Any specific scenes, characters, or emotional tendencies

If the user says "anything is fine", select a classic design (Archplot) without further inquiry.

### Step 2: Launch story-designer agent

Use the Agent tool to launch `story-designer`. Pass the user's requirements as the task description. Save output to `design-brief.md`.

```
Agent: story-designer
Prompt: [User's story requirements]
Save output to: design-brief.md
```

### Step 3: Launch story-writer agent

After story-designer completes, read `design-brief.md`, then use the Agent tool to launch `story-writer`. Paste the complete design brief into the prompt. **Instruct the writer to consult `${CLAUDE_PLUGIN_ROOT}/references/` for methodological references when needed.**

```
Agent: story-writer
Prompt: Write the story draft based on the following design brief. For any methodological questions, consult ${CLAUDE_PLUGIN_ROOT}/references/ for detailed guidance and examples.
[Paste complete design-brief.md content]
Save output to: story-draft.md
```

### Step 4: Launch story-reviewer agent

After story-writer completes, use the Agent tool to launch `story-reviewer`. Provide both the design brief and the story draft.

```
Agent: story-reviewer
Prompt: Review the following story draft against the design brief.
Design brief: [Paste design-brief.md]
Story draft: [Paste story-draft.md]
Save output to: review-report.md
```

### Step 5: Process review results

Read `review-report.md`:

- **Pass**: Present the final story to the user.
- **Return to Designer**: Feed reviewer's suggestions back to story-designer, redesign, then return to Step 3.
- **Return to Writer**: Feed reviewer's suggestions back to story-writer, revise, then return to Step 4.

**Maximum two loops** to prevent infinite rewriting. After two loops, present the result regardless of review outcome.

## Agent Invocation Rules

All agents must use `run_in_background: false` (foreground execution) to ensure sequential pipeline progression.

## Reference Files (shared across skill and agents)

Reference files are located at `${CLAUDE_PLUGIN_ROOT}/references/`. They are shared resources used by both the orchestrator skill and all three agents. Do NOT inline reference content into agent prompts — only provide the directory path.

| File | Content (technique count) | Used by |
|------|--------------------------|---------|
| `story-design.md` | Story structure: values, events, scenes, beats, sequences, acts, story triangle, inciting incident, gap, progressive complications, act/crisis design, climax/resolution, antagonist principle (4 layers), exposition, set-piece scenes, point-of-no-return, turning point 4 effects, foreshadowing 3-layer, emotional alternation, dilemma 3-party framework, 3 interest strategies, exposition-as-ammunition, plus self-check checklist (16 techniques) | Designer, Writer |
| `character-design.md` | Characters: characterization vs true character, four selves, 12 inner motivations, 6 dimension types, defining dimension, character arc (6 types), 4-step character design (prepare/reveal/change/complete), 2 creation paths (outside-in self-story interview, inside-out character writing), 8 protagonist qualities, 7 foil functions, 5 empathy balancing techniques, cast design solar system, narrator types, complete workflow checklist (13 sections) | Designer, Writer |
| `scene-writing.md` | Scene writing: inside-out method (with Chinatown demo), gap creation method, 6-step scene analysis, scene design principles, exposition-in-scene release, visual-first writing, self-check checklist (7 techniques) | Writer |
| `dialogue-design.md` | Dialogue: dialogue as action, 3-sphere model, text vs subtext, behavior vs action, beat structure, 4 conflict levels with dialogue density, 3 functions, 6 conflict types, character-specific dialogue profiles, 3 sentence structures (suspense/accumulation/balanced), on-the-nose detection, desire 5-dimension spectrum, revision 6-step, flaw checklist (11 techniques) | Designer, Writer |
| `examples.md` | End-to-end case studies: Chinatown scene breakdown, Barbara job-hunt sequence, good/bad comparisons for inciting incident, scene design, dialogue, antagonist, exposition, character dimensions, cast design, plus quick reference (5 major sections) | Designer, Writer, Reviewer |

## Output Presentation

Present to the user in this order:
1. **Story text** (from story-draft.md)
2. **Design brief** (from design-brief.md, presented as a collapsed summary table)
3. **Review report** (from review-report.md, noting which issues were fixed)
