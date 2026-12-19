<!-- ═══════════════════════════  HEADER  ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:3b1d6e,100:70a5fd&height=230&section=header&text=Pratyush%20Raj&fontSize=72&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=GPUs%20%E2%80%A2%20Simulations%20%E2%80%A2%20Machine%20Learning%20%E2%80%A2%20Graphics&descSize=18&descAlignY=58" width="100%" alt="Pratyush Raj"/>
</p>

<p align="center">
  <a href="https://github.com/mainpratyushhoon">
    <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=70A5FD&center=true&vCenter=true&width=720&lines=Civil+Engineer+%C3%97+Financial+Engineer+%C3%97+GPU+Programmer;I+ran+10M+agents+at+144+FPS+on+a+GPU;Teaching+neural+nets+to+evolve%2C+not+just+learn;Right+now%3A+writing+a+matching+engine+in+C%2B%2B;I+code+because+I+want+to." alt="typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/pratyush-raj-iitkgp"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:pratyush.r.24@kgpian.iitkgp.ac.in"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/u/mainpratyushhoon/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <img src="https://komarev.com/ghpvc/?username=mainpratyushhoon&style=for-the-badge&color=70a5fd&label=PROFILE+VIEWS" alt="profile views"/>
</p>

---

### `$ whoami`

```cpp
struct Pratyush {
    std::string base      = "IIT Kharagpur";
    std::string degree    = "Dual Degree: B.Tech (Hons.) Civil Engg + Masters in Financial Engg";
    int         gradYear  = 2029;

    std::vector<std::string> thinksIn = { "CUDA kernels", "simulations", "neural nets", "order books" };
    std::vector<std::string> builds   = { "GPU swarms", "world models", "VR research", "3D worlds" };

    void now() {
        build   ("C++ mini exchange: limit order book + matching engine + market-making bot");
        research("pseudo-haptic weight perception in VR, driven by LSTMs");
        grind   ("DSA · LeetCode · Codeforces");
    }

    std::string motto = "I code because I want to.";
};
```

<p align="center">
  <img src="https://img.shields.io/badge/CUDA_swarm-10M_agents_%40_144_FPS-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="10M agents at 144 FPS"/>
  <img src="https://img.shields.io/badge/attack_forecasting-ROC--AUC_0.984-E34F26?style=flat-square&logo=pytorch&logoColor=white" alt="ROC-AUC 0.984"/>
  <img src="https://img.shields.io/badge/jet_engine_RUL-R%C2%B2_0.894-0091BD?style=flat-square&logo=tensorflow&logoColor=white" alt="R2 0.894"/>
  <img src="https://img.shields.io/badge/XRCC_2025-World_Finalist-8A2BE2?style=flat-square&logo=meta&logoColor=white" alt="XRCC world finalist"/>
  <img src="https://img.shields.io/badge/DSA-300%2B_problems-FFA116?style=flat-square&logo=codeforces&logoColor=white" alt="300+ problems"/>
</p>

---

### 🧪 Things I've Built

<table>
<tr>
<td width="50%" valign="top">

#### 🦠 [Slime Mold Ambulance Reallocation](https://github.com/mainpratyushhoon/Slime-Mold-Implementation)
A slime-mold swarm, rewritten in **CUDA**, that grows efficient networks for redeploying ambulances during disasters.
Scaled from **50K agents @ 36 FPS** on CPU to **10M agents @ 144 FPS** on GPU, with a live OpenGL heat-map.

`CUDA` `C++` `OpenGL` `cuRAND`

</td>
<td width="50%" valign="top">

#### 🛰️ [Autonomous Constellation Manager](https://github.com/mainpratyushhoon/AutonomousConstellationManager)
Real-time satellite telemetry, **RK4** orbit propagation and collision alerts.
Swapped O(N²) pair checks for a **KD-Tree → O(N log N)**, shown on a 3D Deck.gl globe.

