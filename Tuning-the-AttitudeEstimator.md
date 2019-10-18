## Parameters

You can get parameters from the Python console of your Choreonoid simulation by

```python
ae.getProperties()  # in our OpenRTM script ae is the AttituteEstimator
```

### Covariances

The AttitudeEstimator has a number of covariance parameters describing how much the estimator "trusts" a given source. Low covariance means high trust, high covariance means low trust.

- ``state_init_cov``: initial state covariance (default: 1e-8)
- ``state_cov``: state covariance (@Mehdi: how to interpret this one?) (default: 3e-14)
- ``gyr_cov``: covariance on gyrometer measurements (default: 1e-10)
- ``lin_acc_cov``: covariance on accelerometer measurements (default: 1e-13)
- ``ori_acc_cov``: @Mehdi how to interpret this one? (default: 0.003)
- ``acc_cov``: @Mehdi how to interpret this one? (default: 0.003)

### Other parameters

- ``offset``: @Mehdi how to interpret this one? (default: 0,0,0)
- ``sampling_time``: time between two control cycles (_e.g._ 0.005 for HRP-4)
