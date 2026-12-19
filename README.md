# RunPod vs Lambda pricing: which GPU cloud is cheaper per hour, where Lambda wins, and the billing traps that decide the real bill

Comparing RunPod and Lambda pricing in December 2026, RunPod is the cheaper option on every GPU model both platforms list, as long as you use its Community Cloud tier: an H100 SXM at $2.69/hr vs Lambda's $4.59, an RTX A6000 at $0.33 vs $1.09, and a B200 at $5.98 vs Lambda's $7.69. RunPod also bills by the second, while Lambda bills by the minute and keeps charging whether you use the machine or not. The flip side: Lambda's 8-GPU B200 node slightly undercuts RunPod's Secure Cloud tier, every instance ships with a fixed set of CPU, RAM and local SSD plus a preinstalled CUDA/PyTorch stack, and it sells clusters of up to 2,000+ GPUs that RunPod doesn't match at that scale.

> **Quick pick:** Most people comparing these two are choosing between RunPod's low Community Cloud rates, per-second billing and wide GPU menu (RTX 4090, 5090, L40S, B300 and more) and Lambda's full machines, fixed specs and big clusters. If price per hour is the deciding factor, RunPod wins on all four overlapping GPU models at its Community tier. 👉 [Check RunPod's current per-GPU prices](https://runpod.io/pricing?ref=9vs4cwnv)

## Hourly GPU prices compared

On-demand prices in USD per GPU-hour. RunPod figures are from its public pricing page (read December 7, 2026); Lambda figures are from its pricing page and service pages in early December 2026. Lambda's per-GPU price depends on instance size, so its column shows the range across 8x and 1x instances.

| GPU | RunPod Community | RunPod Secure | Lambda (8x – 1x) | Cheaper |
| --- | --- | --- | --- | --- |
| H100 SXM 80GB | $2.69 | $3.99 | $4.59 – $4.89 | RunPod, 45% less |
| H100 PCIe 80GB | $1.99 | $2.89 | $3.79 (1x only) | RunPod, 47% less |
| B200 180GB | $5.98 | $7.99 | $7.69 – $7.99 | RunPod, 25% less |
| A100 80GB | $1.39 (SXM) | $1.79 (SXM) | $3.19 (8x only) | RunPod, 56% less |
| RTX A6000 48GB | $0.33 | $0.59 | $1.09 | RunPod, 70% less |
| H200 141GB | $3.59 | $5.29 | not listed on-demand | RunPod |

Both change prices without much notice, so treat this as a snapshot and confirm on each provider's billing page before you rent. The consistent pattern across the last two months of readings: RunPod's Community Cloud is the cheapest rate for every shared model, while Lambda's 8x node pricing occasionally beats RunPod's **Secure Cloud** tier, most notably on the B200 ($7.69 vs $7.99). If you only compare against RunPod Secure, the "RunPod is always cheaper" claim doesn't hold on the B200.

## How each one actually sells GPUs

RunPod rents GPUs as **Pods**, containers you launch from a template or your own image. You pick between Secure Cloud (partner data centres) and Community Cloud (vetted third-party hosts, the cheaper tier), and the pricing page lists 30+ regions. Beyond Pods there's Serverless for inference and Instant Clusters for multi-GPU jobs.

Lambda rents **full virtual machines** through its On-Demand Cloud in fixed 1, 2, 4 or 8 GPU configurations, each with a set amount of CPU, RAM and local SSD. Every instance runs Ubuntu with Lambda Stack preinstalled (NVIDIA drivers, CUDA, PyTorch, TensorFlow, JAX, JupyterLab). Availability is first come, first served, so a popular instance type can be out of stock. For larger jobs it sells 1-Click Clusters of 16 to 2,000+ GPUs. There is no serverless product.

That's the structural difference: a container marketplace with two price tiers versus a fixed menu of fully loaded machines.

## RunPod's billing, storage and the traps worth knowing

Pods are billed **by the second** for compute and storage, so a 37-minute job costs 37 minutes. You pay from prepaid credit, and RunPod's docs say you need at least one hour's worth of credit to start an on-demand Pod. Two details matter more than they first appear:

- When your balance hits $0, Pods stop, and **Pods without a network volume get terminated with their data lost**. If you're running anything overnight, attach a network volume or checkpoint to external storage.
- The default spend limit is $80 per hour. Fine for a single GPU, worth raising deliberately if you're spinning up a multi-GPU Pod.

Storage is billed separately: container disk is $0.10/GB/month and is erased when the Pod stops; a volume disk is $0.10/GB/month while the Pod runs and $0.20 while it's stopped; network volumes run $0.07/GB/month under 1 TB and $0.05 above that, with a $0.14 high-performance tier. Ingress and egress traffic is free, which is genuinely unusual in this market.

RunPod Serverless charges only while your endpoint processes requests and scales to zero between them; listed active-worker rates include $0.75/hr for a 24 GB GPU and $2.72/hr for an A100, plus per-request Public Endpoints for some popular models. Instant Clusters list H200 SXM at $6.35 per GPU-hour and A100 SXM at $2.15 with no commitment, up to 64 GPUs; SLA-backed reserved clusters go to 10,000+ GPUs through sales. 👉 [See RunPod's serverless and cluster pricing alongside the Pod rates](https://runpod.io/pricing?ref=9vs4cwnv)

## Lambda's side: whole machines, per-minute billing, and three price raises in 2026

Lambda bills On-Demand instances in **one-minute increments**, from launch until you terminate the instance, and its docs state plainly that instances are billed for as long as they run whether you use them or not. Invoices come weekly, and sales tax/VAT/GST is added on top.

One thing most comparisons miss: Lambda raised prices three times during 2026. Its 8x H100 SXM went from $2.59 per GPU-hour in 2023, then to $3.44 in February 2026, $3.99 in April, and $4.59 in November, with B200 and A100 moving on the same dates. If you're budgeting a multi-month project on Lambda, that history is worth factoring in.

Lambda's storage model also has a catch. Each instance includes a fixed local SSD (512 GiB up to 22 TiB depending on the type), but persistent filesystems are billed per GiB per month in one-hour increments, keep billing even when not attached to any instance, and **the rate isn't published on the pricing page**; you only see it when you create the filesystem. Traffic in and out is free.

## The real total cost: idle time and tier choice

Both platforms bill while an instance exists, so the most common avoidable bill on either is a machine someone forgot to stop. Using the early-December rates above, a single H100 SXM left running over a 60-hour weekend costs about **$161 on RunPod Community, $239 on RunPod Secure, and $293 on Lambda's 1x rate**. A 24-hour B200 run costs $143.52 on RunPod Community versus $191.76 on both RunPod Secure and Lambda 1x. Set a spend alert and make shutting down part of your job script.

Tier choice inside RunPod matters just as much. Secure Cloud runs roughly **30% to 160% above Community Cloud** depending on the card (the RTX 4090 gap is the widest: $0.89 vs $0.34). Community hosts are third parties, so availability fluctuates and a long-running job can be interrupted. If your workload checkpoints and restarts cleanly, Community is where the savings are; if an interruption costs more than the hourly difference, pay for Secure.

## Compare the whole machine, not just the GPU line

Lambda's per-GPU price comes bundled with real hardware, and the specs are worth reading before you dismiss it as expensive. A 1x H100 SXM includes 26 vCPUs, 225 GiB of RAM and a 2.75 TiB SSD; an 8x node scales to 208 vCPUs, 1,800 GiB RAM and 22 TiB SSD. The $0.30 gap between Lambda's 1x and 8x H100 rates is a volume discount, not a spec difference; each GPU gets the same share of CPU and memory at either size. The GH200 is the interesting outlier: 64 vCPUs and 432 GiB of RAM behind one card at $2.59/hr, which suits data-loading or memory-bound work.

RunPod Pods don't publish a fixed CPU/RAM bundle the same way; specs vary by listing, so check the specific Pod configuration you'd deploy. And if you need a preinstalled, maintained ML stack, Lambda's Lambda Stack is doing real work that you'd otherwise spend an hour setting up yourself on either platform.

## Who should pick which

**Pick RunPod if** you're price-sensitive, running inference or interactive work, want consumer cards like the RTX 4090 ($0.34–$0.89/hr) or RTX 5090 ($0.69–$1.19/hr), need serverless endpoints that scale to zero, or want per-second billing on short jobs. The Community tier is the cheapest place to rent any GPU both platforms sell.

**Pick Lambda if** you're training on data-centre GPUs and want a complete 8-GPU server with stated specs and a preinstalled stack, if a B200 node at $7.69 per GPU-hour fits your budget, or if you need 1-Click Clusters from 16 up to 2,000+ GPUs (H100 from $6.16 per GPU-hour at 16 cards down to $5.54 at 256; a 16-GPU H100 cluster for two weeks runs roughly $33,000). Lambda doesn't do serverless, and popular instances sell out.

Before you book either one: confirm the exact GPU and instance size you priced is actually available at your region and time, check whether your job tolerates a Community-tier host, and attach persistent storage before a long run.

👉 [Check RunPod's full GPU price list and pick your tier](https://runpod.io?ref=9vs4cwnv)

## FAQ

**Is RunPod cheaper than Lambda?**
On the GPUs both list, yes, at each provider's lowest listed rate: A6000 $0.33 vs $1.09 (70% less), H100 PCIe $1.99 vs $3.79 (47%), H100 SXM $2.69 vs $4.59 (41%), B200 $5.98 vs $7.69 (22%), as of early December 2026. The exception to watch: against RunPod's Secure Cloud specifically, Lambda's 8x B200 at $7.69 is slightly cheaper than $7.99.

**Does Lambda have RTX 4090 or RTX 5090 GPUs?**
No. Lambda's public menu covers data-centre cards (B200, H100, A100, GH200, A10, A6000, V100 and similar). RunPod lists both the RTX 4090 and RTX 5090, which is why most image and video generation work gravitates there.

**Do either charge for data transfer?**
No. Both list no ingress or egress fees, which matters when you're moving checkpoints or large datasets around.

**How do the billing models differ in practice?**
RunPod bills per second from prepaid credit and stops Pods at a $0 balance (data on Pods without a network volume is lost). Lambda bills per minute after your instance passes health checks, keeps billing while it runs whether used or not, and invoices weekly. For short, interruptible jobs RunPod's model is cheaper; for either one, an idle machine costs real money.

**Which is better for AI video generation?**
RunPod, for most people. It rents the RTX 4090, RTX 5090 and L40S by the second, offers per-request Public Endpoints for some video models, and a 24 GB card handles most video workloads. Lambda is built around large training jobs on data-centre GPUs.
