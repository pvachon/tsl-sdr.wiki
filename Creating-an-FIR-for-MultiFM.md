One of the sharp edges of `multifm` is that it requires you specify the filter to be used during channelizing. This is in part for simplicity, but also because `multifm` is designed to run in very limited capability environments. The design principle behind `multifm` is that it is not an exploratory tool -- that's what applications like `gqrx` are for. Rather - `multifm` is a production tool, that you're using to support some SDR-based workflow.

This is intended to be a quick guide to how to create a finite impulse response (FIR) filter for use with `multifm` for your particular application.

# FIR Filter Design Basics
We need to design a filter that prevents aliasing when we downsample the signal. Since `multifm` is cutting up the spectrum, potentially for dozens of channels, we want to make sure these channels don't interfere with each other as we decimate the signal to whatever the channel bandwidth is.

For example, if you're capturing a 1 MHz chunk of the spectrum, with 8 channels, each that are 25kHz wide, you'll need a low-pass filter that will, when shifted to a particular frequency will cut out each of the other 7 channels.

Another important detail: when designing this filter, you will need to design it at baseband, as a low-pass filter. This means that the filter is centred around the 0 Hz point. This results in a filter where all taps are real-valued, which makes it a lot easier to work with.

For our example above, a signal might actually only "occupy" 15kHz of a 25 kHz channel. This means your pass band will need to be roughly 15 kHz wide (centred about the centre frequency of the channel). Your stop band would ideally start at 25 kHz, and would attenuate any other signals to a point where they're not going to interfere with the downsampling process.

However, when designing a low-pass filter, remember that the filter is symmetric about baseband. As such, the parameters most filter design tools will take represent half the bandwidth of the full filter. This is because the tool is assuming the input signal is real-valued, at baseband; this isn't the case for `multifm`, but it takes care of this for you. Effectively though, this means you halve the values for bandwidth when using most filter design tools.

One other thing to be aware of: the sharper the cut and roll off of your filter, the more taps you'll require to represent that filter. This increases the computational complexity per sample, and can become costly to compute. A FIR with maybe 512 taps isn't going to hurt too badly, but a FIR with thousands of taps will have a hard time keeping up with the real-time signal being captured. It follows that by increasing the attenuation of the stop band (usually measured in dB), you'll end up with a larger filter kernel.

# `gr_filter_design` Tutorial
Imagine you wanted to capture the 1MHz band that contains Family Radio Service (FRS). Each channel is 12.5 kHz wide. We'll need to design a filter that will have a pass band of approximately 8kHz, and with a stop band that starts around 12.5 kHz (or a bit wider).

Fire up `gr_filter_design` and set it up as follows:
![gr_filter_design screenshot](https://user-images.githubusercontent.com/1207025/55683676-485e5000-5910-11e9-9543-60abfe336f07.png)

Set your sampling rate up front to 1MHz. This is required to ensure the filter is scaled appropriately.

You'll want to design a Low-Pass Filter, set the pass band to 4kHz (half the bandwidth of the full bandpass filter once we shift from baseband), 8kHz stop band at which attenuation will be approximately 40dB (a lot). I usually design these filters at unity gain (Filter Gain of 1), since `multifm` can scale the gain for the filter during setup. Click `Design Filter` and the Remez algorithm will chug away in the background.

In this case, you'll get a 455 tap FIR (big, but not impossibly so). Click the `Filter Coefficients` tab, and grab the entire contents. You'll need to craft this into a JSON file with the following structure:

```js
{
  "lpfTaps" : [ array of taps copied from filter designer ],
  "sampleRate" : 1000000,
  "passBandHz" : 4000,
  "stopBandHz" : 8000
}
```

Now when you start `multifm`, specify the JSON file you just created, in addition to the other configuration file(s) on the command line. Remember that `multifm` will craft its configuration from all the JSON files you specify, in the order you've specified them.

Finally, for further inspiration on how the filters look, have a glance in `etc/` of the source repo for a few sample FIRs for `multifm`.

# Shmoocon Talk
nop and I did a Shmoocon talk that detailed some of how this works for `multifm`. It's a bit dense, but have a look at [the video on Youtube](https://www.youtube.com/watch?v=y4UJOdBRMa4) for some more info.