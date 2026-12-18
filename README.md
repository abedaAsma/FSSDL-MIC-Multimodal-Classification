# FSSDL-MIC-Multimodal-Classification

Official implementation of our peer-reviewed paper published in Machine Intelligence and Emerging Technologies (MIET), Lecture Notes of the Institute for Computer Sciences, Social Informatics and Telecommunications Engineering (LNICST), vol. 491, Springer, 2023.

• Authors: Abeda Asma, Dilshad Noor Mostafa, Koli Akter, Mufti Mahmud, Muhammed J. A. Patwary

• Publication DOI: 10.1007/978-3-031-34622-4_8

Overview

Label scarcity is a major bottleneck in deep learning. FSSDL-MIC addresses this challenge by integrating multimodal feature representations during training with a fuzziness-based sample selection strategy to iteratively pseudo-label high-confidence unlabeled data.

Key Contributions

• Multimodal Feature Fusion: Combines MobileNetV2 visual features with Multilayer Perceptron (MLP) textual representations for richer semantic learning.

• Fuzziness-Based Sample Selection: Quantifies prediction uncertainty (fuzziness) to filter out noisy pseudo-labels and select informative unlabeled samples.

• Unimodal Inference Efficiency: Demonstrates that multimodal semi-supervised training boosts classification accuracy on PASCAL VOC 2007 and Flickr—even when the final deployed model relies solely on unimodal image inputs.


Citation

If you find this repository helpful in your research, please cite:

bibtex
@inproceedings{asma2023fuzziness,
  title={Fuzziness Based Semi-supervised Deep Learning for Multimodal Image Classification},
  author={Asma, Abeda and Mostafa, Dilshad Noor and Akter, Koli and Mahmud, Mufti and Patwary, Muhammed J. A.},
  booktitle={Machine Intelligence and Emerging Technologies},
  pages={91--105},
  year={2023},
  publisher={Springer}
}



