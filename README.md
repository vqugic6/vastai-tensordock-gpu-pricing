# Vast.ai vs TensorDock: which is cheaper per GPU hour, do you need a full VM, and what the $0.14 RTX 4090 listings leave out (verified price table)

On the cheapest listings, Vast.ai undercuts TensorDock on every card both of them rent. An RTX 4090 starts at $0.14/hr against $0.35, an A100 80GB SXM4 at $0.40 against $1.80, an H100 80GB SXM at $1.73 against $2.25. Those are "from" prices read off each site on 2 December 2026 for Vast.ai and 17 October 2026 for TensorDock. The number that decides most rentals sits above them: Vast.ai's median RTX 4090 is $0.47/hr, and its median H100 SXM is $2.40/hr, higher than TensorDock's $2.25 starting price.

Both are marketplaces, not clouds with a fixed price list. Independent hosts set the rates, listings change hourly, and a "from" price is one machine out of hundreds. What follows is the verified numbers side by side, why the floor price is rarely the price you actually pay, the one genuine product difference (a KVM virtual machine versus a Docker container), and two facts about TensorDock's ownership that its own site does not mention.

> **Most readers should rent on Vast.ai.** It has the deeper catalogue per card (635 live RTX 4090 offers, 941 RTX 5090s, 63 H100 SXM), a CLI, Python SDK and REST API, and three rental modes instead of one. Budget $0.47/hr for a 4090 and $0.80/hr for an A100 80GB unless you are willing to bet a run on a low-reliability host.
> 👉 [Check live Vast.ai GPU prices and availability](https://cloud.vast.ai/?ref_id=893641)

## GPU prices side by side

Neither service sells "plans". You rent a specific card from a specific host, so the table is organised by GPU rather than by tier. Vast.ai columns show a median across all live offers plus the single lowest offer; TensorDock shows the "from" price its site advertises.

| GPU | Vast.ai median | Vast.ai lowest | TensorDock from | Rent on Vast.ai |
| --- | --- | --- | --- | --- |
| RTX 4090 24GB (SDXL, LoRA, small-model inference) | $0.47/hr (635 offers) | $0.14/hr | $0.35/hr | [RTX 4090 listings](https://cloud.vast.ai/?ref_id=893641) |
| RTX 5090 32GB (larger image batches, 7B–14B inference) | $0.73/hr (941 offers) | $0.39/hr | not published | [RTX 5090 listings](https://cloud.vast.ai/?ref_id=893641) |
| L40S 48GB (LLM inference, rendering) | $0.73/hr (93 offers) | $0.33/hr | not published | [L40S listings](https://cloud.vast.ai/?ref_id=893641) |
| A100 80GB SXM4 (fine-tuning, scientific work) | $0.80/hr (72 offers) | $0.40/hr | $1.80/hr | [A100 80GB listings](https://cloud.vast.ai/?ref_id=893641) |
| H100 80GB SXM (multi-GPU training, large inference) | $2.40/hr (63 offers) | $1.73/hr | $2.25/hr | [H100 SXM listings](https://cloud.vast.ai/?ref_id=893641) |
| B200 192GB (frontier training) | $8.63/hr (23 offers) | $6.25/hr | not listed | [B200 listings](https://cloud.vast.ai/?ref_id=893641) |

Read the columns carefully, because they are not the same measurement. Vast.ai's $0.14, $0.39 and $1.73 are the cheapest single live offer at the moment of the check; its medians are what a typical rental costs. TensorDock's $0.35, $1.80 and $2.25 are advertised starting prices. So on RTX 4090, Vast.ai's median of $0.47 is still above TensorDock's advertised floor of $0.35, which means a 4090 rental can be cheaper on TensorDock if you find an offer at that price. On A100 80GB SXM4, the gap runs the other way and is wide even at the median: $0.80 against $1.80. On H100 SXM, Vast.ai's median is $2.40 and its floor is $1.73, so the answer depends on which listing you land.

Two more caveats on the TensorDock side. Its A100 80GB figure sits on a page table marked "Last Updated: July 24, 2024", so it is the oldest number in this article. And TensorDock has published nothing for RTX 5090, L40S or B200; its homepage showed no Blackwell data-centre GPUs when checked in October 2026, while Vast.ai lists B200 from $6.25/hr across 23 offers.

## The $0.14 RTX 4090 is a real listing. It is also a coin flip.

Vast.ai's price distribution for the 4090 runs from $0.14 at the floor to a $0.47 median, with the 10th percentile at $0.39. Most of those 635 offers sit near $0.39–0.47. The floor is a handful of machines whose hosts have priced aggressively, and price is not the only thing that varies: each offer carries the GPU model, host reliability score, location, bandwidth and hourly rate, and the reliability score is the field worth reading before you click rent.

Third-party scoring puts numbers on the trade-off. In a 2026 comparison, Vast.ai scores 70/100 overall with 88 for hourly price, 90 for workload interfaces and 88 for supply breadth, but 55 for host reliability, 62 for documentation and 58 for community support. The same review notes that the cheapest offers often come from hosts with weaker reliability scores, that the same job can land on very different hardware and network from one run to the next, and that support is a small team whose usual fix for a failing host is to rent a different machine. Documentation on how to pick a reliable host, or how to debug a fault on the host side, is thin.

That is the honest version of "Vast.ai is cheaper". It is cheaper because you are choosing among hundreds of independent sellers of varying quality, and the platform gives you the score to judge them with rather than a guarantee.

👉 [Compare offers with host reliability scores shown](https://cloud.vast.ai/?ref_id=893641)

## Three rental modes, and one of them can pause mid-run

Vast.ai lets you rent the same machine in three ways, and the choice matters more than a few cents of hourly rate.

**On-demand** holds the machine at the host's listed rate for the rental period, with resources guaranteed and data persisted when the instance is stopped. The offer card shows a maximum duration, and when that contract ends the host may extend it or stop the instance. You cannot switch an instance's type after renting, though you can convert an on-demand instance into a reserved one.

**Interruptible** is a bid. Vast.ai's own docs describe it as often 50% or more below on-demand, and it can be paused when someone outbids you or rents the same machine on demand. Your data is preserved while paused, the instance stops functioning, and it resumes automatically when priority returns. Anything long-running on an interruptible instance needs checkpointing; the docs say this directly.

**Reserved** is not a separate listing you rent. You rent on demand, then prepay for that instance from its card, with discounts up to 50% depending on how long you commit. Credits are locked to that specific instance, and partial refunds exist if you cancel early.

TensorDock's model is simpler and less forgiving: billing is prepaid, the balance drains while servers run, and at zero the servers are deleted. Set up a top-up before a multi-day job. There is no free tier on either platform, and TensorDock requires a $5 minimum deposit.

## Container or a real virtual machine?

This is the difference that decides some workloads outright. Every TensorDock rental is a KVM virtual machine with root access and your own drivers, and Windows 10 images sit alongside the Linux ones. Each VM gets a static IP with every port open. At Core Compute locations there is network storage, so a stopped VM can restart on any server in that site with the same GPU model. Docker comes preinstalled on templates, and spot instances, cloud-init and an API cover automation.

Vast.ai launches a Docker container by default, with a VM option, and gives you SSH, Jupyter and a web console to get in. The automation surface is broader: a `vastai` CLI, a Python SDK, a REST API, a SkyPilot backend, plus serverless inference endpoints and dedicated clusters for teams that want less variance between runs. The catalogue runs from RTX 3060 up to H100, H200 and B200, with a Secure Cloud tier that only lists certified data-centre hosts alongside individual sellers.

What Vast.ai does not offer is a managed Kubernetes or Ray layer, and there is no managed storage product. If your stack assumes either, you are building it yourself on top of rented machines.

So the split is clean. Windows desktop work, GPU-accelerated remote desktops, Adobe apps or anything that needs your own kernel drivers points to TensorDock, and nothing on Vast.ai replaces it. Pipelines that call an API, jobs launched from a Python script, SkyPilot-managed experiments or a serverless inference endpoint point to Vast.ai. TensorDock's integration list, checked against its docs in September 2026, is REST API plus cloud-init: no official Terraform provider, no Python SDK, no managed Kubernetes.

👉 [Launch a Vast.ai instance from the CLI, SDK or API](https://cloud.vast.ai/?ref_id=893641)

## Two things about TensorDock its homepage does not say

**It has changed owners twice in under a year, and the site mentions neither.** Voltage Park acquired TensorDock in March 2025, with the founder moving to run Voltage Park's on-demand business and the marketplace continuing under its own name. Voltage Park then merged with Lightning AI in January 2026, and the platform is being integrated. TensorDock's own pages say nothing about either event. That matters if you are choosing a provider partly on corporate stability: Voltage Park is not an independent alternative to TensorDock, it is the same owner. Other signals point the same way. The GitHub organisation dates from October 2021 but its last public push was April 2025, and the legal page was last updated June 2024.

**The 99.99% uptime figure is a requirement placed on hosts, not an availability commitment to you.** TensorDock vets hosts and removes the ones that miss the standard, and its supply deliberately mixes certified data centres with converted mining rigs. Experience therefore varies by listing, which is the same structural property that makes Vast.ai's cheap offers uneven. Vast.ai's answer to that problem is a per-host reliability score in the listing table plus a Secure Cloud tier of certified facilities; TensorDock's is host vetting plus a headline uptime number.

One thing to discount entirely: TensorDock's own comparison page, last updated 6 July 2024 and carrying a disclaimer that it does not guarantee its information is accurate, claims Vast.ai has no uptime standard, a 10 Mbps minimum bandwidth and support limited to Pacific hours. That page is more than two years old and is sales copy. The same page does concede that TensorDock's pricing is higher, attributing it to thinner host margins and higher power and network redundancy costs.

Compliance is worth checking on the Vast.ai side before you commit. SOC 2 Type II covers the platform only, HIPAA applies only to the Secure Cloud tier, and GDPR is handled with a data processing agreement. If you are processing patient data, the tier you rent in is not a detail.

## Who should not rent on Vast.ai

- **You need a Windows desktop or your own drivers.** TensorDock's KVM machines with Windows 10 images are the only option of the two. Parsec or Moonlight into a rented GPU is a real workflow, and containers do not serve it.
- **You need a fixed price locked before the work starts.** A marketplace quote is a snapshot. Even reserved instances are prepaid against one specific machine.
- **You need multi-node training without assembling it yourself.** Vast.ai has dedicated clusters, but if you want a managed multi-node environment with InfiniBand and a support contract, look at providers that sell clusters as a product (Runpod Clusters, Lambda, Voltage Park, CoreWeave all publish such offerings). Neither marketplace is that.
- **You need managed Kubernetes or a Ray layer on the provider's side.** Vast.ai does not offer either.

## How to decide, and two things to check before you click rent

Match the workload to the mode rather than to the headline price:

- Batch image generation or LoRA fine-tuning that checkpoints every N steps: interruptible on Vast.ai, where the discount can exceed 50% and a pause costs you minutes, not the run.
- Production inference that cannot stop: on-demand, or a serverless endpoint if you would rather not manage a machine.
- The same machine for weeks: rent on demand, then convert to reserved and prepay for up to 50% off.
- A Windows VM, a remote desktop or custom drivers: TensorDock.
- Multi-node training with a support contract: neither of these two.

Before you rent, confirm that the price you are looking at is the price on the offer card at that moment. Every figure in this article is a snapshot: Vast.ai's medians and floors were read on 2 December 2026 from a pool that included 635 RTX 4090 offers, and that pool changes hourly. Then confirm the rental type. An interruptible bid and an on-demand rental for the same GPU can differ by more than half in hourly rate, and only one of them can be paused while your job is running. Check the maximum duration on the card too, since a contract ending mid-training is the failure mode people least expect.

👉 [Filter Vast.ai's live listings by GPU, price and reliability](https://cloud.vast.ai/?ref_id=893641)
