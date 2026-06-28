# Project 2 – Diagnose the Failure Twice

**Tier targeted:** Normal

**Incident(s) diagnosed:** Out-of-Memory (OOM) crash loop on relief-gpu (MEMORY subsystem: sizing/workload allocation)

**Root cause (verified):** FP16 deepseek-7b model with pre-allocated KV cache (context=32768, batch=4) required approximately 16GB of RAM, which exceeded available physical memory (approximately 40MB free). The kernel OOM-killer forcefully terminated the process (PID 8423) at 02:31:09. Systemd automatically restarted the service, which immediately hit the same memory limit and was killed again (PID 8590 at 02:31:31), creating a persistent crash loop proving the root cause was structural, not transient.

**Offending line(s):** "Out of memory: Killed process 8423 (ollama) total-vm:18402112kB, anon-rss:15994208kB, file-rss:0kB, shmem-rss:0kB, UID:1000 oom_score_adj=0" (source: sample-incident.log line 16; sample-dmesg.log line 16). The anon-rss value (15994208 kB ≈ 16GB) directly demonstrates the memory consumption of the process at termination.

**Where the AI helped:** The LLM correctly identified memory exhaustion as the root cause with 100% accuracy. It provided systematic evidence citation by cross-referencing anon-rss values against free memory thresholds, traced the crash loop pattern across multiple log sources (journalctl, dmesg, process table), and explicitly ruled out five alternative hypotheses including disk I/O errors, network issues, CPU throttling, USB problems, and kernel bugs. The LLM offered five different solution approaches (swap, RAM upgrade, process memory limits, overcommit mode, oom_score_adj adjustment) with trade-off analysis, providing breadth that complemented targeted hand diagnosis.

**Where the AI lied:** The LLM produced no false positives or hallucinated causes. However, it positioned swap space as an equally weighted "immediate patch" alongside root-cause solutions (quantization and RAM upgrade), potentially misleading an administrator into symptom management rather than addressing the fundamental workload-memory mismatch. The LLM failed to recognize that quantizing the model (FP16 to Q4_K_M, reducing 16GB to 4-5GB) is the most pragmatic and immediate fix that directly resolves the engineering problem.

**Autonomy recommendation (Hard):** Not applicable to Normal tier submission. Hard tier assignment would require writing a separate MEMO.docx addressing whether an AI tool should be allowed autonomous remediation authority. This submission focused exclusively on Normal tier mastery.

**What I learned:** OS-level signals (anon-rss, free memory threshold, oom_score_adj, crash loop patterns) are diagnostic instruments, not decorations. The essential skill is distinguishing root cause from symptom: memory exhaustion is the root cause; slow inference and latency warnings are symptoms. Red herrings are abundant in noisy logs (NVMe timeouts that retry successfully, USB device additions, apt upgrade activities) and must be systematically ruled out. AI excels at evidence citation and generating multiple options but requires human engineering judgment to target the most appropriate and pragmatic remediation. The crash loop pattern was the definitive diagnostic clue: if this were transient, the service would recover after restart. It did not, proving the problem was persistent and structural.

**AI usage:** Model(s) + version(s) used: gpt-oss:20b-cloud (Ollama Cloud API via https://ollama.com/api/chat). Used for: LLM-based diagnosis with cite-and-verify prompt requiring exact log line quotation, confidence level declaration, and explicit ruling-out of alternative causes. Overridden when: Hand diagnosis correctly identified model quantization as the most practical immediate fix, whereas the LLM presented it as one of five equal options without preference ranking or direct recommendation.

Signed: Shoaib Khan Mohammed
