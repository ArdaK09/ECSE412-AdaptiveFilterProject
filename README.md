# ECSE412-AdaptiveFilterProject

## Opening/Running the **Python** Notebook

1) Create the python environment. *Must have python installed:* `python3 -m venv .venv`
2) Activate the environment
    - Windows
      - cmd: `.venv\Scripts\activate.bat`
      - Powershell: `.venv\Scripts\Activate.ps1`
    - Mac/Linux: `source .venv/bin/activate`
3) Download the required packages for the project `pip3 install -r requirements.txt`.
4) The above command should've installed jupyter which will run the notebook. To run the web interface: `jupyter notebook`
5) Navigate to your browser and select the file of interest: `LMS.ipynb` or `RLS.ipynb`, then from the menu bar select *Run All*.

After these steps you should see the figures in the report and the implementation of the algorithms.

After being done, you can easily leave the python venv via `deactivate` and delete everything by `rm -rf .venv` (PowerShell: `Remove-Item -Recurse -Force .venv`).

## Project Outline

This project implements the following ALE filter with LMS and RLS algorithms:

```text
x[n] ──┬──────────────────────────────(-)──► e[n] ≈ s[n]   (the output)
       │                               ▲
       └─► z^(−nD) ─► FIR h[k,n] ──► î[n]
                     (adapted by LMS / RLS using e[n])
```

The FIR filter's goal is to predict the interference using its M+1 taps `h[0,n], ..., h[M,n]`. </br>
In the stationary tests, a white Gaussian noise signal `s[n]` is mixed with a fixed-frequency sinusoid `i[n]` to create the input `x[n]`.
The sinusoid's phase is drawn at random in each Monte Carlo run, so the learning curves are averaged over all starting phases.
Because of the delay, the white noise is uncorrelated with the filter's input, so the filter can only predict the correlated part of the signal (the interference) and outputs `î[n]`.
Subtracting `î[n]` suppresses the interference frequency, and the output `e[n]` is mostly `s[n]`.
