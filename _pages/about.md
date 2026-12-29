---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am currently pursuing my Ph.D. at [School of Computer Science, Wuhan University](https://cs.whu.edu.cn/), advised by [Prof.Zhongyuan Wang](https://cs.whu.edu.cn/info/1019/2495.htm). My academic journey began at the same institution, where I obtained my Bachelor's and Master's degrees, guided by [Prof.Hua Zou](https://jszy.whu.edu.cn/zouhua/en/index.htm). My CV can be found [here](resources/CV-Qian Zhou.pdf).

My research focuses on machine learning and deep learning, particularly in gait recognition and medical imaging (including image generation, disease classification, and medical treatment planning). I am also interested in multi-modal learning, long-tailed classification, few-shot learning, self-supervised learning, time series data processing, road network representation learning, and autonomous driving.   


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 MHRGait was accepted by AAAI 2027 and selected for an oral presentation.
- *2026.11*: &nbsp;Our GWMDriveVLA paper was released on arXiv.
- *2026.07*: &nbsp;🎉🎉 One paper was accepted by Information Fusion.
- *2026.06*: &nbsp;🎉🎉 One paper was accepted by IEEE TMM.
- *2026.04*: &nbsp;🎉🎉 One paper was accepted by FG 2026.
- *2025.10*: &nbsp;🎉🎉 Two papers were accepted by BIBM 2025.
- *2025.10*: &nbsp;🎉🎉 One paper was accepted by ACM MM Asia 2025.
- *2025.08*: &nbsp;🎉🎉 One paper was accepted by Expert Systems with Applications. 
- *2024.06*: &nbsp;🎉🎉 One paper was accepted by MICCAI 2024.  
- *2023.12*: &nbsp;🎉🎉 One paper was accepted by Information Fusion.  
- *2023.10*: &nbsp;🎉🎉 One paper was accepted by BIBM 2023.  
- *2023.06*: &nbsp;🎉🎉 One paper was accepted by MICCAI 2023.  
- *2022.06*: &nbsp;🎉🎉 One paper was accepted by MICCAI 2022. 

# 📝 Publications
<sup>†</sup> Equal contribution (co-first authors) &nbsp; <sup>*</sup> Corresponding author &nbsp; <sup>‡</sup> Project leader

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/paper/MHRGait.png' alt="MHRGait" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MHRGait: Gait Recognition from Momentum Human Rig Pose](https://arxiv.org/abs/2607.29083)

Huiran Duan<sup>†</sup>, **Qian Zhou**<sup>†</sup>, Xianda Guo, Hua Zou, Guoying Zhao, Zhongyuan Wang\*, Yingli Tian\*

**<font color=blue>AAAI 2027 (Oral) </font>** \| [[**Paper**]](https://arxiv.org/abs/2607.29083) [[**Project**]](https://duanhuiran.github.io/MHRGait-Project/) [[**Code**]](https://github.com/duanhuiran/MHRGait)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/paper/GWMDriveVLA.png' alt="GWMDriveVLA" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models](https://arxiv.org/abs/2611.40897)

Pinhan Fu<sup>†</sup>, Xianda Guo<sup>†‡</sup>, **Qian Zhou**<sup>†</sup>, Ruijie Luo, Jian Liang, Yanlun Peng\*, Mang Ye\*

**<font color=blue>arXiv 2026 (Preprint) </font>** \| [[**Paper**]](https://arxiv.org/abs/2611.40897) [[**Code**]](https://github.com/GWM-Drive-Research/GWMDriveVLA)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Information Fusion</div><img src='images/paper/Information Fusion_2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GaitFuse: A Hierarchical Cross-Modal Alignment and Uncertainty-Aware Fusion Framework for Multi-Modal Gait Recognition](https://www.sciencedirect.com/science/article/pii/S1566253526004926)

**Qian Zhou**, Hua Zou, Gang Wu, Chao Liang, Zhen Han, Zhongyuan Wang\*


**<font color=blue>Information Fusion </font>** \| [[**Paper**]](https://www.sciencedirect.com/science/article/pii/S1566253526004926) 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TMM</div><img src='images/paper/TMM_2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Improving the Generalization of Gait Recognition with Limited Datasets](https://ieeexplore.ieee.org/document/11664346)

**Qian Zhou<sup>†</sup>**, Xianda Guo<sup>†</sup>, Jilong Wang, Chuanfu Shen, Zhongyuan Wang\*, Zhen Han, Qin Zou, Shiqi Yu. 
**<font color=blue>IEEE TMM </font>** \| [[**Paper**]](https://ieeexplore.ieee.org/document/11664346) [[**arXiv**]](https://arxiv.org/abs/2505.15176) 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">FG 2026</div><img src='images/paper/FG_2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GaitProtector: Impersonation-Driven Gait De-Identification via Training-Free Diffusion Latent Optimization](https://arxiv.org/abs/2605.12431)

Huiran Duan<sup>†</sup>, **Qian Zhou<sup>†</sup>**, Zhongliang Guo, Junhao Dong, Yuqi Li, Guoying Zhao, Yingli Tian\*

**<font color=blue>FG 2026 (Poster) </font>** \| [[**Paper**]](https://arxiv.org/abs/2605.12431) 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BIBM 2025</div><img src='images/paper/BIBM_2025_01.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Anatomy-Aware Adaptation of Pre-Trained Models for Medical Difference Visual Question Answering](https://ieeexplore.ieee.org/abstract/document/11356508/)

**Qian Zhou**, Yuhan Gao, Hua Zou\*, Fei Luo\*, Xiwen Bai

**<font color=blue>BIBM 2025 (Regular Paper) </font>** \| [[**Paper**]](https://ieeexplore.ieee.org/abstract/document/11356508/)  [[**Code**]](https://github.com/liyiersan/Med-Diff-VQA) 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BIBM 2025</div><img src='images/paper/BIBM_2025_02.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MSFP-Net: Multi-Scale Fusion of SAM-Derived Priors for Medical Image Segmentation](https://ieeexplore.ieee.org/abstract/document/11356180)

Yaxin Hu<sup>†</sup>, **Qian Zhou<sup>†</sup>**, Hua Zou\*, Fei Luo\*, Yuxuan Yang

**<font color=blue>BIBM 2025 (Regular Paper) </font>** \| [[**Paper**]](https://ieeexplore.ieee.org/abstract/document/11356180)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM Asia 2025</div><img src='images/paper/ACM_MM_Asia_2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Robust 3D CNN with Pyramidal Attention for Spatiotemporal Gait Recognition](https://dl.acm.org/doi/10.1145/3743093.3771076)

Jianyu Chen, **Qian Zhou\***, Qin Zou, Chao Liang, Zengmin Xu, Gang Wu\*, Zhongyuan Wang.

**<font color=blue>ACM MM Asia 2025 (Poster) </font>** \| [[**Paper**]](https://dl.acm.org/doi/10.1145/3743093.3771076)
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ESWA</div><img src='images/paper/ESWA_2025.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Region-aware metric learning for few-shot detection of counterfeit cigarettes from packaging images](https://www.sciencedirect.com/science/article/pii/S0957417425030726)

**Qian Zhou**, Huanrou Ding, Chengzhe Li, Hua Zou\*, Chao Zhang, Ting Zhang

**<font color=blue>Expert Systems with Applications </font>** \| [[**Paper**]](https://www.sciencedirect.com/science/article/pii/S0957417425030726)  [[**Code**]](https://github.com/liyiersan/cig_rec) 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2024</div><img src='images/paper/MICCAI_2024.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Refining Intraocular Lens Power Calculation: A Multi-modal Framework Using Cross-layerAttention and Effective Channel Attention](https://link.springer.com/chapter/10.1007/978-3-031-72378-0_70)

**Qian Zhou**, Hua Zou\*, Zhongyuan Wang, Haifeng Jiang, Yong Wang

**<font color=blue>MICCAI 2024 (Poster) </font>** \| [[**Paper**]](https://link.springer.com/chapter/10.1007/978-3-031-72378-0_70)  [[**Poster**]](resources/MICCAI_2024_Poster.pdf) [[**Code**]](https://github.com/liyiersan/IOL) 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Information Fusion</div><img src='images/paper/Information Fusion_2023.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Uncertainty-aware incomplete multimodal fusion for few-shot Central Retinal Artery Occlusion classification](https://www.sciencedirect.com/science/article/pii/S156625352300516X)

**Qian Zhou**, Ting Chen, Hua Zou\*, Xuan Xiao\*

**<font color=blue>Information Fusion </font>** \| [[**Paper**]](https://www.sciencedirect.com/science/article/pii/S156625352300516X)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BIBM 2023</div><img src='images/paper/BIBM_2023.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RHViT: A Robust Hierarchical Transformer for 3D Multimodal Brain Tumor Segmentation Using Biased Masked Image Modeling Pre-training](https://ieeexplore.ieee.org/abstract/document/10385746/)

**Qian Zhou**, Hua Zou\*, Fei Luo\*, Yishi Qiu

**<font color=blue>BIBM 2023 (Regular Paper) </font>** \| [[**Paper**]](https://ieeexplore.ieee.org/abstract/document/10385746/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2023</div><img src='images/paper/MICCAI_2023.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Incomplete Multimodal Learning for Visual Acuity Prediction After Cataract Surgery Using Masked Self-Attention](https://link.springer.com/chapter/10.1007/978-3-031-43990-2_69)

**Qian Zhou**, Hua Zou\*, Haifeng Jiang, Yong Wang

**<font color=blue>MICCAI 2023 (Poster) </font>** \| [[**Paper**]](https://link.springer.com/chapter/10.1007/978-3-031-43990-2_69)  [[**Poster**]](resources/MICCAI_2023_Poster.pdf) [[**Code**]](https://github.com/liyiersan/MSA) 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2022</div><img src='images/paper/MICCAI_2022.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Long-Tailed Multi-label Retinal Diseases Recognition via Relational Learning and Knowledge Distillation](https://link.springer.com/chapter/10.1007/978-3-031-16434-7_68)

**Qian Zhou**, Hua Zou\*, Zhongyuan Wang

**<font color=blue>MICCAI 2022 (Poster) </font>** \| [[**Paper**]](https://link.springer.com/chapter/10.1007/978-3-031-16434-7_68)  [[**Poster**]](resources/MICCAI_2022_Poster.pdf) 
</div>
</div>

<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 📖 Educations
- *2023.09 - Now*, Ph.D. Student, Computer Science and Technology, School of Computer Science, Wuhan University (WHU).
- *2021.09 - 2023.06*, Master of Engineering, Computer Technology, School of Computer Science, Wuhan University (WHU).
- *2017.09 - 2021.06*, Bachelor of Engineering, Software Engneering, School of Computer Science, Wuhan University (WHU).

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)

# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
