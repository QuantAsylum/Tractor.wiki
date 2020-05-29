## AuditionA01
Allows operator to audition a wave file. This can be helpful for checking volume and tone controls.\
**WAV File Name::**  ???\
**Output Level (0..1):**  ???\
**Operator Instruction::**  ???\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## EfficiencyA07
Measures the efficiency of the amplifier under test. This is done by measuring amplifier output power and measuring amplifier input power (supply voltage and supply current). The ratio of these measurements is the efficiency, expressed in % (0..100). If both Left and Right are selected, then the assumption is that the channels are sharing the power into the amp equally. If a single channel is specified, then the other channel output will be muted and the assumption is the specified channel is using the the full power into the amplifier. \
**Amp Voltage:**  ???\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum Efficiency to Pass (%):**  ???\
**Maximum Efficiency to Pass (%):**  ???\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## FreqResponseA01
Measures the frequency response using a chirp and compares to a mask. NOTE: FFT should be >32768.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Smoothing (1/N), N=:**  ???\
**Mask File Name:**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## FreqResponseA03
Measures the frequency response into the specified load using a chirp and compares to a mask.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Smoothing (1/N), N=:**  ???\
**Mask File Name:**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## GainA01
Measures the gain at a specified frequency and amplitude. Results must be within a given window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum Gain to Pass (dB):**  ???\
**Maximum Gain to Pass (dB):**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## GainA03
Measures the gain at a specified frequency and amplitude at a specified load impedance. Results must be within a given window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum Gain to Pass (dB):**  ???\
**Maximum Gain to Pass (dB):**  ???\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## GainSorted3A01N
Measures the gain at a specified frequency and amplitude on the left channel. The results must fall into 1 of 3 ranges to be considered a 'pass'. If the measured gain falls outside of these 3 ranges, it is considered a 'fail'. The operator will be prompted in the pass/fail screen with a message corresponding to a particular gain range. This allows performance sorting by an operator.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**:**  \
**Minimum Gain to Pass Sort 0 (dB):**  ???\
**Maximum Gain to Pass Sort 0 (dB):**  ???\
**Operator Message Sort 0:**  ???\
**:**  \
**Minimum Gain to Pass Sort 1 (dB):**  ???\
**Maximum Gain to Pass Sort 1 (dB):**  ???\
**Operator Message Sort 1:**  ???\
**:**  \
**Minimum Gain to Pass Sort 2 (dB):**  ???\
**Maximum Gain to Pass Sort 2 (dB):**  ???\
**Operator Message Sort 2:**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## GainSorted5A01N
Measures the gain at a specified frequency and amplitude. The results must fall into 1 of 5 ranges to be considered a 'pass'. If the measured gain falls outside of these 5 ranges, it is considered a 'fail'. The operator will be prompted in the pass/fail screen with a message corresponding to a particular gain range. This allows performance sorting by an operator.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**:**  \
**Minimum Gain to Pass Sort 0 (dB):**  ???\
**Maximum Gain to Pass Sort 0 (dB):**  ???\
**Operator Message Sort 0:**  ???\
**:**  \
**Minimum Gain to Pass Sort 1 (dB):**  ???\
**Maximum Gain to Pass Sort 1 (dB):**  ???\
**Operator Message Sort 1:**  ???\
**:**  \
**Minimum Gain to Pass Sort 2 (dB):**  ???\
**Maximum Gain to Pass Sort 2 (dB):**  ???\
**Operator Message Sort 2:**  ???\
**:**  \
**Minimum Gain to Pass Sort 3 (dB):**  ???\
**Maximum Gain to Pass Sort 3 (dB):**  ???\
**Operator Message Sort 3:**  ???\
**:**  \
**Minimum Gain to Pass Sort 4 (dB):**  ???\
**Maximum Gain to Pass Sort 4 (dB):**  ???\
**Operator Message Sort 4:**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## IdInputA00
Prompts the user to enter some information as a string. This function returns 'pass = true' if the user entered something, it will be converted to upper case and leading and trailing spaces will be removed, but no further qualification is performed on the input string. If the user hit cancel or if the string is empty, then 'pass = false' is returned\
**Prompt Message::**  ???\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ImdA01
Performs IMD ITU Test. This test generates dual tones at 19 and 20 KHz, each with a level 3 dB below the specified amplitude. The combined amplitude of the tones will be the value specified in the test parameters. The resultant mixing product at 1 KHz is measured, and the amplitude relative to the specified amplitude is computed. If the amplitude relative to the specified output amplitude is within the specified window limits, then the test is considered to pass.\
**Minimum Level to Pass (dB):**  ???\
**Maximum Level to Pass (dB):**  ???\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ImdA03
Performs IMD ITU Test. This test generates dual tones at 19 and 20 KHz, each with a level 3 dB below the specified amplitude and at the specified load. The combined amplitude of the tones will be the value specified in the test parameters. The resultant mixing product at 1 KHz is measured, and the amplitude relative to the specified amplitude is computed. If the amplitude relative to the specified output amplitude is within the specified window limits, then the test is considered to pass.\
**Minimum Level to Pass (dB):**  ???\
**Maximum Level to Pass (dB):**  ???\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Load Impedance:**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ImpedanceA03
Measures the output impedance of an amplifier by making a measurement at two load points using the QA450.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum Impedance to Pass (Ω):**  ???\
**Maximum Impedance to Pass (Ω):**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## MicCompareA01
Compares a reference microphone (left channel) to a test microphone (right channel). The difference (L-R) is displayed and compared to a specified mask.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Windowing (mS) (0=none):**  ???\
**Smoothing (1/N), N=:**  ???\
**Mask File Name:**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**Check Phase:**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## PowerA14
Sets the power state on the QA450 and measures the current in that state.\
**Power Enabled:**  ???\
**Minimum Current to Pass (A):**  ???\
**Maximum Current to Pass (A):**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## PromptA00
Instructs the user to complete an action. A PNG image (512x384) may be specified as an instruction aid, and the operatormay optionally decide if the action succeeded or failed. If an image is specified, it will be stretched to fit, maintainingits current aspect ratio.\
**Prompt Message::**  ???\
**Bitmap File Name::**  ???\
**Display Fail Button:**  ???\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## RmsLevelA01
Measures the RMS level in the specified bandwidth. If the resulting measurement is within the specified limits, then 'pass = true' is returned.\
**Maximum Level to Pass (dBV):**  ???\
**Minimum Level to Pass (dBV):**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**RMS Measurement Start (Hz):**  ???\
**RMS Measurement Stop (Hz):**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## RmsLevelA03
Measures the RMS level in the specified bandwidth with the indicated load applied. If the resulting measurement is within the specified limits, then 'pass = true' is returned.\
**Maximum Level to Pass (dBV):**  ???\
**Minimum Level to Pass (dBV):**  ???\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**RMS Measurement Start (Hz):**  ???\
**RMS Measurement Stop (Hz):**  ???\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ShellA00
Executes a shell command with specified arguments. Waits for the specified time for the shell command to complete. If the shell command completes in that time, the test is passed. If not, the test is terminated.\
**Process Name::**  ???\
**Arguments::**  ???\
**Timeout (sec):**  ???\
**Run Minimized:**  ???\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ThdA01
Measures THD at a given frequency and amplitude. Results must be within a given window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum THD to Pass (dB):**  ???\
**Maximum THD to Pass (dB):**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ThdA03
Measures THD at a given frequency and amplitude at a given load. Results must be within a given window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum THD to Pass (dB):**  ???\
**Maximum THD to Pass (dB):**  ???\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ThdB03
Measures THD at a given frequency and amplitude at a given load with power indicated. Results must be withing the specified window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Minimum THD to Pass (dB):**  ???\
**Maximum THD to Pass (dB):**  ???\
**Load Impedance (ohms):**  Specifies the load impedance seen by the DUT.\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\
## ThdNA01
Measures THD+N at a given frequency and amplitude over the specified bandwidth. Results must be within a given window to pass.\
**Test Frequency (Hz):**  The frequency of the QA401 generator.\
**Analyzer Output Level (dBV):**  The level of the QA401 generator.\
**Start Frequency (Hz):**  ???\
**Stop Frequency (Hz):**  ???\
**Minimum THD+N to Pass (dB):**  ???\
**Maximum THD+N to Pass (dB):**  ???\
**Analyzer Input Range:**  This specifies the maximum input level that will be used for the measurement. On the QA401, valid values are 6 and 26 dBV. Make sure to set this value correction to ensure you are getting the resolution you need.\
**FFT Size (k):**  The size of the FFT that will be used for the test. Smaller FFTs run faster, while larger FFTs have more resolution\
**Retry Count:**  The number of times a failed test will be automatically retried before determinging the failure is legitimate.\
**Measure Left Channel:**  If checked, the left channel will be displayed and measured. If not checked, the left channel will be muted and will not be displayed\
**Measure Right Channel:**  If checked, the right channel will be displayed and measured. If not checked, the right channel will be muted and will not be displayed\
**Display Y Max:**  The maximum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Display Y Min:**  The minimum value to be set for the Y axis. The HTML log will collect screen shots, and setting this ensures the screen capture is showing relevant regions.\
**Pre-analyzer Input Gain (dB):**  The amount of gain, in dB that is present at the input of the analyzer. Some instruments, such as the QA450, have built in levels of gain in their outputs. If so, that can be specified here.\
**Test Name:**  The name of the test. This must be unique and should be something meaningful to you as you will see this in the logs\