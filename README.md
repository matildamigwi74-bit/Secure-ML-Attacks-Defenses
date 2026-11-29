<p align="center"><img src="assets/banner.svg" alt="Secure ML: Attacks and Defenses" width="100%"></p>

<p align="center">
![python](https://img.shields.io/badge/python-3-3776AB) ![PyTorch](https://img.shields.io/badge/PyTorch-2-EE4C2C) ![topic](https://img.shields.io/badge/topic-adversarial_ML-8957e5) ![notebooks](https://img.shields.io/badge/notebooks-15-6b7785)
</p>

> **How do you break a machine learning model, and how do you defend it?** Fifteen notebooks that attack and defend models across the whole ML lifecycle, from training data to deployment.

## Highlights

- **Evasion:** FGSM drops an MNIST classifier from **96.1%** to **39.3%** accuracy at ε = 0.1, and 50-step PGD takes it to **0%**. Adversarial training holds **83.6%** under PGD
- **Backdoors:** a small corner-patch trigger makes the model predict class 9 with **100%** success while clean accuracy stays at **98.9%**
- **Poisoning:** flipping 20% of labels costs under 1 point of accuracy, which is exactly why it is hard to notice
- **Secure pipeline:** in the capstone, poisoning cuts accuracy from **97.9% to 84.5%**; it ends with a defense ablation (DP-SGD, adversarial training) and a measurable deployment security checklist
- **Privacy:** membership inference, differential privacy (DP-SGD), federated learning and synthetic data

## Results

| Experiment | Result |
| --- | --- |
| FGSM, ε = 0.05 / 0.1 / 0.2 / 0.3 | 79.6% / 39.3% / 2.4% / 0.05% accuracy |
| PGD, 50 steps: standard vs adversarially trained model | 0.0% vs 83.6% accuracy |
| Backdoor attack success (trigger → class 9) | 100%, clean accuracy 98.9% |
| Label flipping, 0% → 20% poisoned | 97.2% → 96.3% accuracy |
| Secure pipeline, baseline vs poisoned | 97.9% vs 84.5% accuracy |
| Membership inference AUC (best protection) | 0.571 |
| Spam filter evasion | Spam → ham with 3 word swaps |

<table>
<tr>
<td width="50%"><img src="assets/fgsm_accuracy.png" alt="Model accuracy versus FGSM epsilon"></td>
<td width="50%"><img src="assets/targeted_attack.png" alt="Targeted adversarial example: a 7 classified as 2"></td>
</tr>
<tr>
<td><img src="assets/backdoor_trigger.png" alt="Clean and triggered digits for the backdoor attack"></td>
<td><img src="assets/label_flip.png" alt="Accuracy versus label-flip poison fraction"></td>
</tr>
</table>

<p align="center"><img src="assets/baseline_vs_secure.png" alt="Baseline versus secured model under attack" width="100%"></p>

## Threat map

```mermaid
flowchart LR
  subgraph Training
    P[Data poisoning<br/>Labs 3a, 3b]
    T[Trojans & supply chain<br/>Labs 4a, 4b]
  end
  subgraph Inference
    E[Evasion: FGSM, PGD<br/>Lab 2, Assignment 1]
    S[Sponge attacks<br/>Labs 5a, 5b]
  end
  subgraph Privacy
    M[Membership inference<br/>Lab 6a]
    D[DP-SGD, federated,<br/>synthetic data<br/>Labs 7a, 8a, 8b]
  end
  P --> X[Secure ML pipeline<br/>Assignment 2]
  T --> X
  E --> X
  S --> X
  M --> X
  D --> X
```

## Notebooks

| Notebook | Topic | Run |
| --- | --- | --- |
| [lab1_dnn_training_robust_models.ipynb](notebooks/lab1_dnn_training_robust_models.ipynb) | Training baselines and robust models | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab1_dnn_training_robust_models.ipynb) |
| [lab2_evasion_attacks.ipynb](notebooks/lab2_evasion_attacks.ipynb) | FGSM and PGD adversarial examples, targeted and untargeted | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab2_evasion_attacks.ipynb) |
| [lab3a_label_flipping.ipynb](notebooks/lab3a_label_flipping.ipynb) | Label flipping and sample injection | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab3a_label_flipping.ipynb) |
| [lab3b_backdoor_attacks.ipynb](notebooks/lab3b_backdoor_attacks.ipynb) | Backdoor triggers | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab3b_backdoor_attacks.ipynb) |
| [lab4a_trojans_supply_chain.ipynb](notebooks/lab4a_trojans_supply_chain.ipynb) | Model trojans and supply-chain attacks | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab4a_trojans_supply_chain.ipynb) |
| [lab4b_trojan_detection.ipynb](notebooks/lab4b_trojan_detection.ipynb) | Trojan detection and certified defenses | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab4b_trojan_detection.ipynb) |
| [lab4b_exercise_solutions.ipynb](notebooks/lab4b_exercise_solutions.ipynb) | Lab 4b exercise solutions | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab4b_exercise_solutions.ipynb) |
| [lab5a_sponge_attacks.ipynb](notebooks/lab5a_sponge_attacks.ipynb) | Sponge attacks on latency, memory and throughput | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab5a_sponge_attacks.ipynb) |
| [lab5b_sponge_defenses.ipynb](notebooks/lab5b_sponge_defenses.ipynb) | Input validation and resource limits | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab5b_sponge_defenses.ipynb) |
| [lab6a_membership_inference.ipynb](notebooks/lab6a_membership_inference.ipynb) | Membership inference and regularisation | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab6a_membership_inference.ipynb) |
| [lab7a_synthetic_tabular_data.ipynb](notebooks/lab7a_synthetic_tabular_data.ipynb) | VAE and GAN synthetic tabular data | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab7a_synthetic_tabular_data.ipynb) |
| [lab8a_differential_privacy.ipynb](notebooks/lab8a_differential_privacy.ipynb) | Differential privacy and DP-SGD | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab8a_differential_privacy.ipynb) |
| [lab8b_federated_adversarial.ipynb](notebooks/lab8b_federated_adversarial.ipynb) | Federated learning and adversarial training | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/lab8b_federated_adversarial.ipynb) |
| [assignment1_spam_evasion.ipynb](notebooks/assignment1_spam_evasion.ipynb) | Guided word-swap evasion of a spam filter | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/assignment1_spam_evasion.ipynb) |
| [assignment2_secure_ml_pipeline.ipynb](notebooks/assignment2_secure_ml_pipeline.ipynb) | End-to-end secure ML pipeline and deployment checklist | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matildamigwi74-bit/Secure-ML-Attacks-Defenses/blob/main/notebooks/assignment2_secure_ml_pipeline.ipynb) |

## Run it

```bash
git clone https://github.com/matildamigwi74-bit/Secure-ML-Attacks-Defenses.git
cd Secure-ML-Attacks-Defenses
pip install -r requirements.txt
jupyter lab
```

All notebooks run on Colab with a free GPU and download MNIST or CIFAR-10 automatically.
