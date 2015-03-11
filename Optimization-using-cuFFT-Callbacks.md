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

Future Variations that should be safe

* Store template as real phase, calculate both phases within input callback
* Store SNR timeseries as fp16
* Move portion of thresholding code into output callback. 

Future Variations that need accuracy checking

* Load template and/or data as fp16

Callback wishlist 

* Callbacks for input/output of intermediate steps in the FFT

### Tesla K10 Results ###

