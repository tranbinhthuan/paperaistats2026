# Minimax-Optimal Two-Sample Test with Sliced Wasserstein
This repository contains the code for the paper "Minimax-Optimal Two-Sample Test with Sliced Wasserstein".
## Structure
- Folder `Optimization`: Contains the library for Projected Wasserstein https://arxiv.org/pdf/2010.11970 provided by the authors of the paper https://github.com/WalterBabyRudin/KPW_Test/tree/main/sync_Gaussian.
- `Powercomparison.ipynb`, `PowervsNumberProjection.ipynb`: Notebooks to reproduce the power comparison experiments.
All the results are saved in json files in the `results_powercomparison` folder.
- `SimulateNullDistribution.ipynb`: Notebook to simulate the null distribution of the test statistic as described in Section~13 in the supplementary material. The results will be saved json file `SimulatedNullDistribution.json`.
- `TypeIErrorResults.ipynb`: Notebook to reproduce the Type I error experiments. The results will be saved json file `TypeIErrorResults.json`. The mean and standard deviation of the Type I error can be found in Table 1 in the paper.
- `GPU_Timing_A100_GPU.ipynb`, `GPU_Timing_A100_GPU.ipynb`, `timingsCPU.ipynb`: Notebooks to reproduce the computational time experiments on different hardware for the case of Gaussian Mean Shift. Results prent in Figure 3 in the paper.
- `PlotNullDistribution.ipynb`: Notebook to plot the null distribution of the test statistic which is presented in Section~13 in the supplementary material.
- `PowerPlot.ipynb`: Notebook to reproduce the plots for Figure 1, Figure 2, Figure 4, Figure 6 in the paper.


