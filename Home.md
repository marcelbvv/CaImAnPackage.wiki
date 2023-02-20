Welcome to the CaImAnPackage wiki!

# Installation
1. Download package from GitHub
2. Install Anaconda (https://docs.anaconda.com/anaconda/install/index.html)
3. Create new environment in Anaconda:
- Open the terminal or Anaconda prompt
- Change working directory to the package location (i.e. `cd /Users/User/Downloads/CaImAnPackage`)
- Type: `conda env create --name caimanpackage --file=environments.yml`
4. Activate new environment
`conda activate caimanpackage`
5. Run package
`python caimanpackage`


# Basic use
This package relies on the following organisation of data:

```bash
├── 2022.05.20
    ├── M_20
        ├── T_01
            ├── suite2p
                └── plane0
                    ├── F.npy
                    ├── Fneu.npy
                    ├── iscell.npy
                    ├── ops.npy
                    ├── spks.npy
                    └── stat.npy
            ├── T_01.txt
            ├── Tseries_01.xml
            └── Vid_01_proc.npy
        ├── T_02
        ├── T_03
        ├── T_04
        └── T_05
    └── M_21
├── 2022.05.21
├── 2022.05.22
└── 2022.05.23
```
In order to run an analysis, a dataset is required. A dataset (usually grouped by genotype or experiment) is a file containing a list of the locations of experimental data.
## Creating dataset
1. In the main menu, click on 'Create Dataset'
2. Follow instructions
## Running Analysis
1. In the main menu, click on 'Run Analysis'
2. An settings window will open. Either define settings or load a previously saved settings file
3. Select the Dataset to run analysis on
4. Press 'Run Analysis'

   Note: Depending on the size of your dataset, this can take several minutes. Expect around 2 minutes per recording
 
## Visualize data

## Compare datasets and generate plots or excel files

