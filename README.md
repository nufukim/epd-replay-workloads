# EPD Multi-Turn Multimodal Replay Workloads

Private benchmark workload repository for disaggregated Encode-Prefill-Decode (EPD) evaluation in `ispobock/sglang-minimax-collab#358`.

## Dataset: `v2_448_full` (Release [`v2-448-full`](https://github.com/nufukim/epd-replay-workloads/releases/tag/v2-448-full))

Offline multi-turn, multi-image long-trajectory workload used in **Table 1 (`16P` vs `16P + 8E` HiCache saturation throughput, `C = 448`)**.

### Summary Statistics (`build_summary.json`)

| Metric | Value |
| :--- | ---: |
| Groups (`output.group_count`) | `56` |
| Trajectories (`output.trajectory_count`) | `448` |
| Total LLM/VLM Calls (`output.call_count`) | `52,398` |
| Inlined Multimodal Image Parts (`images.inlined_parts`) | `74,058` |
| Unique Images (`images.unique_images`) | `50,099` |
| Average Total Context per Request | `~68k` tokens (`~62k` cached prefix + `~6,158` new tokens) |

### Files in `v2_448_full`

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `build_summary.json` | `657 B` | `9c8d9ff2b313f2d6ef072285d05a8fa9c931db53b90e20f5aedff0c8254ebcb7` |
| `manifest.json` | `5.2 KB` | `6c27a2044c5c7027b1b04cfe33b080ef04fc2f896934698637bb114090f50f3c` |
| `tools.json` | `23.9 KB` | `1eb6d6a4ebafec51c1867a384aab3fec62dd3f195a5abec01655c02252ef01f7` |
| `tools.json.bak_anthropic` | `23.3 KB` | `2b90825862ec18327ef39c5f2b2d7a5b54641ed30d82ebd65c03f2be27d111ca` |
| `recorded_assistants.json.gz` | `27.3 MB` | `c69e627792be3c6572558b85e3411daeea8336a5c9cc0f601667bfe8814ec5a7` |
| `trajectories.jsonl.gz` *(split into `part00`..`part06`, `1800 MiB`/part)* | `12.74 GB` (`11.87 GiB`) | `6596a86bc2ac5b92fe52003c9a7735a6d2e9615f15c185d498a9c88dc64c6ba1` |

### Download, Reassemble & Verify

```bash
gh release download v2-448-full --repo nufukim/epd-replay-workloads -D v2_448_full
cd v2_448_full
cat trajectories.jsonl.gz.part00 \
    trajectories.jsonl.gz.part01 \
    trajectories.jsonl.gz.part02 \
    trajectories.jsonl.gz.part03 \
    trajectories.jsonl.gz.part04 \
    trajectories.jsonl.gz.part05 \
    trajectories.jsonl.gz.part06 > trajectories.jsonl.gz
sha256sum -c SHA256SUMS
rm -f trajectories.jsonl.gz.part*
```
