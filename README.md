<h1 align="center">Hi, I'm Lawson 👋</h1>

<p align="center">
  Undergraduate at <b>UC San Diego</b><br>
  I build data pipelines for robot learning and study how neural networks represent information.
</p>

<p align="center">
  <a href="https://lawson-dong.vercel.app/">Website</a> ·
  <a href="https://dev.to/lawson_dong">Writing</a> ·
  <a href="https://github.com/Lawson-Dong/representation-alignment-">Research notes</a>
</p>

## What I'm building

<img align="right" src="./assets/white-cat.gif" width="116" height="116" alt="A white pixel cat with one blue eye and one golden eye">

**[WaterPipe AI](https://github.com/Lawson-Dong/WaterPipe-AI-Data-Infra) · Data infrastructure for embodied AI**

When two robot arms pass a cube in midair, how can you tell from the recording whether the handoff worked?

The cube’s final position alone can’t tell you whether the second arm caught it in midair or picked it up off the table. I’m building a pipeline that records manipulation tasks in ManiSkill 3 and MuJoCo, saves trajectories to HDF5, and [checks the handoff offline](https://github.com/Lawson-Dong/WaterPipe-AI-Data-Infra#offline-validation). One check looks for at least two consecutive frames where both grippers hold the cube before the second arm takes over.

## Selected experiments

**[TailNet](https://github.com/Lawson-Dong/Dynamic-correction-of-GPD-distribution-DL/blob/Deep-Learning-Model/tail_model.py) · Modeling rare losses**

How likely is tomorrow’s loss to exceed a threshold, and if it does, by how much? I use a neural network to estimate the probability of crossing the threshold and a gated mixture of generalized Pareto distributions to model the excess loss.

**[Representation geometry in ResNets](https://github.com/Lawson-Dong/Depth-Associated-Late-Stage-Representational-Anisotropy-in-Pretrained-ResNets/tree/main/experiment_1) · Where does effective dimensionality peak?**

I measured effective dimensionality using the participation ratio across 100 pairs of image classes. The average peaked at the end of Layer 4 in ResNet-18 and ResNet-34, but at the end of Layer 3 in ResNet-50, ResNet-101, and ResNet-152.

**[nano-GPT](https://github.com/Lawson-Dong/nano-GPT) · A small Transformer from scratch**

I reimplemented a GPT-style language model in PyTorch to follow the full path from tokenizing Shakespeare to sampling text on a laptop CPU.

---

Outside the terminal · **MyGO!!!!!** & **Girls Band Cry** 🎸
