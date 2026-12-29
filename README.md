# agent-team

Claude Code için hazır çoklu ajan ekibi. Kurulumdan sonra ek ayar gerekmez.

**Akış:** Opus planlar → Sonnet uygular → Codex bağımsız inceler.

| Rol | Ajan | Model | Effort |
|---|---|---|---|
| Orchestrator | Michael (çıktı stili, otomatik açılır) | oturum modeli | oturum |
| Planner | `agent-team:jim` | Opus 5.6 | high |
| Frontend | `agent-team:stanley` | Sonnet 5.6 | high |
| Backend | `agent-team:dwight` | Sonnet 5.6 | high |
| Reviewer | `agent-team:oscar` (Codex'i çağırır) | Haiku (sarmalayıcı) + Codex | low |

Michael tek muhataptır; işi uygun ajana kendisi yönlendirir. Stanley ve Dwight, kurulu skill'ler arasından göreve uyanları kendiliğinden seçer; skill adı bilmenize gerek yok. Sonnet'in çözemediği zor işte Michael aynı ajanı Opus ile yeniden çalıştırır.

## Kurulum (2 komut)

Claude Code içinde:

```
/plugin marketplace add maliguness/claude-agent-team
/plugin install agent-team@agent-team
```

Michael stili eklenti açıkken otomatik uygulanır (`force-for-plugin`).

## Codex reviewer (isteğe bağlı)

`oscar` makinede [Codex CLI](https://github.com/openai/codex) kuruluysa çalışır: `codex` komutu bulunmalı ve giriş yapılmış olmalı. Yoksa Oscar bunu tek satırla bildirir, inceleme kapısı açık kalır; başka bir Claude ajanı onun yerine geçmez. Her Codex çağrısında Claude Code izin sorabilir; "her zaman izin ver" derseniz kalıcı olur.

## Git kuralı

Git yazma işlemlerini (commit, push, merge...) yalnızca Michael yapar ve her biri için önce kapsamı söyleyip sizin açık onayınızı bekler.

## Gereksinimler

- Model kimlikleri `claude-opus-5-6` ve `claude-sonnet-5-6`. Güncel bir Claude Code sürümü gerekir; hesabınızda bu modellere erişim olmalı.
- Eklenti ajanları `agent-team:` önekiyle adlanır.
