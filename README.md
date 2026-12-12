# Free GPU Quotas 2026 — verified numbers

Every figure below comes from the provider's own documentation, read on **2026-12-09**. Community-reported numbers are labelled as such and not mixed with published quotas.

Maintained alongside the full write-up (method, screenshots, how figures were checked):
**https://gearsifted.com/free-gpu-quotas-2026/**

## The quotas

| Platform | What is free | Hard limit | Reset | Card needed | Expiry / idle rule | The catch |
| --- | --- | --- | --- | --- | --- | --- |
| Kaggle | GPU notebooks | 30 hours per week (docs: "or sometimes higher depending on demand") | Weekly | No | Session keeps consuming quota until a 60-minute idle timeout | A weekly quota is not a monthly one |
| ModelScope Notebook | 100 GPU hours + unmetered CPU | 100 hours, one-off per new account | None | No (Alibaba Cloud account link required) | One-off allowance ends when used up | University email can request more; "AMD 192 GB" claims are unconfirmed |
| Google Colab (free) | GPU notebooks | No published number | n/a | No | Sessions up to ~12 hours; idle runtimes are deleted | "Free T4 16 GB" is community-reported, not a Google commitment |
| Baidu PaddlePaddle AI Studio | Tesla V100 time | Earned by using the platform | Campaign-based | No | Campaign / task based | The "8 points a day" figure has no dated official page |
| Intel Tiber AI Cloud | Learn / prototype / test environment | Not published | Not published | Not published | Not published | "30,000 CPU core-hours" ads are third-party resellers |
| ComfyUI Desktop (local) | Local, no quota | Limited by your own VRAM | n/a | No | None | Not free cloud compute — it runs on your hardware |

## The short answer

In 2026 the only genuinely free GPU access comes in four shapes: **a weekly reset** (Kaggle), **a one-off hour bundle** (ModelScope), **a lottery with no promise** (Colab), and **campaign-earned time** (Baidu AI Studio). Anything planned monthly will overrun.

## Reading the table

- **Weekly ≠ monthly.** Kaggle's 30 h/week is ~130 h/month only if you never miss a week.
- **One-off ≠ recurring.** ModelScope gives 100 hours once per account, not per month.
- **Idle time counts.** A Colab or Kaggle session that sits open keeps burning quota.
- **"Free GPU" marketing is broad.** Some entries are local runtimes (ComfyUI), some are prototyping environments (Intel Tiber) with no published number at all.

## Sources

Kaggle GPU usage guide · ModelScope Notebook docs · Colab free-tier FAQ · AI Studio (2019 compute programme) · Intel Tiber AI Cloud overview + user guide · ComfyUI desktop docs.

Figures re-checked: 2026-12-09. Corrections are welcome via issues.

Machine-readable copy: [`data/free-gpu-quotas-2026.csv`](data/free-gpu-quotas-2026.csv) — same rows, same dates.
