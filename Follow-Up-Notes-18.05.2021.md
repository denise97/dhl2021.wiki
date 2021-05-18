# Cleaned Dataset
1. Do not remove sections completely
2. ### Continue threshold cleaning
   * Incorporate parameter values
   * Do we need to adapt the high threshold
   * Do we need to adapt the low threshold
   * Do we need to adapt both thresholds
     -   In case they overlap, take the last plausible value 

# Chunking
1. For now, chunk after 65 minutes - keep script flexible to re-run in future for different rule
2. Calculate Sampling Rates for chunks - to provide good input to the model, we need an adapted sampling rate - e.g. take the most representative measure within one hour - resample to exactly 60 mins.
3. Re-do Chunking cross parameter
   * Currently chunking is being done by ICUSTAY_ID/ITEMID, in order to not limit ourselves right from the beginning, we should also create chunks that incorporate all parameter ITEMIDs
   * Analyze: with current chunking - how is the distribution by ICUSTAY_ID -> mainly same chunks for all parameters or differing?

# Medication Analysis
1. It is ok to focus on INPUTEVENTS
2. Not only look at time after alarm, but also before -> One hour before, one hour after
3. Continue as planned - introduce flag to highlight "medically relevant" alarms