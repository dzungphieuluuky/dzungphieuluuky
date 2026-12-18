<div align="center">

<a href="https://dzungphieuluuky.github.io">
  <img src="./assets/hero.svg" alt="Dung Pham — Deep Learning, RL & Diffusion Modeling" width="100%" />
</a>

<br />

<a href="https://dzungphieuluuky.github.io">
  <img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&weight=500&size=15&duration=3200&pause=1200&color=648C77&background=00000000&center=true&vCenter=true&width=720&height=36&lines=Undergraduate+Researcher+%C2%B7+Deep+Learning%2C+RL+%26+Diffusion;Sculpting+signal+from+Gaussian+mist%2C+one+step+at+a+time;Handcrafting+gradients+on+deep-ml.com+%C2%B7+no+vibe-coding;Keeping+a+fragile+peace+with+the+Duolingo+owl+in+German" alt="Research Subtitle" />
</a>

<br />

<a href="https://dzungphieuluuky.github.io">
  <img src="https://img.shields.io/badge/Portfolio_%E2%86%97-5B7B6A?style=flat-square" alt="Portfolio" />
</a>
&nbsp;
<a href="mailto:pndung23@clc.fitus.edu.vn">
  <img src="https://img.shields.io/badge/Email_%E2%86%97-567D94?style=flat-square" alt="Email" />
</a>
&nbsp;
<a href="https://www.linkedin.com/in/dung-pham-99014b29a/">
  <img src="https://img.shields.io/badge/LinkedIn_%E2%86%97-B56B50?style=flat-square" alt="LinkedIn" />
</a>

</div>

<br />

Hi, I’m **Dung Pham** (*Dũng*) — an undergraduate researcher drawn to the quiet mathematics behind how machines imagine and decide. My work lives where **statistical physics**, **generative modeling**, and **reinforcement learning** meet: coaxing structure out of noise, navigating uncertainty, and occasionally figuring out why an RL agent learned to exploit a physics glitch instead of solving the task.

<img src="./assets/wave.svg" alt="" width="100%" />

### `01` &nbsp; Field Notes & Governing Equations

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Diffusion &nbsp;·&nbsp; Form from Mist</b><br />
      <sub>Exploring generative modeling through non-equilibrium thermodynamics—reversing entropy to sculpt coherent structure out of pure Gaussian chaos.</sub>
    </td>
    <td width="50%" valign="top">
      <b>Reinforcement Learning &nbsp;·&nbsp; Catching the Wind</b><br />
      <sub>Studying sequential decision-making, representation learning, and the delicate balance between curiosity and optimality.</sub>
    </td>
  </tr>
</table>

$$d\mathbf{x} = \Big[\mathbf{f}(\mathbf{x}, t) - g(t)^2 \nabla_{\mathbf{x}} \log p_t(\mathbf{x})\Big]dt + g(t)d\bar{\mathbf{w}} \qquad \Big\Vert{} \qquad Q^*(s,a) = \mathbb{E}\Big[R_{t+1} + \gamma \max_{a'} Q^*(S_{t+1}, a') \;\Big\vert{}\; S_t=s, A_t=a\Big]$$

<div align="center">
  <sub><i>Left: Reverse-time SDE pulling signal from noise &nbsp;·&nbsp; Right: Bellman optimality guiding agents through uncertainty</i></sub>
</div>

<br />

### `02` &nbsp; Studio Sketch

```mermaid
flowchart LR
    A["Gaussian Mist<br/>N(0, I)"] -->|"Reverse-Time<br/>Thermodynamics"| B["Diffusion Models"]
    C["Past Experience<br/>Replay Buffer"] -->|"Exploration vs.<br/>Exploitation"| D["Deep RL"]
    B --> E(["Representation &<br/>Neural Architecture"])
    D --> E
    F["deep-ml.com<br/>By Hand"] -.->|"Craftsmanship over<br/>Vibe-Coding"| E
    G["Duolingo Owl"] -.->|"Daily Truce"| H["Broken German"]

    style A fill:#EFECE6,stroke:#9E9589,color:#2D312E
    style B fill:#DCE8DF,stroke:#5B7B6A,color:#1E3026
    style C fill:#EFECE6,stroke:#9E9589,color:#2D312E
    style D fill:#DAE6ED,stroke:#567D94,color:#1B2E3B
    style E fill:#F2DFD7,stroke:#B56B50,color:#3B2118
    style F fill:#F7F5F0,stroke:#B8B2A6,color:#5C5852,stroke-dasharray: 4 4
    style G fill:#F7F5F0,stroke:#B8B2A6,color:#5C5852,stroke-dasharray: 4 4
    style H fill:#F7F5F0,stroke:#B8B2A6,color:#5C5852,stroke-dasharray: 4 4
