Processed HD5 files can be loaded with pandas HDFStore.

Each file contains 3 dataframes:

* 'pulses':
 
   Contains marcobunch data, is indexed by macrobunch number. Columns are: 
   * Timestamp
   * photon energy from undulator setting
   * photon energy from OPIS
   * delay stage actual position
   * attenuator waveplate actual position
   * retarder voltage
   
* 'shotsData':

   Contains shot by shot metadata. Is indexed with a multindex tuple (pulseId, shotId). Columns are:
   * GMD
   * Uv laser power

* 'shotsTof':

   Contains actual shot by shot TOF data. Is indexed as shotsData. Columns are individual samples, column names are corresponding electron energies. Retarder data is ***NOT*** included => energies must be shifted by retarder value.