### Kernels ###
We'll consider 3 of the kernels within the inner loop of the PyCBC analysis code.

 1. **correlate**

     The kernel multiples a complex template and data segment together to create the 'correlation' vector

 2. **ifft**

     Using cuFFT, we take the correlation vector and inverse FFT it to produce an SNR time series.

 3. **threshold**

     Peaks in the SNR timeseries are located by windows maximums within a window size. 

### Callback Variations ###

 1. No callback used
 2. Fuse the correlate and iFFT together
 3. (2) plus simply return zero for the second half of the correlation vector.

### Tesla K10 Results ###

