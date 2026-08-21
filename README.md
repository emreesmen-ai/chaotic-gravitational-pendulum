# chaotic-gravitational-pendulum
Chaotic balance info
# Gravitational Wave Amplification via Chaotic Double Pendulum Systems
## (Kaotik Çift Sarkaç Sistemleri ile Kütleçekim Dalgalarının Amplifikasyonu)

An open-source physics simulation and hypothesis exploring how non-linear chaotic systems can amplify micro-gravitational spacetime fluctuations into macroscopic observable motion.

---

## 🔬 Theoretical Hypothesis / Teorik Hipotez

### English
Traditional gravitational wave detectors (like LIGO/Virgo) rely on ultra-precise laser interferometry to measure subatomic spacetime distortions ($10^{-21}$ scale). This project proposes an alternative, conceptual paradigm: **Chaotic Amplification**. 

A double pendulum is deterministically chaotic and highly sensitive to initial conditions. By modeling the gravitational acceleration ($g$) not as a constant, but as a time-dependent wave function driven by cosmic events (e.g., binary black hole mergers), we demonstrate that micro-scale spacetime fluctuations are integrated into the system's non-linear differential equations. Over time, these microscopic perturbations scale exponentially (The Butterfly Effect), resulting in completely divergent macroscopic trajectories. Thus, chaotic systems could theoretically act as natural amplifiers for stochastic gravitational wave backgrounds.

### Türkçe
Geleneksel kütleçekim dalgası dedektörleri (LIGO/Virgo gibi), uzay-zamanın atom altı düzeydeki esnemelerini ($10^{-21}$ ölçeğinde) ölçmek için ultra hassas lazer interferometrisine güvenir. Bu proje alternatif ve kavramsal bir paradigma önermektedir: **Kaotik Amplifikasyon (Büyütme)**.

Çift sarkaç, deterministik olarak kaotiktir ve başlangıç koşullarına aşırı duyarlıdır. Yerçekimi ivmesini ($g$) sabit bir sayı yerine, kozmik olaylar tarafından tetiklenen zaman bağımlı bir dalga fonksiyonu olarak modellediğimizde, uzay-zamandaki mikro dalgalanmaların sistemin doğrusal olmayan diferansiyel denklemlerine entegre olduğunu görürüz. Zamanla bu mikroskobik sapmalar katlanarak büyür (Kelebek Etkisi) ve makroskobik düzeyde tamamen farklı yörüngeler üretir. Dolayısıyla, kaotik sistemler teorik olarak kütleçekim dalgaları için doğal birer yükseltici görevi görebilir.

---

## 🧮 Mathematical Model / Matematiksel Model

The instantaneous gravitational acceleration $g(t)$ is calculated using the exact value of $\pi$:

$$g(t) = g_0 + h_0 \cdot \cos(2\pi \cdot f_{gw} \cdot t)$$

Where:
- $g_0$: Baseline gravitational acceleration ($9.815615 \text{ m/s}^2$)
- $h_0$: Amplitude of the gravitational wave (scaled for visual demonstration)
- $f_{gw}$: Frequency of the cosmic gravitational wave (Hz)
- $\pi$: True mathematical constant (`np.pi`)

---

## 💻 Simulation Preview / Simülasyon Ekranı

The simulation runs two identical double pendulums with the exact same initial angles simultaneously:
1. **Blue Pendulum (Control Group):** Operates under constant, standard gravity ($g_0$).
2. **Red Pendulum (Experimental Group):** Operates under fluctuating gravity driven by gravitational waves ($g(t)$).

### Divergence States (Canlı Durum Analizi):
- **Stable / Kararlı:** Trajectories overlap perfectly ($t < 5s$).
- **Micro-Deviation / Mikro Sapma:** Non-linear equations begin to compound the cosmic wave effect ($5s < t < 12s$).
- **DIVERGENCE! / Kopma:** The Butterfly Effect takes over. Spacetime fluctuations fully dictate the macroscopic reality ($t > 12s$).

---

## 🚀 How to Run / Nasıl Çalıştırılır?

### Prerequisites / Gereksinimler
Ensure you have Python installed along with the required libraries:
```bash
pip install numpy matplotlib scipy
```

### Execution / Çalıştırma
Clone this repository and run the core script:
```bash
git clone https://github.com
cd chaotic-gravitational-pendulum
python main.py
```

