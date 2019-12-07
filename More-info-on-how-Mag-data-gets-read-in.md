## In short:
### hdr.getquikData().unCalibdata returns uncalibrated data. 
### we do the wrong matrix calibration in sdr and then ignore it and do our lookup calibration in pmd. 
---------------------------------------------------------
The full chain is a mess and looks something like this:

- pmd.getdata calls hdr.getQuikdata()
-  hdr (hiresmag_data) is a class that has no init function, but imports from a parent class sdr.dtac_diag. 
- sdr refers to SSX_basics which has no dtac_diag, but imports ssx_data_read_basics, which does. 
- in ssx_data_read_basics, At the bottom of the init funtion, it calls _get_data, _makeFullData and _processData - see lines 928-930. These DO use the calibration file - HOWEVER, back in process mag data only the unCalibData gets used, which is uncalibrated, so things are only being calibrated once! 


Thus you need to have the calibration file, and it does get opened and used, but not on the data that actually gets used for analysis. To clarify, the calibration that gets applied is not compatible with what the calibration data actually is and thus mathematically can be used, but not physically. Tim's code (what's happening in ssx_data_read_basics) uses matrices to produce a better and more accurate calibration. However, the 4x4 calibration files are lookup tables instead of matrices because we couldn't get matrices since some of the channels were dead during calibration, but then came back to life once installed in the main machine. So we can't use the built in calibration, and also can't remove it because it messes up other things. 

#### so we do the wrong matrix calibration in sdr and then ignore it and do our lookup calibration in pmd. 


