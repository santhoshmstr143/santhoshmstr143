<!-- santOS · profile build 5.0 — design matches https://santhoshmstr143.github.io -->

<div align="center">

<a href="https://santhoshmstr143.github.io"><img src="./assets/hero.svg" width="100%" alt="santOS — Santosh Reddy, Systems & Backend Engineer"/></a>

<a href="https://santhoshmstr143.github.io">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=39FF88&center=true&vCenter=true&width=720&height=40&lines=%24+building+systems+that+survive+failure;%24+sharded%2C+replicated+databases+in+Python;%24+distributed+file+systems+in+C;%24+reliable+transport+over+raw+UDP;%24+RAG+pipelines+with+cited+answers" alt="typing intro"/>
</a>

<p>
  <a href="https://santhoshmstr143.github.io"><img src="https://img.shields.io/badge/boot-santOS-39ff88?style=for-the-badge&labelColor=04060b&logo=gnometerminal&logoColor=39ff88" alt="portfolio"/></a>
  <a href="https://www.linkedin.com/in/mohan-venkata-santosh-reddy-340715381"><img src="https://img.shields.io/badge/LinkedIn-connect-2de2ff?style=for-the-badge&labelColor=04060b&logo=linkedin&logoColor=2de2ff" alt="LinkedIn"/></a>
  <a href="mailto:reddy.mule@students.iiit.ac.in"><img src="https://img.shields.io/badge/mail-reddy.mule%40students.iiit.ac.in-a77bff?style=for-the-badge&labelColor=04060b&logo=maildotru&logoColor=a77bff" alt="Email"/></a>
</p>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## `> whoami`

<img src="./assets/neofetch.svg" width="100%" alt="neofetch: Santosh Reddy — B.Tech CSE at IIIT Hyderabad (2024–2028), systems & backend engineer"/>

I like building things **from the socket up**: a sharded, replicated document database, a distributed file system, a reliable transport protocol over UDP and a Unix shell in C. I also build full-stack apps and retrieval-augmented LLM systems.

```c
// ~/.santosrc
struct engineer santosh = {
    .studying   = "B.Tech CSE @ IIIT Hyderabad (2024 – 2028)",
    .obsessions = { "distributed systems", "systems programming", "computer networks" },
    .also_into  = { "backend engineering", "LLM retrieval (RAG)", "edge ML / IoT" },
    .motto      = "no acknowledged write gets lost",
};
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## `> ls ~/stack`

<table>
  <tr>
    <td width="170"><b><code>languages/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=c,cpp,python,ts,js,bash&theme=dark" alt="C, C++, Python, TypeScript, JavaScript, Bash"/></td>
  </tr>
  <tr>
    <td><b><code>backend/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=fastapi,nodejs,express&theme=dark" alt="FastAPI, Node.js, Express"/> &nbsp;<sub>asyncio · REST · JWT · NDJSON streaming</sub></td>
  </tr>
  <tr>
    <td><b><code>frontend/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=react,vite,threejs&theme=dark" alt="React, Vite, Three.js"/> &nbsp;<sub>Recharts · Capacitor</sub></td>
  </tr>
  <tr>
    <td><b><code>data/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=mongodb,postgres,supabase&theme=dark" alt="MongoDB, PostgreSQL, Supabase"/> &nbsp;<sub>+ a custom WAL storage engine</sub></td>
  </tr>
  <tr>
    <td><b><code>ai-ml/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=pytorch,opencv&theme=dark" alt="PyTorch, OpenCV"/> &nbsp;<sub>FAISS · BM25 · Sentence Transformers · cross-encoders · Gemini API</sub></td>
  </tr>
  <tr>
    <td><b><code>systems/</code></b></td>
    <td><img src="https://skillicons.dev/icons?i=linux,docker,git,raspberrypi&theme=dark" alt="Linux, Docker, Git, Raspberry Pi"/> &nbsp;<sub>POSIX · pthreads · TCP/UDP sockets · select() · fork/exec · signals · Make/gcc · pytest</sub></td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt=""/>

## `> ls ~/projects --sort=depth`

<table>
<tr>
<td width="50%" valign="top">

### 🗄️ [Sharded-Docstore](https://github.com/santhoshmstr143/Sharded-Docstore)
<sub><code>PRJ-001</code> · distributed database · team of 3</sub>

A MongoDB-inspired **distributed JSON document database**: range-based sharding across 3 shards, **synchronous replication** (a write is acked only after `fsync` to both primary and follower WAL), and a coordinator that **fences failed primaries** with terms + leases before promoting followers. Supports **live key-range migration** while the database stays online.

```
client ─► router ─┬─► shard 1 (primary + follower)
                  ├─► shard 2      ▲
                  └─► shard 3      │ HMAC-signed RPC
          coordinator ─────────────┘
```

`Python 3.11` `asyncio` `FastAPI` `Docker` `pytest`<br>
**522 tests passed · 80% branch coverage**

</td>
<td width="50%" valign="top">

### 📂 [LangOS Distributed File System](https://github.com/santhoshmstr143/OSN-Distributed_File_System)
<sub><code>PRJ-002</code> · systems · C</sub>

A distributed file system in **C** with a naming server and storage servers. The **control and data planes are split**: clients ask the naming server where a file lives, then talk to storage directly. **Sentence-level write locks** let many users edit one file at once.

```
client ──1·lookup──► naming server (Trie + LRU)
   │                      │ register
   └──2·direct I/O──► storage servers
