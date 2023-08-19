uGene
Working title: Improve phylogenetic profiling with uMap data science

Project Group
[Vinh Tran](mailto:tran@bio.uni-frankfurt.de)
[Ingo Ebersberger](mailto:ebersberger@bio.uni-frankfurt.de)
[Mattis Kaumann](mailto:s8073936@stud.uni-frankfurt.de)
Project motivation
Genetic profiling plays a significant role in our research group, enabling us to gain insights into gene behavior and evolutionary relationships. Phylogenetic profiles have proven to be highly useful in various applications, and PhyloProfile is our primary tool for this purpose. However, interpreting the information within these profiles can be challenging, mainly due to the large volume of data and the order in which genes are presented.

To address these challenges, we propose a novel approach that integrates the uMap algorithm, known for its speed and accuracy in single-cell clustering, to improve the interpretability of phylogenetic profiles. Two primary downsides of standard phylogenetic profiling are present.

Firstly, the size of the data poses difficulties, as each gene is associated with a comprehensive column of information representing its orthologs in various taxa. This can be overwhelming, particularly with large datasets. The second challenge lies in the order of genes within the profiles.

PhyloProfile selects one order from many possible arrangements of genes and this choice directly impacts the outcomes of the possible investigation. Although PhyloProfile has a couple of cluster algorithms to determine this order. This reduction to a one-dimensional representation is just one of many possible, which can limit the effectiveness of the analysis.

To overcome these challenges, we propose the usage of the uMap algorithm. Thereby we end up in clusters, where every gene is represented by one dot and because of the uMap architecture, there will not be guided by a one-dimensional structure.

Project Implementation
To begin, we have chosen to utilize the uMap clustering algorithm provided by the sklearn Python library. We create a data pipeline to cluster any subset of data with manual settings downloaded from PhyloProfile software. This includes .out and .phyloprofile files.

As well we provide an express version with a graphic user interface, to manage the input conversation, the cluster job, and the result presentation. For those use cases, with large datasets or polluted datasets, where an all-in-one solution is not useful we as well introduce a command line interface.

The whole pipeline is organized in three steps. First data collection and translation, then in the second step perform the uMap clustering and at least the result presentations. The first step is performed by the outToCSV.py converter script. The second and main analytic process is implemented into the main.py file. The display part is managed from the uGen.py which includes a user interface to perform the most common use case of the upstream scripts.

To keep it simple as possible, all handover data are stored in one molten data frame as Pandas readable .csv-file.

How to install
Download all files from [uGene Download](https://github.com/Mattisudu/uGene/).

Extract these files into the installation location.

Installation with Pip
To install uGene, first, open the 'packages.txt' file and install all the necessary Python libraries or use the following command to install pip requirements file:

bash
Copy code
pip install -r requirements.txt
Once all the packages are successfully installed, run the 'uGeneGUI.py' file using Python:

bash
Copy code
python3 uGeneGUI.py
The interpreter will provide you with an IP address and a port number, which you should open in your preferred browser.

Installation with Conda/Pip
If you have Conda, you can create a dedicated environment for uGene and install all the required dependencies. If Conda is not already installed, please install Anaconda on your system and add Conda to your system's PATH.

Follow these steps:

Create and activate a Conda environment named 'uGene':

bash
Copy code
conda create -n uGene
conda activate uGene
Install and use 'pip' in the Conda environment:

bash
Copy code
conda install pip
pip install -r requirements.txt
Enable PhyloProfile support
To enable the PhyloProfile support, make sure you can open your profiles with PhyloProfile. Follow the installation instruction and FAQ thread on the [PhyloProfile wiki](https://github.com/BIONF/PhyloProfile).

Assuming that R is installed and usable on your machine, ensure R is added to the path and callable by the command line.

Windows users can use the following command:

bash
Copy code
setx /M path "%path%;YourRInstallationPath\bin\x64  
Pipeline Usage
... (continued as above, with headers adjusted accordingly)

You can take this markdown and create the respective pages on your GitHub Wiki. Ensure that any links are working correctly and that the layout suits your needs.