`FastAPI` `SciPy` `SGP4` `React` `Deck.gl` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🏰 [TheRedKeep](https://github.com/mainpratyushhoon/TheRedKeep) · *SIH 2026*
Catches network attacks **before** they land. A latent world model imagines the next network state and flags the likely **MITRE ATT&CK** tactic.
XGBoost baseline: **ROC-AUC 0.984 · PR-AUC 0.988**.

`PyTorch` `LSTM / RSSM` `XGBoost` `pandas`

</td>
<td width="50%" valign="top">

#### ✈️ [JetEngine AI](https://github.com/mainpratyushhoon/JetEngine_AI)
Predicts how long a turbofan has left to live (**Remaining Useful Life**) on NASA CMAPSS.
LSTM over 30-cycle windows: **R² 0.894 · RMSE 13.05**, with a live Streamlit dashboard.

`TensorFlow` `Keras` `Streamlit` `Altair`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📚 [Story Consistency Verifier](https://github.com/mainpratyushhoon/StoryConsistencyVerification) · *KDSH 2026*
A RAG pipeline that fact-checks AI-written stories against the original books, scoring every claim with a **local Mistral LLM**.

`SentenceTransformers` `Mistral` `Ollama` `Pathway`

</td>
<td width="50%" valign="top">

#### 🦖 [DinoAI](https://github.com/mainpratyushhoon/DinoAI)
No gradients allowed. Neural nets **evolve** to play Chrome Dino through selection, crossover and mutation.
100 agents · 97 generations · best fitness **78,000+**.

`Python` `NumPy` `Pygame` `Genetic Algorithms`

</td>
</tr>
</table>

<details>
<summary><b>🗃️ More from the workshop</b></summary>
<br/>

| Project | What it is |
|---|---|
| [QuantProject](https://github.com/mainpratyushhoon/QuantProject) | 🚧 In progress: a C++ mini exchange with a market-making bot |
| [PersistenceAnalyzer](https://github.com/mainpratyushhoon/PersistenceAnalyzer) | Defensive Windows tool that finds and reports system persistence mechanisms |
| [PashuNet](https://github.com/mainpratyushhoon/PashuNet) | AI for identifying cattle breeds |
| [SanskritNHeritage](https://github.com/mainpratyushhoon/SanskritNHeritage) | A website for Sanskrit and Indian heritage knowledge |
| [BuckShot-Roulette](https://github.com/mainpratyushhoon/BuckShot-Roulette) | The turn-based mind game, rebuilt in MATLAB |

</details>

---

### 🔬 Research

> **Weight Sensation in VR using LSTMs** · *ongoing, Computer Graphics Society R&D*
>
> Virtual objects weigh nothing, so how do you make your brain *feel* a heavy one? This project puts an LSTM inside the animation rig to create **pseudo-haptic** weight perception in immersive VR.
>
> 🔗 [devraj-1234/weight_sensation_VR_LSTM](https://github.com/devraj-1234/weight_sensation_VR_LSTM)

---

### 🏆 Arenas

| | Event | What I did |
|:-:|---|---|
| 🥇 | **XRCC Online 2025** · World Finalist | Multiplayer VR social world; optimized Blender assets for Unity |
| 🎮 | **InterIIT Tech Meet 14.0** · Game Dev (GDAI) | 3D platformer with real-time world switching, in a 6-member team |
| 🛡️ | **Smart India Hackathon 2026** | AI network-attack forecasting with world models ([TheRedKeep](https://github.com/mainpratyushhoon/TheRedKeep)) |

**Off the leaderboard:** Executive Member, R&D at the **Computer Graphics Society, IIT KGP**. I've led 20+ member cohorts on Blender 3D/VFX showcases and mentored 50+ juniors in rendering and parallel computing.

---

### 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,py,matlab&theme=dark" alt="languages"/>
  &nbsp;
  <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" height="48" alt="CUDA"/>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,fastapi,react,docker,git,linux&theme=dark" alt="ML and backend"/>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=unity,unreal,blender&theme=dark" alt="graphics"/>
  &nbsp;
  <img src="https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white" height="48" alt="OpenGL"/>
</p>

---

### 📊 By the Numbers

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mainpratyushhoon&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&hide=html,css,dockerfile" height="165" alt="top languages"/>
  <a href="https://leetcode.com/u/mainpratyushhoon/"><img src="https://leetcard.jacoblin.cool/mainpratyushhoon?theme=dark&font=JetBrains%20Mono" height="165" alt="LeetCode stats"/></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mainpratyushhoon/mainpratyushhoon/output/github-contribution-grid-snake-dark.svg" width="100%" alt="contribution snake"/>
</p>

<!-- ═══════════════════════════  FOOTER  ═══════════════════════════ -->
<p align="center">
  <i>"I code because I want to."</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:70a5fd,50:3b1d6e,100:0d1117&height=120&section=footer" width="100%" alt="footer"/>
</p>
