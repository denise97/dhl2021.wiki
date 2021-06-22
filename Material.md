# Masterproject Predictive Maintenance for Patients

## General

* GPUs we have access to: ac922-02, ic922-01/02 and dgxa100-01

## Alarm Management in Intensive Care Units

### Materials

* [MIMIC-III](https://mimic.physionet.org/) has irregular vital parameters and alarm thresholds (but no alarm events)
  * **[MIMIC-III Clinical Database 1.4](https://physionet.org/content/mimiciii/1.4/)**
  * [MIMIC website](https://mimic.physionet.org/mimicdata/)
  * [MIMIC-III paper](https://www.nature.com/articles/sdata201635)
  * Guide/scripts [Create MIMIC-III in a local Postgres database](https://github.com/MIT-LCP/mimic-code/tree/master/buildmimic/postgres)
  * Tutorial [Querying MIMIC-III](https://mimic.physionet.org/tutorials/intro-to-mimic-iii/)
  * **Schema [mimic-schema-spy](https://mit-lcp.github.io/mimic-schema-spy/)**
  * CSVs following [RFC 4180 standard](https://tools.ietf.org/html/rfc4180)
  * ["To handle outliers, we make use of a list of clinically reasonable variable ranges provided in the source code repository of Harutyun-yan et al., which was developed in conversation with clinical experts, based on their knowledge of valid clinical measure range."](https://dl.acm.org/doi/pdf/10.1145/3368555.3384469?casa_token=gtpyTeSO0AUAAAAA:faCKlhVdSS4rYFFBoY22OfNfrbP18QoScU77ffS5iRTDRqktdikOdsyELv_EOr0dfl-3wSiLqUJz) citing [this CSV with selected ranges](https://github.com/YerevaNN/mimic3-benchmarks/blob/master/mimic3benchmark/resources/variable_ranges.csv)
* [HiRID](https://hirid.intensivecare.ai/) vital parameters with a high(er) time-resolution but no alarm data
  * **[HiRID, a high time-resolution ICU dataset 1.1.1](https://physionet.org/content/hirid/1.1.1/)**
* [eICU CRD](https://eicu-crd.mit.edu/) periodic vital parameters (every 5 minutes) but also no alarm data
  * **[eICU Collaborative Research Database 2.0](https://physionet.org/content/eicu-crd/2.0/)**
  * [eICU git repo](https://github.com/mit-lcp/eicu-code)
  * **[eICU website](https://eicu-crd.mit.edu/gettingstarted/access/)**
* GitLab Repos Jonas:
  * https://gitlab.hpi.de/jonas.chromik/mimic-alarms
  * https://gitlab.hpi.de/jonas.chromik/eicu-crd-forecasting
* Methods:
  * [TensorFlow tutorial on time series forecasting](https://www.tensorflow.org/tutorials/structured_data/time_series), but
we might want to start simpler with
  * (S)ARIMA(X) models, check out https://www.statsmodels.org/stable/index.html and http://alkaline-ml.com/pmdarima/
  * Time-series forecasting with Recurrent Neural Networks (RNNs) and Hidden Markov Models (HMMs)
 
 ## Federated Learning for Predicting Complications After Surgery
 
* Methods:
  * TensorFlow Federated (https://www.tensorflow.org/federated/tutorials/federated_learning_for_image_classification) or similar framework.
  * Simple Logistic Regression model vs. Neural Network