```

`C` `TCP sockets` `pthreads` `Trie` `LRU cache`<br>
**ACLs · UNDO · 20 checkpoints/file · up to 100 clients**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔎 [Research RAG Platform](https://github.com/santhoshmstr143/research-rag-platform)
<sub><code>PRJ-004</code> · AI · retrieval</sub>

Upload PDFs and ask questions. **Hybrid retrieval** (FAISS semantic + BM25 lexical), **cross-encoder reranking**, and answers from Gemini 2.5 Flash that are **streamed token-by-token with paper and chunk citations**. Uploaded PDFs are searchable right away, with no full reindex.

`FastAPI` `FAISS` `BM25` `Sentence Transformers` `PostgreSQL` `React`

</td>
<td width="50%" valign="top">

### 🎟️ [Felicity Event Management System](https://github.com/santhoshmstr143/Felicity) · [live ↗](https://felicity-ems-mstr.vercel.app)
<sub><code>PRJ-003</code> · full-stack · MERN</sub>

A role-based event platform for IIIT's Felicity fest: registrations, **QR tickets emailed after merch payment approval**, camera QR attendance with **duplicate-scan rejection and an audit log**, per-event forums and aggregation-pipeline analytics.

`MongoDB Atlas` `Express` `React` `Node.js` `JWT` `Nodemailer`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏍️ [Ride Safety Analysis System](https://github.com/santhoshmstr143/ESW-Two_Wheeler_Detection) · [dashboard ↗](https://rider9600.github.io/Safety-index/)
<sub><code>PRJ-005</code> · IoT · edge ML · team of 4</sub>

A Raspberry Pi rig on a two-wheeler: **104 Hz IMU sampling**, a **bidirectional LSTM** that classifies riding events (81% val. acc.), **ResNet-18 pothole detection** (85%), and a live 0–10 safety score streamed through Supabase in under 2 s.

`Raspberry Pi 4` `PyTorch` `OpenCV` `Supabase` `React`

</td>
<td width="50%" valign="top">

### 🐚 [POSIX Shell](https://github.com/santhoshmstr143/OSN-MP1/tree/main/shell) &nbsp;+&nbsp; 📡 [S.H.A.M.](https://github.com/santhoshmstr143/OSN-MP1/tree/main/networking)
<sub><code>PRJ-006/007</code> · systems · networking · C</sub>

**Shell:** a C99 Unix shell with job control, process groups, 10-stage pipelines and redirection, and zombie-free reaping. **78/80 Expect tests pass.**<br>
**S.H.A.M.:** TCP-like reliable transport over **raw UDP**: 3-way handshake, sliding window, cumulative ACKs, 500 ms retransmission and MD5-verified file transfer.

`C99` `POSIX` `signals` `UDP` `select()`

</td>
</tr>
</table>

<details>
<summary><b><code>> cat ~/experience/cosmic3d.log</code></b></summary>
<br>

**Cosmic3D**, Frontend & Backend Developer · *Jan – Apr 2026*

- Integrated CuraEngine/Slic3r behind a Node/Express backend, mapping 60+ slicing parameters and streaming real-time progress to a React/TS frontend.
- Built STL/G-code 3D visualization in Three.js, with the backend extracting filament, layer-count and print-time metadata.
- Shipped Web + Android from a single Vite codebase using Capacitor.

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## `> top --user santhoshmstr143`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=santhoshmstr143&show_icons=true&hide_border=true&bg_color=04060b&title_color=39ff88&icon_color=2de2ff&text_color=a9b6cb&ring_color=39ff88&include_all_commits=true&count_private=true&rank_icon=github" height="170" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=santhoshmstr143&layout=compact&hide_border=true&bg_color=04060b&title_color=39ff88&text_color=a9b6cb&langs_count=8" height="170" alt="Most used languages"/>

<img src="https://streak-stats.demolab.com?user=santhoshmstr143&hide_border=true&background=04060b&ring=39FF88&fire=A77BFF&currStreakNum=E6EDF7&sideNums=E6EDF7&currStreakLabel=39FF88&sideLabels=A9B6CB&dates=7D8BA3&stroke=94C5FF22" width="62%" alt="Contribution streak"/>

### `> render --3d contributions`

<img src="./profile-3d-contrib/profile-night-green.svg" width="100%" alt="3D contribution calendar"/>

### `> ./snake --eat-contributions`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/santhoshmstr143/santhoshmstr143/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/santhoshmstr143/santhoshmstr143/output/github-snake.svg"/>
  <img src="https://raw.githubusercontent.com/santhoshmstr143/santhoshmstr143/output/github-snake-dark.svg" width="100%" alt="Snake eating my contribution graph"/>
</picture>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

<div align="center">

**`> boot the full OS →`** [**santhoshmstr143.github.io**](https://santhoshmstr143.github.io)<br>
<sub>windows, a dock, a working terminal, architecture diagrams for every project, and a tulsi plant drawn in 3D with code. Try the Konami code.</sub>

<br><br>

<img src="./assets/signature.svg" width="100%" alt="signed, Santosh"/>

<img src="https://komarev.com/ghpvc/?username=santhoshmstr143&label=visitors&color=39ff88&style=flat-square&abbreviated=true" alt="profile views"/>

</div>
