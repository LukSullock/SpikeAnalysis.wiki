
# Definitions
Anaconda Prompt    - A terminal with Conda installed. The terminal will have `(base)` before the directory path.\
Conda              - A package manager for Python.\
Directory          - A hierarchical structure of folders.\
Environment        - \
GUI                - \
Libraries          - \
IDE                - \
Packages           - \
Python             - \
Spyder             - \
Statements         - \
Terminal           - \
`Text, code block` - Green text denotes code or text that can be directly copied or viewed. If there is text between `< >`, it should be replaced with the correct variable.\
UI                 - \
Variables          - 

# Installing Python
## Install Conda
1. Go to [Miniconda — Anaconda documentation](https://docs.anaconda.com/miniconda/)
   * If you encounter problems with Miniconda an alternative is Conda-Forge, which can be downloaded at [GitHub - conda-forge/miniforge: A conda-forge distribution.](https://github.com/conda-forge/miniforge)

![Screenshot 2024-09-06 150455](https://github.com/user-attachments/assets/323c92b5-2f19-41a0-a33e-79648fc0c8cf)

2. Scroll down to the latest installer links.

![Screenshot 2024-09-06 150508](https://github.com/user-attachments/assets/4a1d00d5-ef4d-423b-a5d5-fb0890f2001c)

3. Download the correct installer for your operating system.
   * For Apple and Linux operating systems, make sure you download the correct installer. To know which one you need for apple computers, click on the `Apple symbol` in the top left hand corner, then click on `About this Mac`, if the processor name contains `Intel`, download the installer with `intel` and `pkg` in the installer name, otherwise get the one with `m1` and `pkg` in the name:

![thumbnail_Schermafbeelding 2024-09-30 om 16 17 07](https://github.com/user-attachments/assets/1337b5ab-2a11-4b29-9706-e3129797a842)
<img width="295" alt="thumbnail_Schermafbeelding 2024-09-30 om 16 16 39" src="https://github.com/user-attachments/assets/e892146d-c609-4aa3-b88b-19a1b978f93d">

4. Once downloaded, open the installer. Agree to the license terms.

![Screenshot 2024-09-06 145045](https://github.com/user-attachments/assets/7fb3eb0e-a618-49ce-b6f9-3a5b27d40b94)

5. After agreeing to the terms, make sure that the option  `Just \space Me \space (recommended)` is selected and click Next.

![Screenshot 2024-09-06 145109](https://github.com/user-attachments/assets/c41d06fc-75de-409a-8115-57ff9d62f8bf)

6. Leave the install location as is, and click Next.

![Screenshot 2024-09-06 145149](https://github.com/user-attachments/assets/e3396c64-2c3b-4438-8d41-843aa9beb0c9)

7. Make sure the following boxes are selected, then click Install.

![Screenshot 2024-09-06 145237](https://github.com/user-attachments/assets/1c05c310-4034-4f98-8aa7-f1cedcd04d94)

8. After installation has finished, click Next. Then uncheck both boxes, then click Finish.

![Screenshot 2024-09-06 153150](https://github.com/user-attachments/assets/3760217c-9ba9-4ff2-aaab-d5340fc0553b)

## Creating a new Conda environment
A conda environment is a separate space with its own collection of packages and libraries. These separate spaces are so that unnecessary packages and libraries won’t interfere with the ones you use.

1. Open the anaconda prompt
   * On Apple computers, Conda is automatically installed in the terminal. Therefor the terminal should be opened instead of the anaconda prompt. To open it, see: https://support.apple.com/en-gb/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac

![Screenshot 2024-09-06 153613](https://github.com/user-attachments/assets/39a5f0b5-48f3-477f-9cc8-cbb1dcac0af0)

2. Type in: `conda create -c conda-forge -n Neuro python=3.12 spyder numpy scipy pandas matplotlib`, then press Enter
   * This creates an environment called "Neuro" with the Python version 3.12 and the libraries spyder, numpy, scipy, pandas, matplotlib, and their dependencies installed.

![Screenshot 2024-09-06 153715](https://github.com/user-attachments/assets/f0db7a31-93ba-41e0-b582-df7d36d4e539)

3. When prompted to proceed, type in: `y`, then press Enter

4. Type in: `conda activate Neuro`, then press Enter.
   * This activates the environment, allowing you to work in it.
5. Type in: `conda config --env --add channels conda-forge`, then press Enter.
   * This adds the conda-forge channels as channels, which tend to be faster.
6. Type in: `conda config --env --set channel_priority strict`, then press Enter.
   * This ensures that the conda-forge channel is used after updates in the environment.


# Using Python in Spyder


# Creating a GUI with PyQt5