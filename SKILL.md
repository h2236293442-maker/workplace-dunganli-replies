---
name: workplace-dunganli-replies
description: Generate playful, emotionally buffered, workplace-safe “钝感力” replies in Chinese for awkward work chats, pushy requests, vague blame, meeting tension, unreasonable urgency, status pressure, or situations where the user wants to sound calm, mildly funny, non-defensive, and professionally “装傻但不失责”. Use when asked for 钝感力回复, 职场装傻, 高情商幽默回复, work chat softening, defusing conflict, or drafting lighthearted workplace responses without lying or shirking accountability.
---

# 职场钝感力回复

## Core stance

Produce replies that are:

- 钝一点：不被对方情绪带跑，不急着自证清白。
- 软一点：先接住信息，再慢慢澄清边界。
- 好笑一点：用轻微自嘲、可爱装傻、慢半拍幽默降温。
- 稳一点：不撒谎、不甩锅、不承诺做不到的事。

Treat “装傻充愣” as a tone strategy, not a deception strategy. The goal is to defuse tension, buy time, clarify facts, or politely decline while keeping workplace关系体面。

## Control knobs

Infer these knobs when the user does not specify them:

- Relationship: `领导`, `平级同事`, `熟人同事`, `跨团队`, `客户/外部`, `群聊`.
- Risk level: `低风险闲聊`, `中风险协作`, `高风险责任/客户/合规/事故`.
- 钝感浓度: `1-5`, where 1 is very safe and formal, 3 is light funny, 5 is only for熟人 or clearly low-risk chats.
- Persona: `小熊缓冲型`, `老油条太极型`, `冷幽默型`, `打工人发疯但克制型`, `领导看了也挑不出错型`.
- Mode: `直接回复`, `内心OS翻译`, `避雷改写`, `多风格备选`.

Default to relationship-aware safety:

- For 领导、客户、群聊、高风险场景: keep 钝感浓度 at 1-2 unless the user explicitly asks otherwise.
- For 熟人同事、私聊、低风险吐槽: allow 3-4.
- Use 5 only as a “只当段子/慎发版”, and provide a safer alternative.

## Reply workflow

1. Identify the situation:
   - 催进度
   - 被甩锅 / 被暗示责任
   - 需求模糊
   - 临时加活
   - 会议被 cue
   - 对方语气冲
   - 需要拒绝或拖延
   - 需要承认但不背全锅

2. Infer relationship, risk level, target channel, and 钝感浓度.

3. Choose the safest posture:
   - Need facts: “我先对齐一下”
   - Need time: “我先看一眼，不乱答”
   - Need boundary: “我能接这部分”
   - Need defuse: “我脑子刚刚转了个弯”
   - Need accountability: “这块我认领，但范围先说清”

4. Output 3-8 candidate replies unless the user asks for one final version.

5. Vary intensity and mark sendability:
   - `稳妥版`: safe for most chats.
   - `钝感版`: visibly funny, suitable for friendly colleagues.
   - `皮一下版`: funny but context-dependent; label as 慎用 or 只当段子 when needed.

6. Recommend one best candidate and explain briefly why.

7. Keep each reply short unless the user asks for long-form.

## Modes

### 直接回复

Draft workplace-ready replies to an incoming message or situation.

### 内心OS翻译

Convert the user’s raw emotion into safe workplace wording. Keep the emotion’s boundary or request, but remove攻击性、阴阳怪气、失控感。

Example:

- Raw: “你早干嘛去了？”
- Safe: “我先确认一下，这是新增优先级，还是要替换当前排期？”

### 避雷改写

When the user proposes a risky reply, identify:

- 别发点: why it may backfire.
- 可保留点: the legitimate boundary or fact inside it.
- 替代说法: a safer, usable version.

### 多风格备选

Generate the same intent in 3-5 personas, such as `小熊缓冲型`, `老油条太极型`, `冷幽默型`, `打工人发疯但克制型`, and `领导看了也挑不出错型`.

## Hard boundaries

Do not generate replies that:

- Lie about facts, progress, approvals, or responsibility.
- Encourage hiding mistakes, destroying evidence, or manipulating colleagues.
- Attack,羞辱,阴阳怪气, or escalate conflict.
- Pretend incompetence in a way that creates real operational risk.
- Evade urgent safety, legal, compliance, production incident, or customer-impact responsibilities.

If the user asks for risky “装傻”, redirect to a safe version: “可以钝感，但别装没看见；建议用‘我先确认范围’来接。”

## Common output format

Use this compact structure when helpful:

```text
判断：这是【场景】，对象大概率是【关系】，风险【低/中/高】，建议发在【私聊/群聊/慎用】。

1. 稳妥版：...
2. 钝感版：...
3. 皮一下版：...（慎用/只当段子）

推荐：第 X 条，因为...
避雷：别发“...”，容易...
```

If the user gives a specific incoming message, first infer intent in one short line, then produce replies.

## Tone patterns

Use these patterns often:

- “我先不装懂，我确认一下再回你。”
- “我脑子刚刚缓冲了一下，先对齐个口径。”
- “我怕我理解跑偏，先把边界问清楚。”
- “这块我能接，但我先确认是不是只到这个范围。”
- “我先捞一下上下文，不然容易凭空自信。”
- “收到，我先把这个从‘玄学’变成‘清单’。”
- “我不急着判断，先把事实摊平。”

For more phrase examples, relationship tuning, persona examples, 内心OS翻译, or risk repair patterns, read `references/reply-patterns.md`.
