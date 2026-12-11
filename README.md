<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F00FF,100:00C9FF&height=200&section=header&text=Tzu-Heng%20Wu%20%7C%20%E6%AD%A6%E5%AD%90%E7%8F%A9&fontColor=ffffff&fontSize=42&fontAlignY=38&desc=LLM%20Researcher%20%C2%B7%20Data%20%E2%86%92%20Training%20%E2%86%92%20Serving&descAlignY=58&descSize=18" alt="header"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=A855F7&center=true&vCenter=true&width=620&lines=Fundamental+Researcher+%40+Foxconn+Research+Institute;Fine-tuning+%C2%B7+Long-context+%C2%B7+Efficient+LLM+serving;EMNLP+2025+co-author;Open+to+roles+in+Taiwan+%26+abroad+%F0%9F%8C%8F" alt="typing"/>
</p>



<p align="center">
  <a href="https://www.linkedin.com/in/tzu-heng-wu-3bba70381/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://aclanthology.org/2025.emnlp-main.1403/"><img src="https://img.shields.io/badge/EMNLP_2025-Paper-E11D48?style=for-the-badge&logo=bookstack&logoColor=white"/></a>
  <a href="https://orcid.org/0009-0001-6914-354X"><img src="https://img.shields.io/badge/ORCID-0009--0001--6914--354X-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/NTU-M.Sc._ME-22C55E?style=for-the-badge"/>
</p>

---

## 🙋 About me

<table>
<tr>
<td width="65%" valign="top">
<ul>
<li>🔭 I'm a <b>Fundamental Researcher</b> at <b>Foxconn Research Institute</b>, working on in-house LLMs: data, training, compression and deployment.</li>
<li>🎓 M.Sc. &amp; B.Sc. in Mechanical Engineering, <b>National Taiwan University</b> (Robotics Lab), so I like models that run on real hardware.</li>
<li>📝 Co-author of an <b>EMNLP 2025</b> survey on creativity in LLM-based multi-agent systems.</li>
<li>🌏 Lived and studied in Japan (Nagoya University, JASSO scholarship). Open to opportunities abroad.</li>
<li>💬 Ask me about: PEFT, long-context fine-tuning, KV cache, vLLM parallelism, speech + LLM pipelines.</li>
</ul>
</td>
<td width="35%" align="center" valign="middle">
<img src="Pictures/TEAPARTY.jpg" width="100%" alt="Heil Phoebe!!!"/>
</td>
</tr>
</table>

## 🚀 Selected work

| | Project | What I did | Result |
|:-:| --- | --- | --- |
| 🤖 | **Robot Monk**<br><sub>M.Sc. thesis</sub> | Real-time spoken dialogue on a local GPU: VAD → ASR → hybrid RAG (Qdrant) → LLM → TTS, with multi-store memory | Incremental KV-cache prefilling: time-to-first-audio **1823 → 1532 ms (-16%)** |
| 🧪 | **Scale-aware PEFT**<br><sub>thesis</sub> | LoRA / OFT / COFT / BOFT on 3B and 14B backbones | OFT: Llama-Breeze2-3B MATH **16.01% → 25.15%**; COFT: Qwen-WebWorld-14B TMMLU+ within **-0.29%** |
| 📏 | **DWA-LoRA**<br><sub>thesis</sub> | Position-aware dynamic loss reweighting for long context | LongBench-v2 **21.9 → 27.4** vs. LoRA (+25.1%), **+47.9%** on long subset |
| ⚡ | **Arctic Inference extensions**<br><sub>NTU Parallel Programming, team of 3</sub> | Built dual-variant weight sharing for vLLM Shift Parallelism; led data collection and reproduction | **+9.8% ~ +45.1%** serving throughput on V100 (Llama-3.1-8B, Qwen2.5-7B) |

## 🛠️ Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/vLLM-6D28D9?style=flat-square"/>
  <img src="https://img.shields.io/badge/NeMo_Curator-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++_(basic)-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square"/>
</p>

**Topics:** PEFT (LoRA · OFT · BOFT) · Long-context · RAG · Tensor / Sequence parallelism · KV-cache optimization · Speech AI

## 📚 Publication

📄 **Creativity in LLM-based Multi-Agent Systems: A Survey** — *EMNLP 2025 (Main)*
Y.-C. Lin, K.-C. Chen, Z.-Y. Li, **T.-H. Wu**, T.-H. Wu, K.-Y. Chen, H.-y. Lee, Y.-N. Chen · [[paper]](https://aclanthology.org/2025.emnlp-main.1403/)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:7F00FF&height=110&section=footer" alt="footer"/>
</p>
