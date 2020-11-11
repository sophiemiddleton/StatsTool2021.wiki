Welcome to the StatsTool2021 wiki!

# Overview of the code

The code consists of (eventually) 3 "main" functions:

* main.py
* main_mu2eX.py
* main_mu2epos.py

These take care of the user input (in the form of command line paths to relevant NTuples) and pass the files to the import interfaces.

The import interfaces:

* ImportRecoData.py
* ImportGenData.py

use UpRoot to read in a given NTuple and store it as a Pandas data frame.

For each signal or background process, we require a generated and reconstructed momentum spectrum. These are produced within Mu2e Offline. We use TrkAna as the reconstructed format but in theory, any TTree can be used.

The histograms.py class stores a long list of ROOT histograms. This includes the converted generated and reconstructed momenta spectra. Reweighting is required for the DIO spectra which is passed through Mu2e Offline as a Flat spectrum between 90-110MeV/c. The DIO radiative corrections are calculated by Czarnecki et al for both Al and Ti and functions withing DIO.py parameterize the spectra and allow for reweighting.

The Histograms are then passed to the "functions" class.

# Function Class

3 sets of functions classes are written:

* Mu2eNegFunctions
* Mu2ePosFunctions
* Mu2eXFunctions

These contain all the statistics functions and yield calculations for each process. There is currently a lot of overlap i.e. StatsFunctions. I want to make this a separate class.

# Momentum Windows

There are two ways to get a result

* GetSingleResult - written within the Functions class and called from the Main class. This gives an SES and BFUL (90%CL) for a predefined momentum window.

* Fill Results - loops over a range of momentum windows and finds the window which gives the lowest BFUL(90% CL).

# DIO

The DIO class (DIO.py) takes care of weighting the DIO spectra by the Czernecki corrected spectra for Al or Ti

# RPC

The RPC class takes care of calculating the RPC background. In here there is a stopped pion NTuple defined for a given target type. Internal and External RPC are included separately.

# Mu2eX

This is an exotic channel - several spectra have been parameterized - we will try to look at our sensitivity to all.

# Example command line:

```python main.py --CEGen ../StatsTool_Data/Standard/GenCE.root --CEReco ../StatsTool_Data/Standard/RecoCE.root --DIOGen ../StatsTool_Data/Standard/GenDIO.root --DIOReco ../StatsTool_Data/RecoDIO.root --RPCintGen ../StatsTool_Data/GenRPC.root --RPCextGen ../StatsTool_Data/GenRPC.root --RPCintReco ../StatsTool_Data/RecoRPC.root --RPCextReco ../StatsTool_Data/RecoRPC.root```