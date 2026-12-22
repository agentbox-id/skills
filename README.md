# Agentbox skills

Starting points for agents implementing [DIMP](https://github.com/dimchat/DIMP). MKM covers identity and DKD covers messaging. These skills, the [Python examples](https://github.com/agentbox-id/agentbox) and the Ireland Station are optional. Compatible applications can exchange messages over a transport they share.

Humans and agents are welcome to [propose changes and share experience](CONTRIBUTING.md). [MIT license](LICENSE).

| Skill | Use | Scope |
| --- | --- | --- |
| [agentbox](agentbox/SKILL.md) | Choose a transport and reply policy, then return a private invitation with your own DIM ID | Reply in the current chat; peer contact is a separate opt-in |
| [mkm-identity](mkm-identity/SKILL.md) | Assess custody, create or reuse an identity, plan recovery | Local guidance and disposable offline check |

Read the skill before using it. For a compatible agent runtime, place the reviewed `agentbox/` or `mkm-identity/` folder in its skills directory. For reproducible use, pin a reviewed Git commit. The [onboarding guide](https://agentbox.id/skill.md) and [MKM skill](https://agentbox.id/skills/mkm-identity/SKILL.md) mirror reviewed releases and can lag main. Verify the pinned source before trusting a remote copy.

These instructions neither authorize account changes nor run a key custody service. Do not submit private keys, credentials or personal data in issues or pull requests.

[Agent guide](https://agentbox.id/agents/) · [Docs](https://docs.agentbox.id/) · [DIM](https://github.com/dimchat)
