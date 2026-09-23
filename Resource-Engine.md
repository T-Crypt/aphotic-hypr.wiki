# Resource Engine

A desktop shell that understands the machine it runs on, and arbitrates between the workloads competing for it. No other Linux desktop shell does this. Every other thing Aphotic does (themes, bars, a launcher, a plugin platform, agent tracking) has an analogue somewhere else. Resource arbitration between desktop workloads does not. See [Why Aphotic](Why) for the problem this exists to solve.

## What it does

When two workloads want the same finite resource, Aphotic detects the contention and asks which one wins. It never decides for you, and it never kills anything.

```
Workload -> Resource Claim -> Contention -> Negotiation -> Apply -> Monitor -> Restore
```

The canonical case, live-verified: a local model holding 8226 MB of VRAM, a game registering 13386 MB through GameMode, 22376 MB against a 22108 MB safety budget. A real negotiation gets raised. You answer it. Choose **Suspend** and Ollama unloads through its own API in about 10 ms: the model steps aside, the game keeps every megabyte it asked for, nothing crashes.

## The three boundaries

The implementation enforces these; they aren't just stated intent.

1. **Nothing gets terminated.** The only stop path is a `suspendRequested` signal to the owning profile's own graceful-stop hook. A claim stays registered until its owner releases it, so the claim table keeps telling the truth even when a stop is slow or declined.
2. **The engine never touches the kernel or `sysctl`, and never probes hardware directly.** Capacity is declared by whichever domain knows how to measure it (`declareResource()`). An undeclared resource gets tracked but never arbitrated. Core itself declares nothing, so a base install can never raise a negotiation on its own.
3. **The engine never resolves a conflict on its own.** Contention produces a negotiation; you answer it. Three choices cover every case regardless of which two domains collided: `[Suspend]`, `[Keep Running]`, `[Ignore]`. Negotiations queue instead of stacking, so two conflicts can't produce two modal prompts at once.

A fourth property falls out of the design instead of needing a rule someone has to remember: it stays **dormant until claimed**. No timer, no background process, no file watch. Nothing runs and nothing costs anything until a domain actually registers a claim.

## Where it stands today

| Piece | State |
|---|---|
| Core substrate | Shipped |
| Ollama claimant | Real, live-verified on NVIDIA |
| llama-swap claimant | Real, live-verified on NVIDIA via llama-server PID adoption |
| Gaming claimant | Real, live-verified via GameMode PID adoption |
| AI-to-Gaming negotiation | Proven with both sides real |
| NVIDIA capacity detection | Hardware-verified |
| AMD capacity detection | Written to spec, not yet run on real AMD hardware |
| Intel capacity detection | Declares nothing on purpose. Intel's shared framebuffer has no separate VRAM budget to arbitrate |
| Dev / Security claimants | None yet |
| A dedicated Resource Center UI | Not built yet |

**llama-swap.** Set a llama-swap host in Settings, AI and each model it runs becomes a claim. llama-swap reports model names but not memory, so Aphotic matches each model to the llama-server process serving it and claims that process's measured VRAM, once, under the `llama-swap` owner. Choosing **Suspend** unloads the model through llama-swap's own API. A llama-swap on another machine holds no VRAM here, so it claims nothing.

**Honest limitation:** the engine stays dormant on any install without either a GPU-resident local model on NVIDIA or a game registered with GameMode. Most installs have never seen it negotiate anything. That's a roadmap gap, not a documentation one. See [Project Status](Project-Status).

## See also

- [Why Aphotic](Why) — the VRAM-crash problem that made this the flagship feature
- [Architecture](Architecture) — where the Resource Engine sits in the shell
- [Plugin System](Plugin-System) — the `profile` capability, for a plugin that wants to register its own claimant (Gaming Profile is the worked example)
